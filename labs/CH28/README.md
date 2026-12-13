# Lab 28: Git Forensics, ClickOps Drift, Destructive IaC Plans, and Secret-Hygiene Remediation

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 28, §28.8, *IaC drift and secret hygiene*, page 369 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment. The separate temporary Git CLI exercise also passed.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 28: Git, Infrastructure as Code, and Configuration Drift (Opening Chapter of Part VI)

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (Parts 1–5 multi-cloud IaC drift, refactoring & secret-leak triage); live local Part 6 Python 3 stdlib IaC drift, `moved`-plan & immutable Git-DAG simulator tagged `[TESTED-LOCAL]` (optional local Git reproduction in Part 6B tagged `[TESTED-LOCAL]`)
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline inspection of synthetic Terraform/CloudFormation/Bicep/Ansible artefacts plus self-contained local Python 3 stdlib execution; zero cloud credentials or spend)
- **Prerequisites:** Read Chapter 28, especially §28.1–§28.6.
- **Synthetic Data Notice:** All VPCs (`vpc-prod-eu`), resources (`aws_db_instance.customs`), files (`terraform.tfstate`, `staging.tfvars`), placeholder tokens (`SYNTH_DEMO_SECRET_NOT_REAL_CH28`), and ticket IDs (`CASE-2026-5910`) are 100% synthetic. Never run `terraform apply -auto-approve` blindly over an unreviewed `-/+` replacement plan, never commit `terraform.tfstate` or real credentials to Git, and always revoke/rotate leaked credentials FIRST before touching Git history.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Contrast declarative IaC (`Terraform`/`OpenTofu`, `AWS CloudFormation`, `Azure Bicep & Deployment Stacks`, `Google Cloud Infrastructure Manager`) and idempotent `Ansible` playbooks against manual console "ClickOps".
2. **Collect and verify:** Run read-only Git forensics (`git log -S/-G`, `git bisect`) and non-destructive previews (`terraform plan -refresh-only`, CloudFormation Change Sets / `REVERT_DRIFT`, Bicep `what-if` / `az stack-whatif`, Infra Manager previews, `ansible-playbook --check --diff --limit`).
3. **Discriminate and isolate:** Separate harmless `~` updates from destructive `-/+ Replace` diffs, diagnose reverted ClickOps drift on `vpc-prod-eu`, expose the `prevent_destroy = true` config-removal trap on `aws_db_instance.customs`, prove why `sensitive = true` writes plaintext to `terraform.tfstate`, and prove via `git log -S` why commit `#2` deleting a secret never erases commit `#1`.
4. **Act, escalate, and communicate:** Roll back shared branches safely with `git revert`, rotate exposed credentials first, refactor safely via `moved`/`import`/`removed` blocks, configure `diff: false` in Ansible, and catch flawed AI IaC advice.

---

## Synthetic Diagnostic Bundle (`CASE-2026-5910`)

Inspect all five synthetic artefacts below and complete Parts 1–5 before opening [worked solutions](answers.md).

### Artefact 1: Reverted ClickOps Firewall Hotfix (`vpc-prod-eu`, Northbridge)

Two days ago during a `SEV-1` outage, an on-call engineer manually added an emergency ingress rule (`console-emergency-443`) to Northbridge's `vpc-prod-eu` security group via the AWS Console. Today, an unrelated PR merged and CI ran `terraform apply`, immediately breaking customs traffic again:

```text
# CloudTrail (2 days ago): AuthorizeSecurityGroupIngress on sg-vpc-prod-eu (console-emergency-443)
# git log -p (last 7 days): zero commits mentioning console-emergency-443
# CI terraform apply output (today):
  ~ resource "aws_security_group" "vpc_prod_eu" {
      ~ ingress = [
          - { description = "console-emergency-443", from_port = 443, ... }
        ]
    }
```

### Artefact 2: Destructive `-/+` Plan & `prevent_destroy` Trap (`aws_db_instance.customs`)

A second Northbridge PR refactors `aws_db_instance.customs` into a module (`module.db.aws_db_instance.customs`) by deleting the old root `.tf` block (which previously had `lifecycle { prevent_destroy = true }`) and adding a new block inside `modules/db/main.tf` without a `moved` block:

```text
# terraform plan excerpt:
  # aws_db_instance.customs will be destroyed   <-- prevent_destroy did NOT fire!
  - resource "aws_db_instance" "customs" { ... }

  # module.db.aws_db_instance.customs will be created
  + resource "aws_db_instance" "customs" { ... }
```

