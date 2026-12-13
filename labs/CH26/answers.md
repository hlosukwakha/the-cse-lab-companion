# Lab 26 Answer Key & Rubric: Performance Laws, Linux 60-Second Triage, PSI, Dual Storage Ceilings, Flame Graphs, and Honest Load Testing

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 26, §26.8, *Performance and capacity forensics*, page 341.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. cpu.max 25000/100000 = 0.25 CPU; 7,440/12,000 = 62% periods throttled. Host CPU 35% does not rule out container quota pressure.
2. r=1, b=14 and wa=68 with available memory suggest I/O waiting. Check storage latency/queue depth, device throughput/IOPS and provider limits; no single vmstat field proves cause.
3. Use steal-time metrics for hypervisor contention, on-CPU profiles for execution hotspots, off-CPU stacks/wait metrics for blocked work, with approved sampling scope.
4. Use open-loop scheduled arrivals or corrected measurement to avoid coordinated omission; report achieved load, errors and p50/p95/p99 (and p99.9 if enough samples), not just mean.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

## Extended lab solutions

- **Chapter:** Chapter 26: Performance Troubleshooting and Capacity Analysis

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data; live local Part 6 Python 3 perf/capacity harness `[TESTED-LOCAL]`)


---

## Part 1: Worked Solutions: Cgroup v2 Throttling & Kernel PSI (Fixture 1)

1. **Why Vektor's pod stalled on a `65%`-idle node:** Under Kubernetes `resources.limits.cpu: 250m` (`cpu.max = 25000 100000`), Linux **cgroup v2** throttled the container on **`7,440 / 12,000` (`62%`)** CFS periods (`throttled_usec = 412,000,000`), pausing request bursts for up to `75 ms` every `100 ms` even while the 16-vCPU node sat `64.8%` idle [[350](../../REFERENCES.md#reference-350)]. Linux **Pressure Stall Information (PSI)** confirms severe contention with `cpu.pressure some avg10=42.50`; remember **`some`** measures when at least one task is stalled waiting on the resource, whereas **`full`** (exposed on `memory` and `io`) measures when *all* non-idle tasks are stalled simultaneously (`100%` wasted wall time) [[465](../../REFERENCES.md#reference-465)]. Raise or remove the overly tight CPU limit (preserving accurate CPU requests).

---

## Part 2: Worked Solutions: Linux `D`-State Load, `iostat` `%util` & Cloud Storage Ceilings (Fixture 2)

