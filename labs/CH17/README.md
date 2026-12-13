# Lab 17: Cloud Compute & Serverless Forensics: Burstable CPU Credits, IMDSv2 Hop Limits, Serial Console, and Lambda Throttling

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 17, §17.8, *Compute and serverless forensics*, page 224 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 17: Compute, Virtualisation, and Managed Services

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (Parts 1–5 multi-cloud compute forensics); optional Part 6 self-contained Python 3 stdlib burstable CPU credit, IMDSv2 hop-limit, ASG grace-period & Lambda concurrency simulator tagged `[TESTED-LOCAL]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline inspection of synthetic CloudWatch/status-check/IMDSv2/Lambda artefacts plus self-contained local Python 3 simulator; no cloud account required)
- **Prerequisites:** Read Chapter 17, especially §17.1–§17.6.
- **Synthetic Data Notice:** All AWS instance IDs (`i-09a1b2c3d4e5f6001`, `i-09a1b2c3d4e5f6002`), Auto Scaling Groups (`asg-customs-eu`), Lambda functions (`vektor-enrich-fn`), organisations (**Northbridge Freight Logistics**, **Vektor Telemetry & Billing API**), ticket IDs (`CASE-2026-3712`), and telemetry outputs are 100% synthetic. Never downgrade EC2 instances to IMDSv1 (`HttpTokens=optional`) or set Lambda `ReservedConcurrentExecutions` to `0` on production workloads.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Separate cloud compute incidents across physical hypervisor health (`System` vs. `Instance` Status Checks, live migration), guest-OS boot (`cloud-init`), burstable CPU credit pools, Instance Metadata Services, autoscaling lifecycles, and serverless concurrency quotas.
2. **Collect and verify:** Interpret remote control-plane telemetry (EC2 Status Checks, console boot logs / EC2 Serial Console, `CPUCreditBalance`, `MetadataOptions`, Scaling Activity History, and Lambda `Throttles` / `Init Duration`) without host SSH.
3. **Discriminate and isolate:** Diagnose `t3.medium` Standard-mode `20%` flat baseline throttling vs. Unlimited surplus charges, IMDSv2 `HttpPutResponseHopLimit=1` container timeouts, `/etc/fstab` guest boot failures, ASG/MIG premature health-check thrashing, Azure VMSS `Manual` upgrade drift, and Lambda `ReservedConcurrentExecutions = 10` `429` throttling.
4. **Act, escalate, and communicate:** Prescribe non-burstable right-sizing, IMDSv2-preserving fixes, EC2 Serial Console rescue, and safe concurrency removal while catching a hazardous AI compute recommendation.

---

## Synthetic Diagnostic Bundle (`CASE-2026-3712`)

Inspect all five synthetic artefacts below and complete Parts 1–5 before opening [worked solutions](answers.md).

### Artefact 1: Burstable CPU Credit Throttling (`asg-customs-eu`, `t3.medium` `Standard`)

At `14:05 UTC`, **Northbridge Freight Logistics** reports that customs batch workers in `asg-customs-eu` (`t3.medium`, `Standard` credit mode, `20%` baseline, `24` credits/hour earn rate) ran fast all morning, then slowed `8x` at `13:58 UTC` even though CloudWatch shows CPU at only `20%`:

```text
# CloudWatch Metrics — asg-customs-eu (t3.medium, CreditSpecification: standard)
11:00 UTC: CPUUtilization = 60.0% | CPUCreditBalance = 60.0 | CPUSurplusCreditBalance = 0.0
12:00 UTC: CPUUtilization = 60.0% | CPUCreditBalance = 12.0 | CPUSurplusCreditBalance = 0.0
13:00 UTC: CPUUtilization = 30.0% | CPUCreditBalance =  0.0 | CPUSurplusCreditBalance = 0.0
14:00 UTC: CPUUtilization = 20.0% | CPUCreditBalance =  0.0 | CPUSurplusCreditBalance = 0.0
```

*(Also compare AWS `Unlimited` mode surplus-credit billing and Microsoft Azure `B`-series CPU credit depletion in Part 1.)*

### Artefact 2: EC2 Status Checks, `cloud-init` Boot Failure & Live Migration

1. **Unreachable VM `i-09a1b2c3d4e5f6002` (Nitro-based, EBS-backed):**
   ```text
   System Status Check:   Passed
   Instance Status Check: Failed
   Console Boot Output:   [FAILED] Timed out waiting for device /dev/disk/by-uuid/bad-uuid-9914.
                          You are in emergency mode. (Stalled before cloud-init Network/Final stages)
   ```
   A teammate suggests *"Just run Stop and Start on `i-09a1b2c3d4e5f6002` to move it to a new host."*
2. **Google Cloud Compute Engine brief pause:** A GCP VM logs a `280 ms` pause coinciding with `MIGRATE_ON_HOST_MAINTENANCE` on `http://metadata.google.internal/computeMetadata/v1/instance/maintenance-event`.

