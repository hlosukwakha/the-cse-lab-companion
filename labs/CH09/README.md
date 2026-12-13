# Lab 9: Browser & Frontend Forensics: HAR 1.2 Redaction, Fake CORS `502`s, Embedded Cookies, Service Workers, and Web Vitals

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 9, §9.8, *Browser and frontend forensics*, page 120 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** Editorially reviewed synthetic/tabletop exercise; no live service reproduction was performed.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 9: Browser and Frontend Diagnostics

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline inspection of synthetic HAR 1.2 traces, DevTools Console logs, and HTTP headers; no cloud account required)
- **Prerequisites:** Read Chapter 9, especially §9.1–§9.6.
- **Synthetic Data Notice:** All domains (`app.kestrel-saas.example`, `api.kestrel-saas.example`, `portal.meridian-supply.example`, RFC 6761), tenant IDs (`tnt_meridian_01`), ticket IDs (`CASE-2026-2109`), session cookies (`SYNTH_LIVE_COOKIE_8831`), bearer JWTs, SAML/CSRF payloads, and emails (`anna.lindholm@meridian-supply.example`) are 100% synthetic. Never paste live customer HARs or real credentials into notes or AI tools.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Separate browser execution, network waterfall phases, CORS/CSP/HSTS security boundaries, modern cookie partitioning, and Service Worker caches without host shell access.
2. **Collect and verify:** Audit and redact a leaky **HAR 1.2** JSON trace (applying Chrome 130+ default sanitised export principles plus manual `postData`/query-token scrubbing) and interpret DevTools `Preserve log`, `Disable cache`, and `Bypass for network` controls.
3. **Discriminate and isolate:** Distinguish a "fake CORS error" (passing `OPTIONS` `204` followed by `POST` `502` lacking `Access-Control-Allow-Origin`) from an illegal wildcard+credentials CORS setup, diagnose an embedded iframe `SameSite=Lax` login loop, catch a stale Service Worker serving `v5.1.0`, and read `Server-Timing` + Core Web Vitals (`LCP`/`INP`/`CLS`) + Long Tasks (`>50 ms`).
4. **Act, escalate, and communicate:** Prescribe safe CORS, CSP (`Report-Only`), CHIPS cookie, and Service Worker remediations while catching a hazardous AI frontend recommendation.

---

## Synthetic Diagnostic Bundle (`CASE-2026-2109`, Kestrel Workbooks)

Inspect all five synthetic artefacts below and complete Parts 1–5 before opening [worked solutions](answers.md).

### Artefact 1: Leaky Synthetic HAR 1.2 Entry (`CASE-2026-2109`)

A Meridian Supply analyst exported an **unsanitised** HAR 1.2 trace during an SSO login redirect on **Kestrel Workbooks** (`app.kestrel-saas.example` → `api.kestrel-saas.example`, `tnt_meridian_01`):

```json
{
  "log": {
    "version": "1.2",
    "creator": {
      "name": "SyntheticBrowserDevTools",
      "version": "130.0"
    },
    "entries": [
      {
        "startedDateTime": "2026-12-11T10:06:12.110Z",
        "time": 1248,
        "request": {
          "method": "POST",
          "url": "https://api.kestrel-saas.example/v1/sso/callback?access_token=SYNTH_QUERY_TOKEN_4419",
          "headers": [
            {
              "name": "Origin",
              "value": "https://app.kestrel-saas.example"
            },
            {
              "name": "Cookie",
              "value": "ks_session=SYNTH_LIVE_COOKIE_8831; ks_csrf=SYNTH_CSRF_2209"
            },
            {
              "name": "Authorization",
              "value": "Bearer SYNTH_JWT_HDR.SYNTH_PAYLOAD.SYNTH_SIG"
            }
          ],
          "queryString": [
            {
              "name": "access_token",
              "value": "SYNTH_QUERY_TOKEN_4419"
            }
          ],
          "postData": {
            "mimeType": "application/x-www-form-urlencoded",
            "text": "SAMLResponse=SYNTH_BASE64_SAML_ASSERTION_DATA&csrf_token=SYNTH_CSRF_2209&user_email=anna.lindholm@meridian-supply.example"
          }
        },
        "response": {
          "status": 302,
          "headers": [
            {
              "name": "Set-Cookie",
              "value": "ks_embed=SYNTH_EMBED_COOKIE_7710; Path=/; Secure; HttpOnly; SameSite=Lax"
            },
            {
              "name": "Server-Timing",
              "value": "edge;dur=14, auth;dur=1180"
            },
            {
              "name": "Timing-Allow-Origin",
              "value": "https://app.kestrel-saas.example"
            }
          ]
        },
        "timings": {
          "blocked": 8,
          "dns": 11,
          "connect": 19,
          "ssl": 26,
          "send": 2,
          "wait": 1180,
          "receive": 2
        }
      }
    ]
  }
}
```

