# Lab 33 Answer Key & Rubric: FOCUS Billing Forensics, Cost Traps, Commitments, and Billing Escalation

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 33, §33.8, *FinOps billing forensics*, page 436.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. Fixture billed total $18,436.50; effective total $7,436.50. AmazonVPC $936.50, EBS $500, CloudWatch $1,200, BigQuery $3,800; compute effective $1,000, purchase billed $12,000. Recurring anomalies $2,636.50/mo, annualised $31,638. No prior-period baseline is supplied, so changes versus baseline cannot be calculated.
2. Choose effective cost per successful transaction (or other defined business unit) over identical scope/time. Fixture lacks volume; request count of successful transactions and allocation rules rather than invent a denominator.
3. Use endpoint, log-retention, query-scan and orphan checks; verify backups before deletion. Evaluate remaining commitment terms/utilisation before resize. Billing/account owners decide credits.
4. Escalate with UTC billing period, resource IDs, billed/effective cost breakdown, baseline request, mitigation plan and commitment impact; ask account/billing for credit assessment, no promise.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

## Extended lab solutions

- **Chapter:** Chapter 33: FinOps and Cloud Cost Troubleshooting for Support Engineers

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data; live local Part 5 Python 3 FOCUS FinOps harness `[TESTED-LOCAL]`)


---

## Part 1: Worked Solutions: FOCUS Forensics & Unit Economics (Fixture 1)

