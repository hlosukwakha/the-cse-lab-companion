# Lab 25: Metrics, OpenTelemetry Trace Waterfalls, Error Budgets, and Multi-Burn-Rate Alerting

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 25, §25.9, *Metrics, traces and error budgets*, page 328 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 25: Metrics, Tracing, SLOs, and Alerting

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (Parts 1–5 metrics, trace-waterfall & SLO forensics); live local Part 6 Python 3 stdlib percentile-averaging fallacy prover, Prometheus Histogram estimator, OpenTelemetry N+1 trace-waterfall analyser & multi-burn-rate SLO calculator tagged `[TESTED-LOCAL]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline inspection of synthetic Prometheus/OpenTelemetry/SLO telemetry plus real local Python 3 stdlib execution; no cloud account required)
- **Prerequisites:** Read Chapter 25, especially §25.1–§25.7.
- **Synthetic Data Notice:** All services (`checkout-api`, `invoice-summary`), SLO targets (`99.9%` / `43.2` min), burn rates (`14.4x`, `18x`), trace waterfalls (`1,080 ms` of `1,240 ms`), labels (`customer_email`), and ticket IDs (`CASE-2026-5312`) are 100% synthetic. Never average pre-computed Summary percentiles across pods, never attach unbounded high-cardinality labels (`customer_email`, `request_id`, `user_id`) to Prometheus metrics, and never page on-call humans on raw host `CPU > 80%` while ignoring SLO error-budget burn.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Unify Logs, Metrics, and Traces via **OpenTelemetry Exemplars**, map **Four Golden Signals**, **RED**, and **USE** frameworks, and contrast Prometheus, AWS CloudWatch/X-Ray, Azure Monitor/Application Insights, and Google Cloud Monitoring/Cloud Trace.
2. **Collect and verify:** Query aggregated Prometheus **Histograms** (`histogram_quantile()`), inspect **OpenTelemetry** trace waterfalls via W3C `traceparent` / Exemplars, and verify Head-based vs. Tail-based sampling coverage remotely without host SSH.
3. **Discriminate and isolate:** Prove mathematically why averaging Summary p95/p99 fails, diagnose Prometheus TSDB OOM from `customer_email`/`request_id` labels, isolate Vektor's `60`-span (`1,080 ms`) N+1 SQL waterfall, and calculate Kestrel's `18x` error-budget burn rate against a `99.9%` 30-day SLO (`43.2 min`).
4. **Act, escalate, and communicate:** Replace noisy `CPU > 80%` pages with multi-window, multi-burn-rate SLO alerts (`14.4x` `1h`/`5m` & `6x` `6h` pages vs. `1x` `3d` ticket), configure Tail-based error sampling, and reject a flawed AI observability recommendation.

---

## Synthetic Diagnostic Bundle (`CASE-2026-5312`)

Inspect all five synthetic artefacts below and complete Parts 1–5 before opening [worked solutions](answers.md).

### Artefact 1: Misleading Averages, Averaged Summary p95 & Prometheus OOM (`checkout-api`)

On **Kestrel Workbooks**, enterprise tenants report `3.5`-second stalls on `/v2/invoices/summary`, yet Kestrel's executive dashboard displays:

```text
# Dashboard Metrics:
Mean API latency:                92 ms
"Averaged Pod p95" (Summary):   140 ms   <-- PromQL: avg(http_request_duration_seconds{quantile="0.95"})
Load Balancer true fleet p99: 3,520 ms