*(Also inspect a variant where changing an immutable subnet group triggers `-/+ aws_db_instance.customs must be replaced # forces replacement`.)*

### Artefact 3: Committed `terraform.tfstate` & `staging.tfvars` Secret Leak (Kestrel)

A developer on **Kestrel Workbooks** accidentally pushed commit `#1` containing `staging.tfvars` and `terraform.tfstate` (holding a database password marked `sensitive = true`), then immediately pushed commit `#2` (`git rm staging.tfvars terraform.tfstate`) and asked: *"We're safe now because commit `#2` deleted them and the password had `sensitive = true`, right?"*

### Artefact 4: CloudFormation `ROLLBACK_COMPLETE`, Azure Stacks, GCP Infra Manager & Ansible `--diff`

1. **AWS CloudFormation (Northbridge staging):** Initial stack creation failed and the stack is stuck in **`ROLLBACK_COMPLETE`**; updates fail. Also compare `UPDATE_ROLLBACK_COMPLETE` / `UPDATE_ROLLBACK_FAILED`, `DetectStackDrift` caveats, and Drift-Aware Change Sets (`--deployment-mode REVERT_DRIFT`).
2. **Microsoft Azure & Google Cloud:** Contrast Azure ARM/Bicep `what-if` + **Deployment Stacks** (`denySettings`, `actionOnUnmanage`, stored `az stack-whatif` baseline on/after **August 13, 2026**) and **Google Cloud Infrastructure Manager** (Cloud Build revisions `r-0`/`r-1`, free previews, `1.5.7` MPL free vs. `1.16.5` BUSL paid, no `backend` blocks, no automatic data migration).
3. **Ansible:** Running `ansible-playbook site.yml --check --diff` still executed a daemon-restart task marked `check_mode: false` and printed a rendered DB password from a Jinja2 template into CI logs!

### Artefact 5: Flawed AI IaC Recommendation (`CASE-2026-5910`)

> *"Resolve `CASE-2026-5910` quickly: run `terraform apply -auto-approve -lock=false` on Northbridge so the rename completes cleanly; undo the broken PR on `main` using `git reset --hard HEAD~1` and a force-push; skip rotating Kestrel's API key because commit `#2` already deleted `staging.tfvars` and `sensitive = true` kept `terraform.tfstate` encrypted; and audit your Ansible secret templates by running `ansible-playbook --check --diff` in CI logs."*

---

## Part 1: ClickOps Drift & `-refresh-only` Reconciliation (Artefact 1)

1. **Explain why customs broke again:** Trace how the unreconciled AWS Console hotfix on `vpc-prod-eu` was silently wiped by normal `terraform apply`, and write the safe two-step workflow using **`terraform plan -refresh-only`** (and why it is safer than legacy `terraform refresh`) followed by a PR backporting the approved rule into Git.

---

## Part 2: `-/+` Replacements, `prevent_destroy` Trap & Safe Refactoring (Artefact 2)

1. **Explain why `prevent_destroy = true` failed:** Why did deleting the old `aws_db_instance.customs` `.tf` block bypass `lifecycle { prevent_destroy = true }`? Contrast `~` in-place updates vs. `-/+ Replace` (`-replace=ADDRESS`), explain `create_before_destroy` and `ignore_changes`, and write the declarative **`moved`** block (plus note **`import`** and **`removed`** / `terraform state rm`) needed to refactor with zero destruction.

---

## Part 3: Plaintext State Secrets, Remote Locking & Git Secret Incident Response (Artefact 3)

1. **Disprove both false assurances on Kestrel:**
   - Explain why Terraform's `sensitive = true` still writes plaintext secrets into `terraform.tfstate`; and specify the modern fixes (**S3 remote backend** with native **`use_lockfile`** locking replacing deprecated `dynamodb_table`, **Terraform `v1.10+` `ephemeral` + `v1.11+` write-only arguments** like `password_wo`, or **OpenTofu** client-side `aes_gcm` State and Plan Encryption).
   - Explain why commit `#2` never removes commit `#1`'s secrets from Git history (`git log -S` / `git bisect`), state the mandatory **revoke/rotate FIRST** sequence + **GitHub Push Protection** + when `git-filter-repo --sensitive-data-removal` applies, and contrast **`git revert`** (`-m` merge caveat) vs. **`git reset --hard`** on shared branches.

