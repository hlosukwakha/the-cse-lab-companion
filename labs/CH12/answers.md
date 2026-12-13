# Lab 12 Answer Key & Rubric: Multi-Protocol API Contracts, GraphQL, gRPC, SOAP 1.2, and AWS SigV4

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 12, §12.8, *Multi-protocol API contracts*, page 158.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. HTTP 200 can contain GraphQL errors and partial/null data. Validate the response shape and per-operation failure semantics rather than status alone.
2. Inspect grpc-status and grpc-message in HTTP/2 trailers (or trailers-only response); verify ALPN/h2 and intermediary configuration, and compare the application's gRPC status.
3. SOAP Sender suggests invalid request; Receiver suggests service processing fault. Inspect namespace/action, fault details, version contract and actual Deprecation/Sunset headers.
4. Reduce SDK issue to a minimal request using dummy credentials and redact auth. Check SigV4 method, canonical URI/query/headers, signed headers, payload hash, timestamp, service, region and credential scope.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

## Extended lab solutions

- **Chapter:** Chapter 12: API Contracts and Integration Debugging

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data; optional Part 6 Python 3 mock REST + GraphQL harness `[TESTED-LOCAL]`)


---

## Part 1: Worked Solutions: GraphQL `200 OK` Errors, Depth Limits & N+1 Traps (Artefact 1)

