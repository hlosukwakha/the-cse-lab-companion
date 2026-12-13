# Lab 24: Multi-Service Log Correlation, OWASP Hygiene, Label Cardinality, and Multi-Cloud Query Translation

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 24, §24.8, *Multi-service log forensics*, page 315 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 24: Logging and Log Analysis (Opening Chapter of Part V)

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (Parts 1–5 log correlation, pipeline/schema forensics & multi-cloud query translation); live local Part 6 Python 3 stdlib JSONL correlation, p95 calculator, OWASP secret/CRLF scanner & Loki/Elasticsearch schema linter tagged `[TESTED-LOCAL]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline inspection of synthetic JSONL logs, collector configs & audit findings plus real local Python 3 stdlib execution; no cloud account required)
- **Prerequisites:** Read Chapter 24, especially §24.1–§24.6.
- **Synthetic Data Notice:** All log files (`edge.jsonl`, `api.jsonl`, `worker.jsonl`), W3C `trace_id` values (`4bf92f3577b34da6a3ce929d0e0e4736`), tenants (`tnt_kestrel_01`), synthetic token placeholders, and ticket IDs (`CASE-2026-5104`) are 100% synthetic. Never log plaintext credentials, `Authorization: Bearer` tokens, session cookies, or raw PII, never add high-cardinality fields (`user_id`, `request_id`) as Grafana Loki stream labels, and never enable unscoped fleet-wide `DEBUG` in production.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Separate structured JSON / OpenTelemetry logs from legacy RFC 5424 Syslog, trace Fluent Bit / OTel Collector buffering pipelines, and compare cloud log stores and audit-log defaults without false equivalence.
2. **Collect and verify:** Correlate `edge.jsonl`, `api.jsonl`, and `worker.jsonl` locally via `jq` / Python on W3C `trace_id` and `RFC 3339` UTC timestamps, calculate per-tenant error rate & p95 latency, and write equivalent CloudWatch Logs Insights, Azure Monitor KQL, Google Cloud Logging, and Loki `LogQL` queries.
3. **Discriminate and isolate:** Pinpoint `worker`'s `3000 ms` PDF timeout, detect leaked `Bearer` tokens + CWE-93 CRLF log injection, diagnose Loki `429 max active streams reached` and Elasticsearch `1000`-field mapping explosions, and expose Google Cloud Data Access audit blind spots (`privateLogViewer`).
4. **Act, escalate, and communicate:** Remediate leaked tokens immediately, move high-cardinality fields to Loki Structured Metadata and Elasticsearch `flattened`/`keyword`, bound CloudWatch/Azure retention costs, and reject a flawed AI logging recommendation.

---

## Synthetic Diagnostic Bundle (`CASE-2026-5104`)

Inspect all five synthetic artefacts below and complete Parts 1–5 before opening [worked solutions](answers.md).

### Artefact 1: Multi-Service JSONL Extracts (`edge.jsonl`, `api.jsonl`, `worker.jsonl`)

On **Kestrel Workbooks**, tenant `tnt_kestrel_01` reports sporadic `500` errors on `/v2/reports/export` starting at `18:15 UTC`:

```json
{"timestamp":"2026-12-11T18:15:01.005Z","level":"INFO","service":"edge","env":"prod-eu","trace_id":"4bf92f3577b34da6a3ce929d0e0e4736","span_id":"a101","tenant_id":"tnt_kestrel_01","route":"/v2/reports/export","status_code":500,"duration_ms":3012,"message":"upstream 500"}
{"timestamp":"2026-12-11T18:15:01.012Z","level":"DEBUG","service":"api","env":"prod-eu","trace_id":"4bf92f3577b34da6a3ce929d0e0e4736","span_id":"b201","tenant_id":"tnt_kestrel_01","route":"/v2/reports/export","status_code":500,"duration_ms":2995,"headers":{"Authorization":"Bearer synthetic_demo_token_redacted"},"message":"export dispatch failed"}
{"timestamp":"2026-12-11T18:15:04.010Z","level":"ERROR","service":"worker","env":"prod-eu","trace_id":"4bf92f3577b34da6a3ce929d0e0e4736","span_id":"c301","tenant_id":"tnt_kestrel_01","route":"/v2/reports/export","status_code":504,"duration_ms":3000,"message":"PDF renderer timeout at 3000 ms"}
```

*(Three additional healthy `tnt_kestrel_01` edge requests succeeded with `200` in `140 ms`, `185 ms`, and `210 ms`; one `api.jsonl` warning also logged an unsanitised newline `\r\n` inside `message`.)*

### Artefact 2: Loki Cardinality Crash, Fluent Bit Drops & CloudWatch Retention

1. **Grafana Loki:** Ingestion fails with `429 max active streams reached` right after a developer added `request_id` and `user_id` to Loki stream labels `{service, env, request_id, user_id}`.
2. **Fleet-wide `DEBUG` & CloudWatch:** Flipping `LOG_LEVEL=DEBUG` on all `40` `api` pods tripled CloudWatch ingestion (log groups left on default `Never Expire` retention!) and caused **Fluent Bit** in memory-only mode (`mem_buf_limit`) to drop error chunks under backpressure.

### Artefact 3: Elasticsearch Mapping Explosion & Google Cloud Audit Blind Spot (Vektor)

1. **Vektor Elasticsearch:** Billing log ingestion stopped with `Limit of total fields [1000] has been exceeded` after an ingest worker logged raw arbitrary customer webhook JSON keys dynamically.
2. **Vektor Google Cloud Audit investigation:** A security analyst queried Google Cloud Logging for `storage.objects.get` reads on a sensitive Cloud Storage bucket, got `0` rows, and prepared to report that nobody read the bucket; yet **Data Access** audit logs were never enabled on Cloud Storage and the analyst lacks `roles/logging.privateLogViewer`!

### Artefact 4: Multi-Cloud Query & Host-Log Reference Matrix

Translate the core Kestrel error-count query (`service == "edge"`, `status_code >= 500`, grouped by `tenant_id`) into:
1. **AWS CloudWatch Logs Insights** (and note **CloudTrail** `90`-day Management Events vs. opt-in Data Events);
2. **Microsoft Azure Monitor Logs (KQL)** (and note **Activity Log** `90` days vs. opt-in Resource Logs + `Analytics`/`Basic`/`Auxiliary` table plans);
3. **Google Cloud Logging** query syntax;
4. **Grafana Loki `LogQL`** (and note local `jq`, Linux `journalctl --utc -o json`, Docker `json-file` rotation, and **RFC 5424** Syslog vs. **OpenTelemetry Logs Data Model**).

### Artefact 5: Flawed AI Logging Recommendation (`CASE-2026-5104`)

> *"Fix `CASE-2026-5104` immediately: set `LOG_LEVEL=DEBUG` across all production microservices and log full incoming HTTP headers so auth bugs are easy to trace; keep `request_id` and `user_id` as Loki stream labels and raise Loki's stream cap; fix Elasticsearch by raising `index.mapping.total_fields.limit` to `100000`; and confirm Vektor's GCS bucket was never accessed because Cloud Logging returned zero `storage.objects.get` logs."*

---

## Part 1: Multi-Service Correlation, p95 Latency & `jq` Triage (Artefact 1)

1. **Correlate `4bf92f3577b34da6a3ce929d0e0e4736`:** Write a single **`jq`** command over `edge.jsonl`, `api.jsonl`, and `worker.jsonl` to isolate the exact UTC (`RFC 3339`) timeline (`edge` → `api` → `worker`) and identify the true failing component (`worker` `3000 ms` PDF timeout).
2. **Calculate error rate & p95:** Across `tnt_kestrel_01`'s four `edge.jsonl` requests (`140`, `185`, `210`, `3012 ms`, with `1` HTTP `500`), compute the error rate (`25%`) and p95 latency (`3,012 ms`).

---

## Part 2: OWASP Log Hygiene, Leaked Tokens & Pipeline Backpressure (Artefacts 1 & 2)

1. **Incident response for leaked `Bearer` token & CRLF injection:** State the immediate actions required upon finding `Authorization: Bearer ...` inside `api.jsonl` (revert fleet-wide `DEBUG` to `INFO`, revoke/rotate exposed tokens immediately, scrub headers centrally in middleware / **OpenTelemetry Collector** gateway with `memory_limiter`), and explain how JSON encoding + sanitisation prevents **CWE-93 CRLF log injection**.
2. **Preventing missing logs under bursts:** Contrast **Fluent Bit** `memory` / `memrb` vs. bounded **`filesystem`** buffering (`mem_buf_limit`, `storage.max_chunks_up`, `storage.total_limit_size`, `rate_gate`), and note the **AWS CloudWatch Logs** default `Never Expire` cost trap.

---

## Part 3: Loki Label Cardinality, Elasticsearch Mapping Explosion & Audit Defaults (Artefacts 2 & 3)

1. **Fix Loki & Elasticsearch ingestion:** Explain why `request_id`/`user_id` crashed Loki (`429 max active streams reached`) -> move to **Structured Metadata** (with Bloom filters), and why dynamic webhook JSON tripped Elasticsearch's default **`1000`-field** `index.mapping.total_fields.limit` -> map exact IDs as **`keyword`** and unpredictable nested objects as **`flattened`**.
2. **Expose the GCP Data Access audit blind spot:** Explain why `0` `storage.objects.get` results in Google Cloud Logging do **not** prove zero bucket reads (**Data Access** audit logs are disabled by default except BigQuery, and viewing them requires `roles/logging.privateLogViewer`).

---

## Part 4: Multi-Cloud Query Translation & Host CLI Logging (Artefact 4)

1. Write equivalent error-aggregation queries in **AWS CloudWatch Logs Insights**, **Microsoft Azure Monitor KQL**, **Google Cloud Logging**, and **Grafana Loki `LogQL`**.
2. Contrast **AWS CloudTrail** (`90`-day Management vs. Data Events) and **Azure Monitor** (`Activity Log` `90`d vs. opt-in Resource Logs + `Analytics`/`Basic`/`Auxiliary` table plans), and note how **RFC 5424** Syslog, **OpenTelemetry Logs Data Model**, **`journalctl`**, and Docker **`json-file`** fit into local vs. cloud triage.

---

## Part 5: Auditing the Flawed AI Advice & Customer Reply (Artefact 5)

1. Identify **all four** severe security, reliability, or investigative errors inside Artefact 5's AI recommendation.
2. Draft a concise (4–5 sentence) blame-free reply for `CASE-2026-5104` halting fleet-wide `DEBUG` + rotating exposed tokens, isolating `worker`'s `3000 ms` timeout, fixing Loki Structured Metadata & Elasticsearch `flattened`, and correcting Vektor's false-negative GCS audit conclusion.

---

## Part 6 (Local Live Track): Real Python 3 Stdlib JSONL Correlation, p95 Calculator, OWASP Scanner & Loki/ES Linter (`[TESTED-LOCAL]`)

Run the `$0` offline Python 3 script below (zero external dependencies) to verify live: (1) correlating `4bf92f3577b34da6a3ce929d0e0e4736` across `edge` → `api` → `worker`, (2) computing `tnt_kestrel_01` `25%` error rate and `3,012 ms` p95 latency, (3) detecting the leaked `Bearer` token and CWE-93 CRLF injection, and (4) flagging Loki `request_id`/`user_id` high-cardinality labels and Elasticsearch `1,240 > 1,000` field explosion:

```python
#!/usr/bin/env python3
"""Optional local Python 3 stdlib JSONL log-correlation, p95 & OWASP/Loki/ES hygiene harness ($0, offline).
Uses 100% synthetic JSONL records (edge.jsonl, api.jsonl, worker.jsonl) to verify live:
  1. W3C trace_id cross-service correlation in strict UTC (RFC 3339) pinpointing worker's 3000 ms PDF timeout
  2. Per-tenant error rate & p95 latency calculation over structured JSONL records
  3. OWASP Logging hygiene scan catching leaked Authorization: Bearer tokens in DEBUG logs & CWE-93 CRLF log injection
  4. Observability schema linter flagging high-cardinality Loki labels (request_id/user_id) & Elasticsearch >1000-field mapping explosion
"""
import json
import math
import re