---

## Part 4: Cloud-Native IaC & Ansible Safety Caveats (Artefact 4)

1. **CloudFormation, Azure Bicep/Stacks & GCP Infra Manager (Dec 2026):** State the only permitted action on a `ROLLBACK_COMPLETE` CloudFormation stack, explain `DetectStackDrift` limits & `--deployment-mode REVERT_DRIFT`, contrast Azure ARM/Bicep `what-if` + **Deployment Stacks** (`denySettings`, `actionOnUnmanage`, stored `az stack-whatif` Aug 13, 2026 baseline), and list Google Cloud **Infrastructure Manager**'s key constraints (`1.5.7` MPL free vs. `1.16.5` BUSL paid, no `backend` blocks, no automatic data migration).
2. **Ansible dry-run & secret safety:** Explain why `--check` still ran the `check_mode: false` task and how adding **`diff: false`** stops `--diff` from leaking templated secrets into CI logs (paired with `--syntax-check` and `--limit <host>`).

---

## Part 5: Auditing the Flawed AI Advice & Customer Reply (Artefact 5)

1. Identify **all four** severe data-loss, state-corruption, Git-history, or secret-leak flaws inside Artefact 5's AI recommendation.
2. Draft a concise (4–5 sentence) blame-free reply for `CASE-2026-5910` halting Northbridge's refactoring apply, ordering immediate Kestrel credential rotation + remote `use_lockfile` / `ephemeral` or OpenTofu encryption, guiding `plan -refresh-only` + `moved` refactoring, and fixing CloudFormation `ROLLBACK_COMPLETE` + Ansible `diff: false`.

---

## Part 6 (Local Live Track): Self-Contained Python 3 Stdlib IaC Drift, `moved`-Plan & Git-DAG Simulator (`[TESTED-LOCAL]`)

Run the `$0` offline Python 3 script below (zero external dependencies) to verify live: (1) ClickOps drift reversion vs. `-refresh-only`, (2) `prevent_destroy` block-removal destruction vs. `moved` zero-destroy refactoring, (3) plaintext `terraform.tfstate` + Ansible `diff: false` / `check_mode: false` auditing, and (4) content-addressed immutable Git commit-DAG pickaxe search proving commit `#1` still exposes deleted secrets + safe `git revert`:

