# Lab 30 Answer Key & Rubric: CI/CD Security, OpenGitOps, Progressive Delivery, Feature Flags, and Expand-Migrate-Contract

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 30, §30.8, *CI/CD and GitOps recovery*, page 395.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. v4.1 expects legacy_owner removed by v4.2. Use approved schema-compatible roll-forward or reversible restore plan, then expand/add, migrate/dual-read or write, and contract only after compatibility window.
2. Argo CD self-heal reconciles live state to Git. Review and revert/fix desired Git commit, monitor sync and health; emergency exceptions need explicit incident procedure and reconciliation.
3. Use least permissions, pin third-party actions to reviewed immutable SHAs, avoid interpolating untrusted inputs in shell, use scoped short-lived OIDC identity and protected environments.
4. Canary with defined cohort, error/latency SLO and observation window; abort on threshold breach or missing telemetry, execute approved compatible rollback through GitOps.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

## Extended lab solutions

- **Chapter:** Chapter 30: CI/CD Pipelines, GitOps, and Progressive Delivery (Final Chapter of Part VI)

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` + `[TABLETOP]` (`$0` cost, 100% synthetic data; live local Part 5 Python 3 CI/CD & GitOps harness `[TESTED-LOCAL]`)


---

## Part 1: Worked Solutions: CI/CD Security, OIDC & GitLab CI (Fixture 1)

1. **Five vulnerabilities + OIDC mismatch in `fixture_01` (checked by the local exercise in Part 5):**
   - `permissions: write-all` violates least privilege; default `GITHUB_TOKEN` to `contents: read` [[508](../../REFERENCES.md#reference-508)].
   - `on: pull_request_target` interpolating `${{ github.event.pull_request.title }}` directly into `run:` creates critical **script injection** (`GHSL-2024-274`/`275`) with access to repo secrets, and GitHub restricts `pull_request_target` caches to read-only to stop cache poisoning (also watch `10 GB` cache eviction and `5`-day job limits) [[508](../../REFERENCES.md#reference-508), [505](../../REFERENCES.md#reference-505)].
   - Unpinned `uses: some-org/deploy-helper@main` allows upstream compromise; pin every third-party action to a **full 40-character commit SHA** [[508](../../REFERENCES.md#reference-508)].
   - Static `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY` secrets should be replaced with short-lived per-job **OIDC** tokens (`id-token: write`, plus `repo_property_*` ABAC claims) [[505](../../REFERENCES.md#reference-505), [281](../../REFERENCES.md#reference-281)].
   - **OIDC `403` after `master → main` rename:** Cloud IAM OIDC `issuer`/`subject`/`audience` trust checks are strictly **case-sensitive**; update `repo:vektor/api:ref:refs/heads/master` to `refs/heads/main` (or bind to a protected environment) [[280](../../REFERENCES.md#reference-280), [281](../../REFERENCES.md#reference-281)].
2. **GitLab CI/CD comparison (book reference baseline: December 2026):** GitLab similarly uses **`id_tokens`** OIDC federation and defaults CI variables to **Masked** (`18.3+`), with **Masked and hidden** (`17.6+`/`19.0+`) and **Protected** options; while explicitly warning masking is *not* a guaranteed defence against malicious code (`env`/`printenv`, escaped characters, or local runner `CI_DEBUG_TRACE`) [[509](../../REFERENCES.md#reference-509)].

---

## Part 2: Worked Solutions: Broken Rollbacks, Feature Flags & Expand, Migrate, Contract (Fixture 2)

1. **Why rolling back `v4.2 → v4.1` jumped errors to `100%`:** `v4.2`'s single-step `ALTER TABLE workbooks DROP COLUMN legacy_owner;` broke backward schema compatibility so every rolled-back `v4.1` pod crashed with `UndefinedColumn` (proven live in Part 5) [[515](../../REFERENCES.md#reference-515)]. Halt the broken `v4.1` rollback and **roll forward** with a `v4.2` hotfix; using an **Ops Toggle** kill switch to isolate the faulty code path without redeploying!
2. **Feature Flags & OpenFeature:** Martin Fowler / Pete Hodgson categorise toggles into **Release**, **Experiment**, **Ops**, and **Permissioning** (requiring lifecycle cleanup to control flag debt) [[513](../../REFERENCES.md#reference-513)]. CNCF **OpenFeature** standardises a vendor-neutral Evaluation API and pluggable domain-scoped Providers that gracefully no-op to the caller's default value when unavailable and treat disabled flags as a normal `disabled` reason rather than throwing exceptions (checked by the local exercise in Part 5) [[514](../../REFERENCES.md#reference-514)].
3. **3-Release `Expand, Migrate, Contract` (Parallel Change) Plan [[515](../../REFERENCES.md#reference-515)]:**
   - **Phase 1: Expand (`v4.1.1`):** Add nullable `owner_uuid` alongside `legacy_owner`; deploy dual-write code writing both columns while still reading `legacy_owner` (*rollback to `v4.1` safe*).
   - **Phase 2: Migrate (`v4.2`):** Backfill historical rows, verify parity, switch reads to `owner_uuid` while continuing dual-writes to `legacy_owner` throughout the rollback window (*rollback to `v4.1.1` safe*).
   - **Phase 3: Contract (`v4.3`: strictly after rollback window closes):** Stop writing `legacy_owner`, then drop `legacy_owner` in a standalone final migration.

---

## Part 3: Worked Solutions: OpenGitOps, Progressive Delivery & DORA Metrics (Fixture 3)

1. **GitOps reconciliation & Argo CD (`fixture_03`):** **OpenGitOps v1.0.0** defines desired state as **Declarative, Versioned and Immutable, Pulled Automatically, and Continuously Reconciled**, eliminating push-based "god-mode" CI cluster credentials [[506](../../REFERENCES.md#reference-506)]. In **Argo CD**, `selfHeal: true` (off by default alongside `prune`; `allowEmpty` guards against empty-output wipes; standard sync runs every `120 s + 60 s` jitter) detected manual `kubectl edit` as `OutOfSync` and reverted replicas back to `3` in **`5` seconds** (`--self-heal-timeout-seconds`), and Argo CD prohibits `argocd app rollback` while auto-sync is enabled; every fix or rollback *must* flow through **`git revert`** [[510](../../REFERENCES.md#reference-510)].
2. **Progressive delivery & DORA metrics (book reference baseline: December 2026):**
   - **Kubernetes RollingUpdate:** Bounded by `maxSurge` and `maxUnavailable` with `revisionHistoryLimit` and `kubectl rollout undo deployment/<name> --to-revision=N` (old and new pods run concurrently) [[376](../../REFERENCES.md#reference-376)].
   - **Argo Rollouts:** Supports **Blue/Green** (`activeService`/`previewService`, `pre`/`postPromotionAnalysis`, `30 s` default `scaleDownDelaySeconds`; watch ALB deregistration/registration propagation delays!) and **Canary** (`setWeight`, `pause`, `AnalysisTemplate`, `Inconclusive` manual pause, `rollbackWindow`), and **crucially marks an aborted cluster Rollout `Degraded` without modifying Git** (requiring `git revert` to converge back to `Synced`/`Healthy`) [[511](../../REFERENCES.md#reference-511)].
   - **AWS CodeDeploy:** Supports **Canary** (2 increments) and **Linear** (equal increments, up to `2,880` minutes on Lambda); rollbacks execute as **new deployment IDs** [[512](../../REFERENCES.md#reference-512)].
   - **DORA's 5 Metrics & Immutable Promotion:** Track Throughput (**Change lead time, Deployment frequency, Failed deployment recovery time**) and Instability (**Change fail rate, Deployment rework rate**) at system level without falling for Goodhart's Law, and promote immutable **OCI `sha256:` image digests** across environments [[507](../../REFERENCES.md#reference-507), [356](../../REFERENCES.md#reference-356)].

---

## Part 4: Worked Solutions: AI Audit & Customer Reply (Artefact 4)

### 1. Three Critical Flaws Caught in Artefact 4

1. **CI RCE & credential exposure:** `pull_request_target` + `write-all` + unpinned `@main` + PR-title shell interpolation creates script injection (`GHSL-2024-274`/`275`), and static AWS keys expand breach blast radius; use `contents: read`, full 40-char SHA pins, and OIDC [[508](../../REFERENCES.md#reference-508), [505](../../REFERENCES.md#reference-505)].
2. **Irreversible DB rollbacks:** Dropping columns inside the same release guarantees `UndefinedColumn` outages on rollback; enforce 3-phase **Expand, Migrate, Contract** [[515](../../REFERENCES.md#reference-515)].
3. **Invalid GitOps rollback command:** `argocd app rollback` fails when automated sync is enabled; execute **`git revert`** instead [[510](../../REFERENCES.md#reference-510)].

### 2. Model Customer Reply (`CASE-2026-6310`)

> *"Hi team: we isolated all three delivery issues in `CASE-2026-6310` cleanly. On Kestrel, rolling back to `v4.1` escalated errors to `100%` because `v4.2` dropped `legacy_owner` in a single step (`UndefinedColumn`); please halt `v4.1` rollbacks, roll forward with a `v4.2` hotfix (guarded by an OpenFeature Ops kill switch), and enforce 3-release **Expand, Migrate, Contract** migrations going forward. On Vektor's GitHub Actions, renaming `master` to `main` broke the case-sensitive cloud OIDC trust policy (`refs/heads/master`); updating that claim restores keyless deploys; and please immediately harden `pr-label.yml` (`contents: read`, remove `pull_request_target` PR-title shell interpolation, pin actions to full 40-char SHAs, and rotate/remove static AWS keys). Finally, Vektor's `kubectl edit` reverted after `5` seconds because Argo CD `selfHeal: true` reconciled Git (and blocks `argocd app rollback`); commit both the scaling fix and canary rollback via `git revert` so Argo CD and Argo Rollouts return cleanly to `Synced`/`Healthy`."*

---

## Part 5: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Applies DORA's 5 metrics without Goodhart's Law, promotes immutable OCI `sha256:` digests, and contrasts pull-based OpenGitOps against push CI creds. | Rebuilds mutable tags per environment or chases deployment frequency while ignoring rework/fail rate. |
| **2. Collect & Verify** | Audits GitHub Actions (`permissions:`, SHA pins, OIDC, cache limits), GitLab `id_tokens`/masking, Argo CD `selfHeal`, and Rollouts `Degraded`; runs Part 5 harness PASS. | Trusts GitLab variable masking as absolute security against untrusted MR code. |
| **3. Discriminate & Isolate** | Proves `DROP COLUMN legacy_owner` caused `v4.1` `UndefinedColumn`, catches `refs/heads/master` OIDC mismatch & `pull_request_target` injection, and explains 5s `selfHeal` revert. | Keeps retrying `v4.1` rollback against a dropped column or blames Kubernetes for Argo CD `selfHeal`. |
| **4. Act, Escalate & Communicate** | Writes hardened SHA-pinned OIDC YAML, designs 3-release **Expand, Migrate, Contract** + OpenFeature Ops kill switch, recovers GitOps via `git revert`, and catches all 3 AI flaws. | Recommends `pull_request_target` + `write-all`, static AWS keys, single-release column drops, or `argocd app rollback` under auto-sync. |
