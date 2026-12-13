# Lab 36 Answer Key & Rubric: KCS v6 Governance, Diátaxis, Docs-as-Code Runbooks, and PKM Privacy

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 36, §36.8, *Knowledge and runbook quality*, page 474.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. Rewrite issue/environment/resolution/cause with synthetic generic details, verified cause or pending status, validation step and audience controls; do not publish customer identifiers or internal links.
2. Separate explanation (why), reference (facts), how-to (operational steps) and tutorial (guided learning); use links rather than copy stale content.
3. Start with service/alert and exact telemetry source, labels and read-only checks, expected healthy result and clear escalation/rollback boundary; version and test in staging.
4. Remove synthetic PII/secret examples from the proposed publishable note, use approved storage, ownership, review date, version control and link/command validation.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

## Extended lab solutions

- **Chapter:** Chapter 36: Knowledge Management, KCS Content Standards, and Operational Runbook Engineering (Opening Chapter of Part VIII)

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` + `[TABLETOP]` (`$0` cost, 100% synthetic data; live local Part 4 Python 3 KM/Docs-as-Code harness `[TESTED-LOCAL]`)


---

## Part 1: Worked Solutions: KCS v6 Content Standard Audit & Rewrite (Fixture 1)

1. **Six KCS defects caught in `fixture_01` (checked by the local exercise in Part 4):**
   - Exposes customer email (`cfo@meridian-supply.example`) and tenant UUID (`11111111-...`), violating **KCS `Technique 5.1`** (reusable experience only; zero customer-specific or proprietary data) and **Appendix D** incident-vs.-KB boundaries [[582](../../REFERENCES.md#reference-582), [583](../../REFERENCES.md#reference-583)].
   - Exposes internal Jira URL (`https://jira.internal/browse/ENG-4812`) under `Public` `Audience` (`Technique 5.2`) [[524](../../REFERENCES.md#reference-524)].
   - Omits required `Environment` and `Cause` (+ cause-verification test) sections (`Technique 5.1`) [[582](../../REFERENCES.md#reference-582)].
   - Violates **KCS `Technique 7.1` Licensing Model**: a `KCS Contributor` (`KCS II`) creates/validates `Internal` articles and *flags* (never directly edits/publishes) `External` (`Partners`/`Customer`/`Public`) articles; requiring an exam-verified **`KCS Publisher` (`KCS III`)** (licenses are revocable upon repeated violations) [[583](../../REFERENCES.md#reference-583)].
2. **Model Clean KCS v6 Article (`<= 1` page; Confidence: `Validated`; Audience: `Public`; Publisher: `KCS III`):**
   - **Issue:** Users receive Microsoft Entra ID error `AADSTS50105` during SAML SSO sign-in.
   - **Environment:** Kestrel Workbooks SAML 2.0 SSO integrated with Microsoft Entra ID.
   - **Resolution:** 1. Open **Microsoft Entra ID → Enterprise Applications → Kestrel Workbooks → Users and groups**. 2. Assign the user or their security group to the application. 3. Retry sign-in.
   - **Cause:** *Assignment required* is enabled on the Entra ID Enterprise Application and the user is not a member of an assigned group (*Verification test:* check Entra sign-in logs for `AADSTS50105`).
   Applies **KCS Solve Loop** (*Capture, Structure, Reuse, Improve* across `65%`–`90%` issue redundancy; *"Search early, search often"*; *"Reuse is review"*; *"Flag it or fix it"*), restorable **`Archived`** lifecycle state, and non-punitive random-sampled **Content Standard Checklist** (`PAR` / Evolve Loop Value & Health Indicators) coaching [[44](../../REFERENCES.md#reference-44), [524](../../REFERENCES.md#reference-524), [584](../../REFERENCES.md#reference-584), [577](../../REFERENCES.md#reference-577)].

---

## Part 2: Worked Solutions: Diátaxis Split & Docs-as-Code 3 AM Runbook (Fixture 2)

1. **Diátaxis Four-Quadrant Split:** Move the 2021 VPC design history into **Explanation** (*Cognition + Study*), the port/CIDR table into **Reference** (*Cognition + Work*), and the 3 AM incident steps into a concise **How-to Guide** (*Action + Work*: explicitly where troubleshooting guides and operational runbooks live, separate from single-path beginner **Tutorials**), written in crisp active voice [[585](../../REFERENCES.md#reference-585), [564](../../REFERENCES.md#reference-564)].
2. **Model 3 AM Docs-as-Code Runbook & CI Linting (checked by the local exercise in Part 4):**
   - **Entry point & context first (**PagerDuty**):** One short service entry point (`Northbridge Customs API`), owner (`#sre-customs`), exact Prometheus/Loki data source & `namespace="customs-prod"` label names, and links to `./vpc-reference.md` and `./vpc-explanation.md` [[587](../../REFERENCES.md#reference-587)].
   - **Safe tested procedure:** Replace the dangerous unscoped `kubectl delete pod --all --force` with read-only diagnostics (`kubectl -n customs-prod get pods`), explicit **Expected healthy output**, scoped rolling restart (`kubectl -n customs-prod rollout restart deploy/customs-api`), and **If this step fails** escalation branch (keeping any AI SRE agent read-only first) [[587](../../REFERENCES.md#reference-587)].
   - **Living maintenance & Docs-as-Code CI:** Update the playbook immediately whenever a page fires (**Google SRE Workbook Ch. 8**) and feed lessons into curated **teachable postmortems** & on-call learning checklists (**Google SRE Ch. 28**) [[476](../../REFERENCES.md#reference-476), [586](../../REFERENCES.md#reference-586)]. Store in Git (**Write the Docs**) with `CODEOWNERS` PR review and CI gating via **`markdownlint`** (catches `H2 → H4` skipped heading), **`Vale`** (syntax-aware Go prose linter catching *"simply"*/*"obviously"* while skipping code blocks), **`lychee`** (catches dead `./old-ports-2021.md` link), and `mkdocs build --strict` [[588](../../REFERENCES.md#reference-588), [589](../../REFERENCES.md#reference-589), [590](../../REFERENCES.md#reference-590)].

---

## Part 3: Worked Solutions: PKM Shadow-IT Hygiene & AI Audit (Fixture 3 & Artefact 4)

1. **Sanitised PKM Notebook (checked by the local exercise in Part 4):** Purge AWS account ID `123456789012`, `SYNTH_LIVE_TOKEN`, and the customer CSV row (`cfo@meridian-supply.example`) immediately; unsanctioned personal note apps bypass corporate patching, backups, DLP/CASB, and GDPR/HIPAA/PCI controls (`IBM` notes `56%` of organisations observe sensitive data uploaded to unauthorised SaaS) [[591](../../REFERENCES.md#reference-591), [48](../../REFERENCES.md#reference-48)]. Retain *only* generic sanitised command patterns (`jq`, `ss -tulpn`).
2. **Four Flaws Caught in Artefact 4:**
   1. Auto-publishing raw tickets without PII scrubbing or `KCS III` Publisher review leaks customer data and breaks KCS Licensing (`Technique 5.1`, `7.1`) [[582](../../REFERENCES.md#reference-582), [583](../../REFERENCES.md#reference-583)].
   2. Tying bonuses to a 95% monthly AQI percentage turns **Content Standard Checklist** coaching into a punitive quota (`Technique 5.10`) [[584](../../REFERENCES.md#reference-584)].
   3. Keeping VPC essays inline with untested unscoped `kubectl delete pod --all --force` breaks **Diátaxis** and 3 AM runbook safety [[585](../../REFERENCES.md#reference-585), [587](../../REFERENCES.md#reference-587)].
   4. Syncing customer account IDs/payloads into personal note apps creates **Shadow IT** compliance leaks [[591](../../REFERENCES.md#reference-591), [48](../../REFERENCES.md#reference-48)].

---

## Part 5: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Applies KCS v6 Solve Loop (*Capture, Structure, Reuse, Improve*) in the workflow and separates reusable KB knowledge from incident data. | Treats documentation as a separate Friday-afternoon chore or copies raw ticket PII into the KB. |
| **2. Collect & Verify** | Enforces KCS Article State (`WIP` → `Validated` → restorable `Archived`), `KCS III` External licensing, and non-punitive Content Standard coaching; runs Part 4 harness PASS. | Lets a `KCS II` Contributor publish directly to `Public` or weaponises AQI scores as a bonus quota. |
| **3. Discriminate & Isolate** | Splits bloated wikis cleanly across Diátaxis quadrants and configures `markdownlint`, `Vale`, `lychee`, and `CODEOWNERS` to stop rot before merge. | Mixes 1,800-word architecture essays inline with 3 AM restart commands or ignores broken links. |
| **4. Act, Escalate & Communicate** | Replaces unscoped destructive `kubectl` commands with tested read-only checks + failure branches, scrubs Shadow-IT PKM leaks, and catches all 4 AI flaws. | Leaves `kubectl delete pod --all --force` in a playbook or stores customer account IDs in personal note apps. |