1. **Disproving CPU & memory shortages on `nb-customs-vm01`:** Applying the **USE Method** and Brendan Gregg's **60-Second Checklist** (`uptime`, `dmesg`, `vmstat 1`, `mpstat -P ALL 1`, `pidstat 1`, `iostat -xz 1`, `free -m`, `sar -n DEV`, `sar -n TCP,ETCP`, `top`), `vmstat` shows only `r = 1` runnable CPU task alongside **`b = 14`** tasks blocked in uninterruptible sleep (`D`-state); which Linux includes in load average (`16.2`) [[450](../../REFERENCES.md#reference-450), [463](../../REFERENCES.md#reference-463), [464](../../REFERENCES.md#reference-464)]! Meanwhile, `si = so = 0` (zero swap thrashing) and `free -m` shows **`available = 11,720 MiB`** (`11,600 MiB` reclaimable page cache) so memory is healthy [[207](../../REFERENCES.md#reference-207)]. Remember **`%iowait`** (`68%` here) is a sub-category of idle time (busy CPUs can hide slow disks with low `%iowait`), and `iostat(1)` explicitly warns **`%util`** (`98.2%`) is meaningful only for serial devices; trust **`await = 54.8 ms`**, **`aqu-sz = 13.9`**, and **`/proc/pressure/io` `full avg10=51.20`** instead [[464](../../REFERENCES.md#reference-464), [465](../../REFERENCES.md#reference-465)].
2. **Cloud dual storage ceilings (book reference baseline: December 2026):**
   - **AWS EBS `gp3`:** `nvme1n1` is pinned exactly at `gp3`'s **`3,000` IOPS / `125 MiB/s`** baseline (`124.8 MiB/s`, `VolumeQueueLength = 14.1`) while EC2 **EBS-optimized** VM bandwidth is only `38%`; provision higher `gp3` IOPS/MiB/s rather than doubling vCPUs (and watch `BurstBalance` on `gp2`/`st1`/`sc1`) [[466](../../REFERENCES.md#reference-466)].
   - **Microsoft Azure Managed Disks:** Isolate disk-level vs. VM-level throttling by comparing **`VM Cached/Uncached IOPS & Bandwidth Consumed Percentage`** against **`Data/OS Disk Consumed Percentage`** and burst credits (if VM uncached is `100%`, resize the VM, not the disk!) [[467](../../REFERENCES.md#reference-467)].
   - **Google Cloud PD & Hyperdisk:** Persistent Disk scales via `Baseline + (Per-GiB × Combined GiB)` (Balanced `3,000` IOPS / `140 MiB/s` + `6` IOPS/GiB; SSD `6,000` IOPS / `240 MiB/s` + `30` IOPS/GiB, sharing the hypervisor path with network traffic!), whereas **Hyperdisk** decouples half-duplex provisioned IOPS and throughput (bounded by instance limits, requiring `4 KB` I/Os for max IOPS, `>= 256 KB` for max throughput, and adequate queue depth) [[468](../../REFERENCES.md#reference-468)].

---

## Part 3: Worked Solutions: `%steal`, Flame Graphs, OTel Profiles & `ss -ti` (Fixture 3)

1. **`%steal = 44.2%`, Flame Graphs & TCP checks:** High **`%steal`** in `mpstat -P ALL 1` proves the cloud hypervisor involuntarily paused the guest vCPUs; pointing to a noisy neighbour or exhausted **burstable CPU credits** (migrate to a non-burstable compute family) [[463](../../REFERENCES.md#reference-463), [320](../../REFERENCES.md#reference-320)]. In the On-CPU Flame Graph (`99 Hz` `perf_events` sampling), **`json_serialize_batch`** accounts for `720 / 1,000` (`72%`) of samples; remember the **x-axis is sorted alphabetically (NOT chronologically)** to merge frames, while **width** represents sample time; use **Off-CPU** Flame Graphs with in-kernel **eBPF** aggregation (`100k`–`1M/s` scheduler switches) when CPU is idle but requests block on locks/I/O [[469](../../REFERENCES.md#reference-469)]. **OpenTelemetry Profiles** (Public Alpha March 2026, eBPF agent + Collector `v0.148+`) links On-CPU/Off-CPU/Heap profiles directly to `trace_id`/`span_id` [[470](../../REFERENCES.md#reference-470)]. Complement host checks with **`ss -ti`** (`rtt`, `cwnd`, `ssthresh`, `retrans`) and `sar -n DEV` / `TCP,ETCP` to rule out packet drops and TCP retransmissions [[70](../../REFERENCES.md#reference-70), [463](../../REFERENCES.md#reference-463)].

---

## Part 4: Worked Solutions: Quantitative Laws, Coordinated Omission & Load-Test Policy (Fixture 4)

1. **Three quantitative laws (checked by the local exercise in Part 6):**
   - **Little's Law ($L = \lambda W$):** At $\lambda = 500\text{ RPS}$, $W = 0.04\text{ s} \Rightarrow L = 20$ concurrent requests; when $W$ stretches to $1.2\text{ s}$, concurrency jumps $30\times$ to $L = 600$ (with queueing waits diverging nonlinearly as $\rho \to 1$) [[462](../../REFERENCES.md#reference-462)].
   - **Amdahl's Law:** With serial fraction $s = 0.10$ and $p = 16$ cores, $\text{Speedup} \le 1 / (0.10 + 0.90/16) = 6.4\times$ (hard asymptotic cap = $1/0.10 = 10\times$) [[462](../../REFERENCES.md#reference-462)].
   - **Tail Latency Amplification:** With `1%` slow backend calls, `40` parallel calls yield $1 - 0.99^{40} \approx 33.1\%$ slow composite requests and `100` calls yield $1 - 0.99^{100} \approx 63.4\%$; mitigate with **hedged/tied requests**, **service-class isolation**, and **canary requests** [[461](../../REFERENCES.md#reference-461)].
2. **Coordinated Omission & refusing the production stress test:** Closed-loop virtual users pause sending new work during a server stall, hiding catastrophic tail latency (**Coordinated Omission**; proven live in Part 6 where a `2,000 ms` stall reads `15 ms` closed-loop vs. `> 1,700 ms` open-model!) [[471](../../REFERENCES.md#reference-471)]. Use **Grafana k6** open-model `constant-arrival-rate` / `ramping-arrival-rate` executors and raise `preAllocatedVUs` / `maxVUs` until **`dropped_iterations == 0`** (otherwise `dropped_iterations: 482` proves the load generator ran out of VUs!) [[472](../../REFERENCES.md#reference-472)]. **Refuse** the `10,000 RPS` production request against `api.vektor-events.example`: load tests must run strictly in authorised staging/pre-production environments in compliance with cloud testing policies and overload-shedding discipline [[473](../../REFERENCES.md#reference-473), [36](../../REFERENCES.md#reference-36)].

---

## Part 5: Worked Solutions: AI Audit & Customer Reply (Artefact 5)

### 1. Four Severe Flaws Caught in Artefact 5

1. **Misdiagnoses `D`-state load & trusts `%util`:** `b = 14, r = 1` with `await = 54.8 ms` at `3,000` IOPS / `124.8 MiB/s` proves `gp3` disk saturation; doubling vCPUs wastes spend, and `iostat(1)` warns `%util` is invalid on parallel SSDs [[463](../../REFERENCES.md#reference-463), [464](../../REFERENCES.md#reference-464), [466](../../REFERENCES.md#reference-466)].
2. **Worsens cgroup throttling:** Lowering Kubernetes `limits.cpu` from `250m` to `150m` intensifies `nr_throttled` CFS stalls dramatically [[350](../../REFERENCES.md#reference-350)].
3. **Misreads Flame Graphs:** Flame Graphs sort the **x-axis alphabetically (not chronologically)**; read box **width** for hot plateaus [[469](../../REFERENCES.md#reference-469)].
4. **Endangers production & introduces Coordinated Omission:** Firing `10,000 RPS` at production `api.vektor-events.example` violates cloud testing authorisation & overload policies, and a closed-loop 50-thread loop suffers **Coordinated Omission** [[473](../../REFERENCES.md#reference-473), [36](../../REFERENCES.md#reference-36), [471](../../REFERENCES.md#reference-471), [472](../../REFERENCES.md#reference-472)].

### 2. Model Customer Reply (`CASE-2026-5520`)

> *"Hi team: we isolated all four performance bottlenecks in `CASE-2026-5520` cleanly. First, please do not double vCPUs on `nb-customs-vm01`: Linux load average (`16.2`) includes uninterruptible disk waits (`b = 14`, `r = 1`), and `iostat` (`await = 54.8 ms` at `3,000` IOPS / `124.8 MiB/s`) plus `io.pressure` (`full = 51.2%`) confirm you hit EBS `gp3`'s baseline ceiling while VM bandwidth sits at `38%`; raising `gp3` IOPS/MiB/s fixes it directly. Second, moving your staging burstable VM (`%steal = 44.2%`) to a non-burstable compute family and optimising the `72%` `json_serialize_batch` Flame Graph plateau resolves the batch slowdown. Third, Vektor's pod is being cgroup-throttled on `62%` of CFS periods (`nr_throttled = 7,440 / 12,000` under `limits.cpu: 250m`) despite `65%` idle node CPU; raising or removing that tight CPU limit will eliminate those pauses. Finally, we must **not** run a `10,000 RPS` stress test against production `api.vektor-events.example`; instead, let's re-run your staging test using Grafana k6's open-model `constant-arrival-rate` executor with higher `preAllocatedVUs` so `dropped_iterations` reaches `0` and Coordinated Omission no longer masks tail latency."*

---

## Part 6: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Applies Little's Law (`20 → 600`), Amdahl's Law (`6.4×`), and Tail Latency Amplification (`33.1%` / `63.4%`) accurately before recommending scaling. | Recommends doubling vCPUs without checking serial bottlenecks or fan-out breadth. |
| **2. Collect & Verify** | Uses the 60-second Linux checklist, discards line 1 of `vmstat`/`iostat`, checks `free -m` `available`, PSI `some`/`full`, `cpu.stat`, `ss -ti`, and runs Part 6 harness PASS. | Panics over low `free` RAM ignoring page cache, or relies on `iostat` `%util` on parallel NVMe/SSD. |
| **3. Discriminate & Isolate** | Proves `D`-state `gp3` disk cap vs. `38%` VM bandwidth, `%steal = 44.2%`, `62%` cgroup throttling at `35%` host CPU, alphabetical Flame Graph width, and Coordinated Omission (`dropped_iterations: 482`). | Equates load average `16.2` with CPU starvation or reads Flame Graphs left-to-right as chronological time. |
| **4. Act, Escalate & Communicate** | Refuses the unauthorised `10,000 RPS` production stress test, sizes staging open-model `k6` cleanly, separates disk vs. VM caps across AWS/Azure/GCP, and catches all 4 AI hazards. | Approves production load blasting, tightens CPU limits to `150m`, or uses closed-loop tests for internet-facing tail SLAs. |
