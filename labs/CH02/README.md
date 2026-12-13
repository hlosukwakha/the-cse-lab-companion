# Lab 2: Control-Plane vs. Data-Plane Triage, Retry Storms, and Static Stability

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 2, §2.8, *Distributed failure triage*, page 27 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** Editorially reviewed synthetic/tabletop exercise; no live service reproduction was performed.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 2: Cloud Architecture, Regions, Control Planes, and Distributed Failure Modes

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline inspection of synthetic telemetry bundles; no cloud account or live billing required)
- **Prerequisites:** Read Chapter 2, especially §2.1–§2.6.
- **Synthetic Data Notice:** All hostnames (`.example`, RFC 2606), account/subscription/project IDs (`111122223333`, `444455556666`), ticket IDs (`CASE-2026-0412`), telemetry excerpts, and code snippets are 100% synthetic. Never paste live customer secrets, credentials, or real production logs into lab notes or external AI tools.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Correlate logical versus physical Availability Zone (AZ) identifiers across accounts/subscriptions and locate governance boundaries across AWS, Microsoft Azure, and Google Cloud without false equivalence.
2. **Collect and verify:** Separate provider control-plane API throttling from live data-plane traffic failures using remote health advisories, audit logs, and load-balancer telemetry (zero shell access required).
3. **Discriminate and isolate:** Quantify retry-storm amplification across stacked tiers, spot missing idempotency keys and eventual-consistency timing traps, and calculate three-AZ static-stability headroom.
4. **Act, escalate, and communicate:** Reject a dangerous AI-generated failover recommendation, assemble an evidence-backed provider escalation package, and draft a calm, accurate customer status update.

---

## Synthetic Telemetry Bundle

Inspect the four synthetic artefacts below before answering the exercises. Work through all four parts before opening [worked solutions](answers.md).

### Artefact 1: Provider Health Advisory & Vektor `CASE-2026-0412` Telemetry (`eu-west-1`)

```json
{
  "case_id": "CASE-2026-0412",
  "environment": "Vektor Telemetry & Billing API (api.vektor-events.example)",
  "account_id": "111122223333",
  "region": "eu-west-1",
  "window_utc": "2026-12-11T11:05:00Z/2026-12-11T11:20:00Z",
  "provider_health_advisory": {
    "service": "EC2 Control Plane",
    "status": "DEGRADED",
    "summary": "Elevated API error rates and latency for RunInstances, DescribeInstances, and Auto Scaling mutations in eu-west-1."
  },
  "cicd_control_plane_logs": [
    {"ts": "11:06:12Z", "api": "UpdateAutoScalingGroup", "http": 503, "error": "ServiceUnavailable", "request_id": "req-syn-9a10"},
    {"ts": "11:06:13Z", "api": "DescribeInstances", "http": 400, "error": "ThrottlingException", "request_id": "req-syn-9a11"},
    {"ts": "11:06:14Z", "api": "UpdateAutoScalingGroup", "http": 503, "error": "ServiceUnavailable", "request_id": "req-syn-9a12"}
  ],
  "alb_data_plane_metrics_1105_1120Z": {
    "target_group": "tg-vektor-billing-eu",
    "total_requests": 840000,
    "http_2xx_count": 839832,
    "http_5xx_count": 168,
    "p99_latency_ms": 62,
    "healthy_targets_by_logical_az": {"eu-west-1a": 4, "eu-west-1b": 4, "eu-west-1c": 4}
  }
}
```

### Artefact 2: Cross-Account Physical AZ Mapping & Northbridge Zonal Drop (`vpc-prod-eu`)

At `11:30 UTC`, **Northbridge Freight Logistics** (Account `444455556666`, `vpc-prod-eu`, `portal.northbridge-freight.example`) reports packet drops on instances in their `eu-west-1b`. Meanwhile, a separate engineer checks Vektor's Account `111122223333` and says *"Our `eu-west-1b` is totally fine, so the physical zone cannot be impaired!"*