# Prometheus TSDB Crash Log:
level=ERROR msg="OOM killed: active time series spiked from 120,000 to 14,800,000"
New labels added to http_requests_total: {service, env, customer_email, request_id}
```

### Artefact 2: `99.9%` 30-Day SLO Burn & Alert Fatigue (`checkout-api`)

Kestrel's on-call rotation received `74` pages this week for `CPU > 80%` (most resolving automatically during autoscaling), yet **zero pages fired** while `checkout-api` experienced a **`1.8%` HTTP `500` error rate** for `65` minutes against its **`99.9%` 30-day availability SLO**!

### Artefact 3: `1%` Head Sampling Blind Spot & Vektor's N+1 Trace Waterfall (`invoice-summary`)

1. **Missing error traces:** **Vektor Telemetry & Billing API** ran `1%` **head-based sampling** at its entry gateway, dropping `99%` of traces for a rare `500` billing failure.
2. **Exemplar trace waterfall (`1,240 ms` total, API container CPU = `12%`):**
   ```text
   [SERVER] GET /v2/invoices/summary  [0 ms ------------------------------------- 1240 ms] (OK)
     ├─ [INTERNAL] auth.verify        [5 ms - 17 ms]    (12 ms)
     ├─ [CLIENT]   sql.select #1      [20 ms - 38 ms]   (18 ms)  SELECT * FROM line_items WHERE invoice_id = ?
     ├─ [CLIENT]   sql.select #2      [38 ms - 56 ms]   (18 ms)  SELECT * FROM line_items WHERE invoice_id = ?
     ... (60 sequential non-overlapping SQL spans, 18 ms each = 1,080 ms total!) ...
     └─ [INTERNAL] json.encode        [1180 ms - 1238 ms] (58 ms)
   ```

### Artefact 4: Multi-Cloud Metrics, Tracing & Framework Mapping

Map the right framework (**Four Golden Signals**, **RED**, **USE**) to service vs. infrastructure layers, and contrast:
1. **Prometheus** (Counters `rate()`/`increase()`, Gauges, Classic & Native Histograms, Exemplars);
2. **AWS CloudWatch Metrics** (`1 s` high-resolution, **EMF**) & **AWS X-Ray** sampling rules;
3. **Microsoft Azure Monitor Metrics** (`93`-day retention) & **Application Insights** (OpenTelemetry Distro);
4. **Google Cloud Monitoring** (native SLOs / Burn-Rate Alerts) & **Cloud Trace**.

### Artefact 5: Flawed AI Observability Recommendation (`CASE-2026-5312`)

> *"Fix `CASE-2026-5312` quickly: compute fleet p99 in PromQL with `avg(http_request_duration_seconds{quantile=\"0.99\"})`; keep `user_id` and `request_id` as Prometheus Counter labels so you can alert per customer; enable `100%` head-based tracing permanently across every production service so no error is missed; and lower your paging rule to `CPU > 75%` for `2` minutes to catch slowness sooner."*

---

## Part 1: Percentile Math, Prometheus Histograms & Label Cardinality (Artefact 1)

1. **Prove why averaging pre-computed percentiles fails:** Using Pod A (`999` requests at `10 ms`, `1` at `2,000 ms`) and Pod B (`9` requests at `10 ms`, `1` at `2,000 ms`), compare `avg(p99_A, p99_B)` against true fleet `p99`, and write the correct PromQL **Histogram** query (`histogram_quantile(0.99, sum by (le) (rate(...[5m])))`) plus explain how **OpenTelemetry Exemplars** link p99 spikes straight to `trace_id`s.
2. **Fix the Prometheus TSDB OOM:** Explain why adding `customer_email` and `request_id` labels to `http_requests_total` blew up active series (`120k → 14.8M`) and list the proper low-cardinality label set (`service`, `env`, `route_template`, `status_class`).

---

## Part 2: Error Budgets & Multi-Window, Multi-Burn-Rate Alerting (Artefact 2)

1. **Exact SLO & burn-rate math (`checkout-api`):**
   - Calculate the `30`-day error budget in minutes for Kestrel's **`99.9%`** SLO (`30 × 24 × 60 × 0.001 = 43.2 min`).
   - Compute the burn rate of a **`1.8%`** error rate (`1.8% / 0.1% = 18x`) and what percentage of the entire `30`-day error budget it consumes in `1` hour (`18 / 720 = 2.5%`).
2. **Eliminate alert fatigue:** Distinguish **SLI**, **SLO**, and **SLA**, explain why `CPU > 80%` pages fail Google SRE's symptom-based paging principle, and define the three-tier **multi-window, multi-burn-rate** rules (`14.4x` over `1h` confirmed by `5m` consuming `2%` → **page**; `6x` over `6h` consuming `5%` → **page**; `1x` over `3d` consuming `10%` → **ticket**).

---

## Part 3: OpenTelemetry Trace Waterfalls & Head vs. Tail Sampling (Artefact 3)

1. **Dissect Vektor's `invoice-summary` trace:** Explain how `12%` API CPU alongside `60` sequential `18 ms` `CLIENT` SQL spans (`1,080 ms` = `87.1%` of `1,240 ms`) strongly supports an **N+1 database query waterfall** (not CPU saturation), name the span metadata fields (`SpanContext` / W3C `traceparent`, `SpanKind`, Attributes, Events, Links, Status), and state the batch-query fix (`WHERE invoice_id IN (...)`).
2. **Head-based vs. Tail-based sampling:** Explain why `1%` head-based sampling missed the rare `500` errors and how **Tail-based sampling** in an OpenTelemetry Collector Gateway retains `100%` of `ERROR` and `> 1 s` traces while sampling routine fast `200`s.

---

## Part 4: Observability Frameworks & Multi-Cloud Backends (Artefact 4)

1. Contrast **Four Golden Signals** (Latency [separating good vs. error latency!], Traffic, Errors, Saturation), **RED Method** (Rate, Errors, Duration: services), and **USE Method** (Utilisation, Saturation, Errors: infrastructure resources) plus Prometheus **Counter** (`rate()`/`increase()`), **Gauge**, **Classic/Native Histogram**, and **Summary**.
2. Contrast **AWS CloudWatch Metrics** (`1 s` high-resolution, **EMF**) & **X-Ray**, **Azure Monitor Metrics** (`93`-day retention) & **Application Insights** (OpenTelemetry), and **Google Cloud Monitoring** (native SLO/Burn-Rate Alerts) & **Cloud Trace** (Dec 2026).

---

## Part 5: Auditing the Flawed AI Advice & Customer Reply (Artefact 5)

1. Identify **all four** severe mathematical, scalability, cost, or operational flaws inside Artefact 5's AI recommendation.
2. Draft a concise (4–5 sentence) blame-free reply for `CASE-2026-5312` covering Prometheus Histograms + Exemplars, removing `customer_email`/`request_id` labels, batching Vektor's `60`-span N+1 SQL waterfall + Tail-based sampling, and switching from `CPU > 80%` pages to `14.4x` multi-burn-rate SLO alerts.

---

## Part 6 (Local Live Track): Real Python 3 Stdlib Percentile-Fallacy Prover, Histogram Estimator, Trace-Waterfall & SLO Burn-Rate Harness (`[TESTED-LOCAL]`)

Run the `$0` offline Python 3 script below (zero external dependencies) to verify live: (1) `avg(p99_A, p99_B) = 1,005 ms` vs. true fleet `p99 = 10 ms` and aggregated Prometheus `histogram_quantile()`, (2) Prometheus label-cardinality auditing, (3) Vektor's `60`-span (`1,080 ms` / `87.1%`) N+1 trace-waterfall detection + Tail-based sampling rules, and (4) Kestrel's `99.9%` `43.2`-minute error budget and `18x` fast-burn (`2.5%`/hour) page trigger:

```python
#!/usr/bin/env python3
"""Optional local Python 3 stdlib observability, Prometheus Histogram, trace-waterfall & SLO simulator ($0, offline).
Executes live locally to verify:
  1. Percentile-averaging fallacy: proves averaging per-pod Summary p99s gives 1,005 ms when true fleet p99 is 10 ms,
     and demonstrates accurate Prometheus Histogram bucket aggregation (histogram_quantile)
  2. Prometheus label-cardinality audit flagging unbounded labels (customer_email, request_id, user_id)
  3. OpenTelemetry trace-waterfall critical-path analyser detecting Vektor's N+1 waterfall (60 x 18 ms = 1,080 ms of 1,240 ms)
     and comparing 1% head-based sampling vs. tail-based error/high-latency retention
  4. Google SRE SLO error-budget (99.9% 30-day = 43.2 min) & multi-window, multi-burn-rate alerting (14.4x/6x page vs. 1x 3d ticket)
"""
import math


def percentile(sorted_vals: list, q: float) -> float:
    idx = max(0, math.ceil(q * len(sorted_vals)) - 1)
    return sorted_vals[idx]


def histogram_quantile(q: float, bucket_bounds: list, cumulative_counts: list) -> float:
    """Linear-interpolation Prometheus histogram_quantile() estimator across aggregated buckets."""
    total = cumulative_counts[-1]
    rank = q * total
    prev_bound, prev_count = 0.0, 0
    for bound, count in zip(bucket_bounds, cumulative_counts):
        if count >= rank:
            if math.isinf(bound):
                return prev_bound
            bucket_n = count - prev_count
            frac = 0.0 if bucket_n == 0 else (rank - prev_count) / bucket_n
            return prev_bound + frac * (bound - prev_bound)
        prev_bound, prev_count = bound, count
    return prev_bound


def audit_prometheus_labels(labels: list) -> list:
    high_card = {"customer_email", "request_id", "user_id", "trace_id", "session_id", "raw_url"}
    return sorted(set(labels) & high_card)


def analyse_trace_waterfall(total_ms: int, child_spans: list) -> dict:
    db_spans = [s for s in child_spans if s["kind"] == "CLIENT" and s["op"] == "sql.select"]
    db_ms = sum(s["duration_ms"] for s in db_spans)
    pct = round(100.0 * db_ms / total_ms, 1)
    is_n_plus_one = len(db_spans) >= 20 and pct >= 50.0
    return {"db_span_count": len(db_spans), "db_total_ms": db_ms, "db_pct": pct, "n_plus_one": is_n_plus_one}


def evaluate_tail_sampling(trace: dict, baseline_keep: bool) -> bool:
    return trace["status"] == "ERROR" or trace["duration_ms"] > 1000 or baseline_keep


def evaluate_slo_burn(slo: float, window_days: int, long_err_rate: float, short_err_rate: float) -> dict:
    budget = 1.0 - slo
    budget_minutes = window_days * 24 * 60 * budget
    long_burn = round(long_err_rate / budget, 6)
    short_burn = round(short_err_rate / budget, 6)
    pct_budget_1h = (long_burn * (1.0 / (window_days * 24))) * 100.0
    if long_burn >= 14.4 and short_burn >= 14.4:
        action = "PAGE_IMMEDIATELY_FAST_BURN"
    elif long_burn >= 6.0 and short_burn >= 6.0:
        action = "PAGE_MEDIUM_BURN"
    elif long_burn >= 1.0 and short_burn >= 1.0:
        action = "TICKET_SLOW_BURN"
    else:
        action = "OK"
    return {
        "budget_min": round(budget_minutes, 1),
        "burn_rate": round(long_burn, 1),
        "pct_budget_1h": round(pct_budget_1h, 2),
        "action": action,
    }


def main():
    # 1. Prove averaging pre-computed Summary p99 fails mathematically
    pod_a = [10] * 999 + [2000]
    pod_b = [10] * 9 + [2000]
    p99_a = percentile(sorted(pod_a), 0.99)
    p99_b = percentile(sorted(pod_b), 0.99)
    bogus_avg_p99 = (p99_a + p99_b) / 2.0
    true_fleet_p99 = percentile(sorted(pod_a + pod_b), 0.99)
    assert p99_a == 10 and p99_b == 2000 and bogus_avg_p99 == 1005.0 and true_fleet_p99 == 10

    # Verify Prometheus Histogram bucket aggregation across pods matches low tail cleanly
    bounds = [0.05, 0.25, 1.0, 5.0, float("inf")]
    agg_counts = [1008, 1008, 1008, 1010, 1010]  # 1,008 fast <=50ms + 2 slow @2s
    est_p99_s = histogram_quantile(0.99, bounds, agg_counts)
    assert est_p99_s < 0.05

    # 2. Prometheus label cardinality audit
    assert audit_prometheus_labels(["service", "env", "customer_email", "request_id"]) == ["customer_email", "request_id"]
    assert audit_prometheus_labels(["service", "env", "route_template", "status_class"]) == []

    # 3. Vektor N+1 trace waterfall (60 sequential 18 ms SQL spans = 1,080 ms of 1,240 ms) & Tail sampling
    spans = [{"kind": "CLIENT", "op": "sql.select", "duration_ms": 18} for _ in range(60)]
    wf = analyse_trace_waterfall(1240, spans)
    assert wf["db_span_count"] == 60 and wf["db_total_ms"] == 1080 and wf["n_plus_one"] is True
    assert evaluate_tail_sampling({"status": "ERROR", "duration_ms": 180}, baseline_keep=False) is True
    assert evaluate_tail_sampling({"status": "OK", "duration_ms": 1240}, baseline_keep=False) is True
    assert evaluate_tail_sampling({"status": "OK", "duration_ms": 60}, baseline_keep=False) is False

    # 4. Kestrel 99.9% 30-day SLO (43.2 min) & 1.8% error rate = 18x burn -> PAGE!
    slo_res = evaluate_slo_burn(0.999, 30, long_err_rate=0.018, short_err_rate=0.018)
    assert slo_res["budget_min"] == 43.2 and slo_res["burn_rate"] == 18.0 and slo_res["pct_budget_1h"] == 2.5
    assert slo_res["action"] == "PAGE_IMMEDIATELY_FAST_BURN"
    med_res = evaluate_slo_burn(0.999, 30, long_err_rate=0.006, short_err_rate=0.006)
    assert med_res["action"] == "PAGE_MEDIUM_BURN"
    slow_res = evaluate_slo_burn(0.999, 30, long_err_rate=0.001, short_err_rate=0.001)
    assert slow_res["action"] == "TICKET_SLOW_BURN"

    print(
        f"OBSERVABILITY_SLO_HARNESS: PASS (avg_p99={bogus_avg_p99:.0f}ms vs true={true_fleet_p99}ms, "
        f"N+1={wf['db_total_ms']}ms/{wf['db_pct']}%, SLO budget={slo_res['budget_min']}m burn={slo_res['burn_rate']}x)"
    )


if __name__ == "__main__":
    main()
```

---

## Part 7: Self-Verification and Cleanup

1. Compare your PromQL, SLO burn-rate math, trace-waterfall diagnosis, and customer reply against [worked solutions](answers.md).
2. **Cleanup:** Parts 1–5 are offline `[SYNTHETIC-ARTIFACT]` exercises and Part 6 runs strictly in memory with zero external files or network calls; no teardown is required.
