# Lab 17 Answer Key & Rubric: Burstable CPU Credits, EC2 Serial Console, IMDSv2, Autoscaling, and Serverless Concurrency

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 17, §17.8, *Compute and serverless forensics*, page 224.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. Correlate CPU utilisation, CPUCreditBalance, credit usage and surplus metrics with demand/throughput. A baseline plateau after credits deplete suggests throttling, not proof by itself.
2. System status checks concern infrastructure; instance checks concern guest reachability/OS. Inspect console/serial/boot logs and approved recovery options, backups and impact before stop/start.
3. Verify IMDSv2 token method, hop-limit configuration and container network path using safe scoped diagnostics; avoid IMDSv1 fallback or weakening token requirements.
4. Inspect concurrency, throttles, duration, reserved/account limits and downstream capacity; bound retries and test mitigation before requesting an increase.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

## Extended lab solutions

- **Chapter:** Chapter 17: Compute, Virtualisation, and Managed Services

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data; optional Part 6 Python 3 compute simulator `[TESTED-LOCAL]`)


---

## Part 1: Worked Solutions: Burstable CPU Credits (Artefact 1)

1. **Why `asg-customs-eu` flat-lined at `20%`:** On an AWS `t3.medium` (`20%` baseline, `24` earned credits/hr), running `60%` sustained CPU consumes `72` credits/hr (`-48` net credits/hr). Starting from `60.0` banked credits, credits fell to `12.0` after hour 1, hit `0.0` during hour 2, and in **`Standard`** mode AWS hard-capped CPU right down to its `20%` baseline [[320](../../REFERENCES.md#reference-320)].
2. **Standard vs. Unlimited, Azure B-Series & Right-Sizing:**
   - **AWS `Unlimited` mode** avoids sudden throttling by accruing **surplus credits** (sustaining `60%` CPU; `180.0` surplus credits over 5 hours in Part 6), **but** sustained bursting incurs explicit per-vCPU-hour surplus charges [[320](../../REFERENCES.md#reference-320)].
   - **Microsoft Azure `B`-series** follows the same banked-credit model, throttling down to baseline CPU once `CPU Credits Remaining` hits zero [[323](../../REFERENCES.md#reference-323)].
   - **Long-term fix:** Migrate sustained `60%` batch workloads onto a non-burstable general-purpose (`m`-series / `D`-series) or compute-optimised instance family [[320](../../REFERENCES.md#reference-320), [323](../../REFERENCES.md#reference-323)].

---

## Part 2: Worked Solutions: EC2 Status Checks, `cloud-init`, Serial Console & Live Migration (Artefact 2)

1. **System vs. Instance Status Check (`i-09a1b2c3d4e5f6002`):**
   - **System Status Check failed:** Indicates underlying AWS hardware/network failure; **Stop and Start** migrates an EBS-backed VM to healthy physical hardware (whereas OS *Reboot* stays on the impaired host) [[319](../../REFERENCES.md#reference-319)].
   - **Instance Status Check failed (`System: Passed`):** Proves the underlying AWS host is healthy and the failure is inside the **guest OS** (here, an invalid UUID in `/etc/fstab` dropping Linux into emergency mode); so Stop/Start will simply boot the same broken `/etc/fstab` [[319](../../REFERENCES.md#reference-319)].
2. **`cloud-init`, EC2 Serial Console & GCP Live Migration:**
   - **`cloud-init` boot stages:** **`Local`** (pre-network disk/datasource) → **`Network`** (NIC/VPC setup) → **`Config`** (declarative modules) → **`Final`** (customer user-data scripts) [[324](../../REFERENCES.md#reference-324)].
   - **AWS EC2 Serial Console (`ttyS0`):** Provides out-of-band IAM-gated text console access on Nitro-based instances (with account access enabled, IAM permission, and password-configured OS/GRUB rescue access) to edit `/etc/fstab` directly without working networking or public SSH ports [[325](../../REFERENCES.md#reference-325)].
   - **Google Cloud live migration:** `MIGRATE_ON_HOST_MAINTENANCE` on `metadata.google.internal` confirms the `280 ms` pause was a routine Google Cloud host live migration rather than an application crash or VPC outage [[322](../../REFERENCES.md#reference-322)].

---

## Part 3: Worked Solutions: IMDSv2 Hop Limits & Multi-Cloud Metadata Headers (Artefact 3)

1. **Container `HttpPutResponseHopLimit=1` timeout (`i-09a1b2c3d4e5f6001`):** With **IMDSv2** (`HttpTokens = required`), `PUT http://169.254.169.254/latest/api/token` defaults to an IP TTL of **`HttpPutResponseHopLimit = 1`** [[326](../../REFERENCES.md#reference-326)]. Host processes are 1 hop away and succeed, whereas a container behind a Docker bridge traverses `2` hops, dropping the packet in transit [[326](../../REFERENCES.md#reference-326)]. **Two safe fixes keeping `HttpTokens = required`:** (a) migrate container credentials to **EKS Pod Identity** (avoiding host IMDS entirely), or (b) intentionally set **`HttpPutResponseHopLimit = 2`** after security review; **never** re-enable IMDSv1 (`HttpTokens = optional`) [[326](../../REFERENCES.md#reference-326)].
2. **Multi-cloud SSRF metadata headers:**
   - **Microsoft Azure IMDS (`169.254.169.254`):** Mandatory header **`Metadata: true`** + explicit `api-version` query parameter [[327](../../REFERENCES.md#reference-327)].
   - **Google Cloud Metadata Server (`metadata.google.internal`):** Mandatory header **`Metadata-Flavor: Google`** [[322](../../REFERENCES.md#reference-322)].

---

## Part 4: Worked Solutions: Autoscaling, VMSS & Serverless Concurrency (Artefact 4)

1. **Autoscaling grace periods, VMSS upgrades & capacity errors:**
   - Setting an AWS ASG health-check grace period or Google Cloud MIG `--initial-delay` (`60 s`) shorter than real boot/warmup time (`180 s`) causes the controller to terminate healthy booting instances in an infinite **thrash loop**; size grace periods/initial delays above p99 boot time (e.g., `240 s`), tune **scaling cooldowns** to avoid double-scaling, and use **shallow** health checks so a database blip never triggers a MIG autohealing wipeout [[328](../../REFERENCES.md#reference-328), [330](../../REFERENCES.md#reference-330)].
   - In **Azure VMSS `Manual`** upgrade mode, model changes do not roll out to existing instances until explicitly upgraded (unlike `Automatic` or `Rolling` modes) [[329](../../REFERENCES.md#reference-329)].
   - Scaling activity history distinguishes account **vCPU quota exhaustion** (request quota increase) from single-AZ **`InsufficientInstanceCapacity`** (diversify AZs and instance families).
2. **AWS Lambda `429` throttling & multi-cloud cold starts:**
   - `ReservedConcurrentExecutions = 10` caps `vektor-enrich-fn` at `10` concurrent runs, throttling `170` of `180` burst calls with **`429 TooManyRequestsException`** [[321](../../REFERENCES.md#reference-321)]. Setting Reserved Concurrency to **`0`** is an explicit **kill switch** that throttles 100% of calls; **delete/remove** the reserved concurrency setting (or raise it appropriately) to restore the `1,000` unreserved regional quota [[321](../../REFERENCES.md#reference-321)].
   - **Cold-start mitigation (Dec 2026):** **AWS Lambda Provisioned Concurrency** [[321](../../REFERENCES.md#reference-321)], **Microsoft Azure Functions Flex Consumption Always Ready** instances [[331](../../REFERENCES.md#reference-331)], and **Google Cloud Run `--min-instances`** with slim container images [[332](../../REFERENCES.md#reference-332)].

---

## Part 5: Worked Solutions: AI Audit & Customer Reply (Artefact 5)

### 1. Four Severe Errors Caught in Artefact 5

1. **Re-opens SSRF credential exposure:** Reverting to IMDSv1 (`HttpTokens=optional`) removes session-token SSRF protection; keep `HttpTokens=required` and use EKS Pod Identity or `HttpPutResponseHopLimit=2` [[326](../../REFERENCES.md#reference-326)].
2. **Fails to fix guest-OS boot error:** `i-09a1b2c3d4e5f6002` has `System: Passed` / `Instance: Failed` (`/etc/fstab`), so Stop/Start boots the same broken guest OS; rescue via **AWS EC2 Serial Console** [[319](../../REFERENCES.md#reference-319), [325](../../REFERENCES.md#reference-325)].
3. **Kills production Lambda 100%:** Setting `ReservedConcurrentExecutions = 0` disables all invocations; **delete/remove** the reserved concurrency cap instead [[321](../../REFERENCES.md#reference-321)].
4. **Triggers cascading MIG wipeouts:** A `15 s` `--initial-delay` thrashes booting apps, and checking an external database inside MIG autohealing destroys healthy VMs whenever the database blips [[330](../../REFERENCES.md#reference-330)].

### 2. Model Customer Reply (`CASE-2026-3712`)

> *"Hi team: we isolated all four compute findings in `CASE-2026-3712`. First, `asg-customs-eu`'s `t3.medium` instances in `Standard` mode depleted `CPUCreditBalance` to `0` and throttled to their `20%` baseline; moving sustained batch workloads to a non-burstable family (such as `m6i`) removes the cap cleanly. Second, please keep **IMDSv2 (`HttpTokens=required`)** enabled on `i-09a1b2c3d4e5f6001`; the Docker bridge adds a second hop beyond `HttpPutResponseHopLimit=1`, so switching to EKS Pod Identity (or setting `hop-limit=2`) fixes the container timeout securely. Third, `i-09a1b2c3d4e5f6002` shows `System: Passed` / `Instance: Failed` from a broken `/etc/fstab` UUID, so Stop/Start alone will not clear it; connecting via **AWS EC2 Serial Console** lets you repair `/etc/fstab` directly (and please verify your Launch Template). Finally, `vektor-enrich-fn` has a stale `ReservedConcurrentExecutions = 10` cap causing `429` throttles; removing that cap (never setting it to `0`, which disables invocations) will restore full regional concurrency immediately."*

---

## Part 6: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Accurately separates hypervisor `System` vs. guest `Instance` Status Checks, burstable credit models (AWS T / Azure B), IMDSv2/Azure/GCP metadata hardening, ASG/VMSS/MIG lifecycles, and serverless concurrency quotas. | Assumes `20%` CPU means `80%` idle headroom or confuses VMSS `Manual` upgrades with a broken deployment. |
| **2. Collect & Verify** | Reads `CPUCreditBalance`, `cloud-init` boot logs, `MetadataOptions` (`HttpTokens`/`HttpPutResponseHopLimit`), GCP `maintenance-event`, and Lambda `ReservedConcurrentExecutions` without SSH; runs Part 6 simulator PASS. | Ignores `System: Passed` on an unbootable VM or skips checking `ReservedConcurrentExecutions`. |
| **3. Discriminate & Isolate** | Proves `Standard` `20%` baseline cap vs. `Unlimited` surplus billing, isolates `hop-limit=1` container drop, explains why `60 s < 180 s` thrashes ASGs/MIGs, and proves `180 - 10 = 170` throttled Lambda calls. | Suggests Stop/Start for a guest `/etc/fstab` failure or blames Lambda memory/timeout for a `120 ms` `429` throttle. |
| **4. Act, Escalate & Communicate** | Uses EC2 Serial Console, preserves IMDSv2 (`HttpTokens=required`), removes (never zeroes!) Lambda reserved concurrency, catches all 4 AI hazards, and writes a clear blame-free reply. | Re-enables IMDSv1, sets Lambda Reserved Concurrency to `0`, or checks an external DB inside MIG autohealing. |
