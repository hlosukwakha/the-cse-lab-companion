# Lab 23 Answer Key & Rubric: Multi-Runtime Stack Traces, Event-Loop Stalls, Container JVM OOMs, `EMFILE`, and Dependency Drift

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 23, §23.7, *Application runtime failures*, page 300.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. Both synchronous I/O and regex can starve the event loop; correlate event-loop delay with profiling, I/O timing and bounded input-size reproduction.
2. 950 MiB heap in 1,024 MiB container leaves little room for metaspace, stacks, direct buffers and native overhead. Inspect RSS/cgroup events, GC/JFR or approved low-overhead diagnostics in staging.
3. Set explicit HTTP client/request context timeout; close response bodies on every successful response and consume as appropriate for reuse. Preserve wrapped error causes and classify timeout/refusal.
4. Compare resolved lockfile versions and version constraints; pin reproducible dependencies, use a minimal test and git bisect over known good/bad commits in a disposable checkout.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

## Extended lab solutions

- **Chapter:** Chapter 23: Reading Code and Application Runtime Issues (Final Chapter of Part IV)

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data; live local Part 6 Python 3 runtime harness `[TESTED-LOCAL]`)


---

## Part 1: Worked Solutions: Node.js Event Loop, SemVer Drift & `git bisect` (Artefact 1)

