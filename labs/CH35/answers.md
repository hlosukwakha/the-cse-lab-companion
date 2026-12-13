# Lab 35 Answer Key & Rubric: MRE Bug Escalations, BLUF Executive Briefs, PM VoC Synthesis, and Goodhart's Law KPI Audits

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 35, §35.8, *Cross-functional escalation*, page 461.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. Minimal reproduction: affected exporter v4.3.1, synthetic UTF-8 BOM CSV with blank currency cell, exact steps and expected vs actual output, request ID and affected scope. Separate confirmed repro from speculation.
2. Meridian's 14 EU finance users cannot export CSVs on v4.3.1; renewal/QBR risk. BOM-removal workaround available; Sustaining Engineering owns ENG-4812. Request pre-QBR hotfix vs Tuesday release decision by 16:00 UTC; next update 17:00 UTC. All figures synthetic.
3. Fixture rollup 47 tickets, 19 tenants, $1.8M ARR and 38 support hours/60 days; deduplicate tenants and quantify webhook delivery pain, evidence and desired outcome, not a feature promise.
4. Avoid handle-time/close-count bonus in isolation; segment by complexity and combine reopen rate, CSAT, human response time, resolution quality and knowledge reuse.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

## Extended lab solutions

- **Chapter:** Chapter 35: Working with Engineering, Product, TAMs, and Executive Stakeholders (Final Chapter of Part VII)

