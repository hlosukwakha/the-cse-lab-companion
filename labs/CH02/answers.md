# Lab 2 Answer Key & Rubric: Control-Plane vs. Data-Plane Triage, Retry Storms, and Static Stability

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 2, §2.8, *Distributed failure triage*, page 27.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. The advisory and 99.98% successful probes support control-plane impairment with mostly healthy measured data-plane traffic, not universal availability or sufficient future capacity.
2. Three total attempts at each of three tiers give 27 downstream attempts per request, or 5,400 per second at 200 failing requests/s, assuming every tier exhausts its attempts.
3. Compare physical AZ IDs, not account-specific AZ names; verify per-zone capacity and load, including the loss of the largest zone, before deciding whether two zones suffice.
4. Do not terminate healthy instances or retry failover without delay. Pause nonessential changes, use bounded backoff with jitter and a retry budget, and escalate the control-plane evidence.

**Local verification:** Editorially reviewed synthetic/tabletop exercise; no live service reproduction was performed.

## Extended lab solutions

- **Chapter:** Chapter 2: Cloud Architecture, Regions, Control Planes, and Distributed Failure Modes

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data)


---

## Part 1: Worked Solutions: Control-Plane vs. Data-Plane & Failure-Domain Triage

### 1. Plane Separation (`CASE-2026-0412`)

- **Data-plane success rate:**
  $$\frac{839{,}832}{840{,}000} = 0.9998 = 99.98\%\text{ HTTP }2\text{xx}\quad\left(0.02\%\text{ }5\text{xx}\right)$$
