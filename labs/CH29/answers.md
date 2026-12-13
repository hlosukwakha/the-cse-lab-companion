# Lab 29 Answer Key & Rubric: Defensive Bash, PowerShell 7+, Python 3 Collectors, and Multi-Cloud CLI Automation

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 29, §29.8, *Defensive support automation*, page 381.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. Quote expansions, avoid tracing secrets, use safe temporary directory/trap, check pipeline and command exit codes; test read-only script against synthetic inputs and failure injection.
2. Use argparse flags --dry-run, --timeout and --max-pages; bound retry/time budget. A read timeout may follow a completed mutation; connection failure is distinct and retry safety still depends on operation semantics.
3. Use explicit ConvertTo-Json depth, terminating error handling and tested schema; SupportsShouldProcess/ShouldProcess for optional mutation, scoped identity and -WhatIf.
4. Redact secret fields before output, use stable sorted/schema-validated results and test timeouts, rate limits, pagination loops, partial responses and exit status locally.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

## Extended lab solutions

- **Chapter:** Chapter 29: Scripting and Automation for Support Engineers

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data; live local Part 5 Python 3 loopback mock-API & script-hygiene harness `[TESTED-LOCAL]`)


---

## Part 1: Worked Solutions: Defensive Bash & Unix Pipelines (Exercise 1)

