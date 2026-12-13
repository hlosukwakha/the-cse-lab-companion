# Lab 29: Hardening Support Automation: Defensive Bash, PowerShell 7+, Python 3 Collectors, and Multi-Cloud CLIs

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 29, §29.8, *Defensive support automation*, page 381 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 29: Scripting and Automation for Support Engineers

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (Parts 1–4 Bash/PowerShell/Python/Cloud-CLI hardening exercises); live local Part 5 Python 3 stdlib loopback mock-API server, timeout/jittered-retry bundle collector, command-injection guard & Bash/PowerShell static-hygiene auditor tagged `[TESTED-LOCAL]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline inspection of synthetic broken scripts + live local loopback `127.0.0.1` mock-API execution in Python 3 stdlib; zero cloud credentials or spend)
- **Prerequisites:** Read Chapter 29, especially §29.1–§29.6.
- **Synthetic Data Notice:** All API endpoints, scripts (`vektor_bundle.py`), dummy keys (`SYNTH_API_KEY`, `SYNTH_DEMO_TOKEN_NOT_REAL`), and ticket IDs (`CASE-2026-6105`) are 100% synthetic. Never pass untrusted input to Python `subprocess(..., shell=True)`, never run `set -x` over live secrets, never disable TLS verification (`verify=False`), and never run bulk cloud CLI mutations without `--dry-run`/`-WhatIf` and explicit scope pinning.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Apply Google SRE's six-factor **Toil** rubric to distinguish repetitive automatable toil from a novel one-off database repair.
2. **Collect and verify:** Construct read-only, non-interactive cloud CLI queries across **AWS CLI v2** (`--filters`, `--query`, `--no-cli-pager`, `--dry-run`), **Azure CLI** (`--subscription`, `--query`, `--output tsv`), and **Google Cloud `gcloud`** (`--project`, `--filter`, `--format=yaml --limit=1`).
3. **Discriminate and isolate:** Diagnose all five Bash defects (`SC2155`, `SC2086`, `SC2064`, missing `set -euo pipefail`, `set -x` token leak), PowerShell's `ConvertTo-Json` default `-Depth 2` truncation + missing `SupportsShouldProcess`, and Python's omitted `requests` `timeout=` + `shell=True` command injection.
4. **Act, escalate, and communicate:** Build and run a live local timeout/jittered-retry redacted Python bundle collector (`vektor_bundle.py`), harden Bash/PowerShell scripts for `shellcheck` and `PSScriptAnalyzer`, and reject flawed AI scripting shortcuts.

---

## Synthetic Diagnostic Bundle (`CASE-2026-6105`)

Inspect all four synthetic artefacts below and complete Parts 1–4 before opening [worked solutions](answers.md).

### Exercise 1 Artefact: Buggy Northbridge Bash Diagnostic Script (`archive_diag.sh`)

**Analysis only:** Deliberately unsafe example. Do not execute it.

```bash
#!/usr/bin/env bash
set -x
SYNTH_API_KEY="SYNTH_DEMO_TOKEN_NOT_REAL"