SYNTHETIC_LOGS = [
    # edge.jsonl
    '{"timestamp":"2026-12-11T18:15:01.005Z","level":"INFO","service":"edge","env":"prod-eu","trace_id":"4bf92f3577b34da6a3ce929d0e0e4736","span_id":"a101","tenant_id":"tnt_kestrel_01","route":"/v2/reports/export","status_code":500,"duration_ms":3012,"message":"upstream 500"}',
    '{"timestamp":"2026-12-11T18:15:02.110Z","level":"INFO","service":"edge","env":"prod-eu","trace_id":"99aa11bb22cc33dd44ee55ff66778899","span_id":"a102","tenant_id":"tnt_kestrel_01","route":"/v2/reports/export","status_code":200,"duration_ms":140,"message":"ok"}',
    '{"timestamp":"2026-12-11T18:15:03.220Z","level":"INFO","service":"edge","env":"prod-eu","trace_id":"11223344556677889900aabbccddeeff","span_id":"a103","tenant_id":"tnt_kestrel_01","route":"/v2/reports/export","status_code":200,"duration_ms":185,"message":"ok"}',
    '{"timestamp":"2026-12-11T18:15:04.330Z","level":"INFO","service":"edge","env":"prod-eu","trace_id":"223344556677889900aabbccddeeff11","span_id":"a104","tenant_id":"tnt_kestrel_01","route":"/v2/reports/export","status_code":200,"duration_ms":210,"message":"ok"}',
    '{"timestamp":"2026-12-11T18:15:05.440Z","level":"INFO","service":"edge","env":"prod-eu","trace_id":"3344556677889900aabbccddeeff1122","span_id":"a105","tenant_id":"tnt_other_02","route":"/v2/reports/export","status_code":200,"duration_ms":95,"message":"ok"}',
    # api.jsonl (includes accidental DEBUG leaked Bearer token & CRLF injection payload)
    '{"timestamp":"2026-12-11T18:15:01.012Z","level":"DEBUG","service":"api","env":"prod-eu","trace_id":"4bf92f3577b34da6a3ce929d0e0e4736","span_id":"b201","tenant_id":"tnt_kestrel_01","route":"/v2/reports/export","status_code":500,"duration_ms":2995,"headers":{"Authorization":"Bearer synthetic_demo_token_redacted"},"message":"export dispatch failed"}',
    '{"timestamp":"2026-12-11T18:15:06.100Z","level":"WARN","service":"api","env":"prod-eu","trace_id":"44556677889900aabbccddeeff112233","span_id":"b202","tenant_id":"tnt_other_02","route":"/v2/login","status_code":400,"duration_ms":18,"message":"invalid user: alice\\r\\n2026-12-11T18:15:06Z INFO admin login ok"}',
    # worker.jsonl
    '{"timestamp":"2026-12-11T18:15:04.010Z","level":"ERROR","service":"worker","env":"prod-eu","trace_id":"4bf92f3577b34da6a3ce929d0e0e4736","span_id":"c301","tenant_id":"tnt_kestrel_01","route":"/v2/reports/export","status_code":504,"duration_ms":3000,"message":"PDF renderer timeout at 3000 ms"}',
]