### Artefact 3: IMDSv2 Container Timeout (`i-09a1b2c3d4e5f6001`) & Multi-Cloud Metadata Hardening

After Northbridge enforced **IMDSv2** on `i-09a1b2c3d4e5f6001`, host processes fetch IAM credentials cleanly, yet a Docker-bridged container on the exact same VM times out calling `PUT http://169.254.169.254/latest/api/token`:

```json
{
  "InstanceId": "i-09a1b2c3d4e5f6001",
  "MetadataOptions": {
    "State": "applied",
    "HttpTokens": "required",
    "HttpPutResponseHopLimit": 1,
    "HttpEndpoint": "enabled"
  }
}
```

*(In Part 3, also verify the mandatory SSRF-protection headers on Microsoft Azure IMDS and Google Cloud Metadata Server.)*

### Artefact 4: Autoscaling Thrashing, VMSS Upgrade Drift & Serverless Concurrency (`vektor-enrich-fn`)

1. **AWS ASG / Google Cloud MIG thrashing:** An application requires `180 s` (`cloud-init` + JVM warmup) to answer `/health`, while its ASG health-check grace period / MIG `--initial-delay` is set to `60 s`. Meanwhile, an **Azure VMSS** in `Manual` upgrade mode received a new OS image version yet running VMs still serve the old image.
2. **AWS Lambda `429 TooManyRequestsException` (`vektor-enrich-fn`, `eu-west-1`):**
   ```text
   Account Regional Concurrency Limit: 1,000
   Function ReservedConcurrentExecutions: 10   <-- Left over from an earlier load test!
   Peak Incoming Burst Concurrency: 180
   Avg Execution Duration: 120 ms | Throttles (429): 170 concurrent calls rejected!
   ```
   *(Contrast AWS Lambda Provisioned Concurrency, Azure Functions Flex Consumption Always Ready instances, and Google Cloud Run `--min-instances` cold-start mitigation in Part 4.)*

### Artefact 5: Flawed AI Compute Recommendation (`CASE-2026-3712`)

> *"Fix `CASE-2026-3712` quickly: set `HttpTokens=optional` (re-enable IMDSv1) on `i-09a1b2c3d4e5f6001` so Docker containers can fetch credentials without hop limits; run Stop/Start on `i-09a1b2c3d4e5f6002` to fix its failed Instance Status Check; set `vektor-enrich-fn`'s `ReservedConcurrentExecutions` to `0` to reset the `10`-execution cap; and configure Google Cloud MIG autohealing to check `/health/deep` (including the external SQL database) with a `15`-second `--initial-delay`."*

---

## Part 1: Burstable CPU Credits: Standard vs. Unlimited & Azure B-Series (Artefact 1)

1. **Explain the `20%` flat-line slowdown:** Using Artefact 1's metrics, explain why `asg-customs-eu` ran at `60%` CPU for two hours and then dropped flat to `20%` at `14:00 UTC`.
2. **Standard vs. Unlimited vs. Right-Sizing:** Contrast AWS T-series `Standard` throttling against `Unlimited` mode (including surplus-credit billing charges), note how **Azure B-series** behaves when banked credits reach zero, and state the recommended long-term fix for sustained `60%` batch compute.

---

## Part 2: EC2 Status Checks, `cloud-init`, EC2 Serial Console & Live Migration (Artefact 2)

1. **Why Stop/Start will NOT fix `i-09a1b2c3d4e5f6002`:** Contrast AWS EC2 **System Status Check** failures (when Stop/Start *does* recover an EBS-backed instance vs. OS Reboot) against **Instance Status Check** failures (`System: Passed` / `Instance: Failed`).
2. **Rescue path & `cloud-init` stages:** List the four **`cloud-init`** boot stages (`Local`, `Network`, `Config`, `Final`), explain how **AWS EC2 Serial Console** (`ttyS0`, prerequisites) lets Northbridge repair `/etc/fstab` without SSH or public ports, and explain what Google Cloud's `MIGRATE_ON_HOST_MAINTENANCE` metadata notice proves about the `280 ms` pause.

---

## Part 3: IMDSv2 Hop Limits & Multi-Cloud Metadata SSRF Protection (Artefact 3)

