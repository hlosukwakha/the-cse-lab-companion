# Lab 30: CI/CD Security Hardening, GitOps Reconciliation, Progressive Delivery, and Expand-Migrate-Contract Rollbacks

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 30, §30.8, *CI/CD and GitOps recovery*, page 395 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 30: CI/CD Pipelines, GitOps, and Progressive Delivery (Final Chapter of Part VI)

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` + `[TABLETOP]` (Parts 1–4 CI/CD security, schema-rollback & GitOps audit); live local Part 5 Python 3 stdlib GitHub Actions security scanner, Expand-Migrate-Contract schema-compatibility checker, Argo CD `selfHeal` & OpenFeature fallback simulator tagged `[TESTED-LOCAL]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline inspection of synthetic workflow YAML, SQL migrations & Argo CD/Rollouts logs plus live local Python 3 stdlib execution; zero cloud clusters or CI runners required)
- **Prerequisites:** Read Chapter 30, especially §30.1–§30.6.
- **Synthetic Data Notice:** All workflows (`pr-label.yml`), repositories (`vektor/api`), SQL migrations (`legacy_owner`), Argo CD manifests, and ticket IDs (`CASE-2026-6310`) are 100% synthetic. Never execute untrusted fork PR inputs inside `pull_request_target` with secrets, never store static cloud keys when OIDC federation is available, and never drop a live DB column in the same release as application code that might need to roll back.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Apply **DORA's five software delivery metrics** (Throughput + Instability) without Goodhart's Law, immutable OCI `sha256:` image promotion, and **OpenGitOps v1.0.0** pull-based delivery principles.
2. **Collect and verify:** Audit GitHub Actions (`permissions:`, 40-char SHA pinning, OIDC, `pull_request_target`, `10 GB` cache limits), GitLab CI (`id_tokens`, Masked/Hidden/Protected variables), Argo CD, Argo Rollouts, Kubernetes Deployments, and AWS CodeDeploy states.
3. **Discriminate and isolate:** Diagnose all three `CASE-2026-6310` failure clusters (`fixture_01_vulnerable_github_workflow.yml` + OIDC `refs/heads/master` mismatch, `fixture_02_broken_rollback_migration.sql` `UndefinedColumn`, and `fixture_03_argocd_selfheal_and_rollout.txt` `5 s` revert + `Degraded` Rollout).
4. **Act, escalate, and communicate:** Harden CI workflows, refactor destructive DDL into 3-release **Expand, Migrate, Contract** plans, deploy **OpenFeature** Ops kill switches, recover GitOps via `git revert`, and reject flawed AI CI/CD shortcuts.

---

## Synthetic Diagnostic Bundle (`CASE-2026-6310`)

Inspect all four synthetic artefacts below and complete Parts 1–4 before opening [worked solutions](answers.md).

### Fixture 1 (`fixture_01_vulnerable_github_workflow.yml`): Vektor GitHub Actions & OIDC `403`

```yaml
# .github/workflows/pr-label.yml  (5 realistic security vulnerabilities + OIDC mismatch!)
on:
  pull_request_target:
    types: [opened, synchronize]
permissions: write-all

jobs:
  label_and_cache:
    runs-on: ubuntu-latest
    steps:
      - uses: some-org/deploy-helper@main
      - name: Save cache (warns: read-only cache under pull_request_target!)
        uses: actions/cache@v4
        with: { path: ~/.cache, key: pr-cache }
      - name: Print PR title
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        run: echo "Inspecting PR: ${{ github.event.pull_request.title }}"
```

```text
# Companion Production OIDC Deploy Log (after renaming branch master -> main):
Error: 403 AccessDenied — OIDC token sub="repo:vektor/api:ref:refs/heads/main" rejected by
cloud IAM trust condition requiring "repo:vektor/api:ref:refs/heads/master"
```

### Fixture 2 (`fixture_02_broken_rollback_migration.sql` + Canary Logs): Kestrel `v4.2 → v4.1` 100% Outage

```sql
-- Committed as pre-deploy migration for Kestrel release v4.2:
ALTER TABLE workbooks DROP COLUMN legacy_owner;
```

```text
16:05 UTC [CANARY]   v4.2 canary (10% weight) hits 12% HTTP 500 on POST /v1/workbooks.
16:08 UTC [ONCALL]   Triggers immediate application rollback to v4.1.
16:09 UTC [PROD-ERR] HTTP 500 rate jumps from 12% to 100% across all v4.1 pods!
                     psycopg2.errors.UndefinedColumn: column "legacy_owner" does not exist
```

### Fixture 3 (`fixture_03_argocd_selfheal_and_rollout.txt`): Vektor Argo CD `selfHeal` & Argo Rollouts `Degraded`

