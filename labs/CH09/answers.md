# Lab 9 Answer Key & Rubric: Browser Forensics, HAR Redaction, CORS, Cookies, and Service Workers

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 9, §9.8, *Browser and frontend forensics*, page 120.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. Redact cookies, auth, token-bearing URLs, request/response bodies and identifiers; keep useful waterfall timings, correlation IDs and status. Review the sanitised HAR before sharing.
2. A 502 missing CORS headers can appear as CORS failure; compare preflight, actual response and upstream logs. Verify allowed origins and credentials rules only after isolating the upstream fault.
3. Check SameSite/Secure, partitioning and browser policy, CSP frame-ancestors and actual redirect chain; compare a clean profile or controlled service-worker bypass with origin response.
4. Use DNS/connect/TLS/TTFB and long-task evidence to choose the next test. Ask for UTC timestamp, browser version, redacted HAR and one request ID, not cookies or tokens.

**Local verification:** Editorially reviewed synthetic/tabletop exercise; no live service reproduction was performed.

## Extended lab solutions

- **Chapter:** Chapter 9: Browser and Frontend Diagnostics

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic RFC 6761 data)


---

## Part 1: Worked Solutions: HAR 1.2 Redaction & Waterfall Forensics (Artefact 1)

### 1. Six Sensitive Fields Leaked in Artefact 1