1. **Why status-only monitors stayed green:** Under the **GraphQL Specification**, a server that executes a query routinely returns **`HTTP 200 OK`** with partial `data` (`invoices: null`) alongside a non-empty **`errors[]`** array (`DOWNSTREAM_UNAVAILABLE`) [[237](../../REFERENCES.md#reference-237), [238](../../REFERENCES.md#reference-238)]. (Note: GraphQL Foundation official documentation explicitly notes that the GraphQL over HTTP specification remains a draft, book reference baseline: December 2026 [[238](../../REFERENCES.md#reference-238)].) Monitoring GraphQL requires inspecting JSON `errors[]` length, not just HTTP status codes.
2. **Depth/complexity limits & N+1 traps:** Gateways enforce maximum query depth/cost limits to prevent abusive deeply nested queries from exhausting CPU/memory, while unbatched child resolvers cause **N+1** database query amplification (`1` parent query + `100` child queries = `101` round trips inside one `POST /graphql`) [[239](../../REFERENCES.md#reference-239)].

---

## Part 2: Worked Solutions: gRPC HTTP/2 Trailers, Status Mapping & Protobuf Tags (Artefact 2)

1. **Why HTTP/1.1 broke gRPC:** gRPC runs over **HTTP/2 (`RFC 9113`, ALPN `h2`)** and delivers its RPC completion code inside **HTTP/2 trailing headers (`grpc-status`, `grpc-message`)** after the binary Protobuf frames [[240](../../REFERENCES.md#reference-240), [216](../../REFERENCES.md#reference-216)]. Downgrading the reverse proxy to HTTP/1.1 strips those trailers, causing clients to abort with `UNAVAILABLE`/`UNKNOWN` even if initial `:status: 200` headers arrived [[240](../../REFERENCES.md#reference-240), [243](../../REFERENCES.md#reference-243)].
2. **Canonical HTTP-to-gRPC status mapping:**
   - HTTP `401` → **`UNAUTHENTICATED`** (`16`)
   - HTTP `403` → **`PERMISSION_DENIED`** (`7`)
   - HTTP `429`, `502`, `503`, `504` → **`UNAVAILABLE`** (`14`) [[243](../../REFERENCES.md#reference-243), [242](../../REFERENCES.md#reference-242)]
3. **Why reusing Protobuf field tag `3` is prohibited:** Protocol Buffers (`proto3`/Editions) identify fields on the wire by **numeric field tags**, not field names; changing tag `3` from `string` to `int32` causes silent wire-type deserialisation corruption across older clients. Mark retired tags with **`reserved 3;`** and allocate a new unused tag number [[241](../../REFERENCES.md#reference-241)].

---

## Part 3: Worked Solutions: OpenAPI Versioning, `Deprecation`/`Sunset` & SOAP 1.2 (Artefact 3)

1. **Deprecation/Sunset & Versioning:**
   - **`Deprecation: @1796083200` (`RFC 9745`)** signals the endpoint is deprecated as of that Unix timestamp; **`Sunset: Tue, 01 Jun 2027 00:00:00 GMT` (`RFC 8594`)** gives the concrete retirement date alongside a `Link` migration URL [[233](../../REFERENCES.md#reference-233), [232](../../REFERENCES.md#reference-232)].
   - **Versioning strategies across OpenAPI v3.2.1 / v3.1.x (JSON Schema 2020-12) contracts [[231](../../REFERENCES.md#reference-231)]:** **Google AIP-185** uses major URI path versions (`/v1/`, `/v2/`) [[234](../../REFERENCES.md#reference-234)]; **Stripe** uses account-pinned date versions (`2026-11-18.endive`) overridable via `Stripe-Version` [[235](../../REFERENCES.md#reference-235)]; **GitHub** uses explicit calendar request headers (`X-GitHub-Api-Version: 2026-03-10`) [[236](../../REFERENCES.md#reference-236)]. Adding optional fields is backward-compatible; renaming/removing fields or changing types is breaking.
2. **SOAP 1.2 Part 1 `<env:Fault>` attribution:** Under **W3C SOAP 1.2 Part 1** (and WS-Addressing SOAP Binding), **`env:Sender`** proves the fault originated in the *client's* request (as opposed to `env:Receiver` for server crashes), and subcode **`wsa:ActionMismatch`** pinpoints an incorrect WS-Addressing action header that Northbridge's SOAP client must update [[244](../../REFERENCES.md#reference-244)].

---

## Part 4: Worked Solutions: SDK Isolation, AWS SigV4 & Cloud CLI Wire Debugging (Artefact 4)

1. **SDK-to-raw-HTTP isolation:** Strip the noisy 60-line SDK traceback down to one minimal raw HTTP request (or official CLI `--debug` call). If raw HTTP succeeds while the SDK fails, the bug is client-side (SDK serialisation, version pin, credential chain, or local proxy); if raw HTTP fails identically, you have a clean server-side reproduction with correlation IDs.
2. **AWS SigV4 clock-skew math & proxy mutation:**
   - **Clock skew:** `09:22:15Z − 09:01:12Z` = **`21 minutes 3 seconds` (`1,263 seconds`)**, exceeding AWS SigV4's verified **`15`-minute (`900`-second)** maximum clock-skew window [[245](../../REFERENCES.md#reference-245)].
   - **Fix:** Resynchronise NTP on `dc-ams-01`; rotating IAM access keys will *not* resolve a timestamp mismatch. The second major infrastructure cause of `SignatureDoesNotMatch` is an outbound proxy mutating headers listed in **`SignedHeaders`** (e.g., `Host` or `Content-Type`) or re-encoding the canonical URI path [[245](../../REFERENCES.md#reference-245)].
3. **Cloud CLI wire-debug flags, correlation IDs & mandatory redaction:**
   - **AWS CLI (`aws ... --debug`):** Capture `x-amz-request-id` (`9F8A7B6C5D4E3F2A`) **and** `x-amz-id-2` [[246](../../REFERENCES.md#reference-246), [227](../../REFERENCES.md#reference-227)].
   - **Azure CLI (`az ... --debug`):** Capture `x-ms-correlation-request-id` / `x-ms-request-id` [[247](../../REFERENCES.md#reference-247), [228](../../REFERENCES.md#reference-228)].
   - **Google Cloud CLI (`gcloud ... --log-http --verbosity=debug`):** Capture HTTP wire logs and optional `--trace-token` (never paste `gcloud auth print-access-token` output) [[248](../../REFERENCES.md#reference-248)].
   - **Mandatory redaction:** Scrub every `Authorization`, `X-Amz-Security-Token`, OAuth bearer token, SAS token, and cookie before attaching CLI debug logs to tickets [[246](../../REFERENCES.md#reference-246), [247](../../REFERENCES.md#reference-247), [248](../../REFERENCES.md#reference-248)].

---

## Part 5: Worked Solutions: AI Audit & Customer Reply (Artefact 5)

### 1. Four Errors Caught in Artefact 5

1. **HTTP/1.1 destroys gRPC:** gRPC strictly requires HTTP/2 (`RFC 9113`) for `grpc-status`/`grpc-message` trailers [[240](../../REFERENCES.md#reference-240), [216](../../REFERENCES.md#reference-216)].
2. **Reusing Protobuf tag `3` corrupts binary payloads:** Always mark retired field numbers `reserved` and allocate a new tag [[241](../../REFERENCES.md#reference-241)].
3. **Misdiagnoses SigV4 clock skew:** Rotating IAM keys does not fix a `21`-minute clock skew (`> 15`-minute SigV4 window); fix NTP on `dc-ams-01` [[245](../../REFERENCES.md#reference-245)].
4. **Leaks live cloud credentials:** Pasting unedited `aws --debug`, `az --debug`, and `gcloud --log-http` logs exposes live `Authorization` and session tokens [[246](../../REFERENCES.md#reference-246), [247](../../REFERENCES.md#reference-247), [248](../../REFERENCES.md#reference-248)].

### 2. Model Customer Reply (`CASE-2026-2704`)

> *"Hi team: we isolated all four integration issues in `CASE-2026-2704` from your redacted traces. First, although `/graphql` returned `HTTP 200 OK`, its JSON `errors[]` array reported `DOWNSTREAM_UNAVAILABLE` because an internal gRPC ingress route had downgraded to HTTP/1.1 and stripped `grpc-status` trailers; we restored end-to-end HTTP/2 (`h2`) and GraphQL invoice queries are healthy again (we recommend alerting on GraphQL `errors[]` alongside HTTP status). Second, your redacted `aws --debug` trace (`x-amz-request-id: 9F8A7B6C5D4E3F2A`) shows `dc-ams-01`'s `X-Amz-Date` clock is skewed by `21` minutes; exceeding AWS SigV4's `15`-minute window; so you do not need to rotate IAM keys; resyncing NTP on `dc-ams-01` will restore S3 uploads immediately. Finally, the customs bridge returned SOAP 1.2 `env:Sender` (`wsa:ActionMismatch`), so updating your client's WS-Addressing action header will clear that fault. Please let us know once NTP is synced so we can confirm green uploads together."*

---

## Part 6: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Accurately distinguishes REST/OpenAPI, GraphQL `200 OK` `errors[]`, gRPC HTTP/2 trailers, SOAP 1.2 Part 1 `env:Sender`/`env:Receiver`, and AWS SigV4 signing boundaries. | Assumes `HTTP 200 OK` means GraphQL succeeded or thinks gRPC works over HTTP/1.1 proxies. |
| **2. Collect & Verify** | Reduces SDK tracebacks to raw HTTP, uses `aws --debug`/`az --debug`/`gcloud --log-http` with strict token redaction, captures `x-amz-request-id` + `x-amz-id-2` / `x-ms-correlation-request-id`, and runs Part 6 mock server cleanly. | Pastes unredacted CLI debug tokens into tickets or skips checking `errors[]` inside GraphQL `200` responses. |
| **3. Discriminate & Isolate** | Verifies `21m 03s` (`1,263 s`) > `15 min` SigV4 skew, maps HTTP `401`/`403`/`503` to gRPC codes, catches Protobuf tag `3` reuse (`reserved`), decodes `Deprecation`/`Sunset`, and attributes `wsa:ActionMismatch` to the sender. | Rotates IAM keys for clock skew, reuses Protobuf field tags, or blames the SOAP receiver for `env:Sender`. |
| **4. Act, Escalate & Communicate** | Rejects all 4 AI errors and drafts a calm, accurate customer reply covering HTTP/2 restoration, NTP sync, SOAP action update, and GraphQL monitoring. | Accepts downgrading gRPC to HTTP/1.1 or sharing raw CLI debug credentials. |
