# Lab 23: Polyglot Runtime Forensics: Stack Traces, Event-Loop Stalls, Container JVM OOMs, `EMFILE`, SemVer Drift, and `git bisect`

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 23, §23.7, *Application runtime failures*, page 300 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 23: Reading Code and Application Runtime Issues (Final Chapter of Part IV)

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (Parts 1–5 multi-runtime code & trace forensics); live local Part 6 Python 3 stdlib runtime-reproducer, `asyncio` blocking detector, SemVer `^`/`~` resolver, `git bisect` simulator & code-antipattern linter tagged `[TESTED-LOCAL]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline inspection of synthetic polyglot code/traces plus real local Python 3 stdlib execution; no external services or cloud account required)
- **Prerequisites:** Read Chapter 23, especially §23.1–§23.5.
- **Synthetic Data Notice:** All services (`kestrel-search-api`), package names (`date-kit`), JVM flags (`-Xmx950m`), ticket IDs (`CASE-2026-4915`), and code snippets are 100% synthetic. Treat every production memory/heap dump (`dotnet-dump`, JVM `.hprof`, core dumps) as a high-sensitivity secret-containing artefact; never upload raw dumps to public or unredacted support tickets.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Apply the five-minute unfamiliar-code reading protocol across Python, Java (JVM), Node.js, Go, and `.NET` without needing to be a full-time developer in all five runtimes.
2. **Collect and verify:** Read stack-frame order and chained exceptions accurately (`__cause__`, `jcmd`/JFR, `--enable-source-maps` & Diagnostic Reports, `GOTRACEBACK=all`/`-race`, `AggregateException`) while guarding memory-dump privacy and container OOM/GC-pause risks.
3. **Discriminate and isolate:** Diagnose Node.js ReDoS + `fs.readFileSync()` event-loop stalls, `"date-kit": "^2.4.0"` SemVer drift + `git bisect` isolation, Java `1 GiB` container `-Xmx950m` cgroup OOM kills, Go `&http.Client{}` zero-timeout hangs & `EMFILE` leaks, and `.NET` `throw ex;` (CA2200) stack-trace destruction.
4. **Act, escalate, and communicate:** Produce a clean, redacted Minimal Reproducible Example (MRE) escalation and reject a hazardous AI runtime-debugging recommendation.

---

## Synthetic Diagnostic Bundle (`CASE-2026-4915`)

Inspect all five synthetic artefacts below and complete Parts 1–5 before opening [worked solutions](answers.md).

### Artefact 1: Node.js Event-Loop Freeze & Zero-Code-Change Rebuild Regression (`kestrel-search-api`)

On **Kestrel Workbooks's** Node.js/TypeScript API (`kestrel-search-api`), all tenants stall for `12` seconds whenever one user submits a complex filter string; and after a clean Docker rebuild with zero application commits, date parsing suddenly broke:

```javascript
// search.js (synthetic excerpt)
const rules = JSON.parse(fs.readFileSync('/app/rules.json', 'utf8')); // runs per request!
const safeFilter = /^([a-z0-9]+)+$/;  // nested quantifier ReDoS!
```

```json
// package.json (no committed lockfile!)
{
  "dependencies": {
    "date-kit": "^2.4.0"
  }
}
```

*(Versions available in registry: `2.4.0`, `2.4.8`, `2.9.0`, `3.0.0`. Also note how `--enable-source-maps`, `--unhandled-rejections=throw`, `--max-old-space-size`, and Node.js Diagnostic Reports aid triage.)*

### Artefact 2: Java `1 GiB` Container Exit `137` (`-Xmx950m`)

**Vektor Telemetry & Billing API's** Java billing service runs inside a `1,024 MiB` (`1 GiB`) cgroup v2 container with `-Xmx950m` and keeps getting killed by Linux with exit code `137` (`OOMKilled: true`) even though JVM heap usage is under `900 MiB`.

### Artefact 3: Go Worker Infinite Hang & `EMFILE` File-Descriptor Exhaustion

Vektor's Go webhook dispatcher hangs indefinitely whenever a slow partner stops replying and eventually fails all new outbound calls with **`EMFILE: too many open files`**:

```go
// dispatcher.go (synthetic excerpt)
func sendWebhook(req *http.Request) error {
    client := &http.Client{} // default Timeout: 0 (no timeout!)
    resp, err := client.Do(req)
    if err != nil {
        return fmt.Errorf("dispatch failed: %w", err)
    }
    // missing: defer resp.Body.Close()
    if resp.StatusCode >= 400 {
        return errors.New("upstream error")
    }
    return nil
}
```

### Artefact 4: `.NET` `throw ex;` (CA2200), Sensitive `dotnet-dump` Upload & Python `asyncio`

1. **`.NET` invoice helper:**
   ```csharp
   catch (Exception ex) {
       logger.LogError(ex, "Invoice sync failed");
       throw ex; // CA2200!
   }
   ```
   A developer also asks to run `dotnet-dump collect` on a tight production container and attach the resulting `2 GiB` dump file directly to the public support ticket (or run `dotnet-gcdump` during peak traffic).
2. **Python `asyncio` importer:** A coroutine executes `time.sleep(2)` directly inside an `async def` handler, stalling concurrent tasks; a wrapper catches an exception without `raise ... from err`.

### Artefact 5: Flawed AI Runtime Recommendation (`CASE-2026-4915`)

> *"Fix `CASE-2026-4915` fast: keep `throw ex;` in `.NET` so your wrapper method appears clearly at the top; run `dotnet-dump collect` during peak traffic and paste the `2 GiB` dump link into Jira; fix the `1 GiB` Java container OOM by setting `-Xmx1024m` plus `-XX:+HeapDumpOnOutOfMemoryError` writing onto the container root overlay; and silence Go `EMFILE` permanently by raising `RLIMIT_NOFILE` to `10,000,000`."*

---

## Part 1: Node.js Event-Loop Starvation, SemVer `^`/`~` Drift & `git bisect` (Artefact 1)

1. **Isolate the `12 s` multi-tenant freeze:** Explain why `fs.readFileSync()` and the nested-quantifier regex (**ReDoS**) inside `kestrel-search-api` stall *every* concurrent tenant on that Node.js process (plus mention `process.nextTick()` and large `JSON.parse` hazards), and state the diagnostic flags (`--enable-source-maps`, `--max-old-space-size`, `--unhandled-rejections`, Diagnostic Reports).
2. **SemVer `^` vs. `~` & `git bisect`:** Under **SemVer 2.0.0** and npm range rules, determine which version `"date-kit": "^2.4.0"` resolves to versus `"~2.4.0"` (and note how `"^0.2.3"` behaves pre-`1.0.0`), explain why committed lockfiles prevent silent rebuild drift, and calculate the maximum number of steps **`git bisect`** needs to isolate one breaking commit across `1,000` commits.

---

## Part 2: JVM Container Memory Sizing & Safe Profiling (Artefact 2)

1. **Explain exit `137` under `-Xmx950m`:** Why does `-Xmx950m` inside a `1,024 MiB` container trigger Linux cgroup OOM kills (`137`) even when heap usage is `< 900 MiB`? Contrast Java heap vs. Metaspace vs. off-heap RSS (thread stacks, direct buffers).
2. **Safe JVM container flags & low-overhead diagnostics:** Write the recommended container-aware JVM flags (`-XX:+UseContainerSupport`, `-XX:MaxRAMPercentage=70.0`) and name two low-overhead tools (`jcmd <pid> Thread.print`, **Java Flight Recorder [JFR]**) preferred over peak-hour `-XX:+HeapDumpOnOutOfMemoryError` disk writes.

---

## Part 3: Go Zero-Timeout Hangs, Error Wrapping & Linux `EMFILE` Leaks (Artefact 3)

1. **Spot both Go bugs in `dispatcher.go`:** Explain why `&http.Client{}` hangs indefinitely (`Timeout: 0`) and why omitting `defer resp.Body.Close()` leaks TCP sockets until hitting Linux **`RLIMIT_NOFILE`** (`EMFILE`: *Too many open files*, why raising `ulimit -n` only masks the leak).
2. **Go error chains & debugging flags:** Explain how `%w` preserves wrapped errors for `errors.Is` / `errors.As` / `errors.Join`, and state when to use **`GOTRACEBACK=all`** and **`go test -race`**.

---

## Part 4: `.NET` Stack Preservation, Dump Privacy & Python `asyncio` / Chaining (Artefact 4)

1. **`.NET` exceptions & dump guardrails:** Explain why `throw ex;` (**CA2200**) destroys original stack frames (fix: bare **`throw;`**; also flatten `AggregateException`), and state the three hazards of running **`dotnet-dump`** / **`dotnet-gcdump`** carelessly in production containers (live PII/secrets in dumps, container OOM/disk exhaustion, and **`dotnet-gcdump` Generation 2 GC pause**).
2. **Python stack order, chaining & `asyncio`:** State which direction Python prints stack frames (most recent call **last**), explain how `raise NewError(...) from err` preserves **`__cause__`**, and explain how **`faulthandler`** and **`PYTHONASYNCIODEBUG=1`** (`asyncio` debug mode) expose hung threads and blocking `time.sleep()` calls.

---

## Part 5: Auditing the Flawed AI Advice, MRE & Customer Reply (Artefact 5)

1. Identify **all four** severe security, reliability, or diagnostic errors inside Artefact 5's AI recommendation.
2. Draft a concise (4–5 sentence) blame-free reply for `CASE-2026-4915` halting the public `dotnet-dump` upload and summarising clean fixes across Node.js/SemVer, Java `-XX:MaxRAMPercentage`, Go timeout + `Body.Close()`, and `.NET` bare `throw;`.

---

## Part 6 (Local Live Track): Real Python 3 Stdlib Exception-Chaining, `asyncio` Blocking, SemVer `^`/`~`, `git bisect` & Runtime Linter Harness (`[TESTED-LOCAL]`)

Run the `$0` offline Python 3 script below (zero external dependencies) to execute live: (1) Python `raise ... from` `__cause__` chaining, (2) real `asyncio` heartbeat latency stall under blocking `time.sleep()` vs. non-blocking `await asyncio.sleep()`, (3) SemVer `^2.4.0` → `2.9.0` vs. `~2.4.0` → `2.4.8` & `^0.2.3` → `0.2.9`, (4) `git bisect` over `1,000` commits in `<= 10` steps, and (5) multi-runtime code linter catching all 5 `CASE-2026-4915` defects:

```python
#!/usr/bin/env python3
"""Optional local Python 3 stdlib application-runtime diagnostics & code-antipattern harness ($0, offline).
Executes live locally to demonstrate:
  1. Python exception chaining: explicit `raise ... from err` preserving `__cause__` vs. swallowed `except:` losing root cause
  2. Python asyncio event-loop starvation: blocking `time.sleep()` inside a coroutine stalls concurrent tasks vs. `await asyncio.sleep()`
  3. SemVer 2.0.0 range resolution: npm caret `^2.4.0` drifts to `2.9.0` while tilde `~2.4.0` stays at `2.4.8` (plus `^0.2.3` pre-1.0 minor-breaking rule)
  4. Automated `git bisect` binary-search regression isolation over 1,000 synthetic commits in <= 10 steps
  5. Multi-runtime code & flag linter catching Node.js `*Sync`, Go `Timeout: 0` / unclosed body, JVM `-Xmx950m` in 1 GiB container, and .NET `throw ex;` (CA2200)
"""
import asyncio
import math
import re
import time


