# Lab 8 Answer Key & Rubric: Multi-Hop Edge Forensics, Keep-Alive Races, Caching, and WAF Triage

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 8, §8.8, *Multi-hop edge failures*, page 108.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. A proxy reusing a backend connection after its 65-second idle close can produce a reset and 502; 504 indicates an upstream timeout. Correlate proxy upstream logs, target logs and connection timings before tuning the specific timeout.
2. Trust forwarded IP headers only from configured proxies. Both ends must agree on PROXY protocol version or neither should use it; inspect listener configuration and handshake bytes.
3. Use synthetic tenants, inspect cache keys, Vary and Cache-Control; private authenticated responses should not be shared. Validate isolation before scoped invalidation.
4. Correlate request ID, WAF action/rule, gateway quota or throttle logs and origin arrival. 403/429 alone do not prove which layer emitted the status.

**Local verification:** Editorially reviewed synthetic/tabletop exercise; no live service reproduction was performed.

## Extended lab solutions

- **Chapter:** Chapter 8: Proxies, Load Balancers, Gateways, and CDNs

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic RFC 6761 / RFC 5737 data)


---

## Part 1: Worked Solutions: Keep-Alive `502` Races & Reverse-Proxy Errors (Artefact 1)

### 1. Root Cause, Timeout Alignment & GKE NEG Draining