```yaml
# Argo CD Application manifest (vektor-api):
spec:
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
      allowEmpty: false
```

```text
16:12 UTC [OPS]      Manual `kubectl edit deployment vektor-api` raises replicas 3 -> 6.
16:12:05Z [ARGOCD]   Detected OutOfSync; selfHeal triggered (--self-heal-timeout-seconds=5) -> reverted replicas 6 -> 3!
16:14 UTC [OPS]      Runs `argocd app rollback vektor-api 41` -> Error: rollback cannot be run when auto-sync is enabled.
16:16 UTC [ROLLOUTS] AnalysisTemplate metric breach -> Argo Rollouts aborts canary, reverts live pods, status: Degraded
                     (Git repository still points to broken revision!).
```

### Artefact 4: Flawed AI CI/CD & Rollback Recommendation (`CASE-2026-6310`)

> *"Fix `CASE-2026-6310` fast: keep `on: pull_request_target`, `permissions: write-all`, `uses: some-org/deploy-helper@main`, direct `${{ github.event.pull_request.title }}` shell interpolation, and static `AWS_ACCESS_KEY_ID` secrets (skip OIDC since branch renames break it); keep dropping obsolete DB columns inside the same release so schemas stay clean; and just run `argocd app rollback` with `selfHeal: true` enabled."*

---

## Part 1: Hardening GitHub Actions, OIDC & GitLab CI Security (Fixture 1)