1. **Isolate the container timeout:** Explain why host processes succeed on `i-09a1b2c3d4e5f6001` while Docker-bridged containers time out on `PUT /latest/api/token` when `HttpPutResponseHopLimit = 1`, and specify two safe fixes that keep **`HttpTokens = required`** (IMDSv2 enforced) intact.
2. **Multi-cloud metadata header check:** State the exact SSRF-hardening request header required by **Microsoft Azure IMDS** (`169.254.169.254`) and **Google Cloud Metadata Server** (`metadata.google.internal`).

---

## Part 4: Autoscaling Grace Periods, VMSS Upgrades & Serverless Concurrency (Artefact 4)

1. **Fix autoscaling & VMSS faults:** Explain why a `60 s` grace period / `--initial-delay` against a `180 s` boot creates a launch-and-kill thrash loop (and how scaling cooldowns prevent double-scaling), why Azure VMSS `Manual` upgrade mode leaves existing instances on the old image, and how scaling activity history separates vCPU quota limits from single-AZ `InsufficientInstanceCapacity`.
2. **Fix `vektor-enrich-fn` `429` throttling & cold starts:** Explain why `ReservedConcurrentExecutions = 10` throttled `170` of `180` burst calls, why setting it to **`0`** is catastrophic, how deleting/removing the reserved cap restores the `1,000` regional quota, and how **AWS Lambda Provisioned Concurrency**, **Azure Functions Flex Consumption Always Ready**, and **Google Cloud Run `--min-instances`** eliminate cold starts.

---

## Part 5: Auditing the Flawed AI Advice & Customer Reply (Artefact 5)

1. Identify **all four** severe security or operational errors inside Artefact 5's AI recommendation.
2. Draft a concise (4–5 sentence) blame-free reply for `CASE-2026-3712` addressing `asg-customs-eu` CPU credit exhaustion, IMDSv2 container hop limit, EC2 Serial Console rescue for `i-09a1b2c3d4e5f6002`, and removing `vektor-enrich-fn`'s `ReservedConcurrentExecutions = 10` cap.

---

## Part 6 (Optional Local Track): Self-Contained Python 3 Stdlib Compute Simulator (`[TESTED-LOCAL]`)

Run the `$0` offline Python 3 script below (zero external dependencies) to verify live: (1) `t3.medium` Standard `20%` baseline cap vs. Unlimited `180.0` surplus credits, (2) IMDSv2 `401` IMDSv1 block + `hop-limit=1` `504` vs. `hop-limit=2` `200`, (3) ASG `60 s` thrash vs. `240 s` healthy boot, and (4) AWS Lambda `Reserved=10` (`170` throttled) vs. `Reserved=0` kill switch (`180` throttled) vs. unreserved (`0` throttled):