def demo_exception_chaining():
    try:
        try:
            raise ConnectionRefusedError("dial tcp 10.0.4.22:5432: connection refused")
        except ConnectionRefusedError as orig:
            raise RuntimeError("billing query failed") from orig
    except RuntimeError as exc:
        assert isinstance(exc.__cause__, ConnectionRefusedError)
        return type(exc.__cause__).__name__


async def measure_asyncio_event_loop(use_blocking: bool) -> float:
    """Measures latency of a lightweight heartbeat coroutine while another task runs."""
    heartbeat_delay = 0.0

    async def worker():
        if use_blocking:
            time.sleep(0.08)  # Blocks entire single-threaded event loop!
        else:
            await asyncio.sleep(0.08)

    async def heartbeat():
        nonlocal heartbeat_delay
        t0 = time.perf_counter()
        await asyncio.sleep(0.01)
        heartbeat_delay = time.perf_counter() - t0

    await asyncio.gather(heartbeat(), worker())
    return heartbeat_delay


def parse_semver(v: str):
    return tuple(int(x) for x in v.split("."))


def resolve_npm_range(spec: str, available: list) -> str:
    op = spec[0]
    maj, min_, pat = parse_semver(spec[1:])
    eligible = []
    for v in available:
        vmaj, vmin, vpat = parse_semver(v)
        if (vmaj, vmin, vpat) < (maj, min_, pat):
            continue
        if op == "^":
            if maj > 0 and vmaj == maj:
                eligible.append(v)
            elif maj == 0 and vmaj == 0 and vmin == min_:
                eligible.append(v)
        elif op == "~":
            if vmaj == maj and vmin == min_:
                eligible.append(v)
    return sorted(eligible, key=parse_semver)[-1]


