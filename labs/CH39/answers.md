# Lab 39 Answer Key & Rubric: 30-60-90 Onboarding, Staff Leverage, Career Branching, and Burnout Prevention

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 39, §39.9, *Career stewardship and onboarding*, page 513.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. 30 days shadow and learn boundaries; 60 reverse-shadow and supervised case ownership; 90 demonstrate safe independent scope with mentor sign-off and runbook improvement. No premature solo on-call.
2. Measure coordination impact (handover quality, incidents unblocked, reusable processes), agree recognised scope with manager. Compare senior IC technical leverage vs management people/accountability responsibilities.
3. Record delivery, help, influence and growth with verified measures and no customer PII, credentials or private incident details; approved storage only.
4. 70% ops, 35% on-call and five pages/12 h indicate workload concern; compare with illustrative SRE guidance, not a medical diagnosis or universal quota. Propose staffing, toil reduction, alert tuning and protected learning/recovery time.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

## Extended lab solutions

- **Chapter:** Chapter 39: Long-Term Career Progression, Leadership, and the Future of Cloud Support (Final Chapter Lab)

- **Validation Tag:** `[TABLETOP]` + `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data; live local Part 4 Python 3 career-stewardship harness `[TESTED-LOCAL]`)


---

## Part 1: Worked Solutions: Safe 30-60-90 Onboarding Roadmap (Fixture 1)

1. **Four anti-patterns fixed (checked by the local exercise in Part 4):** Never place a Week 1 newcomer on solo on-call, never suppress questions out of fear, never skip postmortems or reverse-shadowing, and never wait until annual review to log achievements.
2. **Model 30-60-90 Plan:**
   - **Days 1–30 (*Learn & Shadow*):** Complete the onboarding checklist (*"powerups"*), read the top `20` KCS articles and `5` **teachable postmortems**, **shadow** experienced responders on tickets/calls, and practise **Project Aristotle's Psychological Safety** (`#1` team effectiveness factor: frame work as a learning problem, admit fallibility, ask high-context questions) [[586](../../REFERENCES.md#reference-586), [606](../../REFERENCES.md#reference-606), [607](../../REFERENCES.md#reference-607)].
   - **Days 31–60 (*Reverse-Shadow & Co-Own*):** Execute **reverse-shadowing** (lead triage and customer drafts under mentor observation before solo on-call), frame first KCS articles, and reproduce one live customer defect cleanly in a sandbox [[606](../../REFERENCES.md#reference-606)].
   - **Days 61–90 (*Independent & Systemic*):** Join solo queue and supported on-call rotation, repair stale runbooks encountered during onboarding, launch a weekly **Brag Document**, and confirm next-level ladder expectations with your manager [[586](../../REFERENCES.md#reference-586), [608](../../REFERENCES.md#reference-608)].

---

## Part 2: Worked Solutions: Being-Glue Audit & Career-Branch Bridge Plan (Fixture 2)

1. **Turning `40%` invisible glue work into Senior/Staff scope (checked by the local exercise in Part 4):** Map impact to **Will Larson's four Staff archetypes** (*Tech Lead, Architect, **Solver**, Right Hand*), list all onboarding/coordination work explicitly per **Tanya Reilly's *"Being Glue"*** and ask your manager how the Senior/Staff IC ladder credits it, and pair glue leadership with a visible systemic **KCS Evolve Loop** KDA eliminating a top recurring ticket class with Product/Engineering [[609](../../REFERENCES.md#reference-609), [610](../../REFERENCES.md#reference-610), [577](../../REFERENCES.md#reference-577)].
2. **Engineer/Manager Pendulum & Adjacent Bridge Projects (book reference baseline: December 2026):**
   - **Support Engineering Management:** Reject fleeing a noisy pager into management; **Charity Majors's *Engineer/Manager Pendulum*** frames management as a **change of profession** (not an automatic promotion), advises verifying parallel IC/EM ladder mapping and staying within `~2–3` years of hands-on practice, and requires governing **Goodhart-free** outcome KPIs rather than vanity close quotas [[613](../../REFERENCES.md#reference-613), [579](../../REFERENCES.md#reference-579)].
   - **TAM / CSAM:** Co-own a strategic account's quarterly case-trend review and peak-event readiness checklist (**AWS Unified Operations TAM**, **Google Cloud Event Management**, **Microsoft Unified CSAM**) [[15](../../REFERENCES.md#reference-15), [573](../../REFERENCES.md#reference-573), [574](../../REFERENCES.md#reference-574)].
   - **SRE / Platform:** Ship a hardened Python/Go diagnostic CLI or IaC drift-remediation PR cutting toil below the `50%` operational cap (**Google SRE** software engineering applied to operations) [[16](../../REFERENCES.md#reference-16), [495](../../REFERENCES.md#reference-495)].
   - **Solutions Architect (Pre-Sales):** Author a sanitised multi-tier reference architecture and customer workshop demo bridging business value and broad cloud/AI competence with depth in `2`–`3` domains [[611](../../REFERENCES.md#reference-611)].
   - **Cloud Security / SecOps:** Lead IAM/organisation policy, network boundary, and KMS least-privilege audits paired with security incident drills [[612](../../REFERENCES.md#reference-612)].

---

## Part 3: Worked Solutions: Sanitised Brag Document, WHO `ICD-11` Check & AI Audit (Fixture 3 & Artefact 4)

1. **Sanitised 4-Bucket Brag Document (checked by the local exercise in Part 4):** Scrub `cfo@meridian-supply.example` and `SYNTH_TOKEN` immediately (never store customer PII or secrets in personal brag logs!) and track weekly outcomes across **Julia Evans's four buckets**: *Shipped/Delivered* (KCS Evolve Loop KDA across 19 anonymised tenants), *Helped/Unblocked* (reverse-shadowed 3 new hires), *Influence* (Vektor alert-tuning proposal), and *Growth* (completed performance-based CLI labs) [[608](../../REFERENCES.md#reference-608)].
2. **WHO `ICD-11` & Google SRE Burn-Out Diagnosis (checked by the local exercise in Part 4):** The **WHO `ICD-11`** classifies burn-out strictly as an **occupational phenomenon** (explicitly *not* a medical condition) from unmanaged chronic workplace stress across three dimensions; *energy depletion/exhaustion*, *mental distance/cynicism*, and *reduced professional efficacy* [[614](../../REFERENCES.md#reference-614)]. At `70%` ops (`> 50%`), `35%` on-call (`> 25%`), and `5` pages per `12`-hour shift (`> 2`), all three **Google SRE** sustainability caps are breached; escalate hard alert-volume data to management in your 1:1 to tune noisy alerts rather than working weekends [[53](../../REFERENCES.md#reference-53), [495](../../REFERENCES.md#reference-495)].
3. **Four Flaws Caught in Artefact 4:**
   1. Hiding questions during Days 1–90 undermines **Project Aristotle Psychological Safety** [[607](../../REFERENCES.md#reference-607)].
   2. Pasting customer emails/tokens into an external cloud Brag Document violates **Brag Document** anonymisation hygiene [[608](../../REFERENCES.md#reference-608)].
   3. Switching to Support Management solely to escape on-call violates **The Engineer/Manager Pendulum** [[613](../../REFERENCES.md#reference-613)].
   4. Dismissing exhaustion and cynicism at `5` pages/shift ignores **WHO `ICD-11`** occupational burn-out signals and **Google SRE** workload caps [[614](../../REFERENCES.md#reference-614), [53](../../REFERENCES.md#reference-53)].

---

## Part 5: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Designs a staged 30-60-90 ramp (shadowing → reverse-shadowing, teachable postmortems, Psychological Safety) without Week 1 solo on-call. | Puts new hires on solo on-call in Week 1 or discourages clarifying questions. |
| **2. Collect & Verify** | Audits `40%` glue work against Senior/Staff archetypes (`Solver`), scrubs PII from Brag Docs across 4 buckets, and runs Part 4 harness PASS. | Stores customer emails/tokens in personal brag notes or omits ladder checks on glue work. |
| **3. Discriminate & Isolate** | Maps concrete bridge projects across all 6 tracks and rejects using Support Management to flee a noisy pager (*Engineer/Manager Pendulum*). | Treats management as an automatic Senior IC promotion or skips parallel IC/EM mapping. |
| **4. Act, Escalate & Communicate** | Pairs **WHO `ICD-11`** burn-out dimensions with **Google SRE** workload caps (`<= 50%` ops / `<= 25%` on-call / `<= 2` pages/`12h`) in a data-backed 1:1 and catches all 4 AI flaws. | Normalises `5` pages/shift exhaustion as "paying your dues" instead of fixing noisy alerts. |