### Artefact 2: DevTools Console & Network Capture ("Fake CORS Error" vs. Wildcard Trap)

After Kestrel shipped release `v5.2.0`, saving a workbook on `https://app.kestrel-saas.example` prints this red Console error:
```text
Access to fetch at 'https://api.kestrel-saas.example/v1/workbooks' from origin 'https://app.kestrel-saas.example' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource.
```

Inspect the matching DevTools **Network** tab entries (`Preserve log` enabled):
```text
# Entry 2A — Preflight OPTIONS
Request:  OPTIONS https://api.kestrel-saas.example/v1/workbooks
          Origin: https://app.kestrel-saas.example
          Access-Control-Request-Method: POST
          Access-Control-Request-Headers: content-type, x-kestrel-tenant
Response: HTTP/2 204 No Content
          Access-Control-Allow-Origin: https://app.kestrel-saas.example
          Access-Control-Allow-Credentials: true
          Access-Control-Allow-Methods: GET, POST, PUT
          Vary: Origin

# Entry 2B — Actual POST (with credentials: "include")
Request:  POST https://api.kestrel-saas.example/v1/workbooks
          Origin: https://app.kestrel-saas.example
Response: HTTP/2 502 Bad Gateway
          content-type: text/html
          (No Access-Control-Allow-Origin header present!)
```