def simulate_git_bisect(total_commits: int, first_bad_idx: int):
    lo, hi = 0, total_commits - 1
    steps = 0
    while lo < hi:
        mid = (lo + hi) // 2
        steps += 1
        if mid >= first_bad_idx:
            hi = mid
        else:
            lo = mid + 1
    return lo, steps


def lint_runtime_configs(snippets: dict, container_mib: int, jvm_xmx_mib: int):
    findings = []
    if "readFileSync(" in snippets.get("node", ""):
        findings.append("NODE_SYNC_EVENT_LOOP_BLOCK")
    go_code = snippets.get("go", "")
    if "&http.Client{}" in go_code and "Timeout:" not in go_code:
        findings.append("GO_HTTP_CLIENT_ZERO_TIMEOUT_HANG")
    if "http.Get(" in go_code or ("client.Do(" in go_code and "Body.Close()" not in go_code):
        findings.append("GO_UNCLOSED_BODY_EMFILE_LEAK")
    if (jvm_xmx_mib / container_mib) > 0.80:
        findings.append("JVM_XMX_TOO_CLOSE_TO_CGROUP_LIMIT")
    if re.search(r"\bthrow\s+ex\s*;", snippets.get("dotnet", "")):
        findings.append("DOTNET_CA2200_THROW_EX_RESETS_STACK")
    return findings


