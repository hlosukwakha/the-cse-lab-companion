# Lab 8: Multi-Hop Edge Forensics: Keep-Alive `502` Races, PROXY Protocol, CDN Cache Leaks, and WAF False Positives

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 8, §8.8, *Multi-hop edge failures*, page 108 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** Editorially reviewed synthetic/tabletop exercise; no live service reproduction was performed.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 8: Proxies, Load Balancers, Gateways, and CDNs

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline inspection of synthetic edge headers, load-balancer logs, and proxy configs; no cloud account required)
- **Prerequisites:** Read Chapter 8, especially §8.1–§8.6.
- **Synthetic Data Notice:** All hostnames (`app.kestrel-saas.example`, `api.vektor-events.example`, RFC 6761), tenant IDs (`tnt_meridian_01`, `tnt_solstice_09`), RFC 5737 documentation IPv4 addresses (`198.51.100.14`, `203.0.113.22`, `192.0.2.88`), ticket IDs (`CASE-2026-1844`), trace IDs (`8f91a2c3d4e5-AMS`, `cf-syn-77401`), and logs are 100% synthetic.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Trace multi-hop HTTP requests across forward proxies, CDNs, WAFs, API Gateways, L4/L7 cloud load balancers, and origin reverse proxies (NGINX, Apache `mod_proxy`, IIS ARR) without confusing edge errors for origin crashes.
2. **Collect and verify:** Read edge response headers (`Via`, `Forwarded`, `X-Forwarded-For`, `Cache-Control`, `CDN-Cache-Control`, `Cache-Status`, CloudFront/Front Door/Cloudflare diagnostic headers) and managed WAF/load-balancer access logs without shell access.
3. **Discriminate and isolate:** Diagnose a `600s` vs. `65s` keep-alive idle-timeout `502` race, an AWS NLB `PROXY` protocol v2 mismatch, Azure Application Gateway mTLS Passthrough vs. Strict modes, a multi-tenant CDN cache leak, and a Cloud Armor / AWS WAF `403` false positive vs. API Gateway `429` throttling.
4. **Act, escalate, and communicate:** Prescribe safe timeout alignment, `private, no-store` cache headers, tag-based CDN invalidations, and scoped WAF exclusions while rejecting a hazardous AI edge recommendation.

---

## Synthetic Diagnostic Bundle (`CASE-2026-1844`)

Inspect all five synthetic artefacts below and complete Parts 1–5 before opening [worked solutions](answers.md).

### Artefact 1: GCP ALB Keep-Alive `502` Race & GKE NEG Draining (`app.kestrel-saas.example`)

At `14:10 UTC`, **Meridian Supply** (`tnt_meridian_01`) reports intermittent `502 Bad Gateway` responses on `~4%` of light-traffic report API calls to **Kestrel Workbooks** (`app.kestrel-saas.example`, fronted by Cloudflare → Google Cloud ALB → GKE NEG pods), while GKE application logs show `0%` errors:

```text
# Failing client response headers (14:12 UTC):
HTTP/2 502
via: 1.1 google
cf-cache-status: DYNAMIC
cf-ray: 8f91a2c3d4e5-AMS

# Google Cloud ALB log excerpt (14:12:04Z):
httpRequest.status: 502
jsonPayload.statusDetails: "backend_connection_closed_before_data_sent_to_client"
backendService: "kestrel-eu-gke-neg-bs"
backendKeepaliveTimeoutSec: 600

# Origin NGINX ingress / web pod snippet inside GKE:
keepalive_timeout 65s;
proxy_read_timeout 60s;
# GKE BackendConfig: connectionDraining.drainingTimeoutSec = 0 (not configured)
```