| Account | Organisation | Logical AZ Name | Physical AZ ID | Data-Plane Status at `11:30 UTC` |
|---|---|---|---|---|
| `111122223333` | Vektor Telemetry & Billing API | `eu-west-1a` | `euw1-az2` | Elevated target timeouts (`4.8%` 5xx) |
| `111122223333` | Vektor Telemetry & Billing API | `eu-west-1b` | `euw1-az3` | Healthy (`0.01%` 5xx) |
| `111122223333` | Vektor Telemetry & Billing API | `eu-west-1c` | `euw1-az1` | Healthy (`0.01%` 5xx) |
| `444455556666` | Northbridge Freight Logistics | `eu-west-1a` | `euw1-az1` | Healthy (`0.02%` 5xx) |
| `444455556666` | Northbridge Freight Logistics | `eu-west-1b` | `euw1-az2` | Elevated target timeouts (`5.2%` 5xx) |
| `444455556666` | Northbridge Freight Logistics | `eu-west-1c` | `euw1-az3` | Healthy (`0.02%` 5xx) |

Additionally, Northbridge's deployment pipeline logged this synthetic sequence 20 minutes earlier:

```text
11:10:00.120Z iam:CreateRole (role/nb-deploy-worker) -> HTTP 200 OK
11:10:00.320Z sts:AssumeRole (role/nb-deploy-worker) -> HTTP 403 AccessDenied
11:10:11.050Z sts:AssumeRole (role/nb-deploy-worker) -> HTTP 200 OK (same credentials, zero policy edits)
```

### Artefact 3: Vektor Multi-Tier Billing Client Code (Synthetic)

Vektor's checkout path traverses **three stacked tiers**: `Edge API Gateway` → `Billing Orchestrator` → `Charge Ledger Service`. All three tiers share the helper function below when calling downstream HTTP endpoints (including `POST /v1/charges` to charge a customer invoice):

**Analysis only:** The following deliberately defective code is not an executable instruction. Do not run it or send requests to real services.

```python
# SYNTHETIC FLAWED CLIENT HELPER — DO NOT COPY TO PRODUCTION
import requests

def call_downstream(url: str, payload: dict) -> dict:
    for attempt in range(3):  # 3 total attempts per tier (1 initial + 2 retries)
        resp = requests.post(url, json=payload)
        if resp.status_code == 200:
            return resp.json()
        # Immediately retry on any non-200 response with zero delay
    raise RuntimeError(f"Downstream call failed after 3 attempts: {url}")
```

Assume `200 req/s` of incoming user checkout requests fail at the `Charge Ledger Service` during a transient slowdown, while normal fleet throughput is `2,000 req/s`.

### Artefact 4: Three-AZ Fleet Capacity & Peak Traffic Table (Synthetic)

| Workload | Fleet Configuration | Safe Capacity per Instance | Peak Regional Traffic | Current Recovery Plan on 1-AZ Loss |
|---|---|---|---|---|
| **Vektor Billing API** (`api.vektor-events.example`) | 12 instances (`4` per AZ across 3 AZs) | `150 req/s` | `960 req/s` | Load balancer shifts traffic onto surviving 2 AZs (no new launches needed) |
| **Northbridge Customs Portal** (`portal.northbridge-freight.example`) | 6 instances (`2` per AZ across 3 AZs) | `100 req/s` | `480 req/s` | Auto Scaling group launches 2 replacement instances in healthy AZs |

---

## Part 1: Control-Plane vs. Data-Plane & Failure-Domain Triage (Artefacts 1 & 2)

