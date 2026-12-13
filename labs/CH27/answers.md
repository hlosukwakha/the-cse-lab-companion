# Lab 27 Answer Key & Rubric: Incident Command, Status Pages, On-Call Caps, Blameless Postmortems, and `NIST SP 800-61 Rev. 3`

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 27, §27.8, *Major incident command*, page 354.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. Assign IC coordination, Ops mitigation, liaison communications, scribe timeline and planning/next steps. State verified customer impact, current action and next update, not an invented ETA.
2. One approved mitigation owner, explicit success metrics and rollback trigger; hand over current status, confirmed facts, ruled-out hypotheses, next action and update time.
3. Replace individual blame with missing safeguards, conditions and measurable actions (migration tests, alert validation, ownership and due dates).
4. 68% ops, 35% on-call and three incidents/shift exceed the example SRE guidelines; discuss staffing/toil and alert quality. Suspected credential misuse/exfiltration triggers security-led containment and evidence preservation.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

## Extended lab solutions

- **Chapter:** Chapter 27: Incident Management, On-Call, and Blameless Postmortems (Final Chapter of Part V)

- **Validation Tag:** `[TABLETOP]` + `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data; live local Part 5 Python 3 incident-hygiene harness `[TESTED-LOCAL]`)


---

## Part 1: Worked Solutions: Incident Command, CAN Report, Status Page & Handoff (Fixture 1)

1. **Declaration triggers & ICS command discipline:** `14:02 UTC` immediately triggered formal declaration because the outage was **customer-visible** (`40%` EU `503`s) and required cross-team coordination (*"Never hesitate to page the IC"*) [[50](../../REFERENCES.md#reference-50), [474](../../REFERENCES.md#reference-474)].
   - **ICS Roles & Boundaries:** **IC** holds final authority regardless of rank and retains undelegated roles; **Operations Lead / SMEs** are the **only** group modifying production and must **never** restart pods without IC instruction (`14:09`–`14:10 UTC` halted immediately!); **Deputy** monitors severity/escalation; **Scribe** maintains the living UTC doc & logs temporary divergences; **Customer Liaison** posts factual status-page updates; **Internal Liaison** briefs executives every ~30 minutes; **Planning** tracks shift handoffs and post-recovery reverts [[50](../../REFERENCES.md#reference-50), [474](../../REFERENCES.md#reference-474)].
   - **Defeating anti-patterns & mitigate-first order:** The IC stops the `14:15 UTC` **Executive Swoop** by routing the VP to the Internal Liaison and ignores the `14:18 UTC` **Grenade Thrower** BGP rumour unless backed by telemetry; executing the `14:30 UTC` rollback **first** while preserving metrics/query snapshots for post-incident review [[50](../../REFERENCES.md#reference-50), [474](../../REFERENCES.md#reference-474)].
2. **Model Deliverables (`fixture_01`):**
   - **CAN Report (`14:20 UTC`):** *Conditions:* ~40% EU tenants hitting `503` since `14:02 UTC` following `v4.18.2` rollout at `13:55 UTC`; DB latency elevated. *Actions:* Uncoordinated restarts halted; Ops executing approved rollback to `v4.18.1`; Scribe preserving query snapshots. *Needs:* Customer Liaison to post status update; Internal Liaison to brief VP off-bridge [[474](../../REFERENCES.md#reference-474)].
   - **Initial Status-Page Update (`14:12 UTC`, *"If in doubt, post it out"*):** *"Investigating: Elevated `503` errors affecting approximately `40%` of EU Kestrel Workbooks tenants beginning at `14:02 UTC`. Our response team is actively mitigating the issue via a release rollback to restore normal service. Next update in 30 minutes (`14:42 UTC`) or sooner upon recovery."* (Verified facts only; `SEV-1` immediate 24/7 response; zero speculation, zero internal hostnames, zero unverified ETAs!) [[474](../../REFERENCES.md#reference-474), [475](../../REFERENCES.md#reference-475)].
   - **Explicit Shift Handoff (`14:45 UTC`):** Outgoing IC announces handoff explicitly in channel + living doc: service restored at `14:30 UTC` (`v4.18.1`), error rate `0.01%`, temporary DB pool override still active (assigned to Planning for revert after `15:30 UTC` bake), incoming US IC confirms assumption of command [[50](../../REFERENCES.md#reference-50)].

---

## Part 2: Worked Solutions: Blameless Postmortem Rewrite & Sanitised External RCA (Fixture 2)

1. **All 6 anti-patterns identified in `fixture_02`:**
   1. **Naming an individual (`Alex`)** in the narrative (triggers name/blame/shame silence cycle) [[479](../../REFERENCES.md#reference-479), [478](../../REFERENCES.md#reference-478)].
   2. **Single-cause `"Root cause: Human error"`** (First Story / Bad Apple fallacy; Cook proves complex systems run in degraded mode and require multiple latent failures with no single root cause) [[480](../../REFERENCES.md#reference-480), [479](../../REFERENCES.md#reference-479)].
   3. **Hindsight bias (`"should have noticed"`)** judging sharp-end actions after the outcome is known [[480](../../REFERENCES.md#reference-480)].
   4. **Naive linear Five Whys stopping at `"retrain Alex"`** (Allspaw's *The Infinite Hows* warns linear 5 Whys stops arbitrarily at human error instead of examining jointly sufficient conditions via `"How?"`; Atlassian notes `"5"` is only shorthand) [[481](../../REFERENCES.md#reference-481), [475](../../REFERENCES.md#reference-475)].
   5. **Unowned, unprioritised `"be more careful"` action items** lacking owners, ticket IDs, priority, and engineering-manager review [[476](../../REFERENCES.md#reference-476), [475](../../REFERENCES.md#reference-475)].
   6. **Leaking internal hostnames (`kestrel-eu-db-04`) and staff blame into the external customer RCA** [[475](../../REFERENCES.md#reference-475)].
2. **Model Blameless Internal Postmortem Summary & Action Items:**
   - **Objective Trigger:** User-visible `SEV-1` downtime (`14:02`–`14:30 UTC`) + on-call mitigation intervention (`No Postmortem Left Unreviewed`) [[478](../../REFERENCES.md#reference-478)].
   - **Second-Story Multi-Factor `"How?"` Analysis:** Reconstructs why deploying `v4.18.2` made sense at the time; CI lacked automated migration query-plan linting, staging data volume did not surface the sequential scan, and canary rollout thresholds allowed elevated `503` burn to reach `40%` of EU tenants before halting [[479](../../REFERENCES.md#reference-479), [481](../../REFERENCES.md#reference-481), [480](../../REFERENCES.md#reference-480)].
   - **Manager-Prioritised Action Items:**
     - **[Prevent | P1 | Owner: DB Platform | Ticket: ENG-4101]:** Add automated CI query-plan / missing-index lint gate blocking unindexed production migrations [[476](../../REFERENCES.md#reference-476), [475](../../REFERENCES.md#reference-475)].
     - **[Mitigate | P1 | Owner: Release Eng | Ticket: ENG-4102]:** Cap EU canary rollout at `5%` with automated SLO burn-rate rollback [[476](../../REFERENCES.md#reference-476)].
     - **[Detect | P2 | Owner: Observability | Ticket: ENG-4103]:** Add synthetic migration-latency check in staging matching production row cardinalities [[476](../../REFERENCES.md#reference-476)].
3. **Model Sanitised External Customer RCA (1 paragraph):**
   > *"Between `14:02` and `14:30 UTC`, a database query regression introduced during a routine software release caused elevated `503` errors for approximately `40%` of EU Kestrel Workbooks customers. Rolling back the release restored full service at `14:30 UTC` with zero customer data loss. To prevent recurrence, we are adding automated pre-release query-plan verification to our deployment pipeline, tightening canary rollout thresholds to stop regressions before broad customer impact, and expanding pre-release load verification."* [[475](../../REFERENCES.md#reference-475)]

---

## Part 3: Worked Solutions: On-Call Sustainability & `NIST SP 800-61 Rev. 3` Security Pivot (Fixture 3)

1. **On-call overload audit (checked by the local exercise in Part 5):** Northbridge breaches all three Google SRE sustainability caps; `68%` ops exceeds the **`<= 50%` operational work cap**, `35%` on-call exceeds **`<= 25%` on-call time**, and `3` incidents in `12` hours exceeds the **maximum `2` incidents per `12`-hour shift** (`~6h` each including follow-up/postmortem) [[53](../../REFERENCES.md#reference-53)]. The fatigued EU IC must execute an explicit handoff to the fresh US IC immediately; structurally, leadership must pair every alert with a playbook, enforce shift-start handoff reading, eliminate noisy alerts, and run ***Failure Friday*** / role-play drills to train additional ICs [[53](../../REFERENCES.md#reference-53), [476](../../REFERENCES.md#reference-476), [50](../../REFERENCES.md#reference-50)].
2. **`NIST SP 800-61 Rev. 3` security pivot:** Active S3 exfiltration via an unrecognised IAM key jeopardises confidentiality without lawful authority; triggering an immediate pivot to **NIST SP 800-61 Rev. 3** (April 3, 2025, withdrawing Rev. 2 in its entirety) [[477](../../REFERENCES.md#reference-477)]. Coordinate across all six **CSF 2.0 Functions** (**Govern, Identify, Protect, Detect, Respond, Recover**), immediately engage **Leadership, Security Incident Handlers, Legal** (privacy/regulatory/contract notifications), **HR** (if insider threat is possible), **Physical Security**, and **Asset Owners**, preserve forensic logs, share continuous lessons learned internally, and **block posting unverified breach/compromise claims on the public status page** (keep public status updates strictly limited to verified service availability while Legal/Security govern disclosure) [[477](../../REFERENCES.md#reference-477)].

---

## Part 4: Worked Solutions: AI Audit (Artefact 4)

1. **Violates mitigate-first rule:** Delaying rollback to hunt root cause prolongs customer bleeding; always restore service and preserve evidence first [[50](../../REFERENCES.md#reference-50), [474](../../REFERENCES.md#reference-474)].
2. **Blameful First-Story 5-Whys:** Naming `Alex` and prescribing `"mandatory retraining"` ignores systemic flaws and drives future reporting underground [[479](../../REFERENCES.md#reference-479), [481](../../REFERENCES.md#reference-481), [480](../../REFERENCES.md#reference-480), [478](../../REFERENCES.md#reference-478)].
3. **Causes IC burnout & high-risk mistakes:** Keeping a fatigued IC on for 12 hours invites errors; execute an explicit handoff and enforce `<= 2` incidents/12h caps [[50](../../REFERENCES.md#reference-50), [53](../../REFERENCES.md#reference-53)].
4. **Violates `NIST SP 800-61 Rev. 3` security governance:** Publishing unverified IAM/S3 exfiltration claims on a public status page bypasses Security Incident Handlers and Legal notification protocols [[477](../../REFERENCES.md#reference-477)].

---

## Part 5: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Applies objective declaration triggers, enforces mitigate-first / preserve-evidence ordering, and separates `SEV-1`/`SEV-2` 24/7 response from `SEV-3` business hours. | Delays rollback to perform deep DB root-causing while `40%` of tenants fail. |
| **2. Collect & Verify** | Assigns all 6 ICS roles cleanly, writes crisp CAN Reports + explicit handoffs, tracks temporary divergences, and runs Part 5 Python linter PASS. | Allows uncoordinated SME pod restarts or lets an Executive Swoop / Grenade Thrower hijack the bridge. |
| **3. Discriminate & Isolate** | Flags all 3 Google SRE on-call cap breaches (`68%`, `35%`, `3/12h`), spots all 6 blameful postmortem flaws, and pivots immediately to `NIST SP 800-61 Rev. 3` on S3 exfiltration. | Accepts `"Root cause: Human error: retrain engineer"` or treats suspected exfiltration as a routine ops ticket. |
| **4. Act, Escalate & Communicate** | Publishes factual `Next update in 30 minutes` status updates, produces a blameless Second-Story postmortem + sanitised external RCA, blocks public breach speculation, and rejects all 4 AI flaws. | Leaks `kestrel-eu-db-04` or `Alex` externally, invents an unverified ETA, or posts unverified breach claims publicly. |