fetch_and_clean() {
  local tok=$(aws sts get-session-token --query Credentials.SessionToken)
  tmpdir=$(mktemp -d)
  trap "rm -rf $tmpdir" EXIT
  aws ec2 describe-instances | jq -r '.Reservations[].Instances[].InstanceId' | xargs -n1 echo
  rm -rf $TMPDIR/*
}
fetch_and_clean
```

*(Contains 5 classic Bash/ShellCheck/CLI defects: missing `set -euo pipefail`, `SC2155`, `SC2064`, `SC2086`, `set -x` leaking `SYNTH_API_KEY`, plus missing AWS `--no-cli-pager` / `--filters` and missing NUL-safe `jq --raw-output0 | xargs -0`.)*

### Exercise 2 Artefact: Buggy Vektor Python Collector (`vektor_bundle.py`)

**Analysis only:** Deliberately unsafe example. Do not execute it.

```python
import requests, subprocess

def collect(domain, token):
    # Bug 1: no timeout= (hangs forever on blackholed socket!), no retries, no max-pages cap, no venv/argparse --dry-run
    r = requests.get("https://api.vektor-events.example/events", headers={"Authorization": f"Bearer {token}"}, verify=False)
    # Bug 2: OS command injection via shell=True on untrusted customer domain!
    out = subprocess.run(f"dig +short {domain}", shell=True, capture_output=True, text=True)
    return {"events": r.json(), "dns": out.stdout, "raw_auth": f"Bearer {token}"}
```

### Exercise 3 Artefact: PowerShell 7.6 Exporter, Cloud CLI Queries & Toil Decision

1. **Buggy PowerShell 7.6 script (Northbridge Azure VM inventory & cleanup):**
   **Analysis only:** Deliberately unsafe example. Do not execute it.

   ```powershell
   $vms = az vm list | ConvertFrom-Json
   $vms | ConvertTo-Json | Out-File ./vm_inventory.json   # Nested NICs turn into "System.Object[]" !
   function Remove-StaleSnapshots {
       param([string[]]$Ids)
       foreach ($id in $Ids) { az snapshot delete --ids $id }
   }
   ```
2. **One-off automation request:** An engineer asks to write a quick unpinned script to execute a first-time, one-off database schema repair across production accounts.

### Artefact 4: Flawed AI Scripting Recommendation (`CASE-2026-6105`)

> *"Fix `CASE-2026-6105` fast: keep `set -x` at the top of `archive_diag.sh` and `local tok=$(aws ...)` on one line for readability; skip `-Depth` on PowerShell `ConvertTo-Json` to keep output compact; in Python, keep `requests.get(url, verify=False)` without a timeout so slow staging endpoints never fail and keep `subprocess.run(f'dig {domain}', shell=True)` for simplicity; and run `az snapshot delete` without `--subscription` or `-WhatIf` so cleanup runs unattended."*

---

## Part 1: Hardening the Broken Bash Script & Safe Unix Pipelines (Exercise 1)

1. **Identify all defects in `archive_diag.sh`:** Explain `set -euo pipefail` (including exact `set -e` exceptions for `if`/`while`/`||`/`!` and `grep` exit code `1`), **`SC2155`** (`local`/`export`/`readonly` masking exit codes), **`SC2086`** (unquoted word splitting/globbing), **`SC2064`** (premature double-quoted `trap` expansion), why **`set -x`** must never run over secrets, and how **`jq --raw-output0 | xargs -0`** prevents whitespace/newline breakage and handles `ARG_MAX`.
2. **Rewrite `archive_diag.sh` cleanly:** Add `set -euo pipefail`, split `local tok`, double-quote variables, single-quote `trap`, pass `--no-cli-pager`, `--profile`/`--region`, and server-side `--filters`, and add a `--dry-run` default.

---

## Part 2: Hardening `vektor_bundle.py` (Exercise 2)

1. **Fix all five Python defects:** Specify how to (a) isolate dependencies via `python3 -m venv` (checking `sys.prefix != sys.base_prefix`), (b) define `--dry-run` / `--timeout` / `--max-pages` flags via `argparse`, (c) enforce explicit `requests` **`timeout=(connect, read)`** inside `with requests.Session()` (distinguishing safe-to-retry `ConnectTimeout` from indeterminate `ReadTimeout`, closing `stream=True` in `with` blocks, removing `verify=False`, and applying **bounded exponential backoff with randomised jitter** on `429`/`5xx`), (d) replace `shell=True` with validated argument lists `subprocess.run(["dig", "+short", domain], check=True)`, and (e) redact `Authorization` headers before saving output.

---

## Part 3: PowerShell 7.6 Hardening, Multi-Cloud CLI Queries & Toil Rubric (Exercise 3)

1. **Harden the PowerShell script:** Explain why `ConvertTo-Json` produced `"System.Object[]"` (default **`-Depth 2`** truncation vs. `ConvertFrom-Json` `-Depth 1024`, `-AsHashtable`, `-DateKind String`), add `$ErrorActionPreference = 'Stop'` (noting `[CmdletBinding()]` statement- vs. script-termination nuance), wrap `Remove-StaleSnapshots` in **`[CmdletBinding(SupportsShouldProcess)]`** + `$PSCmdlet.ShouldProcess()` (`-WhatIf`/`-Confirm`), and state the CI linting command (**`Invoke-ScriptAnalyzer -EnableExit`**).
2. **Write read-only scoped queries across all three cloud CLIs (Dec 2026):**
   - **AWS CLI v2:** Pin `--profile`/`--region`, use server-side `--filters` + JMESPath `--query`, pass `--no-cli-pager`, bound with `--max-items`/`--page-size`, and note `--dry-run` (`DryRunOperation` vs. `UnauthorizedOperation`) + `60 s` default `--cli-read-timeout`.
   - **Azure CLI (`az`):** Pin `--subscription`, filter via `--query`, and capture unquoted shell scalars via `--output tsv`.
   - **Google Cloud (`gcloud`):** Pin `--project`, discover fields via `--format=yaml --limit=1`, filter with uppercase `AND`/`OR`/`NOT`, `key:*`, quoted `~` regex, and `-P2W`, and output via `--format=value(...)` / `json`.
3. **Evaluate the one-off DB repair using Google SRE's 6-factor Toil rubric:** State why a novel, first-time database repair should *not* be scripted into a bulk production mutation.

---

## Part 4: Auditing the Flawed AI Advice & Customer/Team Guidance (Artefact 4)

1. Identify **all four** severe security, data-loss, or reliability errors inside Artefact 4's AI recommendation.
2. Draft a concise (4–5 sentence) blame-free summary for `CASE-2026-6105` detailing the Bash (`shellcheck`), PowerShell (`-Depth 10` / `-WhatIf`), Python (`timeout=(5, 15)`, list-based `subprocess`, header redaction), and Toil-rubric remediations.

---

## Part 5 (Local Live Track): Real Local Loopback Mock-API, Timeout/Jittered-Retry Collector & Script-Hygiene Harness (`[TESTED-LOCAL]`)

Run the `$0` offline Python 3 script below (zero external dependencies; starts an in-process `127.0.0.1` mock server and shuts it down cleanly) to execute live: (1) all 8 Bash/PowerShell static-hygiene lint checks, (2) real timeout detection against a slow `/slow` endpoint, (3) real `429` recovery via jittered exponential backoff + `max_pages=2` cap + `Authorization` redaction, (4) command-injection rejection (`api.vektor-events.example; id`) + safe list-based `subprocess.run`, and (5) Google SRE 6-factor Toil classification:

```python
#!/usr/bin/env python3
"""Self-contained local Python 3 stdlib loopback mock-API, timeout/jittered-retry collector & script-hygiene harness ($0, offline).
Runs an in-process 127.0.0.1 HTTP mock server (cleaned up cleanly on exit) to verify live:
  1. Bash & PowerShell static-hygiene auditor catching SC2155 (`local tok=$(...)`), SC2086 (unquoted `$TMPDIR`),
     SC2064 (double-quoted `trap`), missing `set -euo pipefail`, `set -x` secret leak, PowerShell `ConvertTo-Json`
     default `-Depth 2` truncation, missing `SupportsShouldProcess`, and missing `$ErrorActionPreference = 'Stop'`
  2. Live local `vektor_bundle.py` collector against 127.0.0.1 mock API:
     - Explicit timeout catches a slow/blackholed `/slow` endpoint in ~0.15s instead of hanging indefinitely
     - Bounded exponential backoff with jitter recovers cleanly from a synthetic `429` burst on `/events?page=1`
     - Pagination cap (`--max-pages 2`), `--dry-run` safety default, and automatic `Authorization` header redaction
  3. Subprocess command-injection guard: validates domain tokens & uses list args (refusing `shell=True`)
  4. Google SRE 6-factor Toil classifier distinguishing repetitive automatable toil from one-off DB repairs
"""
import http.server
import json
import random
import re
import socket
import socketserver
import subprocess
import sys
import threading
import time
import urllib.error
import urllib.request


class MockVektorHandler(http.server.BaseHTTPRequestHandler):
    attempt_counts = {"page1": 0}

    def log_message(self, format, *args):
        return  # Keep harness stdout concise

    def do_GET(self):
        if self.path == "/slow":
            time.sleep(0.6)
            self.send_response(200)
            self.end_headers()
            self.wfile.write(b'{"status":"late"}')
            return
        if self.path == "/events?page=1":
            MockVektorHandler.attempt_counts["page1"] += 1
            if MockVektorHandler.attempt_counts["page1"] == 1:
                self.send_response(429)
                self.send_header("Retry-After", "0.02")
                self.end_headers()
                self.wfile.write(b'{"error":"rate_limited"}')
                return
            self.send_response(200)
            self.send_header("Content-Type", "application/json")
            self.end_headers()
            payload = {
                "page": 1,
                "next_page": 2,
                "items": [{"id": "evt-101", "headers": {"Authorization": "Bearer SYNTH_DEMO_TOKEN_NOT_REAL"}}],
            }
            self.wfile.write(json.dumps(payload).encode("utf-8"))
            return
        if self.path == "/events?page=2":
            self.send_response(200)
            self.send_header("Content-Type", "application/json")
            self.end_headers()
            payload = {
                "page": 2,
                "next_page": 3,
                "items": [{"id": "evt-102", "headers": {"Authorization": "Bearer SYNTH_DEMO_TOKEN_NOT_REAL"}}],
            }
            self.wfile.write(json.dumps(payload).encode("utf-8"))
            return
        self.send_response(404)
        self.end_headers()


class ReusableTCPServer(socketserver.ThreadingMixIn, socketserver.TCPServer):
    allow_reuse_address = True
    daemon_threads = True


def fetch_with_jittered_retry(url: str, timeout_s: float = 0.2, max_attempts: int = 3) -> dict:
    rng = random.Random(42)
    for attempt in range(1, max_attempts + 1):
        try:
            with urllib.request.urlopen(url, timeout=timeout_s) as resp:
                return json.loads(resp.read().decode("utf-8"))
        except urllib.error.HTTPError as exc:
            if exc.code in (429, 500, 502, 503, 504) and attempt < max_attempts:
                base = 0.02 * (2 ** (attempt - 1))
                time.sleep(rng.uniform(0.0, base))
                continue
            raise


def redact_bundle(items: list) -> list:
    redacted = []
    for item in items:
        copy_item = json.loads(json.dumps(item))
        if "Authorization" in copy_item.get("headers", {}):
            copy_item["headers"]["Authorization"] = "[REDACTED]"
        redacted.append(copy_item)
    return redacted


def safe_domain_probe_cmd(domain: str) -> list:
    if not re.fullmatch(r"[A-Za-z0-9.-]{1,253}", domain):
        raise ValueError(f"Rejected unsafe domain input (command injection attempt): {domain!r}")
    return ["dig", "+short", domain]


def lint_bash_and_powershell(bash_src: str, ps_src: str) -> list:
    issues = []
    if "set -euo pipefail" not in bash_src:
        issues.append("BASH_MISSING_STRICT_MODE")
    if re.search(r"\b(local|export|readonly)\s+\w+=\$\(", bash_src):
        issues.append("BASH_SC2155_MASKED_EXIT_CODE")
    if re.search(r"rm\s+-rf\s+\$\w+", bash_src):
        issues.append("BASH_SC2086_UNQUOTED_EXPANSION")
    if re.search(r'trap\s+"[^"]*\$\w+', bash_src):
        issues.append("BASH_SC2064_PREMATURE_TRAP_EXPANSION")
    if re.search(r"\bset\s+-x\b", bash_src):
        issues.append("BASH_XTRACE_SECRET_LEAK_RISK")
    if "ConvertTo-Json" in ps_src and "-Depth" not in ps_src:
        issues.append("PS_CONVERTTO_JSON_DEFAULT_DEPTH_2_TRUNCATION")
    if "SupportsShouldProcess" not in ps_src:
        issues.append("PS_MISSING_SUPPORTS_SHOULD_PROCESS_WHATIF")
    if "$ErrorActionPreference = 'Stop'" not in ps_src:
        issues.append("PS_MISSING_ERROR_ACTION_STOP")
    return issues


def classify_toil(props: dict) -> str:
    score = sum(bool(props.get(k)) for k in ("manual", "repetitive", "automatable", "tactical", "no_enduring_value", "linear_scaling"))
    return "AUTOMATE_TOIL" if (props.get("repetitive") and props.get("automatable") and score >= 5) else "KEEP_MANUAL_OR_ENGINEERING"


def main():
    # 1. Static Bash & PowerShell audit (CASE-2026-6105)
    buggy_bash = 'set -x\nlocal tok=$(aws sts get-session-token)\ntrap "rm -rf $tmpdir" EXIT\nrm -rf $TMPDIR/*\n'
    buggy_ps = '$vms = az vm list | ConvertFrom-Json\n$vms | ConvertTo-Json\n'
    assert set(lint_bash_and_powershell(buggy_bash, buggy_ps)) == {
        "BASH_MISSING_STRICT_MODE",
        "BASH_SC2155_MASKED_EXIT_CODE",
        "BASH_SC2086_UNQUOTED_EXPANSION",
        "BASH_SC2064_PREMATURE_TRAP_EXPANSION",
        "BASH_XTRACE_SECRET_LEAK_RISK",
        "PS_CONVERTTO_JSON_DEFAULT_DEPTH_2_TRUNCATION",
        "PS_MISSING_SUPPORTS_SHOULD_PROCESS_WHATIF",
        "PS_MISSING_ERROR_ACTION_STOP",
    }
    clean_bash = 'set -euo pipefail\nlocal tok\ntok=$(aws sts get-session-token --no-cli-pager)\ntrap \'rm -rf "$tmpdir"\' EXIT\n'
    clean_ps = "[CmdletBinding(SupportsShouldProcess)]\n$ErrorActionPreference = 'Stop'\n$vms | ConvertTo-Json -Depth 10\n"
    assert lint_bash_and_powershell(clean_bash, clean_ps) == []

    # 2. Live loopback mock server testing explicit timeout, 429 jittered retry, max-pages cap & redaction
    server = ReusableTCPServer(("127.0.0.1", 0), MockVektorHandler)
    port = server.server_address[1]
    thread = threading.Thread(target=server.serve_forever, daemon=True)
    thread.start()
    try:
        # 2a. Explicit timeout stops blackholed `/slow` call cleanly instead of hanging forever
        timed_out = False
        try:
            urllib.request.urlopen(f"http://127.0.0.1:{port}/slow", timeout=0.15)
        except (TimeoutError, socket.timeout, urllib.error.URLError):
            timed_out = True
        assert timed_out is True

        # 2b. Paginated collection capped at max_pages=2 with 429 jittered backoff + header redaction
        collected = []
        page = 1
        max_pages = 2
        while page <= max_pages:
            data = fetch_with_jittered_retry(f"http://127.0.0.1:{port}/events?page={page}", timeout_s=0.5)
            collected.extend(data["items"])
            page = data.get("next_page", max_pages + 1)
        redacted = redact_bundle(collected)
        assert len(redacted) == 2
        assert all(item["headers"]["Authorization"] == "[REDACTED]" for item in redacted)
        assert MockVektorHandler.attempt_counts["page1"] == 2
    finally:
        server.shutdown()
        server.server_close()

    # 3. Command-injection rejection + safe list-based subprocess execution
    assert safe_domain_probe_cmd("api.vektor-events.example") == ["dig", "+short", "api.vektor-events.example"]
    rejected = False
    try:
        safe_domain_probe_cmd("api.vektor-events.example; id")
    except ValueError:
        rejected = True
    assert rejected is True
    proc = subprocess.run([sys.executable, "-c", "print('SAFE_LIST_EXEC')"], capture_output=True, text=True, check=True)
    assert proc.stdout.strip() == "SAFE_LIST_EXEC"

    # 4. Google SRE 6-factor Toil check (repetitive audit vs. one-off DB repair)
    assert classify_toil({"manual": True, "repetitive": True, "automatable": True, "tactical": True, "no_enduring_value": True, "linear_scaling": True}) == "AUTOMATE_TOIL"
    assert classify_toil({"manual": True, "repetitive": False, "automatable": False, "tactical": True, "no_enduring_value": False, "linear_scaling": False}) == "KEEP_MANUAL_OR_ENGINEERING"

    print(
        "SCRIPT_SAFETY_HARNESS: PASS (8/8 Bash/PS lint checks, loopback timeout caught, "
        "429 jittered retry + max_pages=2 + redaction PASS, shell=True injection blocked)"
    )


if __name__ == "__main__":
    main()
```

---

## Part 6: Self-Verification and Cleanup

1. Compare your hardened Bash/PowerShell/Python code, multi-cloud CLI queries, Toil decision, and summary against [worked solutions](answers.md).
2. **Cleanup:** Parts 1–4 are offline `[SYNTHETIC-ARTIFACT]` exercises and Part 5 runs strictly in memory on an ephemeral loopback port (`127.0.0.1:0`) that shuts down automatically in `finally`; zero leftover files or cloud spend.
