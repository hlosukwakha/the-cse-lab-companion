# Lab 28 Answer Key & Rubric: Git Forensics, Terraform/OpenTofu Drift & Secrets, Cloud-Native IaC, and Ansible Safety

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 28, §28.8, *IaC drift and secret hygiene*, page 369.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. Compare live configuration, state and Git; inspect a refresh-only plan without applying. Codify authorised desired configuration in a reviewed PR and check the normal plan before change.
2. Identify replacement reason and resource identity; moved blocks handle address refactors, not arbitrary immutable property changes. Review state, backups and impact before approval.
3. Sensitive marking suppresses display, not state contents. Removing a secret from a later commit leaves prior Git objects; revoke/rotate and follow approved history cleanup.
4. Restrict state backend access with encryption/locking and audit, contain exposure, rotate credentials, preserve incident evidence and review access/history under security ownership.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment. The separate temporary Git CLI exercise also passed.

## Extended lab solutions

- **Chapter:** Chapter 28: Git, Infrastructure as Code, and Configuration Drift (Opening Chapter of Part VI)

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data; live local Part 6 Python 3 stdlib IaC/Git-DAG harness `[TESTED-LOCAL]`; optional Part 6B workstation `git` CLI snippet `[NOT-YET-TESTED]`)


---

## Part 1: Worked Solutions: ClickOps Drift & `-refresh-only` Reconciliation (Artefact 1)