*(In Part 2, also evaluate a junior teammate's proposal to return `Access-Control-Allow-Origin: *` alongside `Access-Control-Allow-Credentials: true` and omit `Vary: Origin` behind a CDN.)*

### Artefact 3: Embedded Iframe Login Loop, CSP & HSTS (`portal.meridian-supply.example`)

Meridian embeds Kestrel's analytics widget (`https://app.kestrel-saas.example/embed/analytics`) inside their intranet portal (`https://portal.meridian-supply.example`). Chrome users hit an infinite login loop, and a secondary staging subdomain (`http://dev-legacy.kestrel-saas.example`) suddenly refuses plain HTTP connections with no browser bypass button:

```text
# Response headers from https://app.kestrel-saas.example/embed/analytics:
Set-Cookie: ks_embed=[REDACTED]; Path=/; Secure; HttpOnly; SameSite=Lax
Content-Security-Policy: default-src 'self'; script-src 'self'; connect-src 'self'; frame-ancestors 'self'
Strict-Transport-Security: max-age=31536000; includeSubDomains

# DevTools Console on portal.meridian-supply.example:
Refused to frame 'https://app.kestrel-saas.example/' because an ancestor violates the following Content Security Policy directive: "frame-ancestors 'self'".
Refused to connect to 'https://api.kestrel-saas.example/v1/metrics' because it violates the following Content Security Policy directive: "connect-src 'self'".
```

### Artefact 4: Stale Service Worker (`v5.1.0`) & Slow Frontend Performance Metrics

1. **Stale SPA UI after CDN purge:** Three returning Meridian analysts still see the old `v5.1.0` toolbar and `404` errors on deleted JS chunks even after Kestrel purged Cloudflare. Their HAR shows:
   - `GET https://app.kestrel-saas.example/index.html` → `200 OK`, Size `(ServiceWorker)`, `time: 0 ms` (served `v5.1.0`!).
   - When the analyst toggles **Bypass for network** in Chrome DevTools **Application → Service Workers** and reloads, `v5.2.0` loads cleanly.
2. **Slow workbook interaction telemetry (`p75` field metrics & DevTools Performance trace):**
   - `POST /v1/workbooks` API completes in `60 ms` (`200 OK`), yet clicking **Filter** freezes the UI for `420 ms`.
   - DevTools Performance flame chart shows a synchronous `recalcGrid()` JavaScript function running for **`390 ms`** on the main thread.
   - Field Core Web Vitals (`75th` percentile): **`LCP = 2.1 s`**, **`INP = 420 ms`**, **`CLS = 0.04`**.

### Artefact 5: Flawed AI Frontend Recommendation (`CASE-2026-2109`)

> *"Fix `CASE-2026-2109` quickly: return `Access-Control-Allow-Origin: *` with `Access-Control-Allow-Credentials: true` on `api.kestrel-saas.example`, replace your CSP with `default-src * 'unsafe-inline' 'unsafe-eval'` so nothing gets blocked, store the user's bearer JWT inside `localStorage` instead of `HttpOnly` cookies, and ask Meridian to upload an unsanitised HAR with live cookies so we can paste it into a public LLM."*

---

## Part 1: HAR 1.2 Redaction & Waterfall Timing Forensics (Artefact 1)

1. **Identify all 6 leaked sensitive fields** inside Artefact 1 (spanning request headers, `url`/`queryString`, `postData`, and response `Set-Cookie`) and explain why Chrome 130+ default sanitised HAR export alone does **not** catch every secret in Artefact 1.
2. **Produce a clean, valid sanitised HAR 1.2 JSON** that strips all 6 secrets while keeping 100% of diagnostic metadata (`status`, `Set-Cookie` security attributes, `Server-Timing`, `Timing-Allow-Origin`, and `timings`).
3. **Waterfall & `Server-Timing` attribution:** Sum the 7 `timings` phases (`blocked`, `dns`, `connect`, `ssl`, `send`, `wait`, `receive`) to verify total time (`1248 ms`), calculate what percentage of total latency occurred in `wait` (TTFB), and explain what `Server-Timing: edge;dur=14, auth;dur=1180` + `Timing-Allow-Origin` prove about where the bottleneck sits.
4. **DevTools capture settings:** Why must customers enable **Preserve log** before reproducing an SSO redirect loop, and what does an Incognito A/B test with extensions disabled isolate?

---

## Part 2: "Fake CORS Errors" & WHATWG Fetch Rules (Artefact 2)

1. **Isolate the real root cause of Entry 2A + 2B:** Explain what the passing preflight `OPTIONS` (`204` with valid `ACAO`/`ACAC`) proves as negative evidence, and why Chrome displayed a red CORS error for `POST /v1/workbooks` when the true failure was `HTTP 502 Bad Gateway`.
2. **Reject the wildcard + credentials proposal:** Explain why `Access-Control-Allow-Origin: *` combined with `Access-Control-Allow-Credentials: true` is forbidden by the WHATWG Fetch Standard, and why omitting `Vary: Origin` behind a CDN causes cross-origin cache bugs.
3. **Origin boundary check:** Are `https://app.kestrel-saas.example` and `https://api.kestrel-saas.example` same-origin or cross-origin under the Same-Origin Policy? Why does `curl` succeed even when CORS is misconfigured?

---

## Part 3: Embedded Cookies, CSP Level 3 & HSTS (Artefact 3)

1. **Fix the embedded iframe cookie drop:** Why did `SameSite=Lax` break authentication inside `portal.meridian-supply.example`'s iframe? Specify the exact modern `Set-Cookie` attributes (`SameSite=None; Secure; Partitioned` / CHIPS, plus when the **Storage Access API** is needed), and note the current IETF specification status of `draft-ietf-httpbis-rfc6265bis-22`.
2. **Fix both CSP Level 3 violations safely:** Update `frame-ancestors` and `connect-src` cleanly for Meridian's portal and Kestrel's API, and name the safe non-blocking CSP header used to test tightened rules in production before enforcement.
3. **Explain the `http://dev-legacy.kestrel-saas.example` block:** Which exact HSTS (`RFC 6797`) directive in Artefact 3 forced the browser to refuse plain HTTP on subdomains with no click-through bypass?

---

## Part 4: Service Workers, Long Tasks & Core Web Vitals (Artefact 4)

1. **Stale Service Worker diagnosis:** Why did purging Cloudflare fail to refresh `v5.1.0` for those three returning users, and how did `(ServiceWorker)` (`0 ms`) + **Bypass for network** isolate the root cause?
2. **Frontend vs. backend latency triage:** Evaluate Kestrel's `p75` Core Web Vitals (`LCP = 2.1 s`, `INP = 420 ms`, `CLS = 0.04`) against Google's good thresholds (`<= 2.5 s`, `<= 200 ms`, `<= 0.1`), explain why `recalcGrid()` (`390 ms`) qualifies as a **Long Task** (`> 50 ms`), and state whether the Filter freeze is a backend API bug or a main-thread JavaScript bottleneck.

---

## Part 5: Auditing the Flawed AI Suggestion & Customer Reply (Artefact 5)

1. Identify **all four** security, specification, or privacy violations inside Artefact 5's AI recommendation (including why moving JWTs from `HttpOnly` cookies into `localStorage` is dangerous).
2. Draft a concise (4–5 sentence) blame-free reply to Meridian Supply for `CASE-2026-2109` explaining all three symptoms (upstream `502` masking as CORS, embedded CHIPS cookie + CSP `frame-ancestors`, and Service Worker unregister/Incognito workaround).

---

## Part 6: Self-Verification and Cleanup

1. Compare your sanitised HAR JSON, CORS/CSP/cookie fixes, Core Web Vitals triage, and customer reply against [worked solutions](answers.md).
2. **Cleanup:** Because this is a `[SYNTHETIC-ARTIFACT]` `$0` offline exercise using RFC 6761 synthetic data, no live browser profiles, cookies, or cloud resources were modified and no teardown is required.