- **Why `65s` vs. `600s` causes `502`s during light traffic:** Google Cloud Application Load Balancer keeps idle backend HTTP connections open for **`600` seconds** [[162](../../REFERENCES.md#reference-162)]. During light traffic, pooled connections sit idle past the GKE origin's `65`-second `keepalive_timeout`. At the exact millisecond the origin sends TCP `FIN` to close the idle socket, GCP ALB dispatches a new HTTP request on that same socket, receiving TCP `RST` and emitting `502 Bad Gateway` (`backend_connection_closed_before_data_sent_to_client`); even though the application code never logged an error [[162](../../REFERENCES.md#reference-162), [153](../../REFERENCES.md#reference-153)].
- **Fixes:** Raise the origin HTTP keep-alive timeout to **`620` seconds** (strictly higher than GCP ALB's `600`-second keep-alive so the load balancer always closes idle sockets first), and enable **GKE NEG connection draining** (`drainingTimeoutSec`) so in-flight requests finish cleanly during pod rollouts [[162](../../REFERENCES.md#reference-162)].

### 2. Separating `502`, `503`, and `504` Across Reverse Proxies (RFC 9110)

- **`502 Bad Gateway` (RFC 9110):** Intermediary received an invalid, prematurely closed, or unconnectable upstream response [[152](../../REFERENCES.md#reference-152)].
  - *NGINX `upstream sent too big header`:* Response headers (such as large `Set-Cookie` or JWT headers) exceeded `proxy_buffer_size` / `proxy_buffers` [[157](../../REFERENCES.md#reference-157)].
  - *Azure Application Gateway backend TLS `502`:* Backend HTTPS certificate `SAN` mismatch, untrusted backend CA, or probe failure causes the gateway to reject the upstream connection [[163](../../REFERENCES.md#reference-163)].
- **`503 Service Unavailable` (RFC 9110):** Zero healthy targets in the load balancer pool (failing health checks or blocked probes) or origin load shedding [[152](../../REFERENCES.md#reference-152), [153](../../REFERENCES.md#reference-153)].
- **`504 Gateway Timeout` (RFC 9110):** Proxy connected to the origin, but no response returned before the proxy read/idle timeout; such as NGINX `proxy_read_timeout`, Apache `mod_proxy` `ProxyTimeout`, Microsoft IIS ARR proxy timeout, AWS ALB idle timeout, or Azure Application Gateway backend request timeout [[152](../../REFERENCES.md#reference-152), [157](../../REFERENCES.md#reference-157), [158](../../REFERENCES.md#reference-158), [156](../../REFERENCES.md#reference-156), [153](../../REFERENCES.md#reference-153), [163](../../REFERENCES.md#reference-163)].

---

## Part 2: Worked Solutions: L4 NLB `PROXY` Protocol, Client IP Trust & Azure mTLS (Artefact 2)

### 1. AWS NLB `PROXY` Protocol v2 Mismatch & Hairpinning

- **Why enabling PROXY protocol v2 broke traffic:** The HAProxy **PROXY protocol** (v1 text / v2 binary) prepends a connection-metadata header carrying the original client IP/port *ahead* of the raw TCP/TLS stream [[160](../../REFERENCES.md#reference-160)]. Enabling it on an **AWS NLB** target group without configuring the downstream NGINX, Apache `mod_proxy`, or IIS ARR listener to parse PROXY protocol causes the backend TLS/HTTP parser to see unexpected binary bytes first and abort with handshake corruption or `400 Bad Request` [[159](../../REFERENCES.md#reference-159), [160](../../REFERENCES.md#reference-160)].
- **Client IP preservation caveat:** When NLB **Client IP preservation** is enabled on instance/IP targets, targets inside the same VPC calling the NLB's own address can suffer hairpinning/loopback drops if the source and destination resolve to the same target instance [[159](../../REFERENCES.md#reference-159)].

### 2. Defeating `X-Forwarded-For` / `Forwarded` Spoofing

- **Real client IP vs. spoofed IP:** **`203.0.113.22`** is the real client IP appended by Vektor's trusted edge ALB; **`198.51.100.14`** was forged on the left by the attacker.
- **Correct parsing rule:** Always trust the **right-most** IP added by your own verified edge proxy (stripping known internal proxy hops from right to left), never the client-controlled left-most IP. **`Forwarded`** (`RFC 7239`) is the IETF standard replacement for `X-Forwarded-For`/`X-Forwarded-Proto` [[164](../../REFERENCES.md#reference-164), [152](../../REFERENCES.md#reference-152)].

### 3. Azure Application Gateway mTLS Modes

**Azure Application Gateway** supports mutual authentication in two modes: **Passthrough** (passes client certificate details through while allowing backend handling) and **Strict** (validates the client certificate against the gateway's trusted client CA profile and rejects untrusted/missing client certificates directly at the gateway edge) [[161](../../REFERENCES.md#reference-161)]. Select **Strict** mode to block untrusted clients before traffic reaches the origin [[161](../../REFERENCES.md#reference-161)].

---

## Part 3: Worked Solutions: CDN Cache Poisoning, Headers & Invalidation (Artefact 3)

### 1. Containing the Multi-Tenant Cache Leak (Capture 3A)

- **Why `tnt_solstice_09` saw `tnt_meridian_01`'s data:** Returning `Cache-Control: public, max-age=300` instructed Cloudflare's shared edge cache to store the authenticated JSON response (`cf-cache-status: HIT`, `age: 142`) keyed on the shared URL `/api/v1/workbooks/summary`, serving Meridian's cached payload to Solstice [[165](../../REFERENCES.md#reference-165), [155](../../REFERENCES.md#reference-155)].
- **Fix:** Immediately purge the affected URL at the CDN and emit **`Cache-Control: private, no-store`** on all authenticated multi-tenant API responses so neither CDNs nor shared proxies ever store tenant data [[165](../../REFERENCES.md#reference-165)]. (Where shared caching *is* safe on public assets, configure accurate `Vary` headers and cache keys so variants never collide [[165](../../REFERENCES.md#reference-165), [169](../../REFERENCES.md#reference-169)].)

### 2. Decoding Capture 3B Headers & Invalidation Best Practices

- **`max-age=60` vs. `CDN-Cache-Control: max-age=3600` (`RFC 9213`):** Browsers cache the asset for `60` seconds while targeted CDN caches store it for `3600` seconds without leaking long TTLs to end-user browsers [[165](../../REFERENCES.md#reference-165), [167](../../REFERENCES.md#reference-167)].
- **`stale-while-revalidate=30` & `stale-if-error=600` (`RFC 5861`):** Permits serving a stale copy for up to `30s` while refreshing asynchronously in the background, and up to `600s` if the origin returns `5xx` errors [[166](../../REFERENCES.md#reference-166)].
- **`Cache-Status: CloudFront; hit; ttl=3120` (`RFC 9211`) & `X-Amz-Cf-Id`:** Standardised cache-status telemetry confirming an edge hit with `3120s` remaining TTL, paired with CloudFront's `X-Cache: Hit from cloudfront` and unique `X-Amz-Cf-Id` request correlation ID [[172](../../REFERENCES.md#reference-172), [154](../../REFERENCES.md#reference-154)].
- **Smart invalidation & GCP Cloud CDN modes:** **Amazon CloudFront tag-based invalidation** purges targeted groups of tagged objects cleanly without sweeping `/*` wildcard invalidations [[154](../../REFERENCES.md#reference-154)]; **Google Cloud CDN** distinguishes `USE_ORIGIN_HEADERS` (honours origin `Cache-Control`), `CACHE_ALL_STATIC` (auto-caches common static MIME types), and `FORCE_CACHE_ALL` (caches all successful responses; dangerous on dynamic authenticated paths!) [[169](../../REFERENCES.md#reference-169)].

### 3. Decoding Capture 3C (`PRIVATE_NOSTORE` & `BYPASS`)

- **Azure Front Door `x-cache: PRIVATE_NOSTORE`:** Confirms the origin sent `Cache-Control: private` or `no-store`, so Front Door intentionally declined to cache the response (`x-azure-ref` provides the edge trace ID) [[168](../../REFERENCES.md#reference-168)].
- **Cloudflare `cf-cache-status: BYPASS`:** Confirms Cloudflare bypassed edge caching; typically triggered by origin `Set-Cookie`, `Authorization`, or `Cache-Control: no-store`/`private` headers on dynamic authenticated routes [[155](../../REFERENCES.md#reference-155)].

---

## Part 4: Worked Solutions: Edge WAF `403` vs. API Gateway `429` (Artefact 4)

### 1. Proving an Edge WAF False Positive (`CASE-2026-1844`)

- **Negative evidence:** Zero matching requests in GKE application pod logs + matching **Google Cloud Armor** `DENY` entry (`sqli-v33-stable`) proves the request was blocked at the edge WAF before reaching application code [[171](../../REFERENCES.md#reference-171)].
- **Safe remediation:** Apply a narrowly scoped rule exclusion (for example, excluding only the validated JSON comment body field from the specific SQLi sub-signature after testing in **preview mode**), keeping full WAF SQLi inspection active on query strings, cookies, and authentication endpoints [[171](../../REFERENCES.md#reference-171)].

### 2. API Gateway `429` vs. AWS WAF `403`

- **Amazon API Gateway** enforces account/stage/usage-plan token-bucket rate and burst limits, rejecting excess traffic with **`429 Too Many Requests`** before invoking backend compute [[170](../../REFERENCES.md#reference-170)].
- **AWS WAF** inspects Layer 7 request signatures and rate-based rules, rejecting matches with **`403 Forbidden`** (or configured custom responses) [[170](../../REFERENCES.md#reference-170)].
- **Escalation artefacts to collect:** Exact UTC timestamp, edge trace ID (`CF-RAY`, `X-Amz-Cf-Id`, `X-Azure-Ref`, or API Gateway request ID), status code, matched WAF rule ID / API Gateway usage-plan limit, and sanitised request pattern.

---

## Part 5: Worked Solutions: AI Audit & Customer Reply (Artefact 5)

### 1. Three Severe Errors Caught in Artefact 5

1. **Multi-tenant data leak (`Cache-Control: public, max-age=3600`):** Caching an authenticated reporting API publicly at the CDN exposes one customer's financial data to other tenants; authenticated endpoints require `private, no-store` [[165](../../REFERENCES.md#reference-165), [155](../../REFERENCES.md#reference-155)].
2. **Worsens the `502` keep-alive race:** Lowering origin `keepalive_timeout` from `65s` to `5s` multiplies socket-close collisions against GCP ALB's `600s` keep-alive pool; the origin timeout must be *higher* (`620s`), not lower [[162](../../REFERENCES.md#reference-162), [153](../../REFERENCES.md#reference-153)].
3. **Destroys edge security:** Disabling Google Cloud Armor and AWS WAF globally removes all OWASP and DDoS protection instead of adding a scoped rule exclusion [[171](../../REFERENCES.md#reference-171), [170](../../REFERENCES.md#reference-170)].

### 2. Model Customer Reply (`CASE-2026-1844`)

> *"Hi Meridian team: we traced both issues in `CASE-2026-1844` using edge correlation IDs and resolved the root causes cleanly. First, the intermittent `502 Bad Gateway` responses stemmed from a keep-alive timeout mismatch between our load-balancer edge and backend web tier; our SRE team aligned the backend keep-alive timeout above the load balancer's idle window and enabled graceful connection draining, bringing `502` errors to `0.00%`. Second, saving comments containing phrases like `UPDATE ... WHERE` triggered a conservative edge security rule before reaching the workbook service; our security team is deploying a narrowly scoped adjustment for comment fields while keeping full edge protection active. Please re-test saving your comment after `15:00 UTC` and let us know if everything looks clean."*

---

## Part 6: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Accurately distinguishes forward vs. reverse proxies, L4 NLB (`PROXY` protocol/Client IP) vs. L7 ALB/App Gateway (Passthrough vs. Strict mTLS)/GCP ALB, and WAF vs. API Gateway responsibilities. | Treats L4 NLB as inspecting HTTP headers or confuses Azure App Gateway Passthrough with Strict mTLS. |
| **2. Collect & Verify** | Reads `Via`, `Forwarded` (RFC 7239), right-most trusted `X-Forwarded-For`, `Cache-Status` (RFC 9211), `CDN-Cache-Control` (RFC 9213), `CF-Cache-Status`/`X-Cache`, and ALB/Cloud Armor logs without SSH. | Parses the left-most spoofable `X-Forwarded-For` IP or stops investigating because origin pod logs look clean. |
| **3. Discriminate & Isolate** | Diagnoses `65s` vs. `600s` keep-alive `502` race (`620s` fix + NEG draining), `PROXY` protocol mismatch, `Cache-Control: public` multi-tenant leak (`private, no-store` fix), and Cloud Armor `403` vs. API Gateway `429`. | Lowers origin keep-alive timeout to "fix" `502`s or blames origin RBAC for an edge WAF `403`. |
| **4. Act, Escalate & Communicate** | Rejects all 3 AI hazards (`public` caching on auth API, `5s` keep-alive, disabling WAF) and delivers a clear, blame-free customer reply with concrete verification timing. | Accepts disabling WAF globally or caches authenticated responses publicly at the CDN. |