1. **Why customs broke again on `vpc-prod-eu`:** Because the emergency AWS Console rule (`console-emergency-443`) was never backported into `.tf` code, the next normal `terraform apply` reconciled live cloud state back to the stale Git configuration and silently deleted the rule (proven live in Part 6) [[482](../../REFERENCES.md#reference-482)].
2. **Safe drift workflow:** Run **`terraform plan -refresh-only`** (and `apply -refresh-only`, introduced in `v0.15.4+`; safer than legacy `terraform refresh` which silently overwrote state) to inspect out-of-band console changes without touching live cloud resources, then codify the approved emergency rule in Git via PR and verify a clean zero-diff `terraform plan` [[482](../../REFERENCES.md#reference-482)].

---

## Part 2: Worked Solutions: `-/+` Replacements, `prevent_destroy` Trap & Safe Refactoring (Artefact 2)

1. **Why `prevent_destroy = true` did NOT protect `aws_db_instance.customs`:** Terraform stores `lifecycle { prevent_destroy = true }` only in `.tf` configuration; **not in `terraform.tfstate`** [[491](../../REFERENCES.md#reference-491)]. Deleting the old resource block during a rename removes the guard alongside it and causes Terraform to plan destroying the real database!
2. **Reading diffs & refactoring safely:** Always separate safe in-place updates (`~`) from destructive **`-/+ Replace`** plans (`# forces replacement`, or intentional **`-replace=ADDRESS`** replacing legacy `taint`) [[482](../../REFERENCES.md#reference-482)]. Use `create_before_destroy` and `ignore_changes` deliberately, and add a declarative **`moved`** block (alongside **`import`** for adopting existing console resources and **`removed`** / `terraform state rm` for detaching without destruction) [[491](../../REFERENCES.md#reference-491)]:
   ```hcl
   moved {
     from = aws_db_instance.customs
     to   = module.db.aws_db_instance.customs
   }
   ```

---

## Part 3: Worked Solutions: Plaintext State Secrets, Remote Locking & Git Rollbacks (Artefact 3)

1. **Why Kestrel is NOT safe:**
   - **Plaintext `terraform.tfstate`:** Marking a variable or output `sensitive = true` redacts CLI/UI output *only*; Terraform still writes the plaintext secret straight into `terraform.tfstate`! Never edit or commit `terraform.tfstate` to Git; use an encrypted **remote backend** with automatic state locking (AWS S3 native **`use_lockfile`**, as legacy `dynamodb_table` is deprecated; avoid `-lock=false` and reserve `force-unlock <LOCK_ID>` strictly for your own stuck lock), adopt **Terraform `v1.10+` `ephemeral`** values + **`v1.11+` write-only arguments** (`password_wo`/`value_wo`), or enable **OpenTofu** client-side State and Plan Encryption (`aes_gcm` with KMS/`pbkdf2` and `fallback` migration) [[488](../../REFERENCES.md#reference-488), [489](../../REFERENCES.md#reference-489), [490](../../REFERENCES.md#reference-490)].
   - **Git history persistence & safe rollback:** Commit `#2` (`git rm`) leaves commit `#1`'s secrets permanently readable via **`git log -S "<secret>" -p`** (or `-G` regex pickaxe / `git bisect` for regression isolation; proven live in Part 6's content-addressed Git DAG simulator!) [[486](../../REFERENCES.md#reference-486), [419](../../REFERENCES.md#reference-419)]. **Mandatory response:** (1) **revoke and rotate every exposed credential FIRST** (once revoked, history rewrites are generally unnecessary); (2) enable **GitHub Push Protection** and add `*.tfstate*` to `.gitignore`; (3) reserve destructive **`git-filter-repo --sensitive-data-removal`** + `git push --force --mirror` + collaborator re-clones strictly for non-revocable data (such as PII) [[487](../../REFERENCES.md#reference-487)]. To undo bad commits on shared branches, always use **`git revert`** (supplying `-m <parent>` for merge commits and noting future re-merge effects); never `git reset --hard` + force-push [[486](../../REFERENCES.md#reference-486)].

---

## Part 4: Worked Solutions: Cloud-Native IaC & Ansible Safety Caveats (Artefact 4)

1. **Multi-cloud IaC comparison (book reference baseline: December 2026):**
   - **AWS CloudFormation:** A stack in **`ROLLBACK_COMPLETE`** (after a failed initial create) permits **stack deletion only**; unlike `UPDATE_ROLLBACK_COMPLETE` (reverted cleanly) or `UPDATE_ROLLBACK_FAILED` (fix errors then continue rollback/delete). Preview updates with **Change Sets**, remember `DetectStackDrift` checks explicitly set template/parameter properties only (not defaults and not automatically nested stacks), and use **Drift-Aware Change Sets** (`--deployment-mode REVERT_DRIFT`) for 3-way diffs across Actual, Previous, and Desired state [[483](../../REFERENCES.md#reference-483)].
   - **Microsoft Azure ARM / Bicep & Deployment Stacks:** Built on declarative **Azure Resource Manager (ARM)**, Bicep **`what-if`** previews (`+` Create, `-` Delete, `~` Modify, `NoChange`) pair with **Deployment Stacks** enforcing **`denySettings`** (blocking out-of-band ClickOps edits/deletes), **`actionOnUnmanage`** (`detachAll` vs. `delete`), and stored **`az stack-whatif`** result resources (requiring a stack baseline created/updated on or after **August 13, 2026**) [[24](../../REFERENCES.md#reference-24), [484](../../REFERENCES.md#reference-484)].
   - **Google Cloud Infrastructure Manager:** Runs managed Terraform inside Cloud Build with sequential immutable revisions (`r-0`, `r-1`, ...) and GCS state plus **free previews**, defaults to free MPL 2.0 Terraform **`1.5.7`** (vs. paid BUSL **`1.16.5`**), forbids `backend` blocks and sensitive inputs, and performs **no automatic data migration or service continuity** on replacements [[492](../../REFERENCES.md#reference-492)].
2. **Ansible safety (`--check` / `--diff`):** Ansible converges hosts idempotently (`--syntax-check`, `--check`, `--diff`, `--limit <host>`), but `--check` is a simulation that **still executes tasks marked `check_mode: false`**, and `--diff` prints rendered secrets into logs unless **`diff: false`** is explicitly set on sensitive tasks [[485](../../REFERENCES.md#reference-485)].

---

## Part 5: Worked Solutions: AI Audit & Customer Reply (Artefact 5)

### 1. Four Severe Flaws Caught in Artefact 5

1. **Destroys database & corrupts state:** Running `terraform apply -auto-approve -lock=false` over an unreviewed rename destroys `aws_db_instance.customs` and disables concurrency locking [[482](../../REFERENCES.md#reference-482), [488](../../REFERENCES.md#reference-488)].
2. **Breaks shared Git history:** `git reset --hard HEAD~1` + force-pushing `main` rewrites shared history; always use **`git revert`** [[486](../../REFERENCES.md#reference-486)].
3. **Leaves compromised credentials live:** Commit `#2` does not remove commit `#1`'s secret, and `sensitive = true` does *not* encrypt `terraform.tfstate`; **revoke/rotate immediately** [[487](../../REFERENCES.md#reference-487), [489](../../REFERENCES.md#reference-489)].
4. **Leaks secrets into CI logs:** Running `ansible-playbook --check --diff` on secret templates without **`diff: false`** dumps plaintext credentials into CI output (and `check_mode: false` still mutates!) [[485](../../REFERENCES.md#reference-485)].

### 2. Model Customer Reply (`CASE-2026-5910`)

> *"Hi team: please **halt** applying Northbridge's refactoring PR and immediately **revoke and rotate every credential** that appeared in Kestrel's `staging.tfvars` and `terraform.tfstate` (`CASE-2026-5910`). Deleting files in commit `#2` does not remove them from Git history, and Terraform's `sensitive = true` still stores plaintext secrets inside `terraform.tfstate`; so rotating those keys first, migrating state to an S3 remote backend with native `use_lockfile` locking (plus `ephemeral`/write-only arguments or OpenTofu `aes_gcm` encryption), and enabling GitHub Push Protection is essential. On Northbridge's `vpc-prod-eu`, your customs rule vanished because the console hotfix was never backported into Terraform; let's run `terraform plan -refresh-only`, codify the rule via PR, and add a declarative `moved` block so `aws_db_instance.customs` refactors with zero destruction (remembering that deleting a `.tf` block bypasses `prevent_destroy`). Finally, delete and recreate the `ROLLBACK_COMPLETE` CloudFormation stack with Change Sets, and add `diff: false` to sensitive Ansible template tasks so `--diff` never prints secrets to CI logs."*

---

## Part 6: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Contrasts Terraform/OpenTofu, CloudFormation, Azure Bicep/Deployment Stacks, GCP Infra Manager, and Ansible accurately without false equivalences. | Assumes all cloud IaC tools store customer-managed state files or automatically migrate data on replacements. |
| **2. Collect & Verify** | Uses `git log -S/-G`, `git bisect`, `terraform plan -refresh-only`, Change Sets/`what-if`, and scoped `ansible-playbook --check --diff --limit`; runs Part 6 Python harness PASS. | Runs `terraform apply -auto-approve` or legacy `terraform refresh` without reviewing diffs. |
| **3. Discriminate & Isolate** | Proves ClickOps drift reversion, exposes the `prevent_destroy` block-removal trap, proves plaintext `terraform.tfstate` + commit `#1` Git persistence, and identifies `ROLLBACK_COMPLETE` delete-only state. | Believes `sensitive = true` encrypts state, or believes commit `#2` deleting a secret makes it safe. |
| **4. Act, Escalate & Communicate** | Rotates exposed secrets FIRST, uses `git revert` on shared branches, writes a clean `moved` block, enforces Ansible `diff: false`, and catches all 4 AI IaC hazards. | Recommends `-lock=false`, `git reset --hard` on `main`, skipping secret rotation, or running `--diff` on unguarded secret templates. |