1. `request.headers`: `Cookie: ks_session=SYNTH_LIVE_COOKIE_8831; ks_csrf=SYNTH_CSRF_2209`: live session & CSRF cookies [[176](../../REFERENCES.md#reference-176), [49](../../REFERENCES.md#reference-49)].
2. `request.headers`: `Authorization: Bearer SYNTH_JWT_HDR.SYNTH_PAYLOAD.SYNTH_SIG`: active bearer credential [[49](../../REFERENCES.md#reference-49)].
3. `request.url` & `request.queryString`: `access_token=SYNTH_QUERY_TOKEN_4419`: query-string access token [[49](../../REFERENCES.md#reference-49)].
4. `request.postData.text`: `SAMLResponse=SYNTH_BASE64_SAML_ASSERTION_DATA`: sensitive federated SSO assertion [[49](../../REFERENCES.md#reference-49)].
5. `request.postData.text`: `csrf_token=SYNTH_CSRF_2209` & `user_email=anna.lindholm@meridian-supply.example`: CSRF token and personal email PII [[49](../../REFERENCES.md#reference-49)].
6. `response.headers`: `Set-Cookie: ks_embed=SYNTH_EMBED_COOKIE_7710; ...`: newly issued session cookie value [[177](../../REFERENCES.md#reference-177)].

**Why Chrome 130+ default sanitised export alone is not enough:** Starting in **Chrome 130**, DevTools exports sanitised HARs by default stripping `Cookie`, `Set-Cookie`, and `Authorization` headers [[177](../../REFERENCES.md#reference-177)], **but** engineers must still audit and scrub secrets embedded inside `queryString` (`access_token`) and `postData` (`SAMLResponse`, `csrf_token`, PII) before sharing traces [[49](../../REFERENCES.md#reference-49)].

### 2. Properly Sanitised HAR 1.2 JSON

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
          "url": "https://api.kestrel-saas.example/v1/sso/callback?access_token=[REDACTED]",
          "headers": [
            {
              "name": "Origin",
              "value": "https://app.kestrel-saas.example"
            },
            {
              "name": "Cookie",
              "value": "[REDACTED]"
            },
            {
              "name": "Authorization",
              "value": "[REDACTED]"
            }
          ],
          "queryString": [
            {
              "name": "access_token",
              "value": "[REDACTED]"
            }
          ],
          "postData": {
            "mimeType": "application/x-www-form-urlencoded",
            "text": "SAMLResponse=[REDACTED]&csrf_token=[REDACTED]&user_email=[REDACTED]"
          }
        },
        "response": {
          "status": 302,
          "headers": [
            {
              "name": "Set-Cookie",
              "value": "ks_embed=[REDACTED]; Path=/; Secure; HttpOnly; SameSite=Lax"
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

### 3. Waterfall Math & `Server-Timing` Attribution

- **Total waterfall duration:** $8 + 11 + 19 + 26 + 2 + 1180 + 2 = \mathbf{1{,}248\text{ ms}}$ (`blocked` + `dns` + `connect` + `ssl` + `send` + `wait` + `receive`) [[176](../../REFERENCES.md#reference-176)].
- **TTFB (`wait`) share:** $1180 / 1248 \times 100 = \mathbf{94.6\%}$ of total latency occurred waiting for the first response byte (`dns` `11 ms`, `connect` `19 ms`, and `ssl` `26 ms` were fast).
- **`Server-Timing` + `Timing-Allow-Origin` proof:** `Server-Timing: edge;dur=14, auth;dur=1180` isolates virtually the entire `wait` delay to the backend **`auth`** stage (`1180 ms` vs. `14 ms` at the edge), and `Timing-Allow-Origin: https://app.kestrel-saas.example` explicitly authorises cross-origin frontend telemetry scripts on `app.kestrel-saas.example` to read those `Server-Timing` entries [[180](../../REFERENCES.md#reference-180), [181](../../REFERENCES.md#reference-181)].

### 4. DevTools Capture Settings & Incognito Isolation

- **Why `Preserve log` is mandatory:** Without **Preserve log** enabled in DevTools Network preferences, browser page navigations during `302` SSO redirects clear all earlier network entries and destroy the failing login evidence [[182](../../REFERENCES.md#reference-182)]. (Enable **Disable cache** only when isolating caching, and **Show CORS errors in console** for detailed diagnostics [[182](../../REFERENCES.md#reference-182)].)
- **Incognito A/B test:** Reproducing in an Incognito/InPrivate profile with extensions disabled immediately isolates third-party ad-blockers/privacy extensions cancelling requests locally and stale Service Workers from true backend failures.

---

## Part 2: Worked Solutions: "Fake CORS Errors" & WHATWG Fetch Rules (Artefact 2)

### 1. Proving the Upstream `502` Root Cause

- **Negative evidence from Entry 2A (`OPTIONS`):** Preflight `OPTIONS` succeeded with `HTTP 204 No Content` returning `Access-Control-Allow-Origin: https://app.kestrel-saas.example`, `Access-Control-Allow-Credentials: true`, and `Vary: Origin`; proving Kestrel's CORS allowlist **already permits** `app.kestrel-saas.example` [[174](../../REFERENCES.md#reference-174), [183](../../REFERENCES.md#reference-183)].
- **Why Console printed a CORS error on Entry 2B (`POST`):** The actual `POST /v1/workbooks` failed upstream with **`HTTP 502 Bad Gateway`** generated by an intermediary/gateway that omitted `Access-Control-Allow-Origin`. Because the `502` response lacked CORS headers, the browser hid the error body from JavaScript and logged a misleading red CORS Console block; a classic "fake CORS error" whose real root cause is the upstream `502` [[183](../../REFERENCES.md#reference-183)].

### 2. Why Wildcard `*` + Credentials Fails & Why `Vary: Origin` Matters

- **Wildcard + credentials prohibition:** Under the **WHATWG Fetch Standard**, browsers strictly reject `Access-Control-Allow-Origin: *` when a request includes credentials (`credentials: "include"` / `Access-Control-Allow-Credentials: true`); the server must echo the validated exact origin (`https://app.kestrel-saas.example`) [[174](../../REFERENCES.md#reference-174), [183](../../REFERENCES.md#reference-183)].
- **CDN `Vary: Origin` hygiene:** When an API echoes dynamic `Access-Control-Allow-Origin` headers across multiple allowed origins behind a shared cache/CDN, omitting `Vary: Origin` lets the CDN serve a response cached with Origin A's `ACAO` header to Origin B, breaking Origin B's browser CORS checks (RFC 9111) [[165](../../REFERENCES.md#reference-165), [183](../../REFERENCES.md#reference-183)].

### 3. Same-Origin Boundary & `curl`

Under the **Same-Origin Policy** (`scheme + host + port`), `https://app.kestrel-saas.example` and `https://api.kestrel-saas.example` have different hosts and are **cross-origin** [[173](../../REFERENCES.md#reference-173)]. CORS is enforced exclusively by **web browsers** to protect user sessions; CLI tools like `curl` ignore CORS headers completely, which is why `curl` can succeed even when browser JavaScript is blocked [[183](../../REFERENCES.md#reference-183)].

---

## Part 3: Worked Solutions: Embedded Cookies, CSP Level 3 & HSTS (Artefact 3)

### 1. Embedded Iframe Cookie Fix & `rfc6265bis` Status

- **Why `SameSite=Lax` broke the iframe:** Under **RFC 6265** and its active IETF successor Internet-Draft **`draft-ietf-httpbis-rfc6265bis-22`** (updated October 2026; not yet a final RFC), `SameSite=Lax` cookies are withheld on cross-site subrequests and embedded iframes (`portal.meridian-supply.example` framing `app.kestrel-saas.example`) [[187](../../REFERENCES.md#reference-187), [188](../../REFERENCES.md#reference-188), [175](../../REFERENCES.md#reference-175)].
- **Fix (defaults book reference baseline: December 2026):** Issue the embedded session cookie with **`SameSite=None; Secure; HttpOnly; Partitioned`** (**CHIPS**: *Cookies Having Independent Partitioned State*: keying the third-party cookie cleanly to the top-level site `portal.meridian-supply.example`). If an embedded widget genuinely requires *unpartitioned* cross-site state across multiple portals, request user-granted access via the **Storage Access API** (`document.requestStorageAccess()`) [[175](../../REFERENCES.md#reference-175)].

### 2. Fixing Both CSP Level 3 Violations Safely

- **Updated CSP directives (W3C CSP Level 3):**
  - Change `frame-ancestors 'self'` → **`frame-ancestors 'self' https://portal.meridian-supply.example`** (authorises Meridian's intranet portal to frame the embed without allowing arbitrary clickjacking sites) [[184](../../REFERENCES.md#reference-184), [185](../../REFERENCES.md#reference-185)].
  - Change `connect-src 'self'` → **`connect-src 'self' https://api.kestrel-saas.example`** (permits `fetch`/XHR calls to Kestrel's API origin) [[184](../../REFERENCES.md#reference-184), [185](../../REFERENCES.md#reference-185)].
- **Safe production rollout header:** Test tightened policies first with **`Content-Security-Policy-Report-Only`** so violations are logged without blocking live users [[184](../../REFERENCES.md#reference-184), [185](../../REFERENCES.md#reference-185)].

### 3. Why `http://dev-legacy.kestrel-saas.example` Was Blocked (HSTS)

`Strict-Transport-Security: max-age=31536000; includeSubDomains` (**RFC 6797**) instructs browsers to force HTTPS on the parent domain **and every subdomain** (`*.kestrel-saas.example`) for one year and forbid click-through on invalid/missing TLS certificates; blocking plain HTTP access to `dev-legacy.kestrel-saas.example` automatically [[186](../../REFERENCES.md#reference-186)].

---

## Part 4: Worked Solutions: Service Workers, Long Tasks & Core Web Vitals (Artefact 4)

### 1. Stale Service Worker Isolation

A registered **Service Worker** (W3C Service Workers specification) acts as an in-browser programmable network proxy that intercepts `fetch` calls before they reach the network [[190](../../REFERENCES.md#reference-190), [191](../../REFERENCES.md#reference-191)]. Even after Kestrel purged Cloudflare, the returning users' cached Service Worker continued serving old `v5.1.0` `index.html` (`0 ms` network time, `(ServiceWorker)`), referencing deleted JS bundles. Toggling **Bypass for network** (or **Update on reload** / **Unregister**) in Chrome DevTools **Application → Service Workers** proved the live CDN served `v5.2.0` cleanly [[192](../../REFERENCES.md#reference-192), [191](../../REFERENCES.md#reference-191)].

### 2. Core Web Vitals & Long Task Triage

| Metric (`p75`) | Observed Value | Google "Good" Threshold [[179](../../REFERENCES.md#reference-179)] | Assessment |
|---|---|---|---|
| **LCP** (Largest Contentful Paint) | `2.1 s` | `<= 2.5 s` | **Good** |
| **INP** (Interaction to Next Paint) | **`420 ms`** | `<= 200 ms` | **Needs Improvement / Poor** |
| **CLS** (Cumulative Layout Shift) | `0.04` | `<= 0.1` | **Good** |

- **Main-thread frontend bottleneck (NOT backend API):** Because browsers run JavaScript, layout, and input handling on a single main thread, any synchronous task exceeding **`50 ms`** is a **Long Task** [[178](../../REFERENCES.md#reference-178)]. `recalcGrid()` blocking the main thread for **`390 ms`** directly causes the `420 ms` `INP` freeze even though the backend `POST /v1/workbooks` returned `200 OK` in `60 ms` [[178](../../REFERENCES.md#reference-178), [179](../../REFERENCES.md#reference-179)].

---

## Part 5: Worked Solutions: AI Audit & Customer Reply (Artefact 5)

### 1. Four Security, Spec, or Privacy Violations Caught in Artefact 5

1. **Invalid CORS specification:** Combining `Access-Control-Allow-Origin: *` with `Access-Control-Allow-Credentials: true` violates the WHATWG Fetch Standard and is rejected by browsers [[174](../../REFERENCES.md#reference-174), [183](../../REFERENCES.md#reference-183)].
2. **Destroys CSP XSS defences:** `default-src * 'unsafe-inline' 'unsafe-eval'` disables CSP Level 3 protection completely instead of scoping explicit origins and testing with `Content-Security-Policy-Report-Only` [[184](../../REFERENCES.md#reference-184), [185](../../REFERENCES.md#reference-185)].
3. **Exposes credentials to XSS via `localStorage`:** Unlike `HttpOnly` cookies, Web Storage (`localStorage`/`sessionStorage`) is directly readable by any JavaScript executing on the origin, turning any XSS bug into immediate bearer-token theft [[189](../../REFERENCES.md#reference-189), [187](../../REFERENCES.md#reference-187)].
4. **Catastrophic HAR credential exposure:** Requesting an unsanitised HAR with live cookies and pasting it into a public LLM violates browser-trace privacy best practices and risks immediate session hijacking [[49](../../REFERENCES.md#reference-49), [177](../../REFERENCES.md#reference-177)].

### 2. Model Customer Reply (`CASE-2026-2109`)

> *"Hi Meridian team: thank you for sharing the sanitised HAR trace for `CASE-2026-2109`. We isolated all three issues cleanly: (1) the CORS error in Console during workbook saves is actually masking an upstream `502 Bad Gateway` on our API tier (your CORS preflight succeeded with `204`), which our platform team is actively resolving; (2) the embedded analytics login loop stems from cross-site iframe cookie and framing rules, so our engineering team is updating the embedded session cookie to `SameSite=None; Secure; Partitioned` alongside an explicit `frame-ancestors` entry for `https://portal.meridian-supply.example`; and (3) the three analysts seeing `v5.1.0` have a cached browser Service Worker; unregistering it under DevTools `Application → Service Workers` (or opening a fresh Incognito window) will load `v5.2.0` right away while we deploy an automated refresh update. I will follow up by `11:00 UTC` once the API and embedded fixes are live."*

---

## Part 6: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Separates SOP/CORS/CSP/HSTS boundaries, modern cookie partitioning (CHIPS & Storage Access API), Web Storage XSS limits, and Service Worker vs. CDN caching cleanly. | Conflates CDN cache purges with Service Worker caches or treats `app.` and `api.` subdomains as same-origin. |
| **2. Collect & Verify** | Redacts all 6 secrets in Artefact 1 (including `queryString` & `postData` beyond Chrome 130's header defaults), verifies `1248 ms` waterfall (`94.6%` `wait` / `auth: 1180 ms`), and uses `Preserve log` + Incognito A/B isolation. | Leaves `access_token` or `SAMLResponse` unredacted in the HAR or forgets `Preserve log` during SSO redirects. |
| **3. Discriminate & Isolate** | Identifies the fake CORS `502` via passing `OPTIONS` `204`, specifies `SameSite=None; Secure; Partitioned` + scoped CSP directives, explains HSTS `includeSubDomains`, and links `390 ms` Long Task to `420 ms` `INP` failure. | Touches CORS allowlists before checking the `502` Network status or blames backend latency for a `390 ms` JS Long Task. |
| **4. Act, Escalate & Communicate** | Rejects all 4 AI violations (wildcard+credentials, `unsafe-inline`/`eval`, JWT in `localStorage`, unsanitised HAR in public LLM) and delivers a calm, accurate customer reply. | Accepts `ACAO: *` with credentials, moves tokens into `localStorage`, or asks the customer for live session cookies. |