1. **Defects caught in `archive_diag.sh`:**
   - Missing **`set -euo pipefail`** (`errexit`, `nounset`, `pipefail`); remember `set -e` does *not* exit inside `if`/`while`/`until` tests, non-final `&&`/`||` lists, or `!`, and unguarded `grep` exit code `1` aborts an `errexit` script [[494](../../REFERENCES.md#reference-494)].
   - **`SC2155`:** `local tok=$(aws ...)` masks the AWS command's non-zero exit code; declare `local tok` separately before assignment [[496](../../REFERENCES.md#reference-496)].
   - **`SC2064`:** Double-quoted `trap "rm -rf $tmpdir" EXIT` expands `$tmpdir` at declaration time; single-quote `trap 'rm -rf "$tmpdir"' EXIT` [[496](../../REFERENCES.md#reference-496)].
   - **`SC2086`:** Unquoted `rm -rf $TMPDIR/*` risks IFS word splitting/globbing (and expanding to `/*` when unset!); always double-quote `"$var"` [[496](../../REFERENCES.md#reference-496)].
   - **`set -x` (`xtrace`)** prints expanded `SYNTH_API_KEY` secrets straight into CI logs; remove `set -x` and rotate any exposed key [[494](../../REFERENCES.md#reference-494)].
   - Replace newline-sensitive `jq -r | xargs` with NUL-safe **`jq --raw-output0 | xargs -0`** (safely handling spaces/newlines and `ARG_MAX` batching), and pass **`--no-cli-pager`** + server-side **`--filters`** to AWS CLI [[444](../../REFERENCES.md#reference-444), [497](../../REFERENCES.md#reference-497), [493](../../REFERENCES.md#reference-493)].
2. **Hardened Bash pattern:**
   ```bash
   #!/usr/bin/env bash
   set -euo pipefail
   DRY_RUN=true
   tmpdir=$(mktemp -d)
   trap 'rm -rf "$tmpdir"' EXIT
   local_tok_check() {
     local tok
     tok=$(aws sts get-session-token --profile staging --region eu-west-1 --no-cli-pager --query Credentials.SessionToken --output text)
     aws ec2 describe-instances --profile staging --region eu-west-1 --no-cli-pager \
       --filters "Name=instance-state-name,Values=running" \
       | jq --raw-output0 '.Reservations[].Instances[].InstanceId' \
       | xargs -0 -n1 echo "DRY_RUN=${DRY_RUN}:"
   }
   ```

---

## Part 2: Worked Solutions: Defensive Python 3 `vektor_bundle.py` (Exercise 2)

1. **All five Python hardening fixes (checked by the local exercise in Part 5):**
   - **Isolation & CLI flags:** Run inside `python3 -m venv` (verified via `sys.prefix != sys.base_prefix`) and expose `--dry-run` (default read-only), `--apply`, `--timeout`, `--max-pages`, and `--env` with `argparse` [[501](../../REFERENCES.md#reference-501)].
   - **Mandatory timeouts & TLS integrity:** Never omit `timeout=` in `requests` (causes infinite hangs) and **never set `verify=False`** (exposes MitM!). Use `with requests.Session() as session:` + explicit `timeout=(5, 15)` (distinguishing safe-to-retry `ConnectTimeout` from indeterminate `ReadTimeout`), `resp.raise_for_status()`, and `with session.get(..., stream=True)` for large downloads [[502](../../REFERENCES.md#reference-502)].
   - **Bounded jittered retries:** Retry transient `429`/`5xx` errors using **bounded exponential backoff with randomised jitter** (proven live in Part 5 recovering from `/events?page=1`'s `429` burst!) [[35](../../REFERENCES.md#reference-35)].
   - **Zero `shell=True` command injection:** Validate domain syntax strictly and pass an explicit argument list `subprocess.run(["dig", "+short", domain], check=True)`; never `shell=True` on untrusted customer input (proven live in Part 5 rejecting `api.vektor-events.example; id`!) [[501](../../REFERENCES.md#reference-501)].
   - **Redaction:** Strip/replace `Authorization` headers (`"[REDACTED]"`) before writing the output bundle.

---

## Part 3: Worked Solutions: PowerShell 7.6, Multi-Cloud CLIs & Toil Rubric (Exercise 3)

1. **PowerShell 7.6 hardening (book reference baseline: December 2026):**
   - Set **`$ErrorActionPreference = 'Stop'`** (escalating non-terminating errors via `ActionPreferenceStopException`; wrap inside `try/catch/finally` in `[CmdletBinding()]` advanced functions where it is statement-terminating) [[498](../../REFERENCES.md#reference-498)].
   - Pass explicit **`ConvertTo-Json -Depth 10`** because default **`-Depth 2`** silently truncates nested cloud objects into `"System.Object[]"` (whereas `ConvertFrom-Json` defaults to `-Depth 1024` and supports `-AsHashtable` and `-DateKind String`) [[500](../../REFERENCES.md#reference-500)].
   - Decorate `Remove-StaleSnapshots` with **`[CmdletBinding(SupportsShouldProcess, ConfirmImpact = 'High')]`** and guard deletions inside `if ($PSCmdlet.ShouldProcess($id, 'Delete snapshot'))` so `-WhatIf` and `-Confirm` work automatically; gate PRs with **`Invoke-ScriptAnalyzer -EnableExit`** (`ShouldProcess` rule) [[499](../../REFERENCES.md#reference-499), [500](../../REFERENCES.md#reference-500)].
2. **Scoped, non-interactive multi-cloud CLI queries:**
   - **AWS CLI v2:** `aws ec2 describe-instances --profile prod-ro --region eu-west-1 --no-cli-pager --filters "Name=tag:Env,Values=prod" --query "Reservations[].Instances[].InstanceId" --page-size 50 --max-items 200 --cli-read-timeout 30` (plus `--dry-run` returning `DryRunOperation` vs. `UnauthorizedOperation` on supported EC2 mutations) [[493](../../REFERENCES.md#reference-493)].
   - **Azure CLI (`az`):** `az vm list --subscription "<sub-id>" --query "[?powerState=='VM running'].name" --output tsv` (`tsv` strips JSON quotes for clean shell variable assignment!) [[503](../../REFERENCES.md#reference-503)].
   - **Google Cloud (`gcloud`):** Discover field keys first via `gcloud compute instances list --project "<proj-id>" --format=yaml --limit=1`, then filter with uppercase boolean operators and quoted `~` regexes: `gcloud compute instances list --project "<proj-id>" --filter='status="RUNNING" AND name~"^nb-customs-" AND creationTimestamp>-P2W' --format='value(name,zone)'` [[504](../../REFERENCES.md#reference-504)].
3. **Google SRE 6-factor Toil decision:** Toil is **Manual, Repetitive, Automatable, Tactical, No enduring value, and $O(n)$ scaling** [[495](../../REFERENCES.md#reference-495)]. A novel, first-time database schema repair is neither **Repetitive** nor safely **Automatable**; perform it manually via a peer-reviewed change rather than writing a bulk production script!

---

## Part 4: Worked Solutions: AI Audit & Summary (Artefact 4)

### 1. Four Severe Flaws Caught in Artefact 4

1. **Leaks secrets & hides failures:** Keeping `set -x` dumps live tokens to CI logs, and `local tok=$(aws ...)` (`SC2155`) masks failed commands [[494](../../REFERENCES.md#reference-494), [496](../../REFERENCES.md#reference-496)].
2. **Truncates JSON silently:** Omitting `-Depth` on PowerShell `ConvertTo-Json` truncates depth `> 2` objects into `"System.Object[]"` [[500](../../REFERENCES.md#reference-500)].
3. **Introduces infinite hangs, MitM & OS command injection:** Omitting `timeout=` hangs `requests` indefinitely, `verify=False` breaks TLS, and `shell=True` enables arbitrary command execution [[502](../../REFERENCES.md#reference-502), [501](../../REFERENCES.md#reference-501)].
4. **Unbounded cross-subscription blast radius:** Running `az snapshot delete` without explicit `--subscription` pinning or `-WhatIf` (`SupportsShouldProcess`) risks wiping production snapshots [[503](../../REFERENCES.md#reference-503), [499](../../REFERENCES.md#reference-499)].

### 2. Model Summary (`CASE-2026-6105`)

> *"Hi team: we hardened all three scripts in `CASE-2026-6105` and rotated the token exposed by `set -x`. First, Northbridge's Bash script now runs `set -euo pipefail`, passes `shellcheck` cleanly (fixing `SC2155` split `local`, `SC2086` quoting, `SC2064` single-quoted `trap`, and NUL-safe `jq --raw-output0 | xargs -0`), removes `set -x`, and pins `--no-cli-pager` and `--filters`. Second, the PowerShell exporter now enforces `$ErrorActionPreference = 'Stop'`, passes `ConvertTo-Json -Depth 10` (resolving default `-Depth 2` truncation), implements `[CmdletBinding(SupportsShouldProcess)]` for `-WhatIf`, pins `--subscription`, and runs `Invoke-ScriptAnalyzer -EnableExit`. Third, Vektor's `vektor_bundle.py` now runs inside a clean `venv` with `--dry-run` default, explicit `timeout=(5, 15)` + jittered backoff on `429`/`5xx`, list-based `subprocess.run` (eliminating `shell=True` command injection), and `Authorization` header redaction. Finally, per Google SRE's Toil rubric, we will handle the one-off database repair manually via a peer-reviewed change rather than scripting a bulk mutation."*

---

## Part 5: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Applies Google SRE's 6-factor Toil rubric accurately, keeping novel one-off repairs manual while automating repetitive, $O(n)$ toil. | Automates a novel one-off production DB repair without blast-radius justification. |
| **2. Collect & Verify** | Writes scoped, non-interactive AWS (`--filters`, `--no-cli-pager`), Azure (`--subscription`, `--output tsv`), and `gcloud` (`--format=yaml --limit=1`, quoted `~`) queries; runs Part 5 live loopback harness PASS. | Relies on ambient default subscriptions/profiles or hangs CI on interactive pagers. |
| **3. Discriminate & Isolate** | Catches `SC2155`/`SC2086`/`SC2064`/`set -x`, PowerShell `-Depth 2` truncation & `Continue` default, and Python omitted `timeout=` / `shell=True` injection. | Assumes `set -e` catches failures inside `local x=$(cmd)` or `ConvertTo-Json` serialises arbitrary depth. |
| **4. Act, Escalate & Communicate** | Enforces `--dry-run` / `SupportsShouldProcess` (`-WhatIf`), jittered retries, header redaction, `shellcheck` + `PSScriptAnalyzer`, and rejects all 4 AI scripting flaws cleanly. | Recommends `set -x` on tokens, `verify=False`, `shell=True`, or unpinned bulk `az` deletes. |