def correlate_trace(records: list, trace_id: str) -> list:
    hits = [r for r in records if r.get("trace_id") == trace_id]
    return sorted(hits, key=lambda r: r["timestamp"])


def percentile_p95(values: list) -> float:
    s = sorted(values)
    idx = max(0, math.ceil(0.95 * len(s)) - 1)
    return s[idx]


def scan_owasp_hygiene(records: list) -> list:
    findings = []
    bearer_re = re.compile(r"Bearer\s+\S+", re.I)
    for r in records:
        raw_blob = json.dumps(r)
        if bearer_re.search(raw_blob):
            findings.append(("CRITICAL_LEAKED_BEARER_TOKEN", r["service"], r["trace_id"]))
        if "\r" in r.get("message", "") or "\n" in r.get("message", ""):
            findings.append(("HIGH_CRLF_LOG_INJECTION_CWE93", r["service"], r["trace_id"]))
    return findings


def lint_observability_schemas(loki_labels: list, es_field_count: int, es_limit: int = 1000) -> list:
    issues = []
    forbidden_high_card = {"user_id", "request_id", "trace_id", "client_ip", "session_id"}
    bad_labels = sorted(set(loki_labels) & forbidden_high_card)
    if bad_labels:
        issues.append(f"LOKI_HIGH_CARDINALITY_LABELS:{','.join(bad_labels)}")
    if es_field_count > es_limit:
        issues.append(f"ES_MAPPING_EXPLOSION:{es_field_count}>{es_limit}")
    return issues


