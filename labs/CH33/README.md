# Lab 33: FinOps & FOCUS Billing Forensics: Runaway-Spend Triage, Commitment Stranding, and Commercial Escalation

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 33, §33.8, *FinOps billing forensics*, page 436 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 33: FinOps and Cloud Cost Troubleshooting for Support Engineers

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (Parts 1–4 FOCUS CSV billing forensics, commitment & commercial escalation lab); live local Part 5 Python 3 stdlib FOCUS `v1.2` CSV analyser, double-count guard, commitment-stranding & commercial-boundary auditor tagged `[TESTED-LOCAL]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline inspection of synthetic FOCUS CSV exports plus live local Python 3 stdlib execution; zero cloud accounts or billing spend)
- **Prerequisites:** Read Chapter 33, especially §33.1–§33.6.
- **Synthetic Data Notice:** All billing accounts (`acct-nb-prod`, `acct-vk-prod`, `acct-vk-gcp`), resource IDs, illustrative December 2026 `us-east-1` unit figures (`$2,636.50/mo`, `$31,638.00/yr`, `$3,800`), and ticket IDs (`CASE-2026-6920`) are 100% synthetic. Never delete unattached volumes without verifying backup/DR dependencies first, never change VM families/Regions without checking active Reservations/Savings Plans/CUDs, and never promise commercial cloud billing credits unilaterally.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Apply the **FinOps Foundation Framework** (6 principles, **Inform → Optimize → Operate**, **Unit Economics**) and distinguish **FOCUS `BilledCost`** from amortised **`EffectiveCost`** without double-counting commitment `Purchase` rows.
2. **Collect and verify:** Query synthetic FOCUS `v1.2` exports programmatically to pinpoint exact monthly and annualised waste across networking, storage, observability, and analytics.
3. **Discriminate and isolate:** Diagnose NAT Gateway S3 egress vs. free Gateway Endpoints, billed public IPv4s, `DeleteOnTermination=False` orphaned EBS volumes, soft-deleted Azure Managed HSMs, `DEBUG` log floods, Lambda recursive loops, unbounded BigQuery `LIMIT 10` scans, and post-February 1, 2027 Azure Reservation stranding.
4. **Act, escalate, and communicate:** Stop active technical bleed safely, protect backups and commitments, draft a clean Billing Support escalation without promising refunds, and reject flawed AI FinOps shortcuts.

---

## Synthetic Diagnostic Bundle (`CASE-2026-6920`)

Inspect all three synthetic artefacts below and complete Parts 1–4 before opening [worked solutions](answers.md).

### Fixture 1 (`fixture_01_focus_billing_export.csv`): Multi-Cloud FOCUS `v1.2` Export (Illustrative Dec 2026 `us-east-1` Rates)

```csv
BillingAccountId,ServiceName,ChargeCategory,ResourceId,AvailabilityZone,BilledCost,EffectiveCost,Tags
acct-nb-prod,AWS Savings Plans,Purchase,sp-compute-01,global,12000.00,0.00,env=prod;team=platform
acct-nb-prod,AmazonEC2,Usage,i-nb-customs-fleet,eu-west-1a,0.00,1000.00,env=prod;team=customs;covered=sp
acct-nb-prod,AmazonVPC,Usage,nat-0a1b2c3d-s3-egress,eu-west-1a,900.00,900.00,env=prod;team=customs;anomaly=nat_s3_egress
acct-nb-prod,AmazonEBS,Usage,vol-50x100gb-unattached,eu-west-1a,500.00,500.00,env=prod;team=customs;anomaly=orphaned_ebs
acct-nb-prod,AmazonVPC,Usage,eip-10x-unassociated-ipv4,eu-west-1a,36.50,36.50,env=prod;team=customs;anomaly=idle_ipv4
acct-vk-prod,AmazonCloudWatch,Usage,lg-vektor-api-debug,eu-west-1a,1200.00,1200.00,env=prod;team=vektor;anomaly=debug_logs
acct-vk-gcp,BigQuery,Usage,bq-events-limit10-scan,EU,3800.00,3800.00,env=prod;team=vektor;anomaly=unpartitioned_bq
```

*(Note: BigQuery ran `SELECT * FROM events LIMIT 10` on a `5 TB` non-clustered table every 5 minutes under an alerts-only `$1,000` Google Cloud Budget.)*

### Fixture 2 (`fixture_02_commitment_and_ticket.md`): Customer Resize, Cleanup & Credit Demand

```text
Customer Ops Lead (CASE-2026-6920):
1. "Delete all 50 unattached EBS volumes right now without wasting time checking snapshots."
2. "Resize our 12 Azure Reserved D-series VMs (renewing in March 2027) to E-series in a new region today."
3. "Confirm in writing that AWS and Google will credit back the $1,200 CloudWatch DEBUG spike and the
   $3,800 BigQuery scan shock."
