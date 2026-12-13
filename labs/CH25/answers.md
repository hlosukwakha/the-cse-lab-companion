# Lab 25 Answer Key & Rubric: Metrics, Histograms, OpenTelemetry Tracing, SLOs, and Multi-Burn-Rate Alerting

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 25, §25.9, *Metrics, traces and error budgets*, page 328.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. Nearest-rank p99 A = 10 ms, B = 2,000 ms; average 1,005 ms is not a fleet percentile. Combined 1,008 fast of 1,010: rank 1,000 = 10 ms. Use aggregatable histogram buckets.
2. 30 days = 43,200 min; 0.1% budget = 43.2 min equivalent at constant request rate. 1.8/0.1 = 18× burn, 18/720 = 2.5% budget in an hour.
3. 60 × 18 = 1,080 ms; 1,080/1,240 ≈ 87.1%. Compare query count and trace latency after controlled batching, checking result correctness.
4. Page on multi-window burn (e.g. 14.4× 1 h and 5 min); inspect low-cardinality labels and sampling bias. Tail sampling targets errors/slow traces but is not a capture guarantee.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

## Extended lab solutions

- **Chapter:** Chapter 25: Metrics, Tracing, SLOs, and Alerting

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data; live local Part 6 Python 3 observability/SLO harness `[TESTED-LOCAL]`)


---

## Part 1: Worked Solutions: Percentile Math, Histograms & Label Cardinality (Artefact 1)