1. **Why `kestrel-search-api` froze across all tenants:** Node.js executes JavaScript on a single event-loop thread; running synchronous I/O (`fs.readFileSync()`) and catastrophic-backtracking regexes (**ReDoS**) (alongside giant `JSON.parse` or recursive `process.nextTick()`) stalls *every* concurrent socket on that process [[425](../../REFERENCES.md#reference-425)]. Enable **`--enable-source-maps`** for readable TypeScript frames, cap V8 heap safely below container limits with **`--max-old-space-size`**, respect default **`--unhandled-rejections=throw`**, and capture **Node.js Diagnostic Reports** when needed [[430](../../REFERENCES.md#reference-430)].
2. **SemVer `^` vs. `~` & `git bisect`:** Under **SemVer 2.0.0** and npm range semantics, `"date-kit": "^2.4.0"` upgrades across minor releases to **`2.9.0`** (whereas `"~2.4.0"` restricts to patch **`2.4.8`**, and pre-`1.0.0` `"^0.2.3"` restricts to **`0.2.9`** because minor increments can break pre-1.0 APIs) [[426](../../REFERENCES.md#reference-426), [427](../../REFERENCES.md#reference-427)]. Committing dependency lockfiles prevents silent rebuild drift. To isolate one breaking commit across `1,000` commits, **`git bisect`** requires at most **`10` binary-search steps** (`2^10 = 1,024`, checked by the local exercise in Part 6) [[419](../../REFERENCES.md#reference-419)].

---

## Part 2: Worked Solutions: JVM Container Memory & Safe Profiling (Artefact 2)

1. **Why `-Xmx950m` triggered exit `137` in a `1,024 MiB` container:** `-Xmx` bounds only the **Java heap**, leaving only `74 MiB` for Metaspace, thread stacks, code cache, and direct buffers; pushing total process RSS past the Linux cgroup v2 `memory.max` ceiling so the kernel OOM-kills the container with exit `137` [[428](../../REFERENCES.md#reference-428), [353](../../REFERENCES.md#reference-353)].
2. **Safe container sizing & profiling:** Enable **`-XX:+UseContainerSupport`** (default on modern JVMs) and set **`-XX:MaxRAMPercentage=70.0`** (leaving `~30%` headroom for off-heap memory) [[428](../../REFERENCES.md#reference-428)]. Prefer low-overhead **`jcmd <pid> Thread.print`** and **Java Flight Recorder (JFR)** over peak-hour **`-XX:+HeapDumpOnOutOfMemoryError`** writes onto small container disks (and treat any `.hprof` dump as high-sensitivity PII/secrets) [[429](../../REFERENCES.md#reference-429)].

---

## Part 3: Worked Solutions: Go Timeouts, Error Wrapping & `EMFILE` (Artefact 3)

1. **Two bugs in `dispatcher.go`:**
   - `&http.Client{}` defaults to **`Timeout: 0`** (wait forever), causing goroutines to hang indefinitely on stalled partner endpoints; always configure an explicit `Timeout` (e.g., `10 * time.Second`) [[420](../../REFERENCES.md#reference-420)].
   - Omitting **`defer resp.Body.Close()`** leaks open TCP file descriptors until the process hits Linux **`RLIMIT_NOFILE`** (`getrlimit(2)` / `open(2)`) and fails with **`EMFILE`** (*Too many open files*); raising `ulimit -n` only postpones the crash without fixing the leak [[421](../../REFERENCES.md#reference-421), [420](../../REFERENCES.md#reference-420)].
2. **Go error chains & diagnostics:** Wrapping with `fmt.Errorf("...: %w", err)` preserves wrapped errors for **`errors.Is`**, **`errors.As`**, and **`errors.Join`** [[431](../../REFERENCES.md#reference-431)]. Use **`GOTRACEBACK=all`** to inspect all goroutines during hangs/panics, and run staging tests with **`go test -race`** to catch concurrent data races [[420](../../REFERENCES.md#reference-420)].

---

## Part 4: Worked Solutions: `.NET` Stack Preservation, Dump Privacy & Python `asyncio` (Artefact 4)

1. **`.NET` exceptions & dump guardrails:** Writing `throw ex;` (**CA2200**) resets and destroys the original stack trace; always use bare **`throw;`** (or `ExceptionDispatchInfo`) and flatten **`AggregateException`** before logging [[423](../../REFERENCES.md#reference-423)]. Never attach a `2 GiB` **`dotnet-dump`** to a public support ticket: memory dumps expose live tokens and customer PII, capturing `dotnet-dump` inside tight containers risks **cgroup OOM kills**, and **`dotnet-gcdump`** triggers a **Generation 2 GC pause** stalling live requests [[432](../../REFERENCES.md#reference-432), [353](../../REFERENCES.md#reference-353)].
2. **Python stack order, chaining & `asyncio`:** Python prints the **most recent call last** (read bottom-up); `raise NewError(...) from err` preserves the original exception in **`__cause__`** (checked by the local exercise in Part 6) [[422](../../REFERENCES.md#reference-422)]. Use **`faulthandler`** to dump hung thread tracebacks and **`PYTHONASYNCIODEBUG=1`** (`asyncio` debug mode) to catch blocking calls like `time.sleep()` starving the event loop (proven live in Part 6 delaying the heartbeat by `> 70 ms` vs. `< 50 ms` for `await asyncio.sleep()`) [[422](../../REFERENCES.md#reference-422), [424](../../REFERENCES.md#reference-424)].

---

## Part 5: Worked Solutions: AI Audit & Customer Reply (Artefact 5)

### 1. Four Severe Flaws Caught in Artefact 5

1. **Destroys stack traces:** `throw ex;` (**CA2200**) wipes the real failure line; always use bare `throw;` [[423](../../REFERENCES.md#reference-423)].
2. **Leaks secrets & risks container OOM:** Capturing `dotnet-dump` during peak traffic risks OOM kills, and pasting a `2 GiB` memory dump link into Jira exposes live customer PII and credentials [[432](../../REFERENCES.md#reference-432)].
3. **Guarantees JVM OOM & fills container disk:** `-Xmx1024m` leaves zero off-heap headroom in a `1 GiB` container (use `-XX:MaxRAMPercentage=70.0`), and writing `.hprof` heap dumps onto a small container overlay exhausts host disk [[428](../../REFERENCES.md#reference-428), [429](../../REFERENCES.md#reference-429), [353](../../REFERENCES.md#reference-353)].
4. **Masks a real FD leak:** Setting `RLIMIT_NOFILE` to `10,000,000` delays `EMFILE` without fixing missing `defer resp.Body.Close()` [[421](../../REFERENCES.md#reference-421), [420](../../REFERENCES.md#reference-420)].

### 2. Model Customer Reply (`CASE-2026-4915`)

> *"Hi team: please do **not** upload the `2 GiB` `dotnet-dump` to this ticket, as memory dumps contain live tokens and customer PII (and taking full dumps inside tight containers risks OOM kills). We isolated all four root causes in `CASE-2026-4915` cleanly from your redacted code excerpts and traces: (1) on Kestrel's `kestrel-search-api`, `fs.readFileSync()` and a nested-quantifier ReDoS regex are blocking the single-threaded Node.js event loop across all users, while `"date-kit": "^2.4.0"` drifted to `2.9.0` without a lockfile; replacing the synchronous call/regex and committing a lockfile fixes both; (2) on Vektor's `1 GiB` Java container, `-Xmx950m` left insufficient off-heap headroom, causing cgroup exit `137`; switching to `-XX:+UseContainerSupport -XX:MaxRAMPercentage=70.0` (and profiling with JFR/`jcmd` if needed) resolves it cleanly; (3) on Vektor's Go dispatcher, `&http.Client{}` defaults to `Timeout: 0` and omits `defer resp.Body.Close()`, causing infinite hangs and `EMFILE` descriptor leaks; adding a `10 s` timeout and closing bodies fixes both; and (4) switching `.NET` from `throw ex;` (CA2200) to bare `throw;` will preserve original stack frames cleanly."*

---

## Part 6: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Applies the 5-minute code-reading protocol cleanly across Python, Java, Node.js, Go, and `.NET`, separating stack-frame order and container cgroup vs. runtime heap limits. | Reads Python traces top-down or assumes `-Xmx` caps total JVM container memory. |
| **2. Collect & Verify** | Uses `faulthandler`/`PYTHONASYNCIODEBUG=1`, `jcmd`/JFR, `--enable-source-maps`, `GOTRACEBACK=all`/`-race`, and `git bisect`; runs Part 6 Python runtime harness PASS. | Requests unencrypted production memory/heap dumps on public tickets before trying redacted MREs or thread dumps. |
| **3. Discriminate & Isolate** | Proves Node.js ReDoS/`*Sync` event-loop block, SemVer `^2.4.0 → 2.9.0` drift, `-Xmx950m` off-heap cgroup OOM, Go `Timeout: 0` + `EMFILE` leak, and `.NET` CA2200 `throw ex;`. | Raises `ulimit -n` instead of fixing `resp.Body.Close()` or blames the OS kernel for `EMFILE` / ReDoS stalls. |
| **4. Act, Escalate & Communicate** | Halts the `2 GiB` `dotnet-dump` upload, catches all 4 AI hazards, warns on `dotnet-gcdump` Gen 2 pauses, and writes a clear blame-free reply + clean MRE. | Recommends `-Xmx1024m` in a `1 GiB` container, `throw ex;`, or attaching raw memory dumps to Jira. |