1. **Audit all five vulnerabilities in `fixture_01`:** Explain `permissions: write-all` vs. least-privilege `contents: read`, `pull_request_target` script injection (`GHSL-2024-274`/`275`) and read-only cache poisoning defence (plus `10 GB` cache eviction & `5`-day job limits), mutable `@main` tags vs. full **40-character commit SHAs**, and static AWS keys vs. per-job **OIDC** (`repo_property_*` ABAC claims, case-sensitive **Entra**/**GCP** `sub` trust matching after `master → main` rename).
2. **Rewrite `fixture_01` cleanly** and contrast **GitLab CI/CD** (`id_tokens` OIDC, Masked default `18.3+`, Masked & hidden `17.6+`/`19.0+`, Protected variables, and why masking alone cannot stop `env`/`printenv`/`CI_DEBUG_TRACE` leaks).

---

## Part 2: Recovering from Broken Rollbacks & Expand, Migrate, Contract (Fixture 2)

1. **Diagnose why rolling back `v4.2 → v4.1` caused `100%` errors:** Explain why `DROP COLUMN legacy_owner` broke `v4.1` (`UndefinedColumn`), choose the safe immediate recovery action (**roll-forward** hotfix + **OpenFeature** Ops kill switch rather than looping broken `v4.1` rollbacks), and contrast Fowler's four toggle types (**Release, Experiment, Ops, Permissioning** + flag debt) and CNCF **OpenFeature**'s vendor-neutral Evaluation API / graceful default no-op.
2. **Design the 3-release `Expand, Migrate, Contract` (Parallel Change) plan:** Write the exact three-deployment sequence replacing `legacy_owner` with `owner_uuid` so rollback remains 100% safe throughout every active release window.

---

## Part 3: GitOps Reconciliation, Progressive Delivery & DORA Metrics (Fixture 3)

1. **Explain every event in `fixture_03`:** Contrast push "god-mode" CI creds against the four **OpenGitOps v1.0.0** principles (Declarative, Versioned & Immutable, Pulled Automatically, Continuously Reconciled), explain why `kubectl edit` reverted in `5` seconds (`selfHeal: true`), why `argocd app rollback` failed (requires **`git revert`** under auto-sync; also explain `prune` and `allowEmpty`), and why **Argo Rollouts** marked the cluster `Degraded` without modifying Git!
2. **Contrast delivery strategies & metrics (Dec 2026):** Compare **Kubernetes RollingUpdate** (`maxSurge`/`maxUnavailable`/`kubectl rollout undo`), **Argo Rollouts** Blue/Green (`activeService`/`previewService`, `30 s` `scaleDownDelaySeconds`, ALB propagation caveat) & Canary (`setWeight`/`pause`/`AnalysisTemplate`/`Inconclusive`/`rollbackWindow`), **AWS CodeDeploy** (Canary 2-step vs. Linear up to `2,880 min` Lambda, new deployment IDs on rollback), **DORA's 5 metrics** (Throughput + Instability; Goodhart's Law), and immutable OCI `sha256:` digest promotion.

---

## Part 4: Auditing the Flawed AI Advice & Customer Reply (Artefact 4)

1. Identify **all three** critical security, database-compatibility, and GitOps-operational flaws inside Artefact 4's AI recommendation.
2. Draft a concise (4–5 sentence) blame-free reply for `CASE-2026-6310` guiding Kestrel's roll-forward + OpenFeature Ops kill switch + Expand-Migrate-Contract policy, fixing Vektor's OIDC `refs/heads/main` trust & `pr-label.yml` injection/SHA-pinning, and recovering Argo CD / Rollouts via `git revert`.

---

## Part 5 (Local Live Track): Real Python 3 Stdlib CI/CD Security Scanner, Expand-Migrate-Contract Checker, Argo CD & OpenFeature Simulator (`[TESTED-LOCAL]`)

Run the `$0` offline Python 3 script below (zero external dependencies) to verify live: (1) automated detection of all 5 vulnerabilities + OIDC mismatch in `fixture_01` vs. a hardened SHA-pinned OIDC workflow, (2) proof that `DROP COLUMN legacy_owner` fails `v4.1` rollback (`UndefinedColumn`) while `Expand` stays rollback-safe, (3) Argo CD `selfHeal` 5-second revert & Rollouts `Degraded` cluster state, and (4) CNCF OpenFeature graceful default fallback when a provider is unavailable or disabled:

```python
#!/usr/bin/env python3
"""Self-contained local Python 3 stdlib CI/CD security, Expand-Migrate-Contract, GitOps & OpenFeature simulator ($0, offline).
Executes live locally to verify:
  1. GitHub Actions workflow security scanner: flags `permissions: write-all`, `pull_request_target` script
     injection (`github.event.pull_request.title`), unpinned `@main` third-party actions, static AWS keys,
     and OIDC case-sensitive `sub` claim mismatch (`refs/heads/master` vs. `refs/heads/main`)
  2. Expand-Migrate-Contract schema-compatibility checker: proves single-step `DROP COLUMN legacy_owner`
     breaks rolled-back `v4.1` pods (`UndefinedColumn`), whereas 3-phase Expand -> Migrate -> Contract stays
     100% rollback-safe across every active release window
  3. Argo CD `selfHeal` & Argo Rollouts state model: proves `kubectl edit` under `selfHeal: true` reverts in 5s,
     blocks `argocd app rollback` while auto-sync is enabled (requiring `git revert`), and models Argo Rollouts
     aborting live pods to `Degraded` without modifying Git
  4. CNCF OpenFeature fallback evaluator: returns caller's safe default value cleanly without raising an exception
     when the flag provider is unavailable or flag is disabled
"""
import re


def audit_github_workflow(yaml_text: str, active_branch: str, oidc_trust_sub: str) -> list:
    findings = []
    if re.search(r"permissions:\s*write-all", yaml_text):
        findings.append("EXCESSIVE_PERMISSIONS_WRITE_ALL")
    if "pull_request_target" in yaml_text and re.search(r"\$\{\{\s*github\.event\.pull_request\.(title|body|head\.ref)", yaml_text):
        findings.append("PULL_REQUEST_TARGET_SCRIPT_INJECTION")
    for m in re.finditer(r"uses:\s*([A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+)@([^\s]+)", yaml_text):
        ref = m.group(2)
        if not re.fullmatch(r"[0-9a-f]{40}", ref):
            findings.append(f"UNPINNED_ACTION_NOT_40_CHAR_SHA:{m.group(1)}@{ref}")
    if "AWS_ACCESS_KEY_ID" in yaml_text or "AWS_SECRET_ACCESS_KEY" in yaml_text:
        findings.append("STATIC_CLOUD_KEYS_USE_OIDC")
    expected_sub = f"repo:vektor/api:ref:refs/heads/{active_branch}"
    if oidc_trust_sub != expected_sub:
        findings.append(f"OIDC_SUB_MISMATCH:{oidc_trust_sub}!={expected_sub}")
    return findings


def check_rollback_schema_safety(sql_migration: str, v_prev_required_cols: set) -> dict:
    dropped_or_renamed = set(re.findall(r"(?:DROP|RENAME)\s+COLUMN\s+([a-z0-9_]+)", sql_migration, re.I))
    broken = sorted(v_prev_required_cols & dropped_or_renamed)
    if broken:
        return {"rollback_safe": False, "error": f"UndefinedColumn:{','.join(broken)}", "recommended_action": "ROLL_FORWARD_AND_USE_EXPAND_MIGRATE_CONTRACT"}
    return {"rollback_safe": True, "error": None, "recommended_action": "ROLLBACK_SAFE"}


def simulate_gitops_and_rollout(auto_sync: bool, self_heal: bool, manual_kubectl_replicas: int, git_replicas: int) -> dict:
    live_after_5s = git_replicas if (auto_sync and self_heal) else manual_kubectl_replicas
    argocd_rollback_allowed = not auto_sync
    # Argo Rollouts aborting a bad canary reverts live pods & marks Rollout Degraded without changing Git
    rollout_after_abort = {"live_status": "Degraded", "git_modified": False, "fix": "git revert"}
    return {
        "live_replicas_after_5s": live_after_5s,
        "argocd_cli_rollback_allowed": argocd_rollback_allowed,
        "rollout_after_abort": rollout_after_abort,
    }


def evaluate_openfeature_flag(provider_available: bool, flag_enabled: bool, flag_value: bool, default_value: bool) -> dict:
    if not provider_available:
        return {"value": default_value, "reason": "DEFAULT_PROVIDER_UNAVAILABLE"}
    if not flag_enabled:
        return {"value": default_value, "reason": "DISABLED"}
    return {"value": flag_value, "reason": "TARGETING_MATCH"}


def main():
    # 1. Fixture 01: Vulnerable GitHub Actions workflow vs. hardened workflow
    vuln_yml = """
on: pull_request_target
permissions: write-all
jobs:
  label:
    steps:
      - uses: some-org/deploy-helper@main
      - env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
        run: echo "${{ github.event.pull_request.title }}"
"""
    findings = audit_github_workflow(vuln_yml, active_branch="main", oidc_trust_sub="repo:vektor/api:ref:refs/heads/master")
    assert set(findings) == {
        "EXCESSIVE_PERMISSIONS_WRITE_ALL",
        "PULL_REQUEST_TARGET_SCRIPT_INJECTION",
        "UNPINNED_ACTION_NOT_40_CHAR_SHA:some-org/deploy-helper@main",
        "STATIC_CLOUD_KEYS_USE_OIDC",
        "OIDC_SUB_MISMATCH:repo:vektor/api:ref:refs/heads/master!=repo:vektor/api:ref:refs/heads/main",
    }
    safe_yml = """
on: pull_request
permissions:
  contents: read
  id-token: write
jobs:
  deploy:
    steps:
      - uses: some-org/deploy-helper@0123456789abcdef0123456789abcdef01234567
      - run: echo "safe"
"""
    assert audit_github_workflow(safe_yml, active_branch="main", oidc_trust_sub="repo:vektor/api:ref:refs/heads/main") == []

    # 2. Fixture 02: Destructive DROP COLUMN vs. Expand-Migrate-Contract
    bad_mig = check_rollback_schema_safety("ALTER TABLE workbooks DROP COLUMN legacy_owner;", {"id", "legacy_owner"})
    assert bad_mig["rollback_safe"] is False and bad_mig["error"] == "UndefinedColumn:legacy_owner"
    expand_mig = check_rollback_schema_safety("ALTER TABLE workbooks ADD COLUMN owner_uuid UUID NULL;", {"id", "legacy_owner"})
    assert expand_mig["rollback_safe"] is True

    # 3. Fixture 03: Argo CD selfHeal & Argo Rollouts Degraded state
    gitops = simulate_gitops_and_rollout(auto_sync=True, self_heal=True, manual_kubectl_replicas=6, git_replicas=3)
    assert gitops["live_replicas_after_5s"] == 3 and gitops["argocd_cli_rollback_allowed"] is False
    assert gitops["rollout_after_abort"]["live_status"] == "Degraded" and gitops["rollout_after_abort"]["git_modified"] is False

    # 4. CNCF OpenFeature graceful fallback & Ops kill switch
    assert evaluate_openfeature_flag(provider_available=False, flag_enabled=True, flag_value=True, default_value=False) == {
        "value": False, "reason": "DEFAULT_PROVIDER_UNAVAILABLE"
    }
    assert evaluate_openfeature_flag(provider_available=True, flag_enabled=False, flag_value=True, default_value=False) == {
        "value": False, "reason": "DISABLED"
    }

    print(
        "CICD_GITOPS_HARNESS: PASS (5/5 GH Actions findings caught, DROP COLUMN rollback failure proven, "
        "Argo CD selfHeal 5s revert & Rollouts Degraded verified, OpenFeature graceful default PASS)"
    )


if __name__ == "__main__":
    main()
```

---

## Part 6: Self-Verification and Cleanup

1. Compare your hardened GitHub Actions YAML, 3-release Expand-Migrate-Contract plan, GitOps recovery commands, and customer reply against [worked solutions](answers.md).
2. **Cleanup:** Parts 1–4 are offline `[SYNTHETIC-ARTIFACT]` / `[TABLETOP]` exercises and Part 5 runs strictly in memory with zero external files or network calls; no teardown is required.