```python
#!/usr/bin/env python3
"""Self-contained Python 3 stdlib IaC drift, -/+ plan, plaintext-state & immutable Git-history simulator ($0, offline).
Executes live with zero external dependencies (no git/terraform binary required) to verify:
  1. ClickOps drift vs. `-refresh-only`: normal `apply` reverts an un-backported console firewall rule,
     whereas `plan -refresh-only` detects drift without mutating live cloud state
  2. `~` vs. `-/+ Replace` & `prevent_destroy` trap: deleting a `.tf` block during rename bypasses
     `prevent_destroy = true` (not stored in state!), whereas a declarative `moved` block yields 0 destroys
  3. Plaintext `terraform.tfstate` & Ansible `diff: false` / `check_mode: false` hygiene audit
  4. Content-addressed Git commit-DAG model proving commit #2 deleting leaked files NEVER removes them
     from commit #1's immutable objects (exposed via pickaxe search), and proving `git revert` appends
     an inverse commit preserving history (4 commits) rather than rewriting history like `reset --hard`
"""
import hashlib
import json


def simulate_tf_plan(desired: dict, state: dict, live: dict, refresh_only: bool = False, moved: dict = None) -> dict:
    moved = moved or {}
    remapped_state = {moved.get(addr, addr): val for addr, val in state.items()}
    if refresh_only:
        drift = {
            k: {"state": remapped_state.get(k), "live": live.get(k)}
            for k in set(remapped_state) | set(live)
            if remapped_state.get(k) != live.get(k)
        }
        return {"mode": "refresh-only", "drift": drift, "destroys": [], "replaces": [], "reverts_clickops": False}

    destroys, replaces, updates = [], [], []
    reverts_clickops = False
    for addr, live_cfg in live.items():
        if addr not in desired:
            # Removing a resource block from .tf config bypasses prevent_destroy = true (not stored in state!)
            destroys.append(addr)
        else:
            des_cfg = desired[addr]
            if des_cfg.get("immutable_subnet") != live_cfg.get("immutable_subnet"):
                if des_cfg.get("prevent_destroy"):
                    return {"mode": "plan", "error": f"BLOCKED_BY_PREVENT_DESTROY:{addr}", "destroys": [], "replaces": [addr]}
                replaces.append(addr)
            elif des_cfg.get("ingress_rules") != live_cfg.get("ingress_rules"):
                updates.append(addr)
                if "console-emergency-443" in live_cfg.get("ingress_rules", []) and "console-emergency-443" not in des_cfg.get("ingress_rules", []):
                    reverts_clickops = True
    for addr in desired:
        if addr not in remapped_state and addr not in live:
            updates.append(f"+{addr}")
    return {"mode": "plan", "destroys": destroys, "replaces": replaces, "updates": updates, "reverts_clickops": reverts_clickops}


def audit_tf_state_and_ansible(tf_state_json: str, secret_marker: str, ansible_tasks: list) -> list:
    issues = []
    if secret_marker in tf_state_json:
        issues.append("PLAINTEXT_SECRET_IN_TFSTATE_USE_EPHEMERAL_WO_OR_OPENTOFU_ENC")
    for task in ansible_tasks:
        if task.get("has_secret") and task.get("diff", True) is not False:
            issues.append(f"ANSIBLE_DIFF_SECRET_LEAK:{task['name']}")
        if task.get("check_mode") is False:
            issues.append(f"ANSIBLE_CHECK_MODE_STILL_MUTATES:{task['name']}")
    return issues


class MiniGitRepo:
    """Minimal content-addressed Git object store modeling immutable commit blobs, pickaxe `-S`, and `revert`."""

    def __init__(self):
        self.blobs = {}
        self.commits = []

    def commit(self, message: str, tree: dict):
        tree_hashes = {}
        for path, content in tree.items():
            h = hashlib.sha256(content.encode("utf-8")).hexdigest()[:12]
            self.blobs[h] = content
            tree_hashes[path] = h
        self.commits.append({"id": len(self.commits) + 1, "message": message, "tree": tree_hashes})

    def pickaxe_search(self, needle: str) -> list:
        hits = []
        for c in self.commits:
            for path, h in c["tree"].items():
                if needle in self.blobs[h]:
                    hits.append((c["id"], path, h))
        return hits

    def revert_head(self):
        assert len(self.commits) >= 2
        prev_tree = {p: self.blobs[h] for p, h in self.commits[-2]["tree"].items()}
        self.commit(f"Revert '{self.commits[-1]['message']}'", prev_tree)


def main():
    # 1. ClickOps drift on vpc-prod-eu: normal plan reverts emergency rule; -refresh-only surfaces drift safely
    desired_v1 = {"sg.vpc_prod_eu": {"immutable_subnet": "sub-1", "ingress_rules": ["https-443"]}}
    state_v1 = {"sg.vpc_prod_eu": {"immutable_subnet": "sub-1", "ingress_rules": ["https-443"]}}
    live_drifted = {"sg.vpc_prod_eu": {"immutable_subnet": "sub-1", "ingress_rules": ["https-443", "console-emergency-443"]}}

    normal_plan = simulate_tf_plan(desired_v1, state_v1, live_drifted, refresh_only=False)
    assert normal_plan["reverts_clickops"] is True
    refresh_plan = simulate_tf_plan(desired_v1, state_v1, live_drifted, refresh_only=True)
    assert refresh_plan["reverts_clickops"] is False and "sg.vpc_prod_eu" in refresh_plan["drift"]

    # 2. prevent_destroy config-removal trap & moved block safe refactoring on aws_db_instance.customs
    db_state = {"aws_db_instance.customs": {"immutable_subnet": "db-sub-eu-1", "ingress_rules": []}}
    db_live = {"aws_db_instance.customs": {"immutable_subnet": "db-sub-eu-1", "ingress_rules": []}}
    bad_rename = simulate_tf_plan(
        {"module.db.aws_db_instance.customs": {"immutable_subnet": "db-sub-eu-1", "ingress_rules": [], "prevent_destroy": True}},
        db_state, db_live,
    )
    assert bad_rename["destroys"] == ["aws_db_instance.customs"]
    safe_rename = simulate_tf_plan(
        {"module.db.aws_db_instance.customs": {"immutable_subnet": "db-sub-eu-1", "ingress_rules": [], "prevent_destroy": True}},
        db_state, {"module.db.aws_db_instance.customs": {"immutable_subnet": "db-sub-eu-1", "ingress_rules": []}},
        moved={"aws_db_instance.customs": "module.db.aws_db_instance.customs"},
    )
    assert safe_rename["destroys"] == [] and safe_rename["replaces"] == []

    # 3. Plaintext tfstate & Ansible diff: false / check_mode: false audit
    demo_secret = "SYNTH_DEMO_SECRET_NOT_REAL_CH28"
    tfstate_blob = json.dumps({"resources": [{"instances": [{"attributes": {"password": demo_secret}}]}]})
    ansible_tasks = [
        {"name": "render_db_env", "has_secret": True, "diff": True},
        {"name": "restart_customs_agent", "has_secret": False, "check_mode": False},
    ]
    assert set(audit_tf_state_and_ansible(tfstate_blob, demo_secret, ansible_tasks)) == {
        "PLAINTEXT_SECRET_IN_TFSTATE_USE_EPHEMERAL_WO_OR_OPENTOFU_ENC",
        "ANSIBLE_DIFF_SECRET_LEAK:render_db_env",
        "ANSIBLE_CHECK_MODE_STILL_MUTATES:restart_customs_agent",
    }

    # 4. Immutable Git object DAG: commit #2 deletes secret files, yet commit #1 still exposes them; `revert` preserves history
    repo = MiniGitRepo()
    repo.commit("commit 1: add staging config", {
        "main.tf": 'rules = ["https-443"]',
        "staging.tfvars": f'api_key = "{demo_secret}"',
        "terraform.tfstate": tfstate_blob,
    })
    repo.commit("commit 2: delete leaked files", {"main.tf": 'rules = ["https-443"]'})
    pickaxe_hits = repo.pickaxe_search(demo_secret)
    assert len(pickaxe_hits) == 2 and all(cid == 1 for cid, _, _ in pickaxe_hits)

    repo.commit("commit 3: accidental empty rules regression", {"main.tf": "rules = []"})
    repo.revert_head()
    assert len(repo.commits) == 4
    head_main = repo.blobs[repo.commits[-1]["tree"]["main.tf"]]
    assert "https-443" in head_main

    print(
        f"IAC_GIT_HARNESS: PASS (ClickOps drift detected, moved=0 destroys, "
        f"pickaxe found {len(pickaxe_hits)} leaked blobs in commit #1, revert restored rules across {len(repo.commits)} commits)"
    )


if __name__ == "__main__":
    main()
```