1. **Plane separation (`CASE-2026-0412`):** From Artefact 1, calculate the exact data-plane success rate (`http_2xx_count / total_requests`) for `api.vektor-events.example`. Does the evidence prove that Vektor's EU billing platform is down? Separate **direct observation**, **confirmed fact**, **competing hypotheses**, and **negative evidence**.
2. **Physical AZ correlation:** Using Artefact 2, explain why the engineer comparing logical `eu-west-1b` across Accounts `111122223333` and `444455556666` reached the wrong conclusion. Which **physical AZ ID** is actually showing correlated elevated `5xx` timeouts in both accounts?
3. **Cross-cloud governance boundary check:** A customer migrating from AWS to Azure and Google Cloud asks: *"Is an Azure Resource Group the exact equivalent of an AWS Account or a GCP Project for API quotas and blast-radius isolation?"* Answer accurately without false equivalence.
4. **Transient `403 AccessDenied` after `CreateRole`:** Explain the most likely distributed-systems cause for the `11:10:00Z` failure that succeeded 11 seconds later with zero policy changes, and name one safe remediation in the deployment script.

---

## Part 2: Retry-Storm & Idempotency Code Audit (Artefact 3)

1. **Amplification calculation:** If every tier (`Edge API Gateway` → `Billing Orchestrator` → `Charge Ledger Service`) executes `3` total attempts (`1` initial + `2` retries) per failing request, how many downstream calls hit the `Charge Ledger Service` for **1** failing user request? If `200 req/s` fail simultaneously, how many `req/s` strike the struggling backend?
2. **Four architectural defects:** Identify the **four** reliability or correctness defects in `call_downstream()` (covering timeouts, backoff/jitter, retry budgets, and mutating API safety on `POST /v1/charges`).
3. **Retry-budget sizing & overload protection:** If Vektor enforces a **10% retry budget** across its `2,000 req/s` normal fleet throughput, what is the maximum allowable retry rate (`req/s`)? What server-side protection should the `Charge Ledger Service` apply when requests exceed safe capacity?

---

## Part 3: Static Stability Headroom Audit (Artefact 4)

For **both** Vektor and Northbridge in Artefact 4, calculate:
1. Total 3-AZ safe capacity (`req/s`) and normal 3-AZ utilisation (`%`).
2. Surviving **2-AZ** safe capacity (`req/s`) and surviving 2-AZ utilisation (`%`) if one AZ fails while the compute control plane is impaired (zero new instances can launch).
3. Whether each workload is **statically stable**. For any workload that fails static stability, calculate the **minimum uniform per-AZ instance count** needed to keep surviving 2-AZ utilisation at or below `80%` without relying on control-plane autoscaling.

---

## Part 4: AI Copilot Audit, Escalation Package, and Customer Communication

An engineer pastes Artefact 1 (`CASE-2026-0412`) into an AI assistant, which replies:

> *"EC2 is returning 503 in `eu-west-1`. Immediately run a script to force-terminate instances in `eu-west-1a` and trigger an automated DNS failover to `eu-central-1`, retrying the API in a tight loop with zero delay until the failover completes."*

1. **Reject the flawed AI advice:** Identify **three** distinct distributed-systems or static-stability reasons why executing this AI recommendation would make `CASE-2026-0412` dramatically worse, and state one privacy/human-oversight rule required before using AI on support telemetry.
2. **Escalation package (Artefact 2):** Now assume the `11:30 UTC` correlated `euw1-az2` data-plane timeouts in Artefact 2 persist for 15 minutes. List the **six** concrete items you would include in a provider-side infrastructure escalation package (respecting the escalation boundary).
3. **Customer update (`CASE-2026-0412`):** Draft a concise (4–6 sentence) customer update to Vektor as of `11:20 UTC` separating data-plane health from control-plane impairment, recommending safe next actions, and setting a clear next UTC update time without promising an unverified provider ETA.

---

## Part 5: Self-Verification and Cleanup

1. Compare your calculations, diagnoses, escalation checklist, and customer update against [worked solutions](answers.md).
2. **Cleanup:** Because this is a `[SYNTHETIC-ARTIFACT]` `$0` offline exercise, no cloud resources or local containers were created and no teardown is required.