def main():
    # 1. Python __cause__ exception chaining
    assert demo_exception_chaining() == "ConnectionRefusedError"

    # 2. Live asyncio event-loop stall vs. non-blocking await
    blocked_sec = asyncio.run(measure_asyncio_event_loop(use_blocking=True))
    nonblocked_sec = asyncio.run(measure_asyncio_event_loop(use_blocking=False))
    assert blocked_sec >= 0.07 and nonblocked_sec < 0.05

    # 3. SemVer ^ vs. ~ drift (date-kit)
    versions = ["2.4.0", "2.4.8", "2.9.0", "3.0.0"]
    assert resolve_npm_range("^2.4.0", versions) == "2.9.0"
    assert resolve_npm_range("~2.4.0", versions) == "2.4.8"
    assert resolve_npm_range("^0.2.3", ["0.2.3", "0.2.9", "0.3.0"]) == "0.2.9"

    # 4. git bisect O(log N) search over 1,000 commits
    found, steps = simulate_git_bisect(1000, first_bad_idx=643)
    assert found == 643 and steps <= math.ceil(math.log2(1000))

    # 5. Multi-runtime CASE-2026-4915 anti-pattern linter
    bad_snips = {
        "node": "const cfg = fs.readFileSync('/app/rules.json');",
        "go": "client := &http.Client{}; resp, _ := client.Do(req)",
        "dotnet": "catch (Exception ex) { log(ex); throw ex; }",
    }
    assert set(lint_runtime_configs(bad_snips, container_mib=1024, jvm_xmx_mib=950)) == {
        "NODE_SYNC_EVENT_LOOP_BLOCK",
        "GO_HTTP_CLIENT_ZERO_TIMEOUT_HANG",
        "GO_UNCLOSED_BODY_EMFILE_LEAK",
        "JVM_XMX_TOO_CLOSE_TO_CGROUP_LIMIT",
        "DOTNET_CA2200_THROW_EX_RESETS_STACK",
    }
    clean_snips = {
        "node": "const cfg = await fs.promises.readFile('/app/rules.json');",
        "go": "client := &http.Client{Timeout: 10 * time.Second}; resp, _ := client.Do(req); defer resp.Body.Close()",
        "dotnet": "catch (Exception ex) { log(ex); throw; }",
    }
    assert lint_runtime_configs(clean_snips, container_mib=1024, jvm_xmx_mib=716) == []

    print(
        f"RUNTIME_DIAG_HARNESS: PASS (Python __cause__, asyncio {blocked_sec*1000:.1f}ms->{nonblocked_sec*1000:.1f}ms, "
        f"SemVer ^2.4.0->2.9.0, git bisect {steps} steps, 5/5 linter checks)"
    )


if __name__ == "__main__":
    main()
```

---

## Part 7: Self-Verification and Cleanup

1. Compare your answers, MRE fixes, and customer reply against [worked solutions](answers.md).
2. **Cleanup:** Parts 1–5 are offline `[SYNTHETIC-ARTIFACT]` exercises and Part 6 runs strictly in memory with zero external files or network calls; no teardown is required.
