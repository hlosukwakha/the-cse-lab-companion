# Lab 37 Answer Key & Rubric: End-to-End Multi-Layer Cloud Incident Capstones

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 37, §37.9, *Multi-layer incident capstone*, page 486.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. Pick one packet: Northbridge (route/SG vs stale DNS vs TLS), Kestrel (SSO vs incompatible rollback), or Vektor (throttling vs DNS/N+1 vs credential exposure). Build UTC evidence timeline from its packet; distinguish observation and inference.
2. Northbridge: scoped restore and reviewed IaC/chain fix; Kestrel: incident command, schema-compatible recovery and federation owner; Vektor: security containment, quota/query/DNS remediation by owners. Separate reversible containment from permanent correction.
3. Assign IC/ops/communications, report confirmed impact and next update, attach redacted per-layer evidence/IDs and requested action; no unsupported recovery promise.
4. Capture contributing system conditions, measurable owners/actions, sanitised KCS note and verification test. Repeat for all three packets; compare diagnostic boundaries, not only root cause labels.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

## Extended lab solutions

- **Chapter:** Chapter 37: End-to-End Multi-Layer Cloud Incident Capstone Case Studies

- **Validation Tag:** `[TABLETOP]` + `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data; live local Part 5 Python 3 3-capstone simulator `[TESTED-LOCAL]`)


---

## Part 1: Worked Solutions: Public Cloud Postmortem Patterns

1. **AWS `US-EAST-1` (Dec 7–10, 2021):** Control-plane/scaling capacity interactions also disrupted internal support tooling and status channels; proving operational resilience requires separating data-plane survivability from regional control-plane and support-channel dependencies [[592](../../REFERENCES.md#reference-592)].
2. **Google Cloud `europe-west2` (Oct 19–20, 2026 *Preliminary Incident Report*):** A utility power event compounded by a PLC generator-transfer fault and UPS battery depletion took `europe-west2-b` hardware offline, and automated failover drove cross-zone RPC timeouts, admission-queue saturation, and `500`/`503` errors; remembering corrective action dates through December 18, 2026 remain provisional in a Preliminary Incident Report until final closure [[593](../../REFERENCES.md#reference-593)].
3. **Cloudflare–AWS `us-east-1` (Aug 21, 2025, `16:27`–`20:18 UTC`):** A customer traffic surge saturated direct peering links, and BGP prefix withdrawals shifted load onto an offsite switch and half-capacity DCI link; showing cross-provider traffic engineering is essential so route shifts do not overload secondary links [[594](../../REFERENCES.md#reference-594)].

---

## Part 2: Worked Solutions: Capstone 1: Northbridge (`CAP-2026-8101`)

1. **Four correlated layers (checked by the local exercise in Part 5):**
   - **Transport, DNS & TLS:** Missing TCP `SYN-ACK` is consistent with security-group ingress drops; corroborate with the configuration and flow evidence (`RFC 9293`), high-TTL split-horizon caching serves the retired IP (`RFC 9499`), and `openssl s_client` reveals a missing TLS 1.3 intermediate certificate (`RFC 9846`) [[69](../../REFERENCES.md#reference-69), [92](../../REFERENCES.md#reference-92), [113](../../REFERENCES.md#reference-113)].
   - **IaC Drift & FinOps:** Sunday's manual console edit ("ClickOps drift") was reverted by scheduled CI applying S3-locked Terraform state (`tf-state-locking-s3`, `tf-drift-plan-replace`), while `20,000 GB/mo` of private-subnet S3 archival traffic crossed a paid NAT Gateway (`$900.00/mo` processing at illustrative Dec 2026 `us-east-1` rates) [[488](../../REFERENCES.md#reference-488), [482](../../REFERENCES.md#reference-482), [131](../../REFERENCES.md#reference-131)].
2. **Safe remediation & non-defensive update:** Reject repeating manual console edits! Upload the complete TLS 1.3 chain, verify DNS TTL convergence, run `terraform plan -refresh-only`, codify both the partner SG rule and a free S3 VPC Gateway Endpoint in one peer-reviewed Git PR, and send a calm BLUF update acknowledging customs impact with explicit `30`-minute cadence rather than blaming the partner's DNS [[482](../../REFERENCES.md#reference-482), [567](../../REFERENCES.md#reference-567), [570](../../REFERENCES.md#reference-570)].

---

## Part 3: Worked Solutions: Capstone 2: Kestrel (`CAP-2026-8102`)

1. **ICS command & multi-layer isolation (checked by the local exercise in Part 5):** Establish **ICS** roles immediately (Incident Commander, Operations Lead, Communications Lead) to route executive swoops away from Ops [[50](../../REFERENCES.md#reference-50)]. Separate the **CSP3** `frame-ancestors` + **SAML 2.0** cert/`Audience` auth loop from the `v4.2` single-step column drop that broke rolled-back `v4.1` pods `100%` (`UndefinedColumn`) because it bypassed **Parallel Change (`Expand, Migrate, Contract`)** [[184](../../REFERENCES.md#reference-184), [282](../../REFERENCES.md#reference-282), [515](../../REFERENCES.md#reference-515)]. Inspect PostgreSQL transaction isolation locks (`pg_stat_activity`) and `EXPLAIN` plans, drain blocking retries, stop repeated `v4.1` rollbacks, and roll forward with a schema-compatible hotfix [[391](../../REFERENCES.md#reference-391), [397](../../REFERENCES.md#reference-397)].
2. **Blameless postmortem & KCS v6 closure:** Reject naming the migration author; conduct a **blameless postmortem** (Just Culture / Second Story: fix CI migration linting so single-step drops cannot ship) and publish a sanitised, modular `<= 1`-page **KCS v6** article (`Issue / Environment / Resolution / Cause`, zero customer PII, governed under proper `Confidence`/`Audience` state) [[479](../../REFERENCES.md#reference-479), [582](../../REFERENCES.md#reference-582), [524](../../REFERENCES.md#reference-524)].

---

## Part 4: Worked Solutions: Capstone 3: Vektor (`CAP-2026-8103`)

1. **Correlating the `9.4 s` p99 SLO burn (checked by the local exercise in Part 5):** SLO fast-burn alerting triggers multi-signal triage [[460](../../REFERENCES.md#reference-460)]: **Brendan Gregg's 60-second methodology**, **Linux Kernel `PSI`** (`some avg10=42.5%`), and **Kubernetes** `cpu.stat` (`68%` throttled) isolate severe cgroup CPU throttling + `ndots:5` DNS delay (`4.1 s`), **Docker JSON-file** rotation explains missing stderr lines, and the **OpenTelemetry** trace waterfall exposes `4.8 s` of serial N+1 database child spans; fix by raising/tuning CPU limits, using FQDNs/tuned `ndots`, batching the N+1 query, and adjusting container log rotation [[463](../../REFERENCES.md#reference-463), [465](../../REFERENCES.md#reference-465), [369](../../REFERENCES.md#reference-369), [368](../../REFERENCES.md#reference-368), [448](../../REFERENCES.md#reference-448)].
2. **Security containment & AI verification:** Immediately disable `DEBUG` logging and enforce **OWASP Logging** header redaction, inspect the **GuardDuty** `AKIA` prefix (long-term IAM user key; deactivate/rotate cleanly while preserving audit logs), flag pasting raw logs as an **OWASP LLM Top 10 2025** sensitive-data breach (`LLM02`), and reject the wildcard `"Action": "*"` AI IAM suggestion (`LLM05`/`LLM06`) per human-verification and data-governance rules (**Google Cloud Gemini** warns no input filter blocks pasted secrets and outputs must be validated independently) [[445](../../REFERENCES.md#reference-445), [540](../../REFERENCES.md#reference-540), [516](../../REFERENCES.md#reference-516), [517](../../REFERENCES.md#reference-517)].

---

## Part 5: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Capstone Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Connects public postmortem cascades (AWS/GCP Preliminary/Cloudflare) to the 5-stage diagnostic loop and declares ICS on SEV-1 immediately. | Treats a multi-layer outage as one isolated error or lets executive swoops derail Ops. |
| **2. Collect & Verify** | Correlates TCP/DNS/TLS + Terraform drift, CSP3/SAML + PostgreSQL locks/`EXPLAIN`, and SLO/PSI/K8s/Docker/OTel spans; runs Part 5 simulator PASS. | Guesses root cause from one log tail or skips checking Terraform state / OTel child spans. |
| **3. Discriminate & Isolate** | Pinpoints ClickOps drift revert, non-backward-compatible `UndefinedColumn` rollback, and compound CPU-throttling + `ndots:5` + N+1 DB + `AKIA` token leak. | Retries a broken `v4.1` rollback or ignores an active Bearer token leak during latency triage. |
| **4. Act, Escalate & Communicate** | Ships Git-PR drift/S3-endpoint fix, schema-safe roll-forward + blameless postmortem + sanitised KCS v6 article, and rejects wildcard AI IAM fixes cleanly. | Re-applies manual ClickOps edits, names individuals in RCAs, or executes `"Action": "*"` AI output. |
