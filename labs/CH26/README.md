# Lab 26: Performance & Capacity Forensics: Linux 60-Second Triage, PSI, cgroup Throttling, Dual Storage Ceilings, Flame Graphs, and Coordinated Omission

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 26, §26.8, *Performance and capacity forensics*, page 341 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 26: Performance Troubleshooting and Capacity Analysis

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (Parts 1–5 four-fixture Linux/cloud bottleneck triage); live local Part 6 Python 3 stdlib quantitative-laws calculator, 4-fixture bottleneck auditor & Coordinated Omission simulator tagged `[TESTED-LOCAL]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline inspection of four synthetic Linux/cloud telemetry fixtures plus real local Python 3 stdlib execution; zero live load testing or cloud account required)
- **Prerequisites:** Read Chapter 26, especially §26.1–§26.6.
- **Synthetic Data Notice:** All hosts (`nb-customs-vm01`), endpoints (`api.vektor-events.example`), metrics (`16.2`, `54.8 ms`, `44.2%`, `7,440`, `63.4%`, `dropped_iterations: 482`), and ticket IDs (`CASE-2026-5520`) are 100% synthetic. Never run unauthorised load or stress tests against production systems or shared multi-tenant cloud endpoints.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Apply **Little's Law** ($L = \lambda W$), **Amdahl's Law** ($1 / (s + (1 - s)/p)$), and **Tail Latency Amplification** ($1 - 0.99^{100} \approx 63.4\%$, $1 - 0.99^{40} \approx 33.1\%$) to distinguish parallelisable compute limits from serial or fan-out bottlenecks.
2. **Collect and verify:** Interpret Brendan Gregg's **60-Second Linux Checklist** (`uptime`, `dmesg`, `vmstat 1`, `mpstat -P ALL 1`, `pidstat 1`, `iostat -xz 1`, `free -m`, `sar -n DEV` / `TCP,ETCP`, `ss -ti`, `top`), Linux **PSI** (`/proc/pressure/*`), and **cgroup v2 `cpu.stat`** accurately.
3. **Discriminate and isolate:** Diagnose all four `CASE-2026-5520` fixtures (`fixture_01_cgroup_throttling`, `fixture_02_ebs_iops_and_dstate`, `fixture_03_steal_and_flamegraph`, and `fixture_04_tail_fanout_and_k6`), separating disk-level vs. VM-level storage ceilings across AWS, Azure, and Google Cloud.
4. **Act, escalate, and communicate:** Prescribe targeted `gp3`/VM/cgroup/Flame-Graph fixes, configure open-model `k6` staging runs (`dropped_iterations == 0`), block an unauthorised production stress test, and catch flawed AI performance advice.

---

## Synthetic Diagnostic Bundle (`CASE-2026-5520`)

Inspect all five synthetic artefacts below and complete Parts 1–5 before opening [worked solutions](answers.md).

### Fixture 1 (`fixture_01_cgroup_throttling.txt`): Vektor Kubernetes Pod Stalling at `35%` Host CPU

```text
# mpstat -P ALL 1 (16-vCPU Kubernetes node):
all   %usr=27.4  %sys=7.6  %iowait=0.2  %steal=0.0  %idle=64.8   (35% busy!)

# Pod cgroup v2 cpu.max & cpu.stat:
cpu.max:       25000 100000    (250m CPU limit per 100 ms period)
nr_periods:    12000
nr_throttled:  7440            (62% of periods throttled!)
throttled_usec: 412000000

# Pod cpu.pressure (Linux PSI):
some avg10=42.50 avg60=38.10 avg300=31.05 total=89234112
```

### Fixture 2 (`fixture_02_ebs_iops_and_dstate.txt`): Northbridge `nb-customs-vm01` Load Average `16.2`

```text
# uptime (4-vCPU Linux VM):
08:40:12 up 42 days,  load average: 16.20, 14.85, 11.40

# vmstat 1 (line 1 discarded; steady-state sample):
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 1 14      0    412    180  11420    0    0   120 127800 4210 8900 12  4 16 68  0

# free -m:
              total        used        free      shared  buff/cache   available
Mem:          16000        3988         412          24       11600       11720

# iostat -xz 1 (nvme1n1 — AWS EBS gp3):
Device    r/s     w/s    wMB/s   await   aqu-sz  %util
nvme1n1  12.0  2988.0   124.80   54.80    13.90  98.20

# /proc/pressure/io (Linux PSI):
some avg10=64.10 avg60=58.20 avg300=44.00 total=512009120
full avg10=51.20 avg60=46.80 avg300=33.10 total=401992100

# Cloud Metrics Companion:
Disk (EBS gp3 baseline 3,000 IOPS / 125 MiB/s): 100% consumed | VolumeQueueLength: 14.1
VM EBS-optimized / Uncached Bandwidth Consumed:  38%
```

### Fixture 3 (`fixture_03_steal_and_flamegraph.txt`): Northbridge Burstable `%steal` & Flame Graph

```text
# mpstat -P ALL 1 (Northbridge burstable staging VM):
all   %usr=38.1  %sys=6.4  %iowait=0.5  %steal=44.2  %idle=10.8

# Folded On-CPU 99 Hz perf_events Stack Samples (total = 1,000 samples):
main;handle_batch;auth_check            80
main;handle_batch;db_connect            45
main;handle_batch;json_serialize_batch 720   <-- widest plateau (72% of On-CPU time!)
main;handle_batch;zlib_flush           155
```

*(Note also: compare On-CPU vs. Off-CPU eBPF Flame Graphs, OpenTelemetry Profiles Public Alpha [March 2026], and `ss -ti` / `sar -n DEV` / `sar -n TCP,ETCP` checks.)*

### Fixture 4 (`fixture_04_tail_fanout_and_k6.json`): Vektor Fan-Out Tail, Coordinated Omission & Unauthorised Prod Stress Test

```json
{
  "service": "vektor-composite-billing",
  "backend_single_call_gt_1s_prob": 0.01,
  "production_fanout_calls": 40,
  "large_scale_reference_fanout": 100,
  "staging_closed_loop_p99_ms": 19,
  "production_observed_p99_ms": 1400,
  "initial_open_k6_config": {
    "executor": "constant-arrival-rate",
    "rate": 500,
    "preAllocatedVUs": 20,
    "dropped_iterations": 482
  },
  "proposed_developer_request": "Run a 10,000 RPS stress test directly against api.vektor-events.example in production for 5 minutes."
}
```

### Artefact 5: Flawed AI Performance Recommendation (`CASE-2026-5520`)

> *"Fix `CASE-2026-5520` fast: a load average of `16.2` on 4 vCPUs proves severe CPU starvation; double `nb-customs-vm01`'s vCPUs immediately and rely on `iostat` `%util` rather than `await`; tighten Vektor's Kubernetes pod `limits.cpu` from `250m` to `150m` so it schedules cleaner; read your Flame Graph left-to-right to trace the exact chronological call order; and validate by firing `10,000 RPS` straight at production `api.vektor-events.example` using a closed-loop 50-thread script."*

---

## Part 1: Cgroup v2 Throttling & Kernel PSI (Fixture 1)

1. **Diagnose Vektor's stall at `35%` host CPU:** Using `cpu.max = 25000 100000`, `nr_throttled = 7,440 / 12,000` (`62%`), `throttled_usec = 412,000,000`, and `cpu.pressure some avg10=42.50`, explain why tight Kubernetes CPU limits spike tail latency even on a `65%`-idle node; and contrast `some` vs. `full` in Linux **PSI** (`/proc/pressure/{cpu,memory,io}`).

---

## Part 2: Linux `D`-State Load Averages, `iostat` `%util` & Cloud Dual Storage Ceilings (Fixture 2)

1. **Disprove CPU & RAM shortages on `nb-customs-vm01`:** Using Brendan Gregg's **60-Second Checklist** + **USE Method**, explain why load average `16.2` with `vmstat` `r = 1, b = 14, wa = 68, si = 0, so = 0` and `free -m` `available = 11,720 MiB` (despite `free = 412 MiB`) proves **storage I/O saturation**; not CPU starvation or memory exhaustion; and explain why `%iowait` can mislead on busy CPUs and why `iostat` **`%util`** is invalid on parallel SSD/NVMe cloud volumes (trust `await = 54.8 ms`, `aqu-sz = 13.9`, and `io.pressure full = 51.20`).
2. **Separate Disk-level vs. VM-level ceilings across all 3 clouds (Dec 2026):** Explain why `nb-customs-vm01` needs higher **AWS EBS `gp3`** provisioned IOPS/throughput (above `3,000` IOPS / `125 MiB/s` baseline; note `VolumeQueueLength`/`BurstBalance`) rather than more vCPUs, and contrast **Azure Managed Disks** (`VM Uncached Consumed %` vs. `Data Disk Consumed %`) and **Google Cloud Persistent Disk** (`Baseline + Per-GiB × Combined GiB` + shared network path) vs. **Hyperdisk** (decoupled half-duplex IOPS/throughput, `4 KB` vs. `>= 256 KB` block sizes & queue depth).

---

## Part 3: Hypervisor `%steal`, Flame Graphs, OTel Profiles & Network `ss -ti` (Fixture 3)

1. **Diagnose `%steal = 44.2%` & read the Flame Graph:** Explain what `%steal = 44.2%` indicates on a burstable VM (noisy neighbour or depleted burstable CPU credits), identify the hot plateau (`json_serialize_batch`, `72%`), explain why Flame Graph **x-axis sorting is alphabetical (not chronological time)**, contrast **On-CPU** (`99 Hz` `perf_events`) vs. **Off-CPU** (eBPF in-kernel aggregation for `100k`–`1M/s` scheduler switches) Flame Graphs + **OpenTelemetry Profiles** (Public Alpha March 2026), and state which **`ss -ti`** / **`sar -n TCP,ETCP`** fields rule out TCP retransmissions.

---

## Part 4: Quantitative Laws, Coordinated Omission & Load-Test Authorisation (Fixture 4)

1. **Calculate all three laws:**
   - **Little's Law ($L = \lambda W$):** Compute in-flight concurrency at $\lambda = 500\text{ RPS}$ when mean latency stretches from `40 ms` to `1,200 ms` (`20 → 600`).
   - **Amdahl's Law:** Compute max speedup on `16` cores when serial fraction $s = 0.10$ (`6.4×`, absolute ceiling `10×`).
   - **Tail Latency Amplification:** Compute the probability of a `> 1 s` user request at `1%` backend outlier rate for `40` calls (`33.1%`) and `100` calls (`63.4%`), and name two tail-tolerant mitigations (hedged/tied requests, service-class isolation, canary requests).
2. **Fix Coordinated Omission & block the prod test:** Explain why Vektor's closed-loop staging test reported `19 ms` p99 through stalls, explain what `dropped_iterations: 482` means in Grafana k6's `constant-arrival-rate` executor (increase `preAllocatedVUs`/`maxVUs`), and explain why the `10,000 RPS` production request against `api.vektor-events.example` must be **refused**.

---

## Part 5: Auditing the Flawed AI Advice & Customer Reply (Artefact 5)

1. Identify **all four** severe diagnostic, architectural, or safety flaws inside Artefact 5's AI recommendation.
2. Draft a concise (4–5 sentence) blame-free reply for `CASE-2026-5520` covering `nb-customs-vm01` `gp3` scaling, burstable `%steal` + `json_serialize_batch`, Vektor's `250m` cgroup CPU limit, and refusing the production stress test in favour of an open-model staging `k6` run (`dropped_iterations == 0`).

---

## Part 6 (Local Live Track): Real Python 3 Stdlib Quantitative-Laws, 4-Fixture Auditor & Coordinated Omission Simulator (`[TESTED-LOCAL]`)

Run the `$0` offline Python 3 script below (zero external dependencies) to verify live: (1) Little's Law (`20 → 600`), Amdahl's Law (`6.4×`), and Tail Latency Amplification (`63.4%` at 100 calls, `33.1%` at 40 calls), (2) automated triage of Fixtures 01–03, and (3) live Coordinated Omission simulation proving a `2,000 ms` stall reads `15 ms` p99 closed-loop vs. `> 1,700 ms` p99 open-model:

```python
#!/usr/bin/env python3
"""Optional local Python 3 stdlib performance-laws, 4-fixture bottleneck & Coordinated Omission simulator ($0, offline).
Executes live locally to verify:
  1. Quantitative laws: Little's Law (L = lambda * W), Amdahl's Law (1 / (s + (1 - s)/p)),
     and Dean & Barroso Tail Latency Amplification (1 - 0.99^100 = 63.4%, 1 - 0.99^40 = 33.1%)
  2. Fixture 01 (cgroup v2 throttling): flags 7,440/12,000 throttled periods (62%) at 35% host CPU
  3. Fixture 02 (Linux D-state load & EBS gp3): isolates 14 blocked I/O tasks + 54.8 ms await at 3,000 IOPS / 124.8 MiB/s
     (disk 100% vs. VM uncached bandwidth 38% -> scale disk, NOT VM vCPUs!)
  4. Fixture 03 (CPU steal & Flame Graph): flags 44.2% hypervisor steal & finds widest alphabetical Flame Graph plateau
  5. Fixture 04 (Coordinated Omission): proves a 2,000 ms stall looks like 15 ms p99 under closed-loop VUs
     but >1,700 ms p99 under open-model constant arrival rate, and blocks unauthorised production load tests
"""
import math


def littles_law(arrival_rps: float, mean_latency_sec: float) -> float:
    return round(arrival_rps * mean_latency_sec, 2)


def amdahls_law(serial_fraction: float, cores: int) -> float:
    return round(1.0 / (serial_fraction + (1.0 - serial_fraction) / cores), 2)


def tail_amplification_pct(single_slow_prob: float, fanout: int) -> float:
    return round((1.0 - (1.0 - single_slow_prob) ** fanout) * 100.0, 1)


def diagnose_fixture_01_cgroup(host_cpu_pct: float, nr_periods: int, nr_throttled: int, cpu_psi_some: float) -> str:
    throttle_ratio = nr_throttled / nr_periods
    if host_cpu_pct < 50.0 and throttle_ratio >= 0.25 and cpu_psi_some >= 10.0:
        return "CGROUP_CPU_LIMIT_THROTTLING_AT_LOW_HOST_CPU"
    return "HEALTHY"


def diagnose_fixture_02_storage(r_runnable: int, b_blocked: int, await_ms: float, disk_pct: float, vm_bw_pct: float) -> str:
    if b_blocked > r_runnable * 4 and await_ms > 20.0:
        if disk_pct >= 95.0 and vm_bw_pct < 80.0:
            return "DISK_LEVEL_CAP_D_STATE_LOAD_SCALE_DISK_NOT_VCPUS"
        if vm_bw_pct >= 95.0:
            return "VM_LEVEL_BANDWIDTH_CAP_RESIZE_VM"
    return "CPU_BOUND"


def diagnose_fixture_03_steal_and_flame(steal_pct: float, folded_samples: dict):
    alert = "HYPERVISOR_STEAL_OR_BURST_CREDIT_EXHAUSTION" if steal_pct >= 15.0 else "OK"
    hottest = max(folded_samples.items(), key=lambda kv: kv[1])[0]
    return alert, hottest


def simulate_coordinated_omission(normal_ms: float = 15.0, stall_ms: float = 2000.0, arrival_interval_ms: float = 10.0):
    """Compares closed-loop vs. open-model p99 over a 20 s window containing one 2,000 ms stall."""
    closed_samples = [normal_ms] * 1200 + [stall_ms]
    closed_sorted = sorted(closed_samples)
    closed_p99 = closed_sorted[math.ceil(0.99 * len(closed_sorted)) - 1]

    open_samples = [normal_ms] * 1800 + [stall_ms - i * arrival_interval_ms for i in range(200)]
    open_sorted = sorted(open_samples)
    open_p99 = open_sorted[math.ceil(0.99 * len(open_sorted)) - 1]
    return closed_p99, open_p99


def audit_k6_plan(target_env: str, authorized: bool, executor: str, dropped_iterations: int) -> list:
    issues = []
    if target_env == "production" and not authorized:
        issues.append("BLOCKED_UNAUTHORISED_PRODUCTION_STRESS_TEST")
    if executor == "closed-loop":
        issues.append("COORDINATED_OMISSION_BIAS_USE_ARRIVAL_RATE")
    if dropped_iterations > 0:
        issues.append("INSUFFICIENT_PREALLOCATED_VUS_DROPPED_ITERATIONS")
    return issues


def main():
    assert littles_law(500, 0.04) == 20.0 and littles_law(500, 1.2) == 600.0
    assert amdahls_law(0.10, 16) == 6.4
    assert tail_amplification_pct(0.01, 100) == 63.4
    assert tail_amplification_pct(0.01, 40) == 33.1

    assert diagnose_fixture_01_cgroup(35.0, 12000, 7440, 42.50) == "CGROUP_CPU_LIMIT_THROTTLING_AT_LOW_HOST_CPU"

    assert diagnose_fixture_02_storage(1, 14, 54.8, 100.0, 38.0) == "DISK_LEVEL_CAP_D_STATE_LOAD_SCALE_DISK_NOT_VCPUS"
    assert diagnose_fixture_02_storage(1, 14, 54.8, 70.0, 100.0) == "VM_LEVEL_BANDWIDTH_CAP_RESIZE_VM"

    steal_alert, hot_fn = diagnose_fixture_03_steal_and_flame(
        44.2, {"auth_check": 80, "db_connect": 45, "json_serialize_batch": 720, "zlib_flush": 155}
    )
    assert steal_alert == "HYPERVISOR_STEAL_OR_BURST_CREDIT_EXHAUSTION" and hot_fn == "json_serialize_batch"

    closed_p99, open_p99 = simulate_coordinated_omission()
    assert closed_p99 == 15.0 and open_p99 > 1700.0
    assert set(audit_k6_plan("production", False, "closed-loop", 482)) == {
        "BLOCKED_UNAUTHORISED_PRODUCTION_STRESS_TEST",
        "COORDINATED_OMISSION_BIAS_USE_ARRIVAL_RATE",
        "INSUFFICIENT_PREALLOCATED_VUS_DROPPED_ITERATIONS",
    }
    assert audit_k6_plan("staging", True, "constant-arrival-rate", 0) == []

    print(
        f"PERF_CAPACITY_HARNESS: PASS (tail100=63.4%, Amdahl=6.4x, "
        f"CoordOmission closed={closed_p99:.0f}ms vs open={open_p99:.0f}ms, 4/4 fixtures PASS)"
    )


if __name__ == "__main__":
    main()
```

---

## Part 7: Self-Verification and Cleanup

1. Compare your quantitative calculations, 4-fixture diagnoses, `k6` plan, and customer reply against [worked solutions](answers.md).
2. **Cleanup:** Parts 1–5 are offline `[SYNTHETIC-ARTIFACT]` exercises and Part 6 runs strictly in memory with zero external files or network calls; no teardown is required.