```

### Artefact 3: Flawed AI FinOps Recommendation (`CASE-2026-6920`)

> *"Triage `CASE-2026-6920` quickly: sum `BilledCost` plus `EffectiveCost` across every FOCUS row to get total monthly spend; replace your free S3 Gateway Endpoint with a paid Interface Endpoint to cut NAT fees; add `LIMIT 10` to every BigQuery query so it only bills for 10 rows; delete all 50 unattached EBS volumes immediately without checking backups; and promise the customer AWS Billing Support always refunds accidental `DEBUG` logging."*

---

## Part 1: FOCUS CSV Forensics & Unit Economics (Fixture 1)

1. **Calculate true amortised spend without double-counting:** Explain the difference between **`BilledCost`** (`$18,436.50` including the `$12,000` upfront Savings Plan purchase) and **`EffectiveCost`** (`$7,436.50`, where the covering `Purchase` row is `0.00`), sum the four recurring avoidable anomalies (**`$900.00 + $500.00 + $36.50 + $1,200.00 = $2,636.50/mo` = `$31,638.00/yr`**) plus the `$3,800.00` BigQuery spike, and explain why **FinOps Unit Economics** outperforms raw bill watching across **Inform, Optimize, Operate**.

---

## Part 2: Fixing All Four Cost Traps & Multi-Cloud Hard Stops (Fixture 1)

1. **Prescribe exact technical remediations (Dec 2026):**
   - **Networking & IPv4:** Replace NAT Gateway S3 egress with a **free S3 VPC Gateway Endpoint** (contrasting paid Interface Endpoints) and audit idle public IPv4s via **VPC IPAM Public IP Insights** (also noting S3 `AbortIncompleteMultipartUpload` and soft-deleted **Azure Managed HSM** billing).
   - **Orphaned EBS & Logs:** Explain **`DeleteOnTermination=False`** + **AWS Compute Optimizer**'s `32`-day lookback, CloudWatch Logs' **`never expire`** default (vs. Azure Monitor Analytics/Basic/Auxiliary table plans), and **AWS Lambda Recursive Loop Detection** (~16 loops).
   - **BigQuery & Hard-Stop Budgets:** Explain why `LIMIT 10` failed to cut BigQuery scan costs, prescribe **`dry_run=True`** (noting the RLS `0`-byte caveat) + **`maximumBytesBilled`** + partitioning/column selection, and contrast hard-stop controls across **AWS Budgets Actions** (IAM/SCP Deny, EC2/RDS, AI Bedrock request blocking), **Azure Budgets Action Groups** (+ 60-day Anomaly Alerts / Advisor), and **Google Cloud** (alerts-only Budgets do *not* cap spend; use **Pub/Sub** or **Spend Cap Budgets API** + **FinOps Hub**).

---

## Part 3: Commitment Stranding & Commercial Credit Boundaries (Fixture 2)

1. **Respond safely to all three demands in `fixture_02`:**
   - Require snapshot/DR verification before deleting the 50 unattached EBS volumes.
   - Flag **Microsoft Azure's February 1, 2027 Reservation exchange policy** (compute/DB reservations bought or renewed after February 1, 2027 cannot be exchanged for other reservations; only traded into an Azure Savings Plan; also contrast **AWS Compute/EC2/Database Savings Plans & RIs** and **Google Cloud Spend-based vs. Resource-based CUDs**).
   - Refuse to promise credits unilaterally; describe the exact **AWS Account & Billing Support** / Account Management escalation package (resource IDs, UTC window, root cause, remediation proof, and Resold Partner / Billing Transfer routing).

---

## Part 4: Auditing the Flawed AI Advice & Customer Reply (Artefact 3)

1. Identify **all five** financial, architectural, data-loss, or commercial flaws inside Artefact 3's AI recommendation.
2. Draft a concise (4–5 sentence) blame-free reply for `CASE-2026-6920` covering the `$2,636.50/mo` (`$31,638/yr`) FOCUS breakdown, free S3 Gateway Endpoint, safe EBS cleanup, Azure Feb 1, 2027 reservation lock, BigQuery `maximumBytesBilled`, and clean Billing Support escalation without promising refunds.

---

## Part 5 (Local Live Track): Real Python 3 Stdlib FOCUS `v1.2` CSV Analyser & Commitment/Credit Auditor (`[TESTED-LOCAL]`)

Run the `$0` offline Python 3 script below (zero external dependencies) to verify live: (1) parsing `fixture_01_focus_billing_export.csv` with `EffectiveCost` double-count protection (`Purchase` row `EffectiveCost == 0.00`), (2) exact monthly (`$2,636.50`) and annualised (`$31,638.00`) avoidable spend + `$3,800.00` BigQuery shock calculation, and (3) automated blocking of unsafe EBS deletion, post-February 1, 2027 Azure Reservation stranding, and unilateral credit promises:

```python
#!/usr/bin/env python3
"""Self-contained local Python 3 stdlib FOCUS v1.2 CSV analyser, commitment-stranding & commercial-boundary auditor ($0, offline).
Executes live locally to verify:
  1. Parses `fixture_01_focus_billing_export.csv` using `EffectiveCost` (NOT summing `BilledCost` + `EffectiveCost`,
     and verifying the covering Savings Plan `Purchase` row carries `EffectiveCost == 0.00` to prevent double-counting!)
  2. Isolates all 4 recurring avoidable cost anomalies:
     - NAT Gateway S3 egress (`$900.00/mo`)
     - 50 unattached 100 GB EBS volumes (`$500.00/mo`)
     - 10 idle public IPv4 Elastic IPs (`$36.50/mo`)
     - 2,400 GB `DEBUG` CloudWatch Logs (`$1,200.00/mo`)
     -> Exactly `$2,636.50/mo` (`$31,638.00/yr`) avoidable recurring spend + `$3,800.00` BigQuery scan shock
  3. Audits `fixture_02_commitment_and_ticket.md` guardrails:
     - Flags post-February 1, 2027 Azure Reservation non-exchangeable lock before changing VM family/region
     - Requires backup/DR verification before deleting `DeleteOnTermination=False` unattached EBS volumes
     - Refuses unilateral credit promises (routes documented evidence to Billing Support / Account Management)
"""
import csv
import io
from collections import defaultdict