- **Does the evidence prove Vektor's EU billing platform is down?** **No.** It proves the opposite: the live data plane serving billing API customers is healthy across all three AZs (`4` healthy targets per AZ, `62 ms` p99 latency), while only control-plane provisioning/mutation APIs (`UpdateAutoScalingGroup`, `DescribeInstances`) are degraded [[21](../../REFERENCES.md#reference-21), [26](../../REFERENCES.md#reference-26)].
- **Structured evidence reasoning (`PF-05` discipline):**
  - *Direct observation:* CI/CD calls to `UpdateAutoScalingGroup` and `DescribeInstances` returned `503`/`ThrottlingException` at 1-second intervals (`11:06:12Z`–`11:06:14Z`) during an active EC2 Control Plane advisory, while ALB data-plane metrics recorded `99.98% 2xx`.
  - *Confirmed fact:* Provisioning/mutation operations on the `eu-west-1` compute control plane are degraded, and the CI/CD runner is sending tight-loop retries; live billing API traffic is healthy [[21](../../REFERENCES.md#reference-21)].
  - *Competing hypotheses:* (H1) Control-plane-only impairment leaving statically stable running workloads unaffected; (H2) Concurrent data-plane outage across `eu-west-1`; (H3) Client-side retry storm amplifying account-level API throttling [[35](../../REFERENCES.md#reference-35)].
  - *Negative evidence:* `839,832 / 840,000` (`99.98%`) `2xx` responses and `12/12` healthy targets directly falsify H2.

### 2. Physical AZ Correlation (Artefact 2)

- **Why the logical-name comparison failed:** Cloud providers map logical AZ names (`eu-west-1a/b/c` on AWS; logical zones `1/2/3` on Microsoft Azure) independently per account or subscription to balance capacity evenly across facilities [[18](../../REFERENCES.md#reference-18), [19](../../REFERENCES.md#reference-19)]. Comparing `eu-west-1b` across two separate accounts compares two different physical datacenters (`euw1-az3` vs. `euw1-az2`).
- **Affected physical AZ ID:** **`euw1-az2`** is the exact physical facility exhibiting correlated elevated `5xx` timeouts in both accounts; mapped to logical `eu-west-1a` in Vektor (`4.8%` 5xx) and logical `eu-west-1b` in Northbridge (`5.2%` 5xx) [[18](../../REFERENCES.md#reference-18)]. Always correlate cross-account incidents using physical AZ IDs (or physical zone mappings on Azure) rather than logical names [[18](../../REFERENCES.md#reference-18), [19](../../REFERENCES.md#reference-19)].

### 3. Cross-Cloud Governance Boundary Check (No False Equivalence)

- **No.** Treating an Azure Resource Group as equivalent to an AWS Account or a Google Cloud Project is a false equivalence:
  - **AWS:** An **AWS Account** (grouped inside Organizational Units under an Organization Root) is the primary resource, IAM, quota, and blast-radius boundary [[22](../../REFERENCES.md#reference-22)].
  - **Microsoft Azure:** A **Subscription** (grouped under Management Groups up to 6 levels deep below the Root Management Group, inside an Entra Tenant) is the billing, quota, and primary policy boundary; a **Resource Group** is a logical lifecycle container *inside* a Subscription managed via Azure Resource Manager (ARM) [[23](../../REFERENCES.md#reference-23), [24](../../REFERENCES.md#reference-24)].
  - **Google Cloud:** A **Project** (grouped under optional Folders inside an Organization) is the primary resource, billing, quota, API-enablement, and IAM trust boundary, paired with zonal, regional, and multi-regional/global reliability primitives [[25](../../REFERENCES.md#reference-25), [20](../../REFERENCES.md#reference-20)].

### 4. Transient `403 AccessDenied` After `CreateRole`

- **Root mechanism:** **Eventual consistency** [[32](../../REFERENCES.md#reference-32)]. Global identity services replicate policy and role updates asynchronously across distributed servers; AWS explicitly documents that IAM changes are eventually consistent and experience a brief propagation window [[33](../../REFERENCES.md#reference-33)]. Calling `sts:AssumeRole` `200 ms` after `iam:CreateRole` hit a replica that had not yet received the new role, whereas the retry 11 seconds later succeeded after propagation converged [[32](../../REFERENCES.md#reference-32), [33](../../REFERENCES.md#reference-33)].
- **Safe remediation:** Add a brief propagation wait or bounded exponential-backoff retry loop on initial `AccessDenied` immediately following role creation (or pre-provision IAM roles outside the hot deployment path).

---

## Part 2: Worked Solutions: Retry-Storm & Idempotency Code Audit (Artefact 3)

### 1. Retry-Storm Amplification Calculations

- **Downstream calls per 1 failing user request (3 stacked tiers × 3 attempts per tier):**
  $$3 \times 3 \times 3 = 3^3 = 27\text{ downstream calls per failing user request}$$
- **Total request rate hitting `Charge Ledger Service` when `200 req/s` fail:**
  $$200\text{ req/s} \times 27 = 5{,}400\text{ req/s}$$
  This `27×` traffic multiplier turns a localized slowdown into a full **cascading failure** across surviving backend replicas [[35](../../REFERENCES.md#reference-35), [34](../../REFERENCES.md#reference-34)].

### 2. Four Architectural Defects in `call_downstream()`

1. **No connect or read timeouts:** `requests.post(url, json=payload)` has no `timeout=` argument. Under distributed partial failure (where a remote node hangs without closing TCP), worker threads block indefinitely and exhaust connection pools [[30](../../REFERENCES.md#reference-30), [35](../../REFERENCES.md#reference-35)].
2. **Zero-delay synchronized retries (no exponential backoff or jitter):** Retrying immediately in a tight loop hammers an overloaded dependency with synchronized spikes (thundering herd). Clients should back off exponentially with randomised **jitter** [[35](../../REFERENCES.md#reference-35)].
3. **No retry budget / single-layer retry ownership:** Stacking unbounded retries across all three tiers multiplies load (`27×`). Retries should occur at a single well-defined layer bounded by a **retry budget** [[35](../../REFERENCES.md#reference-35), [36](../../REFERENCES.md#reference-36)].
4. **Non-idempotent retries on mutating `POST /v1/charges`:** Under partial failure, a client cannot distinguish whether the server crashed *before* charging the card or the network dropped the `200 OK` *after* charging the card [[30](../../REFERENCES.md#reference-30)]. Retrying `POST /v1/charges` without a stable client-supplied **idempotency key** risks double-charging customers [[37](../../REFERENCES.md#reference-37)].

### 3. Retry-Budget Sizing & Server-Side Overload Protection

- **10% retry budget on `2,000 req/s` normal fleet throughput:**
  $$2{,}000\text{ req/s} \times 0.10 = 200\text{ retry req/s maximum}$$
  Once fleet-wide retries reach `200 req/s`, clients stop retrying failed requests so traffic cannot snowball during a sustained outage [[36](../../REFERENCES.md#reference-36)].
- **Server-side protection:** Enforce **load shedding and graceful degradation**; fast-failing excess or low-priority requests with `429 Too Many Requests` / `503 Service Unavailable` rather than letting queues grow until every request times out [[36](../../REFERENCES.md#reference-36), [34](../../REFERENCES.md#reference-34)].

---

## Part 3: Worked Solutions: Static Stability Headroom Audit (Artefact 4)

| Metric | Vektor Billing API (`api.vektor-events.example`) | Northbridge Customs Portal (`portal.northbridge-freight.example`) |
|---|---|---|
| **Current 3-AZ fleet** | `12` instances (`4` per AZ × `150 req/s`) | `6` instances (`2` per AZ × `100 req/s`) |
| **Total 3-AZ safe capacity** | $12 \times 150 = \mathbf{1{,}800\text{ req/s}}$ | $6 \times 100 = \mathbf{600\text{ req/s}}$ |
| **Normal 3-AZ utilisation** | $960 / 1{,}800 = \mathbf{53.3\%}$ | $480 / 600 = \mathbf{80.0\%}$ |
| **Surviving 2-AZ capacity (0 launches)** | $8 \times 150 = \mathbf{1{,}200\text{ req/s}}$ | $4 \times 100 = \mathbf{400\text{ req/s}}$ |
| **Surviving 2-AZ utilisation** | $960 / 1{,}200 = \mathbf{80.0\%}$ (`+240 req/s` headroom) | $480 / 400 = \mathbf{120.0\%}$ (`-80 req/s` shortfall: **overloaded!**) |
| **Statically stable?** | **YES**: survives 1-AZ loss with zero control-plane launches [[27](../../REFERENCES.md#reference-27), [28](../../REFERENCES.md#reference-28)]. | **NO**: depends on launching 2 instances via an impaired control plane during an AZ outage [[27](../../REFERENCES.md#reference-27), [28](../../REFERENCES.md#reference-28)]. |

- **Remediation for Northbridge (minimum uniform per-AZ count for `<= 80%` 2-AZ utilisation):**
  - Required surviving 2-AZ capacity for `480 req/s` at `<= 80%`:
    $$\frac{480}{0.80} = 600\text{ req/s} \implies \frac{600}{100\text{ req/s per instance}} = 6\text{ instances across }2\text{ AZs} = \mathbf{3\text{ instances per AZ}}\text{ (9 total)}$$
  - Verification with `3` instances per AZ (`9` total):
    - 3-AZ capacity = `900 req/s` (`53.3%` normal utilisation).
    - Surviving 2-AZ capacity = `600 req/s` → $480 / 600 = \mathbf{80.0\%}$ utilisation (`+120 req/s` headroom) with **zero control-plane API calls required during recovery** [[27](../../REFERENCES.md#reference-27), [28](../../REFERENCES.md#reference-28), [29](../../REFERENCES.md#reference-29)].

---

## Part 4: Worked Solutions: AI Copilot Audit, Escalation Package, and Customer Update

### 1. Rejecting the Flawed AI Copilot Recommendation

1. **Amplifies control-plane retry storm:** Retrying an already degraded control plane in a tight loop with zero delay compounds API throttling and cascading overload [[35](../../REFERENCES.md#reference-35), [34](../../REFERENCES.md#reference-34)].
2. **Destroys working capacity & violates static stability:** Force-terminating live instances during a compute control-plane impairment removes healthy data-plane capacity while the control plane cannot reliably launch replacements [[27](../../REFERENCES.md#reference-27), [28](../../REFERENCES.md#reference-28)].
3. **Unjustified cross-Region failover / CAP split-brain risk:** Triggering an automated DNS failover to `eu-central-1` when the `eu-west-1` data plane is `99.98%` healthy exposes billing data to replication lag, data loss, or split-brain inconsistency under partition [[31](../../REFERENCES.md#reference-31)].
4. **Mandatory AI governance rule:** Redact secrets and customer-identifying metadata before prompting any AI tool, treat AI outputs strictly as unverified hypotheses, verify commands against official documentation, and require explicit human approval before any state-changing action.

### 2. Provider Infrastructure Escalation Package (Artefact 2: Persistent `euw1-az2` Timeouts)

1. **Problem statement & impact:** Elevated `5xx` target timeouts (`4.8%`–`5.2%`) isolated strictly to one physical zone starting at `11:30 UTC`.
2. **Affected Region & physical AZ ID:** Region `eu-west-1`, **physical AZ ID `euw1-az2`** (explicitly mapped from logical `eu-west-1a` in Account `111122223333` / `eu-west-1b` in Account `444455556666`) [[18](../../REFERENCES.md#reference-18)].
3. **Exact UTC timeline:** `11:05Z` control-plane advisory began; `11:30Z`–`11:45Z` data-plane timeouts observed inside `euw1-az2` while `euw1-az1` and `euw1-az3` remained at `0.01%`–`0.02%`.
4. **Sample control-plane `RequestId`s & data-plane telemetry:** `req-syn-9a10`, `req-syn-9a11`, `req-syn-9a12` plus load-balancer target health and latency metrics by AZ.
5. **Hypotheses already ruled out:** Confirmed zero customer security-group, NACL, or route-table changes in `vpc-prod-eu` and healthy target status in `euw1-az1` and `euw1-az3`.
6. **Explicit requested action:** Confirm whether `euw1-az2` is experiencing a provider-side zonal network or host impairment and advise on safe zonal traffic shift / recovery status.

### 3. Model Customer Status Update (`CASE-2026-0412`, `11:20 UTC`)

> *"Hi Vektor team: I have verified the current status of `CASE-2026-0412` as of `11:20 UTC`. First, your live billing API (`api.vektor-events.example`) data plane is healthy across all three Availability Zones, serving `99.98%` `2xx` responses (`62 ms` p99 latency) with sufficient two-AZ headroom; customer billing traffic is not down. Second, the cloud provider has an active advisory for elevated errors specifically on the `eu-west-1` EC2 control plane, which explains why your Terraform deployment and autoscaling API calls returned `503` and `ThrottlingException`. We recommend pausing non-urgent deployments, holding off on a cross-Region failover to `eu-central-1`, and ensuring your CI/CD runner uses exponential backoff with jitter rather than 1-second retries. I am monitoring the provider control-plane advisory and your data-plane metrics and will send the next update at `11:50 UTC`."*

---

## Part 5: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Correctly correlates physical AZ ID `euw1-az2` across accounts and distinguishes AWS Accounts, Azure Subscriptions/Resource Groups, and GCP Projects accurately. | Compares logical `eu-west-1b` directly across accounts or equates Azure Resource Groups to AWS Accounts. |
| **2. Collect & Verify** | Computes `99.98%` data-plane `2xx` success rate from remote telemetry and separates control-plane degradation from data-plane failure without requesting host shell access. | Declares the entire Region down from CI/CD `503` logs alone or demands invasive host access first. |
| **3. Discriminate & Isolate** | Verifies `27×` amplification (`5,400 req/s`), `200 req/s` retry budget, all 4 client defects (timeout, jitter, budget, idempotency), eventual-consistency IAM lag, and Northbridge's `120%` 2-AZ overload (`3/AZ` fix). | Misses multiplicative retry stacking, overlooks missing idempotency keys on `POST /v1/charges`, or assumes Auto Scaling fixes an AZ loss during a control-plane outage. |
| **4. Act, Escalate & Communicate** | Rejects all 3 hazards in the flawed AI recommendation, supplies physical AZ ID `euw1-az2` in the escalation package, and writes a calm customer update with an explicit UTC next checkpoint and zero invented ETAs. | Follows the AI failover/terminate script, omits physical AZ IDs, or invents a provider resolution ETA. |
