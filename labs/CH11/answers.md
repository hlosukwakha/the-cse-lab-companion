# Lab 11 Answer Key & Rubric: Wire-Level HTTP Forensics, Idempotency, Rate Limits, and Cursor Pagination

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 11, §11.8, *HTTP retries and pagination*, page 146.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. GET/HEAD safe and idempotent; PUT/DELETE idempotent but not safe; POST/PATCH not inherently idempotent. A lost response does not imply a failed charge.
2. Use a local mock: same key + same body returns the original charge; same key + changed body returns conflict under the example contract; check duplicate side effects and key scope/expiry.
3. Respect Retry-After 12 seconds, use bounded exponential backoff and jitter without retrying earlier than instructed; cap attempts, elapsed time and retry budget.
4. Use a stable unique sort key/cursor (and defined snapshot semantics if needed), not ever-larger offsets. Supply redacted URL/method, status, correlation ID, relevant response headers and UTC time.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

## Extended lab solutions

- **Chapter:** Chapter 11: HTTP, REST APIs, and Wire-Level Debugging

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data; optional Part 6 Python 3 mock REST harness `[TESTED-LOCAL]`)


---

## Part 1: Worked Solutions: Method Idempotency & `Idempotency-Key` (Artefact 1)

### 1. HTTP Method Safety & Idempotency (`RFC 9110` / `RFC 5789`)