1. **Why averaging pre-computed Summary percentiles fails:**
   - Pod A (`999` @ `10 ms` + `1` @ `2,000 ms`) has `p99 = 10 ms`; Pod B (`9` @ `10 ms` + `1` @ `2,000 ms`) has `p99 = 2,000 ms`. Averaging yields `(10 + 2000) / 2 = 1,005 ms`, even though only `2 / 1,010` (`0.2%`) of fleet requests were slow and the true fleet `p99` is `10 ms` (checked by the local exercise in Part 6) [[453](../../REFERENCES.md#reference-453)].
   - **Correct PromQL (Histograms):** `histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))` (or **Native Histograms**, Dec 2026), paired with **OpenTelemetry Exemplars** attaching sample `trace_id`s straight onto Histogram buckets for one-click trace drill-down [[451](../../REFERENCES.md#reference-451), [453](../../REFERENCES.md#reference-453), [449](../../REFERENCES.md#reference-449)].
2. **Prometheus label-cardinality fix:** Every unique label combination creates an active TSDB series in RAM; adding `customer_email` and `request_id` to `http_requests_total` exploded series from `120k` to `14.8M`, OOM-killing Prometheus [[452](../../REFERENCES.md#reference-452)]. Keep metric labels strictly low-cardinality (`service`, `env`, `route_template`, `status_class`) and store user/request IDs in Exemplars, traces, and structured OpenTelemetry logs correlated by `TraceId`/`SpanId` [[452](../../REFERENCES.md#reference-452), [449](../../REFERENCES.md#reference-449), [433](../../REFERENCES.md#reference-433)].

---

## Part 2: Worked Solutions: Error Budgets & Multi-Burn-Rate Alerting (Artefact 2)

1. **Exact SLO & burn-rate calculations (`checkout-api`):**
   - **Error Budget (`1 - SLO`):** `1 - 0.999 = 0.001` (`0.1%`). Over `30` days (`43,200` minutes), `43,200 × 0.001 = 43.2 minutes` [[459](../../REFERENCES.md#reference-459)].
   - **Burn Rate:** `1.8%` errors / `0.1%` budget = **`18x` burn rate**; consuming **`18 / 720 = 2.5%`** of the entire 30-day error budget in a single hour (checked by the local exercise in Part 6) [[460](../../REFERENCES.md#reference-460)].
2. **SLI/SLO/SLA & symptom-based multi-burn-rate alerting:**
   - **SLI** = measured ratio of good events; **SLO** = internal target (`99.9%`); **SLA** = looser external legal contract carrying credits [[459](../../REFERENCES.md#reference-459)].
   - Raw `CPU > 80%` is a noisy **cause** alert that causes alert fatigue while missing user-impacting `500` errors [[446](../../REFERENCES.md#reference-446)]. Replace it with **multi-window, multi-burn-rate** rules: **`14.4x`** over `1h` confirmed by `5m` (consumes `2%` of 30-day budget → **page immediately**, catching Kestrel's `18x` burn cleanly!), **`6x`** over `6h` (consumes `5%` → **page**), and **`1x`** over `3d` (consumes `10%` → **business-hours ticket**, alongside Google Cloud's `10x` `1–2h` / `2x` `24h` starting guidance) [[460](../../REFERENCES.md#reference-460), [458](../../REFERENCES.md#reference-458)].

---

## Part 3: Worked Solutions: OpenTelemetry Trace Waterfalls & Sampling (Artefact 3)

1. **Vektor `invoice-summary` N+1 trace waterfall:** Low container CPU (`12%`) paired with `60` sequential non-overlapping `CLIENT` `sql.select` spans (`18 ms` each = **`1,080 ms`**, or **`87.1%`** of the `1,240 ms` request) strongly supports an **N+1 database query waterfall** rather than compute saturation [[448](../../REFERENCES.md#reference-448)]. Each span carries **Span Context** (`trace_id`/`span_id` propagated via **W3C Trace Context** `traceparent`), `SpanKind` (`SERVER`/`CLIENT`/`INTERNAL`/`PRODUCER`/`CONSUMER`), Attributes, Events, Links, and Status [[448](../../REFERENCES.md#reference-448), [253](../../REFERENCES.md#reference-253)]. Batch the `60` queries into one `WHERE invoice_id IN (...)` query (cutting latency from `1,240 ms` to `~85 ms`).
2. **Head-based vs. Tail-based sampling:** `1%` **head-based sampling** decides at entry before knowing whether the request will fail, dropping `99%` of rare errors; **Tail-based sampling** in an **OpenTelemetry Collector Gateway** (deployed in an agent-to-gateway topology with `memory_limiter` protection and trace-ID routing) buffers complete traces briefly and retains `100%` of `ERROR` and high-latency (`> 1 s`) traces alongside a `1%` baseline [[454](../../REFERENCES.md#reference-454), [437](../../REFERENCES.md#reference-437)].

---

## Part 4: Worked Solutions: Frameworks & Multi-Cloud Backends (Artefact 4)

1. **Frameworks & metric types:** Use **Four Golden Signals** (Latency [separating good vs. failed requests], Traffic, Errors, Saturation) for user-facing systems [[446](../../REFERENCES.md#reference-446)], **RED Method** (Rate, Errors, Duration) for request-driven microservices [[447](../../REFERENCES.md#reference-447)], and **USE Method** (Utilisation, Saturation, Errors) for infrastructure resources (CPU, disk, network, pools) [[450](../../REFERENCES.md#reference-450)]. Always wrap Prometheus **Counters** in `rate()`/`increase()`, use **Gauges** for point-in-time values, and use **Histograms** (Classic/Native) rather than Summaries for fleet percentiles [[451](../../REFERENCES.md#reference-451)].
2. **Multi-cloud backends (book reference baseline: December 2026):**
   - **AWS:** **CloudWatch Metrics** (`60 s` standard & `1 s` high-resolution, plus **Embedded Metric Format [EMF]** from structured logs) and **AWS X-Ray** segments/subsegments with configurable **Sampling Rules** [[455](../../REFERENCES.md#reference-455), [456](../../REFERENCES.md#reference-456)].
   - **Microsoft Azure:** **Azure Monitor Metrics** (`93`-day retention) and **Application Insights** built on the **OpenTelemetry** Distro [[457](../../REFERENCES.md#reference-457)].
   - **Google Cloud:** **Cloud Monitoring** native **Service Monitoring** (SLIs, SLOs, Error Budgets, and **Burn-Rate Alerting**) paired with **Cloud Trace** [[458](../../REFERENCES.md#reference-458)].

---

## Part 5: Worked Solutions: AI Audit & Customer Reply (Artefact 5)

### 1. Four Severe Flaws Caught in Artefact 5

1. **Mathematically invalid percentile math:** `avg(http_request_duration_seconds{quantile="0.99"})` averages pre-computed Summary quantiles; use **Histograms** and `histogram_quantile()` instead [[453](../../REFERENCES.md#reference-453)].
2. **Crashes Prometheus TSDB:** Keeping `user_id` and `request_id` as Prometheus Counter labels triggers an unbounded high-cardinality time-series explosion; use low-cardinality labels + **Exemplars** [[452](../../REFERENCES.md#reference-452), [449](../../REFERENCES.md#reference-449)].
3. **Explodes tracing cost:** `100%` permanent head-based tracing creates massive ingestion/storage bills; use **Tail-based sampling** to retain `100%` of errors/slow traces plus a small healthy baseline [[454](../../REFERENCES.md#reference-454)].
4. **Worsens alert fatigue:** Lowering a cause-based page to `CPU > 75%` for `2` minutes wakes engineers on healthy autoscaling bursts instead of user-impacting **multi-burn-rate SLO** breaches [[446](../../REFERENCES.md#reference-446), [460](../../REFERENCES.md#reference-460)].

### 2. Model Customer Reply (`CASE-2026-5312`)

> *"Hi team: we isolated all four observability issues in `CASE-2026-5312` cleanly. First, average latency (`92 ms`) and averaged Prometheus Summary p95s (`140 ms`) mathematically mask tail latency; switching to Prometheus **Histograms** (`histogram_quantile(0.99, ...)`) with **OpenTelemetry Exemplars** exposes the real `3.5 s` p99 and links straight into slow traces. Second, removing `customer_email` and `request_id` from `http_requests_total` labels addresses the cardinality risk; verify memory and ingestion recovery after the change (keep user/request IDs strictly in Exemplars, traces, and logs). Third, Vektor's Exemplar trace waterfall for `invoice-summary` proved `1,080 ms` of its `1,240 ms` latency comes from `60` sequential `18 ms` SQL spans (an N+1 waterfall); batching that lookup into one query removes the stall, while enabling **Tail-based sampling** in your OTel Collector Gateway targets retention of error and slow traces, subject to collector capacity, routing and upstream sampling. Finally, replacing noisy `CPU > 80%` pages with Google SRE multi-window, multi-burn-rate SLO alerts (`14.4x` `1h`/`5m` page for your `99.9%` / `43.2`-minute budget) will cut alert fatigue while immediately catching `18x` burn events like today's `1.8%` error spike."*

---

## Part 6: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Unifies Logs, Metrics, Traces via Exemplars, maps Four Golden Signals / RED / USE accurately, and contrasts Prometheus, CloudWatch/X-Ray, Azure Monitor/App Insights, and GCP Monitoring/Trace. | Confuses infrastructure USE metrics with user-facing RED/Golden Signals or equates SLOs with legal SLAs. |
| **2. Collect & Verify** | Writes valid `histogram_quantile()` PromQL, inspects W3C trace waterfalls via Exemplars, verifies sampling coverage, and runs Part 6 Python harness PASS. | Plots raw Counter totals without `rate()` or trusts `0` error traces under `1%` head sampling as zero errors. |
| **3. Discriminate & Isolate** | Proves `avg(p99)` fallacy (`1,005 ms` vs. `10 ms`), isolates `customer_email` TSDB OOM, diagnoses `60`-span `1,080 ms` N+1 waterfall, and computes `43.2 min` budget & `18x` burn rate. | Blames container CPU at `12%` for an N+1 I/O waterfall or averages per-pod Summary p95s. |
| **4. Act, Escalate & Communicate** | Deploys Histograms + Exemplars, Tail-based sampling, and `14.4x`/`6x`/`1x` multi-burn-rate SLO alerts; catches all 4 AI observability hazards cleanly. | Recommends `avg(quantile="0.99")`, `user_id` metric labels, `100%` permanent head sampling, or `CPU > 75%` pages. |