1. **Exact FOCUS totals (checked by the local exercise in Part 5):**
   - **Total `BilledCost`:** `$18,436.50` (reflects cash invoice basis including the `$12,000.00` upfront Savings Plan `Purchase` row) [[549](../../REFERENCES.md#reference-549)].
   - **Total `EffectiveCost`:** `$7,436.50` (amortised true usage cost after discounts, with **`EffectiveCost = 0.00`** on the covering `Purchase` row to prevent double-counting!) [[549](../../REFERENCES.md#reference-549)].
   - **Four recurring avoidable anomalies:** NAT Gateway S3 egress (`$900.00`) + 50 unattached EBS volumes (`$500.00`) + 10 idle public IPv4 EIPs (`$36.50`) + `DEBUG` CloudWatch Logs (`$1,200.00`) = **`$2,636.50/mo` (`$31,638.00/yr`)**, plus the **`$3,800.00`** BigQuery scan shock (illustrative December 2026 `us-east-1` reference rates).
   - **FinOps Framework:** Ground optimisations in the 6 principles, **Inform → Optimize → Operate** phases, and **Unit Economics** (business value per cloud dollar rather than raw bill watching) [[548](../../REFERENCES.md#reference-548)].

---

## Part 2: Worked Solutions: Remediating All Cost Traps & Hard-Stop Controls (Fixture 1)

1. **Networking, IPv4 & orphaned resources:**
   - Add a **free S3 VPC Gateway Endpoint** to remove `$900.00/mo` NAT Gateway processing (unlike paid Interface Endpoints) [[131](../../REFERENCES.md#reference-131), [553](../../REFERENCES.md#reference-553)].
   - Track all billed public IPv4 addresses (in-use & idle EIPs) via **VPC IPAM Public IP Insights**, add S3 `AbortIncompleteMultipartUpload` lifecycle rules, note **AWS Compute Optimizer** flags unattached `DeleteOnTermination=False` EBS volumes after `32` days (verify backups/DR first!), and remember soft-deleted **Azure Managed HSMs** keep billing full hourly rates [[553](../../REFERENCES.md#reference-553), [554](../../REFERENCES.md#reference-554), [536](../../REFERENCES.md#reference-536)].
2. **Observability, serverless & BigQuery:**
   - Revert `DEBUG` logs to `INFO`, set explicit retention instead of CloudWatch Logs' **`never expire`** default (and use Azure Monitor Basic/Auxiliary table plans for low-touch logs), and rely on **AWS Lambda Recursive Loop Detection** (~16 loops) to halt infinite trigger loops [[438](../../REFERENCES.md#reference-438), [441](../../REFERENCES.md#reference-441), [555](../../REFERENCES.md#reference-555)].
   - In **BigQuery**, `LIMIT 10` on a non-clustered table does *not* cut scanned bytes; enforce **`dry_run=True`** (remembering RLS tables return `0` bytes on dry runs!), **`maximumBytesBilled`**, column projection, partitioning/clustering, and daily quotas [[556](../../REFERENCES.md#reference-556)].
3. **Multi-cloud billing & hard stops (book reference baseline: December 2026):**
   - **AWS:** `Data Exports` (`CUR 2.0`, `FOCUS 1.2`, EKS Split Cost Allocation), **Cost Anomaly Detection**, and **AWS Budgets Actions** (auto IAM/SCP Deny, EC2/RDS targeting, or blocking new Bedrock requests on AI budgets) [[550](../../REFERENCES.md#reference-550), [554](../../REFERENCES.md#reference-554)].
   - **Azure:** **Microsoft Cost Management** (`FOCUS` export, Budgets + Action Groups, 60-day Anomaly Alerts, daily Advisor) [[551](../../REFERENCES.md#reference-551)].
   - **Google Cloud:** Alerts-only Budgets do **not** cap spend; use **Pub/Sub** programmatic automation (at-least-once, multi-hour delay) or **Spend Cap Budgets API** alongside **FinOps Hub** and BigQuery `FOCUS 1.2` Preview exports [[552](../../REFERENCES.md#reference-552)].

---

## Part 3: Worked Solutions: Commitment Stranding & Billing Escalation (Fixture 2)

1. **Safe responses to `fixture_02` (checked by the local exercise in Part 5):**
   - **Unattached EBS volumes:** Never delete blindly; verify zero DR/compliance dependencies and snapshot before removal [[554](../../REFERENCES.md#reference-554)].
   - **Azure Reservation stranding:** Under Microsoft's December 7, 2026 update, compute/database reservations purchased or renewed **after February 1, 2027** can **no longer be exchanged for other reservations**; only traded into an Azure Savings Plan (`<= 65%`, `$/hr` flexible vs. `<= 72%` SKU/Region Reservations) [[559](../../REFERENCES.md#reference-559)]. Likewise verify **AWS Compute (`<= 66%`) / EC2 Instance (`<= 72%`) / Database (`<= 35%`) Savings Plans & RIs** (non-cancellable; Spot ineligible) and **Google Cloud Spend-based vs. Resource-based CUDs** before changing VM families or Regions [[558](../../REFERENCES.md#reference-558), [560](../../REFERENCES.md#reference-560)].
   - **Billing Support credit boundary:** Never promise refunds unilaterally! Stop active runaway spend first, document exact account IDs, resource ARNs/IDs, UTC timeframe, root cause, and remediation proof, and open a free **AWS Account and Billing Support** case (Web/Phone with root/billing IAM perms; routing to Billing Transfer owner or Resold Support Partner as needed) or route to Account Management [[557](../../REFERENCES.md#reference-557)].

---

## Part 4: Worked Solutions: AI Audit & Customer Reply (Artefact 3)

### 1. Five Flaws Caught in Artefact 3

1. Summing `BilledCost + EffectiveCost` double-counts bills; use **`EffectiveCost`** alone (`0` on covering `Purchase` rows) [[549](../../REFERENCES.md#reference-549)].
2. S3 **Gateway Endpoints are FREE**; replacing one with an Interface Endpoint *adds* hourly/AZ + per-GB charges [[553](../../REFERENCES.md#reference-553)].
3. `LIMIT 10` on non-clustered BigQuery tables does **not** reduce bytes scanned; use **`maximumBytesBilled`** + partitioning + column selection [[556](../../REFERENCES.md#reference-556)].
4. Deleting 50 unattached EBS volumes without verifying backups/DR risks permanent data loss [[554](../../REFERENCES.md#reference-554)].
5. Technical support must **never guarantee billing refunds**; escalate documented evidence to Billing Support [[557](../../REFERENCES.md#reference-557)].

### 2. Model Customer Reply (`CASE-2026-6920`)

> *"Hi team: using your FOCUS `EffectiveCost` export (excluding the `$12,000` upfront Savings Plan `Purchase` row so we do not double-count), we isolated `$2,636.50/mo` (`$31,638/yr`) in recurring avoidable spend plus the `$3,800` BigQuery scan shock. On Northbridge, adding a **free S3 VPC Gateway Endpoint** eliminates the `$900/mo` NAT Gateway processing fee immediately; before deleting the `50` unattached `DeleteOnTermination=False` EBS volumes (`$500/mo`) and `10` idle EIPs (`$36.50/mo`), let's verify zero DR/backup dependencies and capture final snapshots. Please pause moving your `12` Azure Reserved D-series VMs to E-series in another region until FinOps reviews coverage; under Microsoft's February 1, 2027 policy, reservations renewed after that date cannot be exchanged for other reservations (only traded into a Savings Plan). On Vektor, reverting `DEBUG` logging to `INFO` with explicit retention stops the `$1,200/mo` CloudWatch spike, and setting BigQuery `maximumBytesBilled` + column selection + partitioning prevents future scan shocks (since `LIMIT` on non-clustered tables does not reduce bytes scanned, and alerts-only GCP Budgets do not cap spend). While technical support cannot promise credits unilaterally, we have prepared the full resource-ID, UTC-window, and remediation evidence packet for your AWS Billing Support and Google Cloud Account Management credit review."*

---

## Part 5: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Applies FinOps 6 principles, Inform/Optimize/Operate, Unit Economics, and FOCUS `EffectiveCost` (`0` on `Purchase` rows) accurately. | Sums `BilledCost` + `EffectiveCost` or tracks raw invoices without business unit economics. |
| **2. Collect & Verify** | Isolates all 4 recurring spikes (`$2,636.50/mo` / `$31,638/yr`) + `$3,800` BigQuery scan from FOCUS CSV and runs Part 5 harness PASS. | Double-counts the `$12,000` upfront Savings Plan purchase row. |
| **3. Discriminate & Isolate** | Distinguishes free S3 Gateway vs. paid Interface Endpoints, `DeleteOnTermination=False`, `never expire` CloudWatch, BigQuery `LIMIT` myth, alerts-only GCP Budgets, and Azure's Feb 1, 2027 reservation rule. | Recommends `LIMIT 10` to cut BigQuery scan bills or assumes GCP Budget alerts stop spending. |
| **4. Act, Escalate & Communicate** | Requires backup checks before EBS deletion, protects Azure/AWS/GCP commitments, escalates cleanly to Billing Support without promising credits, and catches all 5 AI flaws. | Deletes unattached volumes unchecked, strands reservations, or promises guaranteed refunds. |