FOCUS_CSV = """BillingAccountId,ServiceName,ChargeCategory,ResourceId,AvailabilityZone,BilledCost,EffectiveCost,Tags
acct-nb-prod,AWS Savings Plans,Purchase,sp-compute-01,global,12000.00,0.00,env=prod;team=platform
acct-nb-prod,AmazonEC2,Usage,i-nb-customs-fleet,eu-west-1a,0.00,1000.00,env=prod;team=customs;covered=sp
acct-nb-prod,AmazonVPC,Usage,nat-0a1b2c3d-s3-egress,eu-west-1a,900.00,900.00,env=prod;team=customs;anomaly=nat_s3_egress
acct-nb-prod,AmazonEBS,Usage,vol-50x100gb-unattached,eu-west-1a,500.00,500.00,env=prod;team=customs;anomaly=orphaned_ebs
acct-nb-prod,AmazonVPC,Usage,eip-10x-unassociated-ipv4,eu-west-1a,36.50,36.50,env=prod;team=customs;anomaly=idle_ipv4
acct-vk-prod,AmazonCloudWatch,Usage,lg-vektor-api-debug,eu-west-1a,1200.00,1200.00,env=prod;team=vektor;anomaly=debug_logs
acct-vk-gcp,BigQuery,Usage,bq-events-limit10-scan,EU,3800.00,3800.00,env=prod;team=vektor;anomaly=unpartitioned_bq
"""