- **Validation Tag:** `[TABLETOP]` + `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data; live local Part 5 Python 3 stakeholder harness `[TESTED-LOCAL]`)


---

## Part 1: Worked Solutions: Engineering MRE vs. BLUF Executive Brief (Fixture 1)

1. **Model MRE Engineering Bug Escalation (`ENG-4812`, checked by the local exercise in Part 5):**
   - **Summary:** `[Export] UTF-8 BOM CSV export throws HTTP 500 NullPointerException on empty currency cell (v4.3.1)`
   - **Minimal, Complete, Reproducible Steps (copyable text: never PNG screenshots!):** Paste the exact 3-row UTF-8 BOM CSV tested fresh in staging, exact `v4.3.1` build, UTC `10:42` + `trace_id=trc-9f2a4c`, expected `200 OK` vs. actual `500 NullPointerException`, hypotheses ruled out (auth, tenant quota, file size), active workaround (export UTF-8 without BOM), and quantified impact (`Meridian Supply`, `$420k` ARR, `14` EU finance users, QBR in `10` days) [[575](../../REFERENCES.md#reference-575), [576](../../REFERENCES.md#reference-576)]. Remember Atlassian's warning that raw Jira priority alone is not a reliable proxy for systemic engineering severity [[576](../../REFERENCES.md#reference-576)].
2. **Model `<= 150`-Word BLUF Executive Brief (checked by the local exercise in Part 5):**
   > *"**Business Impact:** Strategic renewal account Meridian Supply (`$420k` ARR; QBR in 10 days) has `14` EU finance users unable to export UTF-8 BOM CSVs. **Scope:** Isolated to `v4.3.1` CSV exporter when a currency cell is blank (`1` tenant). **Status:** BOM-removal workaround is live today; Sustaining Engineering accepted our minimal repro as `ENG-4812`. **Decision Needed:** Confirm by `16:00 UTC` whether `ENG-4812` qualifies for a pre-QBR hotfix or rides Tuesday's release. **Next Checkpoint:** `17:00 UTC` (`18:00 CET`)."*
   Applies **BLUF** decision-first ordering with zero stack traces, zero team blame, and zero customer-leaked Jira speculation [[562](../../REFERENCES.md#reference-562), [576](../../REFERENCES.md#reference-576)].
3. **Enterprise Cloud Support Ecosystem & Peak-Event Lead Times (book reference baseline: December 2026):** Coordinate proactively via **AWS Unified Operations Team** (7 roles: TAM, DSE, SBAS, IME, Migrations & Events, CIRT, SSE) + **AWS Countdown** (which replaced legacy Infrastructure Event Management [`IEM`]; request quota increases `>= 2` weeks ahead), **Google Cloud Premium Support TAM + Event Management** (`30`-day lead time, `45`-day max monitoring before custom plan, Preparation/Execution/Analysis + blameless retrospective), **Microsoft Unified CSAM** (business outcomes, Proactive Accelerators, narrow event-window blueprints, Services Hub cross-SR visibility), and **CSI Intelligent Swarming** (eliminating over-the-wall silos) [[15](../../REFERENCES.md#reference-15), [572](../../REFERENCES.md#reference-572), [7](../../REFERENCES.md#reference-7), [573](../../REFERENCES.md#reference-573), [574](../../REFERENCES.md#reference-574), [43](../../REFERENCES.md#reference-43)].

---

## Part 2: Worked Solutions: Quantified PM VoC / KDA Problem Brief (Fixture 2)

1. **Exact KDA Rollup (checked by the local exercise in Part 5):** **`47` tickets** across **`19` enterprise tenants** representing **`$1,800,000` (`$1.8M`) combined ARR** and **`38` support hours** over `60` days.
2. **Model 1-Page PM Problem Brief:** Built from **CSI KCS Solve Loop** ticket linking feeding **Evolve Loop `Technique 5.9` Knowledge Domain Analysis (KDA)** (alongside `Technique 5.11` Self-Service Success as customer engagement, driving up to `50%` deflection and `~10%` root-cause issue reduction) and **Intercom's 4 VoC questions**; (1) *Goal:* deliver reliable billing webhooks through corporate security gateways; (2) *Features used:* Vektor Webhook Subscriptions; (3) *Friction:* fixed `3`-second timeout fails behind enterprise WAF inspection hops; (4) *Impact:* `47` tickets / `19` tenants / `$1.8M` ARR / `38` hours; presenting problem-space options without dictating implementation or promising roadmap dates to customers [[44](../../REFERENCES.md#reference-44), [577](../../REFERENCES.md#reference-577), [578](../../REFERENCES.md#reference-578)].

---

## Part 3: Worked Solutions: Goodhart's Law KPI Critique & Outcome Scorecard (Fixture 2)

1. **Why the `$500` close-count + `20`-article quota proposal backfires (checked by the local exercise in Part 5):**
   - **Goodhart's Law (1975) / Strathern (1997)**; echoed by **DORA**; warns *"When a measure becomes a target, it ceases to be a good measure"* [[579](../../REFERENCES.md#reference-579), [507](../../REFERENCES.md#reference-507)].
   - Bonusing `> 120` closed tickets/month under `4` hours drives premature forced closures (spiking **Reopen Rate**), ticket cherry-picking, and rushed responses; while **Zendesk** explicitly requires **Human FRT** to exclude auto-responders and warns against universal FCR targets across simple vs. complex queues (requiring human re-baselining as AI absorbs simple tickets) [[580](../../REFERENCES.md#reference-580)].
   - **CSI KCS Practice 7 (`Technique 7.3`)** explicitly warns *"Goals placed on activities will corrupt the knowledge base"*; a `20`-article monthly quota floods the KB with low-value duplicate junk [[581](../../REFERENCES.md#reference-581)].
2. **Model Triangulated Outcome Scorecard:** Pair **CSAT**, **Reopen Rate**, **Topic-Segmented FCR**, **Human FRT** (excluding auto-responders), **MRE Engineering Acceptance Rate**, **Cost per Resolution**, and **KCS Value Creation Indicators** (article reuse + Content Standard quality); never quotas on raw activity counts [[580](../../REFERENCES.md#reference-580), [581](../../REFERENCES.md#reference-581)].

---

## Part 4: Worked Solutions: Auditing the Flawed AI Advice (Artefact 3)

1. **Four Flaws Caught in Artefact 3:**
   1. Dumping 18 raw messages + a PNG CSV screenshot violates **MRE** (`Minimal`, `Complete` copyable text) [[575](../../REFERENCES.md#reference-575)].
   2. Promising an unapproved Friday Engineering hotfix and a Q1 Product roadmap date breaks internal/external trust firewalls [[576](../../REFERENCES.md#reference-576), [578](../../REFERENCES.md#reference-578)].
   3. Endorsing a `$500` close-count / `< 4 h` TTR bonus triggers **Goodhart's Law** forced closures and spikes **Reopen Rate** [[579](../../REFERENCES.md#reference-579), [580](../../REFERENCES.md#reference-580)].
   4. Setting a `20`-article KCS quota violates **KCS Technique 7.3** and corrupts the knowledge base [[581](../../REFERENCES.md#reference-581)].

---

## Part 5: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Maps AWS Unified Ops / Countdown (`>= 2w`), GCP TAM / Event Mgmt (`30d`/`45d`), MS CSAM, and CSI Intelligent Swarming accurately. | Treats cloud support as an isolated tier tossing tickets over the wall. |
| **2. Collect & Verify** | Builds a fresh-tested copyable MRE (`ENG-4812`) with `trace_id` & ruled-out hypotheses and runs Part 5 harness PASS (`47` tickets / `19` tenants / `$1.8M` ARR). | Pastes raw 18-message threads or PNG screenshots of CSV/JSON into Jira. |
| **3. Discriminate & Isolate** | Produces distinct Engineering MRE vs. `<= 150`-word BLUF Executive Brief, converts 47 tickets via KDA/VoC, and exposes Goodhart's Law in the bonus plan. | Sends 900-word stack traces to VPs or forwards one-off feature demands to PM. |
| **4. Act, Escalate & Communicate** | Protects internal/external trust firewalls, replaces activity quotas with a triangulated outcome scorecard, and catches all 4 AI flaws cleanly. | Promises unapproved Friday hotfixes/Q1 roadmaps or endorses close-count / article-count quotas. |