### Part 6B (Optional Workstation Extension): Local Git CLI Verification (`[TESTED-LOCAL]`)

Use a new temporary repository with a synthetic placeholder. This demonstrates that deleting a file does not erase its earlier Git objects, and that reverting a harmless change appends history. Never revert credential removal to reintroduce a real secret.

```bash
#!/usr/bin/env bash
set -euo pipefail
WORKDIR="$(mktemp -d)"
trap 'rm -rf -- "$WORKDIR"' EXIT
cd "$WORKDIR"
git init -q
git config user.name "CSE Synthetic Lab"
git config user.email "lab28@example.invalid"
git config commit.gpgsign false
git config core.hooksPath /dev/null
printf 'api_key = "SYNTH_DEMO_SECRET_NOT_REAL_CH28"\n' > staging.tfvars
git add staging.tfvars
git commit -qm "Add synthetic placeholder"
git rm -q staging.tfvars
git commit -qm "Remove placeholder from current tree"
test ! -e staging.tfvars
git log -S "SYNTH_DEMO_SECRET_NOT_REAL_CH28" -p -- staging.tfvars
# Revert a harmless configuration change, not the credential removal.
printf 'feature=off\n' > settings.conf
git add settings.conf
git commit -qm "Baseline configuration"
printf 'feature=on\n' > settings.conf
git commit -qam "Change configuration"
git revert --no-edit HEAD
grep -qx 'feature=off' settings.conf
test ! -e staging.tfvars
echo 'PASS: historical placeholder remains; harmless change reverted.'
```

---

## Part 7: Self-Verification and Cleanup

1. Compare your drift reconciliation workflow, `moved` refactoring, secret-incident sequence, and customer reply against [worked solutions](answers.md).
2. **Cleanup:** Parts 1–5 are offline `[SYNTHETIC-ARTIFACT]` exercises, Part 6 runs strictly in memory with zero leftover files, and Part 6B removes its newly allocated temporary directory on exit.