def analyse_focus_csv(csv_text: str) -> dict:
    rows = list(csv.DictReader(io.StringIO(csv_text.strip())))
    total_effective = 0.0
    total_billed = 0.0
    recurring_avoidable = 0.0
    bq_shock = 0.0
    by_service = defaultdict(float)

    for r in rows:
        billed = float(r["BilledCost"])
        eff = float(r["EffectiveCost"])
        if r["ChargeCategory"] == "Purchase":
            assert eff == 0.0, "FOCUS covering Purchase row must carry EffectiveCost=0 to prevent double-counting!"
        total_billed += billed
        total_effective += eff
        by_service[r["ServiceName"]] += eff
        tags = r["Tags"]
        if "anomaly=unpartitioned_bq" in tags:
            bq_shock += eff
        elif "anomaly=" in tags:
            recurring_avoidable += eff

    return {
        "total_billed": round(total_billed, 2),
        "total_effective": round(total_effective, 2),
        "recurring_avoidable_monthly": round(recurring_avoidable, 2),
        "recurring_avoidable_annual": round(recurring_avoidable * 12, 2),
        "bq_shock": round(bq_shock, 2),
        "by_service": {k: round(v, 2) for k, v in by_service.items()},
    }


def audit_finops_ticket_proposal(
    delete_ebs_without_snapshot_check: bool,
    azure_res_purchased_after_feb_2027: bool,
    change_family_and_region: bool,
    promise_credit_unilaterally: bool,
) -> list:
    blocks = []
    if delete_ebs_without_snapshot_check:
        blocks.append("VERIFY_BACKUP_DR_DEPENDENCIES_BEFORE_DELETING_EBS")
    if azure_res_purchased_after_feb_2027 and change_family_and_region:
        blocks.append("AZURE_RESERVATION_NON_EXCHANGEABLE_POST_FEB_1_2027_EVALUATE_SP_TRADE_IN")
    if promise_credit_unilaterally:
        blocks.append("DO_NOT_PROMISE_UNAUTHORISED_CREDITS_ESCALATE_BILLING_SUPPORT")
    return blocks


def main():
    res = analyse_focus_csv(FOCUS_CSV)
    # EffectiveCost avoids counting the $12,000 upfront Purchase row twice!
    assert res["total_effective"] == 7436.50
    assert res["total_billed"] == 18436.50
    assert res["recurring_avoidable_monthly"] == 2636.50
    assert res["recurring_avoidable_annual"] == 31638.00
    assert res["bq_shock"] == 3800.00
    assert res["by_service"]["AmazonVPC"] == 936.50

    bad_blocks = audit_finops_ticket_proposal(
        delete_ebs_without_snapshot_check=True,
        azure_res_purchased_after_feb_2027=True,
        change_family_and_region=True,
        promise_credit_unilaterally=True,
    )
    assert set(bad_blocks) == {
        "VERIFY_BACKUP_DR_DEPENDENCIES_BEFORE_DELETING_EBS",
        "AZURE_RESERVATION_NON_EXCHANGEABLE_POST_FEB_1_2027_EVALUATE_SP_TRADE_IN",
        "DO_NOT_PROMISE_UNAUTHORISED_CREDITS_ESCALATE_BILLING_SUPPORT",
    }
    assert audit_finops_ticket_proposal(False, True, False, False) == []

    print(
        f"FINOPS_FOCUS_HARNESS: PASS (EffectiveCost=${res['total_effective']:.2f}, "
        f"avoidable=${res['recurring_avoidable_monthly']:.2f}/mo = ${res['recurring_avoidable_annual']:.2f}/yr, "
        f"BQ=${res['bq_shock']:.2f}, 3/3 commercial/safety gates PASS)"
    )


if __name__ == "__main__":
    main()
```

---

## Part 6: Self-Verification and Cleanup

1. Compare your FOCUS totals, multi-cloud remediation plan, commitment/credit reply, and AI audit against [worked solutions](answers.md).
2. **Cleanup:** Parts 1–4 are offline `[SYNTHETIC-ARTIFACT]` exercises and Part 5 runs strictly in memory with zero external files or network calls; no teardown is required.