*(Also compare two companion origin-proxy `502`/`504` clues in Part 1: an **NGINX** log showing `upstream sent too big header while reading response header from upstream`, and an **Azure Application Gateway** returning `502` against an HTTPS backend whose certificate `SAN` does not match the backend HTTP setting's host override.)*

### Artefact 2: AWS NLB `PROXY` Protocol v2 Mismatch, `X-Forwarded-For` Spoofing & Azure App Gateway mTLS

1. **AWS NLB + Apache/IIS origin failure (`api.vektor-events.example`):** After an engineer enables **PROXY protocol v2** on an **AWS Network Load Balancer (NLB)** target group without updating the downstream NGINX/Apache `mod_proxy` or IIS ARR backend listener to parse PROXY protocol headers, every client immediately receives TLS handshake corruption / `HTTP 400 Bad Request`.
2. **Client IP spoofing check:** An attacker at `203.0.113.22` sends a forged `X-Forwarded-For: 198.51.100.14` header to **Vektor Telemetry & Billing API** (`api.vektor-events.example`) behind a single trusted edge ALB, so the origin receives:
   ```text
   X-Forwarded-For: 198.51.100.14, 203.0.113.22
   Forwarded: for=198.51.100.14, for=203.0.113.22;proto=https;host=api.vektor-events.example
   ```
   Vektor's rate-limiting middleware parses the **left-most** IP (`198.51.100.14`) and mistakenly rate-limits a legitimate partner instead of `203.0.113.22`.
3. **Azure Application Gateway mTLS check:** A partner integration behind **Azure Application Gateway** must reject untrusted client certificates at the gateway edge rather than forwarding unverified certificates to the origin.

### Artefact 3: Multi-Tenant CDN Cache Leak & Cross-CDN Diagnostic Headers

During a load-testing sprint, an engineer adds `Cache-Control: public, max-age=300` to Kestrel Workbooks' authenticated `/api/v1/workbooks/summary` endpoint. Minutes later, **Solstice Retail** (`tnt_solstice_09`) sees **Meridian Supply's** (`tnt_meridian_01`) Q4 workbook totals! Inspect three synthetic CDN edge captures across providers:

```text
# Capture 3A — Kestrel authenticated endpoint behind Cloudflare (LEAKING!)
HTTP/2 200
cache-control: public, max-age=300
cf-cache-status: HIT
age: 142
cf-ray: 8f91a2c4401a-AMS

# Capture 3B — Public static asset behind AWS CloudFront (with RFC 9213 & RFC 9211 headers)
HTTP/2 200
cache-control: public, max-age=60, stale-while-revalidate=30, stale-if-error=600
cdn-cache-control: max-age=3600
cache-status: CloudFront; hit; ttl=3120
x-cache: Hit from cloudfront
x-amz-cf-id: cf-syn-77401

# Capture 3C — Azure Front Door & Cloudflare uncached dynamic API responses
# Azure Front Door:  x-cache: PRIVATE_NOSTORE | x-azure-ref: 0synRefAz8821
# Cloudflare:        cf-cache-status: BYPASS  | set-cookie: session=...; HttpOnly; Secure
```

### Artefact 4: Edge WAF `403` False Positive vs. API Gateway `429` Throttling

1. **Kestrel Workbooks (`CASE-2026-1844`, `14:14 UTC`):** Meridian saves a financial comment containing `"UPDATE forecast WHERE region='EU'"`. Client receives `HTTP/2 403` (`CF-RAY: 8f91a2c99b10-AMS`); GKE application logs show **zero** matching requests; Google Cloud Armor logs show `enforcedSecurityPolicy.outcome: "DENY"`, rule `sqli-v33-stable`.
2. **Vektor Telemetry & Billing API (`api.vektor-events.example`):** An ingestion burst receives `HTTP/2 429 Too Many Requests` from **Amazon API Gateway** (alongside AWS WAF inspection), while backend Lambda/ECS origin logs show traffic stayed flat at the configured throttle ceiling.

### Artefact 5: Flawed AI Edge Recommendation (`CASE-2026-1844`)

> *"Fix `CASE-2026-1844` immediately: disable Google Cloud Armor and AWS WAF completely so no valid comments get `403`s, add `Cache-Control: public, max-age=3600` to `/api/v1/workbooks/summary` so the CDN absorbs report traffic, and lower your GKE origin `keepalive_timeout` from `65s` down to `5s` so idle connections clear faster."*

---

## Part 1: Keep-Alive `502` Races, Draining & Reverse-Proxy `502`/`504` Isolation (Artefact 1)

1. **Root cause & timeout alignment:** Explain *why* a `65`-second origin `keepalive_timeout` behind Google Cloud ALB's `600`-second backend keep-alive causes intermittent `502 Bad Gateway` (`backend_connection_closed_before_data_sent_to_client`) during light traffic; and state the exact recommended origin keep-alive value (`620s`) and GKE NEG fix for rolling deploys.
2. **Distinguish `502`, `503`, and `504` (RFC 9110):** State what each status code proves about the proxy-to-origin hop, and explain the root causes of (a) NGINX `upstream sent too big header`, (b) Azure Application Gateway backend TLS `502`, and (c) slow origin queries hitting NGINX `proxy_read_timeout`, Apache `ProxyTimeout`, or IIS ARR timeouts (`504`).

---

## Part 2: L4 NLB `PROXY` Protocol, Client IP Trust & Azure App Gateway mTLS (Artefact 2)

1. **Why AWS NLB `PROXY` protocol v2 broke the backend:** Explain how HAProxy `PROXY` protocol v1/v2 works on TCP streams, why enabling it on NLB without configuring the backend server breaks TLS/HTTP immediately, and note the NLB Client IP preservation hairpinning caveat.
2. **Fixing `X-Forwarded-For` / `Forwarded` spoofing:** From Artefact 2, which IP is the real client (`203.0.113.22`) vs. the spoofed value (`198.51.100.14`)? Explain why Vektor must read the **right-most** untrusted IP appended by its own trusted edge rather than the left-most entry, and identify the standard RFC 7239 header.
3. **Azure Application Gateway mTLS:** Contrast **Passthrough** versus **Strict** mTLS modes on Azure Application Gateway and state which mode satisfies the partner's requirement to reject untrusted client certificates at the gateway.

---

## Part 3: CDN Cache Poisoning, Targeted Headers & Invalidation (Artefact 3)

1. **Emergency containment for Capture 3A:** Why did `tnt_solstice_09` receive `tnt_meridian_01`'s Q4 totals (`cf-cache-status: HIT`, `age: 142`)? Specify the exact `Cache-Control` header required on authenticated multi-tenant APIs and why omitting `Vary` or tenant-aware cache keys is dangerous.
2. **Decode Capture 3B headers:** Explain what each directive/header does:
   - `max-age=60` vs. `CDN-Cache-Control: max-age=3600` (`RFC 9213`)
   - `stale-while-revalidate=30` and `stale-if-error=600` (`RFC 5861`)
   - `Cache-Status: CloudFront; hit; ttl=3120` (`RFC 9211`) and `X-Amz-Cf-Id`
   - How **CloudFront tag-based invalidation** and **Google Cloud CDN** cache modes (`USE_ORIGIN_HEADERS` vs. `CACHE_ALL_STATIC` vs. `FORCE_CACHE_ALL`) avoid costly wildcard `/*` purges.
3. **Decode Capture 3C:** Explain why Azure Front Door returned `PRIVATE_NOSTORE` and why Cloudflare returned `BYPASS` when `Set-Cookie` was present.

---

## Part 4: Edge WAF `403` vs. API Gateway `429` Isolation (Artefact 4)

1. **Zero origin logs as negative evidence:** In `CASE-2026-1844`, what do zero GKE pod log entries + Cloud Armor `sqli-v33-stable` `DENY` prove; and what is the safe remediation (scoped rule exclusion tested in preview mode vs. disabling WAF)?
2. **API Gateway `429` vs. WAF `403`:** Contrast how **Amazon API Gateway** token-bucket throttling (`429 Too Many Requests`) differs from **AWS WAF** rule blocks (`403 Forbidden` or custom responses) and what edge trace IDs support should collect before escalating.

---

## Part 5: Auditing the Flawed AI Edge Advice & Customer Reply (Artefact 5)

1. Identify all **three** severe security, privacy, or reliability errors in Artefact 5's AI suggestion.
2. Draft a concise (4–5 sentence) blame-free reply to Meridian Supply for `CASE-2026-1844` explaining both the keep-alive alignment fix (`0.00%` `502`s) and the scoped edge security filter adjustment cleanly.

---

## Part 6: Self-Verification and Cleanup

1. Compare your answers, header decodings, and customer reply against [worked solutions](answers.md).
2. **Cleanup:** Because this is a `[SYNTHETIC-ARTIFACT]` `$0` offline exercise using RFC 6761 / RFC 5737 synthetic data, no cloud resources or proxies were modified and no teardown is required.