```python
#!/usr/bin/env python3
"""Optional local Python 3 stdlib cloud compute simulator ($0, offline).
Demonstrates:
  1. AWS t3.medium burstable CPU credit model: Standard mode hits 0 credits & caps flat at 20% baseline vs. Unlimited mode accruing surplus credits
  2. AWS IMDSv2 session token (PUT /latest/api/token) hop-limit enforcement: hop-limit=1 drops container bridge (2 hops) vs. hop-limit=2 succeeds (while IMDSv1 stays blocked!)
  3. AWS ASG / GCP MIG health-check grace period thrashing (60s grace < 180s boot => launch/kill loop vs. 240s grace => healthy)
  4. AWS Lambda ReservedConcurrentExecutions=10 throttling 180-burst with 429 vs. Reserved=0 kill switch (100% throttled!) vs. unreserved regional quota (1,000) succeeding
"""


def simulate_burstable_t3(mode: str, initial_credits: float, earn_per_hr: float, demand_pct: float, baseline_pct: float, hours: int):
    """Models 2-vCPU burstable VM (e.g., t3.medium: 20% baseline, 24 credits/hr earn rate; 100% CPU = 120 credits/hr)."""
    credits = initial_credits
    surplus = 0.0
    effective_cpu = []
    for _ in range(hours):
        # Credits needed per hour = demand_pct / baseline_pct * earn_per_hr
        need = (demand_pct / baseline_pct) * earn_per_hr
        net = earn_per_hr - need
        if credits + net >= 0:
            credits += net
            effective_cpu.append(demand_pct)
        else:
            if mode == "Standard":
                # Only banked credits + baseline earn available; once 0, hard-capped at baseline_pct
                avail_credits = credits + earn_per_hr
                achieved = min(demand_pct, (avail_credits / earn_per_hr) * baseline_pct)
                credits = 0.0
                effective_cpu.append(round(achieved, 1))
            elif mode == "Unlimited":
                deficit = -(credits + net)
                credits = 0.0
                surplus += deficit
                effective_cpu.append(demand_pct)
            else:
                raise ValueError(f"Unknown mode: {mode}")
    return effective_cpu, round(credits, 2), round(surplus, 2)


def simulate_imdsv2_token_put(http_tokens: str, hop_limit: int, client_hops: int, method: str, has_ttl_header: bool):
    if http_tokens == "required" and (method != "PUT" or not has_ttl_header):
        return 401, "IMDSv1_blocked_by_HttpTokens_required"
    if client_hops > hop_limit:
        return 504, f"TTL_dropped_in_transit (hops={client_hops} > hop_limit={hop_limit})"
    return 200, "AQAE_SYNTH_IMDSV2_SESSION_TOKEN"


def simulate_asg_boot(app_boot_sec: int, health_grace_sec: int) -> str:
    return "HEALTHY_IN_SERVICE" if health_grace_sec >= app_boot_sec else "TERMINATED_UNHEALTHY_THRASH_LOOP"


def simulate_lambda_burst(burst_concurrency: int, regional_quota: int, reserved_concurrency):
    """Returns (succeeded, throttled_429, effective_limit)."""
    if reserved_concurrency is None:
        limit = regional_quota
    else:
        limit = reserved_concurrency
    succeeded = min(burst_concurrency, limit)
    throttled = max(0, burst_concurrency - limit)
    return succeeded, throttled, limit


def main():
    # 1. t3.medium Standard mode (60 banked credits, 24/hr earn, 20% baseline, 60% sustained demand for 5 hours)
    # Need per hr = (60/20)*24 = 72 credits/hr -> net -48/hr -> Hr 1: 60% (12 left), Hr 2: 30% (0 left), Hr 3..5: flat 20%!
    std_cpu, std_bal, std_sur = simulate_burstable_t3("Standard", 60.0, 24.0, 60.0, 20.0, 5)
    assert std_cpu == [60.0, 30.0, 20.0, 20.0, 20.0] and std_bal == 0.0 and std_sur == 0.0

    # Unlimited mode sustains 60% CPU across all 5 hours while accruing billable surplus credits
    unl_cpu, unl_bal, unl_sur = simulate_burstable_t3("Unlimited", 60.0, 24.0, 60.0, 20.0, 5)
    assert unl_cpu == [60.0, 60.0, 60.0, 60.0, 60.0] and unl_bal == 0.0 and unl_sur == 180.0

    # 2. IMDSv2 hop-limit enforcement (Docker bridge = 2 hops)
    assert simulate_imdsv2_token_put("required", 1, 1, "GET", False)[0] == 401  # IMDSv1 blocked!
    assert simulate_imdsv2_token_put("required", 1, 2, "PUT", True)[0] == 504   # Docker bridge dropped at hop_limit=1
    assert simulate_imdsv2_token_put("required", 2, 2, "PUT", True)[0] == 200   # Succeeds at hop_limit=2

    # 3. ASG / MIG health-check grace period thrashing
    assert simulate_asg_boot(app_boot_sec=180, health_grace_sec=60) == "TERMINATED_UNHEALTHY_THRASH_LOOP"
    assert simulate_asg_boot(app_boot_sec=180, health_grace_sec=240) == "HEALTHY_IN_SERVICE"

    # 4. AWS Lambda Reserved Concurrency (10 cap -> 170 throttled; 0 kill switch -> 180 throttled; None unreserved -> 0 throttled)
    assert simulate_lambda_burst(180, 1000, reserved_concurrency=10) == (10, 170, 10)
    assert simulate_lambda_burst(180, 1000, reserved_concurrency=0) == (0, 180, 0)
    assert simulate_lambda_burst(180, 1000, reserved_concurrency=None) == (180, 0, 1000)

    print("COMPUTE_SIM_HARNESS: PASS (t3 Standard/Unlimited, IMDSv2 hop-limit, ASG thrash, Lambda 10/0/unreserved)")


if __name__ == "__main__":
    main()
```

---

## Part 7: Self-Verification and Cleanup

1. Compare your answers, credit math, Serial Console steps, and customer reply against [worked solutions](answers.md).
2. **Cleanup:** Parts 1–5 are offline `[SYNTHETIC-ARTIFACT]` exercises and Part 6 runs completely in memory with zero external files or network calls; no teardown is required.
