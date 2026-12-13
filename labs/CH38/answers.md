# Lab 38 Answer Key & Rubric: X-Y-Z Resumes, Zero-Leak Portfolios, Certifications, and Structured Interviews

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 38, §38.9, *Portfolio and interview readiness*, page 500.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. Rewrite duty statements using action, scope and outcome; use verified metrics only, otherwise qualitative outcomes or marked placeholders. Never invent savings or availability.
2. Treat exposed credential history as incident: revoke/rotate and follow approved history remediation; use synthetic logs, code and screenshots, no employer/private customer assets.
3. Pick one relevant cloud credential and one synthetic support project, set monthly study/practice milestones, check official current exam requirements before booking.
4. Use evidence-driven technical hypothesis/test/escalation and STAR behavioural structure; ask about paging load, ownership, escalation, mentorship and psychological safety.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

## Extended lab solutions

- **Chapter:** Chapter 38: Building a Cloud Support Career: Portfolios, Certifications, and Growth Tracks

- **Validation Tag:** `[TABLETOP]` + `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data; live local Part 5 Python 3 career-readiness harness `[TESTED-LOCAL]`)


---

## Part 1: Worked Solutions: X-Y-Z Resume & Portfolio Remediation (Fixture 1)

1. **Model Honest X-Y-Z Resume Bullets (checked by the local exercise in Part 5):** Replace passive duties with **"Accomplished `[X]`, as measured by `[Y]`, by doing `[Z]`"** aligned to 2026 AWS Cloud Support Engineer qualifications (OSI/TCP/SSL/DNS/BGP, Linux/Windows, `24×7` incidents, customer communication, AI workflows) [[596](../../REFERENCES.md#reference-596), [595](../../REFERENCES.md#reference-595)]:
   - *"Reduced recurring branch VPN and firewall escalation handoffs across `45` sites, cutting median triage time from `4` hours to `35` minutes, by standardising TCP/DNS/TLS packet-capture checklists."*
   - *"Accelerated Tier-2 Linux and authentication incident resolution across `~120` monthly production tickets, eliminating `18` repeat ticket classes, by authoring KCS runbooks and validating AI-assisted log summaries with read-only checks."*
2. **Six Portfolio Remediation Steps (checked by the local exercise in Part 5):**
   - **Rotate credentials first, then scrub Git history:** Deleting `AKIA_SYNTH_PORTFOLIO` in commit `#2` leaves it exposed in commit `#1`; rotate/revoke immediately and purge history [[487](../../REFERENCES.md#reference-487)].
   - **Enable GitHub user-level secret scanning Push Protection** and curate a username-matched **GitHub Profile `README.md`** pinning four clean repositories [[598](../../REFERENCES.md#reference-598)].
   - **Eliminate NDA/PII leaks:** Remove `employer-prod-firewall.conf` and `customer-ticket-4412.png`, replacing them with 100%-synthetic `.example` / `SYNTH_*` postmortems and runbooks [[48](../../REFERENCES.md#reference-48)].
   - **Build hands-on proof ("from certified to hired"):** Complete a structured build such as the 16-step **Cloud Resume Challenge** (2026 Edition: static site, DNS/HTTPS/CDN, serverless API, IaC, CI/CD, and a 3-bug break/fix write-up) alongside a hardened `--dry-run`/timeout/`ShellCheck` diagnostic script [[597](../../REFERENCES.md#reference-597)].

---

## Part 2: Worked Solutions: Six-Month Certification Roadmap (Fixture 1)

1. **High-ROI Roadmap (book reference baseline: December 2026; always check live vendor exam guides before booking):**
   - **Cloud Vendor Role Alignment:** Replace retired `SOA-C02` with **`AWS Certified CloudOps Engineer - Associate (SOA-C03)`** (launched Sept 30, 2025; `130` min, `65` Qs, `$150` USD, `3`-year validity via `50%` voucher / `DevOps Pro` / `1`-yr Skill Builder maintenance; explicitly targets Cloud Support Engineer) or pair with **`SAA`** [[599](../../REFERENCES.md#reference-599)]; for Azure tracks, choose **`AZ-104`** (broad admin) or **`AZ-700`** (networking, updated July 29, 2026) with **free annual open-book online renewal** within a `6`-month window [[600](../../REFERENCES.md#reference-600)]; for GCP tracks, choose **`Associate Cloud Engineer`** (`2h`, `$125`, `3`-yr; `$75` renewal exam or Google Skills) or **`Professional Cloud DevOps Engineer`** (`2h`, `$200`, `2`-yr) [[601](../../REFERENCES.md#reference-601)].
   - **Performance-Based Live CLI Proof:** Pair your cloud-vendor badge with **`CNCF CKA`** (`$445` incl. `1` free retake, `2`-yr CARE validity; **Troubleshooting = `30%`** largest domain!) and/or **`Linux Foundation LFCS`** (`$445`, `2h` CLI, `2` simulator attempts + `1` free retake) / **`Red Hat RHCSA (EX200)`** [[602](../../REFERENCES.md#reference-602), [603](../../REFERENCES.md#reference-603)]. Add **`CompTIA Network+ (N10-009)`** (`720/900`) or **`Security+ (SY0-701 / V8)`** (V7 retiring June 11, 2027 English) only if foundational networking/security gaps remain [[604](../../REFERENCES.md#reference-604)].

---

## Part 3: Worked Solutions: Structured Interviews & Two-Way Vetting (Fixture 2)

1. **Prompt 1 (Vektor `502` Hypothetical: Google re:Work RRK & Problem Solving):** Clarify blast radius first (one route vs. all regions? recent rollout? exact error rate?), propose three competing hypotheses (load-balancer target health/idle timeout vs. upstream pod `OOMKilled`/CPU throttling vs. downstream DB pool exhaustion), and pick low-risk read-only checks (`curl -v`, LB health API, pod events/`logs --previous`, DB metrics) aloud [[605](../../REFERENCES.md#reference-605)].
2. **Prompt 2 (Kestrel De-Escalation `STAR`: Amazon Leadership Principles):** Open with an **X-Y-Z** headline, state `Situation` and `Task` crisply, detail personal `"I"` diagnostic and BLUF/cadence `Action` decisions (no invented ETAs), and close with quantified `Result` + sanitised KCS runbook prevention (zero brain teasers!) [[595](../../REFERENCES.md#reference-595), [596](../../REFERENCES.md#reference-596)].
3. **Prompt 3 (Honest Unknown-Handling):** Never bluff; state the underlying concept (backend health-probe TLS verification/logging) and say candidly: *"I do not have that exact `gcloud` flag memorised; I would verify it with `--help` or official Cloud Load Balancing documentation before running it."* [[605](../../REFERENCES.md#reference-605)].
4. **Four Two-Way Hiring-Manager Questions:** Ask about (1) **on-call rotation cadence, pages per shift, and protected engineering time** [[53](../../REFERENCES.md#reference-53)], (2) **blameless postmortem culture and support-to-engineering ownership** [[478](../../REFERENCES.md#reference-478)], (3) 90-day and 1-year outcome success criteria [[595](../../REFERENCES.md#reference-595)], and (4) sandbox/training support [[605](../../REFERENCES.md#reference-605)].

---

## Part 4: Worked Solutions: Auditing the Flawed AI Career Advice (Artefact 3)

1. **Four Flaws Caught in Artefact 3:**
   1. Fabricating a `95%` downtime metric fails `STAR` behavioural follow-up probing; use honest scope/turnaround X-Y-Z figures [[596](../../REFERENCES.md#reference-596), [595](../../REFERENCES.md#reference-595)].
   2. Uploading real employer firewall configs and customer tickets to public GitHub breaches NDAs, privacy rules, and secret-scanning hygiene [[598](../../REFERENCES.md#reference-598), [487](../../REFERENCES.md#reference-487), [48](../../REFERENCES.md#reference-48)].
   3. Studying retired **`SOA-C02`** dumps and brain teasers wastes months; target **`SOA-C03`** (`CloudOps`) + performance-based CLI practice (`CKA`/`LFCS`) and structured interviews (zero brain teasers) [[599](../../REFERENCES.md#reference-599), [602](../../REFERENCES.md#reference-602), [595](../../REFERENCES.md#reference-595)].
   4. Bluffing forgotten CLI flags fails **Google re:Work** structured Problem Solving rubrics; candid verification beats guessing every time [[605](../../REFERENCES.md#reference-605)].

---

## Part 5: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Converts passive IT duties into honest **X-Y-Z** bullets aligned to 2026 CSE qualifications without inventing metrics. | Leaves duty-only bullets or fabricates unverified percentages. |
| **2. Collect & Verify** | Rotates exposed keys before Git history cleanup, enables **Push Protection**, curates a Profile `README.md` + Cloud Resume Challenge, and runs Part 5 harness PASS. | Leaves `AKIA_SYNTH_PORTFOLIO` in commit `#1` or uploads real employer/customer artefacts. |
| **3. Discriminate & Isolate** | Replaces retired `SOA-C02` with `SOA-C03` / `AZ-104` / `ACE` paired with performance-based CLI exams (`CKA` `30%` Troubleshooting, `LFCS`, `RHCSA EX200`). | Stacks entry-level multiple-choice exams with zero hands-on CLI or break/fix proof. |
| **4. Act, Escalate & Communicate** | Executes clarify-first hypothetical `502` triage, concise `"I"`-focused `STAR` stories, candid unknown-handling, two-way on-call/postmortem vetting, and catches all 4 AI flaws. | Jumps straight to reboots, bluffs forgotten CLI flags, or skips vetting on-call sustainability. |