| Method | Safe? | Idempotent? | Operational Meaning on Retry |
|---|---|---|---|
| **`GET`, `HEAD`** [[152](../../REFERENCES.md#reference-152)] | Yes | Yes | Read-only retrieval; safe to retry on transient timeouts. |
| **`PUT`, `DELETE`** [[152](../../REFERENCES.md#reference-152)] | No | Yes | Repeating yields the same final resource state (even if a second `DELETE` returns `404`). |
| **`POST`** [[152](../../REFERENCES.md#reference-152)] | No | **No** | Creates new resources/side effects; retrying after a timeout without a key creates duplicates (`chg_901`, `chg_902`, `chg_903`) [[37](../../REFERENCES.md#reference-37)]. |
| **`PATCH`** [[218](../../REFERENCES.md#reference-218)] | No | **Not inherently** | Partial modification; non-idempotent in general unless engineered with absolute values or `If-Match` preconditions [[218](../../REFERENCES.md#reference-218), [152](../../REFERENCES.md#reference-152)]. |

### 2. `Idempotency-Key` Replay vs. Conflict (`409`/`422`)

- **Same key + same payload:** The server detects the existing `Idempotency-Key` UUID and replays the original charge outcome (`chg_901`) without creating a second charge [[37](../../REFERENCES.md#reference-37), [214](../../REFERENCES.md#reference-214), [219](../../REFERENCES.md#reference-219)].
- **Same key + different `amount_cents`:** The server rejects the request with **`409 Conflict`** (or `422`) rather than silently overwriting or double-charging [[214](../../REFERENCES.md#reference-214), [219](../../REFERENCES.md#reference-219)].
- **Specification status:** **`draft-ietf-httpapi-idempotency-key-header-09`** (updated November 2026) is an **active IETF Internet-Draft**, not yet a finalised RFC [[219](../../REFERENCES.md#reference-219)]; production patterns are widely established by **Stripe's `Idempotency-Key`** and **Google AIP-155 `request_id`** [[214](../../REFERENCES.md#reference-214), [220](../../REFERENCES.md#reference-220)].

### 3. JSON Precision & HTTP/1.1 vs. HTTP/2 vs. HTTP/3

- **JSON (`RFC 8259`):** Strict UTF-8 (no trailing commas/comments); 64-bit integer IDs exceeding $2^{53} - 1$ lose precision in IEEE-754 JavaScript parsers unless serialised as strings [[223](../../REFERENCES.md#reference-223)].
- **Transport evolution:** **HTTP/1.1 (`RFC 9112`)** suffers application-layer head-of-line (HOL) blocking per TCP socket [[215](../../REFERENCES.md#reference-215)]; **HTTP/2 (`RFC 9113`)** multiplexes binary streams over one TCP connection with HPACK header compression and `RST_STREAM`, eliminating HTTP HOL blocking while retaining TCP packet-loss HOL blocking [[216](../../REFERENCES.md#reference-216)]; **HTTP/3 (`RFC 9114`)** runs over QUIC (UDP `443`) to eliminate cross-stream TCP HOL blocking, falling back to HTTP/2 when corporate firewalls block UDP `443` [[217](../../REFERENCES.md#reference-217)].

---

## Part 2: Worked Solutions: `429` Retry Storms & RFC 9457 (Artefact 2)

### 1. Decoding Artefact 2 Headers & RFC 9457 Problem Details

- **Five canonical RFC 9457 fields (`application/problem+json`, obsoleting RFC 7807):** `type` (`.../problems/rate-limited`), `title` (`Too Many Requests`), `status` (`429`), `detail` (`Tenant quota 1000 req/60s exhausted.`), and `instance` (`/v1/telemetry/events`), plus extension member `correlation_id` (`req_vk_88410a9f`) [[224](../../REFERENCES.md#reference-224)].
- **Rate-limit headers:** `HTTP/2 429` (**RFC 6585**) + `retry-after: 12` tells the client to wait at least `12` seconds [[221](../../REFERENCES.md#reference-221), [152](../../REFERENCES.md#reference-152)]; `ratelimit-policy: "ingest";q=1000;w=60` and `ratelimit: "ingest";r=0;t=12` report quota `1000` per `60 s`, `0` remaining, resetting in `12 s` per the **active IETF Internet-Draft `draft-ietf-httpapi-ratelimit-headers`** (updated November 2026: not yet a finalised RFC) [[222](../../REFERENCES.md#reference-222)].

### 2. Retry Eligibility & Exponential Backoff with Jitter

- **Retryable (with bounds & idempotency):** Transient `429`, `502`, `503`, `504`, and network timeouts. **Non-retryable:** `400`, `401` (except single token refresh), `403`, `404`, `409`, `422` [[152](../../REFERENCES.md#reference-152), [35](../../REFERENCES.md#reference-35)].
- **Capped exponential backoff ceiling (`base = 1 s`, `cap = 60 s`, attempts `0..6`):**
  $$\min(60,\; 1 	imes 2^n) \implies \mathbf{1	ext{s},\; 2	ext{s},\; 4	ext{s},\; 8	ext{s},\; 16	ext{s},\; 32	ext{s},\; 60	ext{s}}$$
- **Why random jitter is essential:** Without random jitter (e.g., full jitter sleeping uniformly in `[0, ceiling]`, honouring `Retry-After` when larger), all `200` workers wake up on identical ticks and perpetuate a synchronised retry storm [[35](../../REFERENCES.md#reference-35)].

---

## Part 3: Worked Solutions: Offset vs. Keyset / Cursor Pagination (Artefact 3)

1. **Why `offset=80000` failed:** SQL `OFFSET 80000 FETCH NEXT 100` forces the database to scan and discard `80,000` preceding rows on every request (linear latency degradation causing `504`s), and concurrent inserts/deletes shift positional offsets; duplicating rows on insert and skipping rows on delete [[225](../../REFERENCES.md#reference-225)].
2. **Cursor / keyset solution:** Pass opaque cursors (`?limit=100&starting_after=chg_900` per **Stripe**, or `page_size` + `page_token` / `next_page_token` per **Google AIP-158 / AIP-132**), backed by an indexed keyset predicate (`WHERE id > @last_id ORDER BY id`, **MS SQL**), providing constant-time index seeks and zero row drift under concurrent writes [[226](../../REFERENCES.md#reference-226), [214](../../REFERENCES.md#reference-214), [225](../../REFERENCES.md#reference-225)].

---

## Part 4: Worked Solutions: URI Encoding, Correlation IDs & Secret-Safe Tooling (Artefact 4)

### 1. Fixing RFC 3986 URI Bugs

- **`?tag=eu#west&region=nl`:** Under **RFC 3986**, `#` begins a client-side **URI fragment** (`#west&region=nl`) that HTTP clients never transmit to the server; so `region=nl` vanished before leaving the client! Percent-encode `#` as **`%23`**: `?tag=eu%23west&region=nl` [[213](../../REFERENCES.md#reference-213)].
- **Double-encoding & case sensitivity:** Encoding `%2F` a second time into `%252F` mutates the literal path; scheme/host are case-insensitive, whereas path segments are case-sensitive (`/v1/Invoices` ≠ `/v1/invoices`) [[213](../../REFERENCES.md#reference-213)].

### 2. Secret-Safe `curl` & Team API Clients

Passing `-H "Authorization: Bearer ..."` in `curl` CLI arguments exposes the secret to local `ps aux` / `/proc/<pid>/cmdline` listings and shell history [[229](../../REFERENCES.md#reference-229)]. Pass headers securely via stdin (`-K -`) with explicit timeouts and `-D -` (scrubbing sensitive headers before sharing any `-v` trace):

```bash
printf 'header = "Authorization: Bearer %s"
' "${VEKTOR_TOKEN}" |   curl -sS -D - --http2 --connect-timeout 5 --max-time 20 -K -     -H "Content-Type: application/json"     -H "Idempotency-Key: 7c9e6679-7425-40de-944b-e07fc1f90ae7"     --data '{"account_id":"acct_apex_14","amount_cents":4900}'     https://api.vektor-events.example/v1/billing/charges
```
- **Team API clients:** Use **Postman Vault** (encrypted local vault not synced to cloud workspaces) + **Postman Secret Scanner**, or **Bruno** (local-first Git collections with `.gitignore`d `.env` secrets) [[230](../../REFERENCES.md#reference-230)].

### 3. Multi-Cloud Request Correlation ID Checklist

- **AWS S3:** Capture **both** `x-amz-request-id` **and** `x-amz-id-2` [[227](../../REFERENCES.md#reference-227)].
- **Microsoft Azure ARM & Microsoft Graph:** Capture `x-ms-correlation-request-id` / `x-ms-request-id` (ARM) and `request-id` / `client-request-id` (Microsoft Graph error payloads) [[228](../../REFERENCES.md#reference-228)].
- **Google Cloud / AIP-155:** Send a client UUID `request_id` (AIP-155) for idempotent tracking and record server correlation/trace IDs [[220](../../REFERENCES.md#reference-220)].

---

## Part 5: Worked Solutions: AI Audit & Customer Reply (Artefact 5)

### 1. Three Flaws Caught in Artefact 5

1. **Exposes live API tokens in CLI args, shell history, and Jira:** Never put `Authorization: Bearer ...` directly in `curl` argv or paste unredacted `curl -v` into Jira; use `curl -K -` / Postman Vault / Bruno and redact auth headers [[229](../../REFERENCES.md#reference-229), [230](../../REFERENCES.md#reference-230)].
2. **Sustains a permanent `429` retry storm:** Retrying all `4xx` and `5xx` errors infinitely every `500 ms` without jitter wastes quota on non-retryable `400`/`401`/`403`/`422` errors and pins the tenant in `429` [[35](../../REFERENCES.md#reference-35), [221](../../REFERENCES.md#reference-221)].
3. **Worsens offset pagination:** Increasing `offset` page size to `10,000` still suffers deep-scan latency and live-insert row drift; migrate to keyset/cursor pagination (`starting_after` / `next_page_token`) [[225](../../REFERENCES.md#reference-225), [226](../../REFERENCES.md#reference-226)].

### 2. Model Customer Reply (`CASE-2026-2510`)

> *"Hi Apex Fleet team: thank you for sharing the correlation IDs (`req_vk_88410a9f`) and request timestamps for `CASE-2026-2510`. We traced all three issues cleanly: (1) during a brief 90-second upstream timeout at `11:02 UTC` (which our platform team is investigating), three retries of `POST /v1/billing/charges` arrived without an `Idempotency-Key` header and created duplicate charges (`chg_901`–`chg_903`); our billing team is initiating reversals for the duplicates while adding a per-operation UUID `Idempotency-Key` header will make future retries replay safely; (2) the `429` responses reflect your `1,000 req/60s` quota being re-triggered by fixed 1-second retries across `200` workers; honouring `Retry-After` with bounded exponential backoff and random jitter will clear the storm immediately; and (3) moving your nightly export from `offset=80000` to cursor pagination (`starting_after` / `next_page_token`) will eliminate deep-page timeouts and skipped records. Please keep live bearer tokens out of tickets (we can verify a redacted `curl -K -` trace in staging together whenever you are ready)."*

---

## Part 6: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Accurately classifies HTTP method safety/idempotency (`GET`/`PUT`/`DELETE` vs. `POST`/`PATCH`), URI `#` fragment rules, HTTP/1.1/2/3 HOL differences, and Internet-Draft status for `Idempotency-Key`/`RateLimit`. | Treats `POST` or `PATCH` as inherently idempotent or forgets that `#` fragments never reach the server. |
| **2. Collect & Verify** | Rewrites unsafe `curl` into `curl -K -` with explicit timeouts, uses Postman Vault/Bruno safely, and captures exact AWS (`x-amz-request-id` + `x-amz-id-2`), Azure/Graph, and AIP-155 correlation IDs. | Passes live tokens in `curl` CLI arguments or pastes raw `curl -v` auth headers into tickets. |
| **3. Discriminate & Isolate** | Decodes RFC 9457 Problem Details + `429`/`Retry-After`/`RateLimit`, verifies `1,2,4,8,16,32,60 s` backoff caps + jitter, proves why `offset=80000` drifts/times out, and verifies Part 6 mock REST server tests (`201`/`200`/`409`/`429`/cursor). | Retries `400`/`422` errors, omits jitter, or increases `offset` page sizes instead of adopting cursor pagination. |
| **4. Act, Escalate & Communicate** | Rejects all 3 AI errors and delivers a calm, blame-free reply addressing reversals, `Idempotency-Key`, backoff, cursor pagination, and token hygiene. | Blames the customer aggressively or asks for their live API token to reproduce. |
