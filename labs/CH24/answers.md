# Lab 24 Answer Key & Rubric: Log Correlation, OWASP Hygiene, Cardinality Discipline, and Multi-Cloud Queries

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 24, §24.8, *Multi-service log forensics*, page 315.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. Filter exact trace ID and UTC window across edge/API/worker, sort by timestamp and distinguish clock skew; correlate span IDs and parent IDs where present.
2. 1/4 = 25% errors; nearest-rank p95 index ceil(.95×4)=4, so 3,012 ms. Need span timing/parent-child evidence, not just end-to-end latency.
3. Restrict access and notify security, revoke/rotate exposed credential as appropriate and preserve required evidence; redact at logging source and collector before wider export.
4. Inspect queue drops, backpressure, parsing/filter errors and ingestion quotas. Keep request/user IDs out of metric labels; check audit logging configuration and permissions separately.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

## Extended lab solutions

- **Chapter:** Chapter 24: Logging and Log Analysis (Opening Chapter of Part V)

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data; live local Part 6 Python 3 JSONL correlation & linter harness `[TESTED-LOCAL]`)


---

## Part 1: Worked Solutions: Multi-Service Correlation, p95 & `jq` (Artefact 1)

1. **`jq` cross-service correlation:**
   ```bash
   jq -c 'select(.trace_id == "4bf92f3577b34da6a3ce929d0e0e4736") | {ts: .timestamp, svc: .service, level: .level, status: .status_code, ms: .duration_ms, msg: .message}' edge.jsonl api.jsonl worker.jsonl
   ```
   Correlating by **W3C Trace Context** `trace_id` and strict **UTC `RFC 3339`** timestamps proves the failure chain is `edge` (`500`, `3012 ms`) → `api` (`500`, `2995 ms`) → **`worker`** (`504`, **`PDF renderer timeout at 3000 ms`**); isolating `worker` as the root failure hop [[444](../../REFERENCES.md#reference-444), [253](../../REFERENCES.md#reference-253), [305](../../REFERENCES.md#reference-305)].
2. **Error rate & p95 math:** Across `tnt_kestrel_01`'s `4` `edge.jsonl` calls (`140`, `185`, `210`, `3012 ms`, with `1` HTTP `500`), error rate = `1 / 4 = 25%` and p95 latency = `3,012 ms` (checked by the local exercise in Part 6).

---

## Part 2: Worked Solutions: OWASP Log Hygiene & Pipeline Backpressure (Artefacts 1 & 2)

1. **Leaked `Bearer` token & CRLF log injection (OWASP):**
   - Immediately revert fleet-wide `LOG_LEVEL=DEBUG` on all `40` `api` pods back to `INFO`, **treat the exposed `Bearer` token as compromised and revoke/rotate it immediately**, strip `Authorization`/Cookie headers centrally in app middleware and the **OpenTelemetry Collector** agent-to-gateway pipeline (placing `memory_limiter` first in the processor chain!), and never enable unscoped fleet-wide `DEBUG` in production [[445](../../REFERENCES.md#reference-445), [437](../../REFERENCES.md#reference-437)].
   - Emitting single-line JSON logs (which escape `\r\n` characters automatically) plus input sanitisation defeats **CWE-93 CRLF log injection** (`invalid user: alice\r\n...` caught live in Part 6) [[445](../../REFERENCES.md#reference-445)].
2. **Preventing collector drops & CloudWatch retention traps:** Configure **Fluent Bit** with bounded **`filesystem`** buffering (`storage.max_chunks_up`, `storage.total_limit_size`) alongside `mem_buf_limit` / `memrb` awareness and **`rate_gate`** load shedding so log bursts do not silently drop error chunks [[436](../../REFERENCES.md#reference-436)]. On **AWS CloudWatch Logs**, explicitly set log-group retention policies (and evaluate lower-cost Infrequent Access / Essentials tiers) to override the default **`Never Expire`** indefinite retention [[438](../../REFERENCES.md#reference-438)].

---

## Part 3: Worked Solutions: Loki Cardinality, Elasticsearch Mapping & GCP Audit Blind Spots (Artefacts 2 & 3)

1. **Loki & Elasticsearch fixes:**
   - **Grafana Loki:** Remove `request_id` and `user_id` from stream labels (`{service="api", env="prod-eu"}` only!) and store high-cardinality IDs in **Structured Metadata** or JSON payloads (accelerated via Bloom filters, Dec 2026) [[434](../../REFERENCES.md#reference-434)].
   - **Elasticsearch:** Never keep adding arbitrary dynamic JSON keys past **`index.mapping.total_fields.limit` (`1000`)**; map exact-match identifiers as **`keyword`** and arbitrary webhook bags as **`flattened`** [[443](../../REFERENCES.md#reference-443)].
2. **GCP Data Access audit blind spot:** Google Cloud **Admin Activity** audit logs are always on, whereas **Data Access** audit logs are **disabled by default** for every service *except BigQuery*; and reading them requires explicit **`roles/logging.privateLogViewer`** [[442](../../REFERENCES.md#reference-442)]. Therefore `0` `storage.objects.get` rows proves auditing was disabled (not zero bucket access!).

---

## Part 4: Worked Solutions: Multi-Cloud Query Translation & Host CLI Logging (Artefact 4)

1. **Equivalent error-count queries across platforms (book reference baseline: December 2026):**
   - **AWS CloudWatch Logs Insights:** `fields @timestamp, tenant_id, status_code | filter service = "edge" and status_code >= 500 | stats count() as errors by tenant_id | sort errors desc` (note **CloudTrail** Event History keeps `90` days of Management Events free, while Data Events require explicit Trail/Lake enablement) [[438](../../REFERENCES.md#reference-438), [439](../../REFERENCES.md#reference-439)].
   - **Microsoft Azure Monitor KQL:** `AppLogs | where Service == "edge" and StatusCode >= 500 | summarize Errors = count() by TenantId | top 10 by Errors desc` (note **Activity Log** keeps `90` days by default while Resource Logs are opt-in via Diagnostic Settings; choose **Analytics**, **Basic**, or **Auxiliary** table plans for cost control) [[440](../../REFERENCES.md#reference-440), [441](../../REFERENCES.md#reference-441)].
   - **Google Cloud Logging:** `jsonPayload.service="edge" AND jsonPayload.status_code>=500` [[442](../../REFERENCES.md#reference-442)].
   - **Grafana Loki `LogQL`:** `sum by (tenant_id) (count_over_time({service="edge", env="prod-eu"} | json | status_code >= 500 [15m]))` [[434](../../REFERENCES.md#reference-434)].
2. **Standards & host CLI tools:** Align structured cloud logs with the **OpenTelemetry Logs Data Model** (unifying `Timestamp`, `Severity`, `Resource`, `Attributes`, and `TraceId`/`SpanId`) alongside legacy **RFC 5424** Syslog severities; inspect host units via `journalctl -u <unit> --utc -o json` and bound container `json-file` logs (`max-size`/`max-file`) [[433](../../REFERENCES.md#reference-433), [435](../../REFERENCES.md#reference-435), [205](../../REFERENCES.md#reference-205), [368](../../REFERENCES.md#reference-368)].

---

## Part 5: Worked Solutions: AI Audit & Customer Reply (Artefact 5)

### 1. Four Severe Flaws Caught in Artefact 5

1. **Causes a credential breach & cost explosion:** Enabling fleet-wide `DEBUG` logging full HTTP headers dumps live `Bearer` tokens/cookies into storage (violating **OWASP Logging Cheat Sheet**), inflates CloudWatch bills, and triggers Fluent Bit backpressure drops [[445](../../REFERENCES.md#reference-445), [436](../../REFERENCES.md#reference-436)].
2. **Destabilises Grafana Loki:** Keeping `request_id`/`user_id` as Loki stream labels and raising stream limits blows up the index; use **Structured Metadata** instead [[434](../../REFERENCES.md#reference-434)].
3. **Destabilises Elasticsearch cluster state:** Raising `index.mapping.total_fields.limit` to `100,000` causes severe memory/cluster-state bloat; map dynamic webhook objects as **`flattened`** and IDs as **`keyword`** [[443](../../REFERENCES.md#reference-443)].
4. **Issues a false security all-clear:** Google Cloud **Data Access** audit logs are disabled by default for Cloud Storage; `0` rows proves auditing wasn't enabled, not zero reads [[442](../../REFERENCES.md#reference-442)].

### 2. Model Customer Reply (`CASE-2026-5104`)

> *"Hi team: please revert `LOG_LEVEL=DEBUG` on Kestrel's production `api` pods back to `INFO` right away and initiate immediate rotation for the `Bearer` tokens emitted into `api.jsonl` during `CASE-2026-5104`. Correlating `edge.jsonl`, `api.jsonl`, and `worker.jsonl` on `trace_id` (`4bf92f3577b34da6a3ce929d0e0e4736`) already isolated `tnt_kestrel_01`'s `500` errors cleanly to `worker`'s `3000 ms` PDF renderer timeout; no fleet-wide `DEBUG` is needed. Second, removing `request_id` and `user_id` from Grafana Loki stream labels (moving them into **Structured Metadata** / JSON payloads) resolves `429 max active streams reached` immediately, and setting an explicit CloudWatch retention policy overrides the default `Never Expire` billing trap. Third, on Vektor's Elasticsearch cluster, mapping dynamic webhook payloads as **`flattened`** (with exact IDs as `keyword`) clears the `1000`-field mapping explosion cleanly. Finally, please do **not** treat `0` GCP Cloud Logging rows as proof that the Cloud Storage bucket was unread; Google Cloud **Data Access** audit logs are disabled by default for Cloud Storage (and require `roles/logging.privateLogViewer`), so let's enable Data Access auditing before drawing any security conclusions."*

---

## Part 6: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Separates OpenTelemetry structured JSON from RFC 5424 Syslog, maps Fluent Bit / OTel Collector buffering, and distinguishes AWS/Azure/GCP audit defaults and retention tiers. | Assumes all cloud data-plane audit logs are enabled by default or that CloudWatch log groups expire automatically. |
| **2. Collect & Verify** | Correlates `edge.jsonl`/`api.jsonl`/`worker.jsonl` via `jq` on `trace_id` & UTC `RFC 3339`, writes valid CloudWatch/KQL/GCP/`LogQL` queries, and runs Part 6 harness PASS. | Greps multi-service logs without `trace_id` correlation or confuses local timezones with UTC. |
| **3. Discriminate & Isolate** | Pinpoints `worker` `3000 ms` timeout, catches leaked `Bearer` token + CWE-93 CRLF injection, proves Loki cardinality & ES `1000`-field causes, and exposes GCP Data Access blindness. | Treats `0` GCP Data Access rows as proof of zero bucket reads or blames `edge` for `worker`'s `504`. |
| **4. Act, Escalate & Communicate** | Halts fleet-wide `DEBUG`, triggers token rotation, applies Loki Structured Metadata + ES `flattened`, and rejects all 4 AI logging hazards cleanly. | Recommends logging full HTTP headers in `DEBUG`, raising Loki stream caps for `user_id`, or raising ES `total_fields.limit` to `100,000`. |