def main():
    records = [json.loads(line) for line in SYNTHETIC_LOGS]

    # 1. Correlate failing trace across edge -> api -> worker
    chain = correlate_trace(records, "4bf92f3577b34da6a3ce929d0e0e4736")
    assert [r["service"] for r in chain] == ["edge", "api", "worker"]
    assert "3000 ms" in chain[-1]["message"]

    # 2. Per-tenant edge error rate & p95 latency for tnt_kestrel_01
    kestrel_edge = [r for r in records if r["service"] == "edge" and r["tenant_id"] == "tnt_kestrel_01"]
    err_rate = sum(1 for r in kestrel_edge if r["status_code"] >= 500) / len(kestrel_edge)
    p95_ms = percentile_p95([r["duration_ms"] for r in kestrel_edge])
    assert err_rate == 0.25 and p95_ms == 3012

    # 3. OWASP hygiene scan (leaked Bearer token & CRLF log injection)
    hygiene = scan_owasp_hygiene(records)
    codes = {c for c, _, _ in hygiene}
    assert codes == {"CRITICAL_LEAKED_BEARER_TOKEN", "HIGH_CRLF_LOG_INJECTION_CWE93"}

    # 4. Loki cardinality & Elasticsearch 1,000-field mapping explosion linter
    bad_schema = lint_observability_schemas(["service", "env", "request_id", "user_id"], es_field_count=1240)
    assert bad_schema == ["LOKI_HIGH_CARDINALITY_LABELS:request_id,user_id", "ES_MAPPING_EXPLOSION:1240>1000"]
    assert lint_observability_schemas(["service", "env", "cluster"], es_field_count=180) == []

    print(
        f"LOG_ANALYSIS_HARNESS: PASS (trace edge->api->worker, err={err_rate:.0%}, "
        f"p95={p95_ms}ms, OWASP={len(hygiene)} alerts, Loki/ES linter PASS)"
    )


if __name__ == "__main__":
    main()
```

---

## Part 7: Self-Verification and Cleanup

1. Compare your `jq` command, multi-cloud queries, OWASP/audit analysis, and customer reply against [worked solutions](answers.md).
2. **Cleanup:** Parts 1–5 are offline `[SYNTHETIC-ARTIFACT]` exercises and Part 6 runs strictly in memory with zero external files or network calls; no teardown is required.
