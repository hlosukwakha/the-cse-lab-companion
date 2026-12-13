# Lab 10 Answer Key & Rubric: Remote System Access, Linux/Windows OS Forensics, and No-Shell Substitutes

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 10, §10.8, *Remote system access*, page 132.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. Compare df -hT and df -i, free -h/MemAvailable, systemctl status and journalctl with bounded filters. Exhausted inodes with free blocks are distinct from memory pressure.
2. Inspect Schannel events and the correct LocalMachine or CurrentUser root/intermediate stores for the service identity; verify the issuer and authorised CA fingerprint before import.
3. Use scoped brokered sessions or hardened SSH/RDP with approved network access, MFA/NLA as applicable and audit logs. Brokered access is not unrestricted root permission; session logging varies by channel.
4. For SaaS request one failing UTC timestamp, request ID, redacted API/browser output and affected scope. Correlate with scoped service telemetry; do not request host credentials.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

## Extended lab solutions

- **Chapter:** Chapter 10: Remote System Access and Operating Systems

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data; optional Part 6 read-only Linux script `[TESTED-LOCAL]`)


---

## Part 1: Worked Solutions: Linux Inodes, Page Cache, `systemd` & RHEL CA (Artefact 1)

### 1. Inode Exhaustion vs. Block Space (`app-eu-02`)

- **Root cause:** `df -hT /var` shows `17G` (`42%`) free blocks, **but `df -i /var` shows `100%` `IUse%` (`2,621,440 / 2,621,440` inodes used, `0` free)** [[206](../../REFERENCES.md#reference-206)]. Every file/directory requires an inode; millions of orphaned `0`-byte `.lock` files in `/var/spool/manifests/tmp` exhausted the inode table and triggered `Errno 28: No space left on device` (`ENOSPC`) [[206](../../REFERENCES.md#reference-206)].
- **Mitigation & permanent fix:** Safely purge stale `.lock` files in `/var/spool/manifests/tmp`, verify `df -i /var` drops cleanly, and restart `customs-worker.service`; permanently fix the worker's temp-file cleanup (plus a `systemd` cleanup timer) in Infrastructure as Code / machine images because ephemeral cloud VMs discard ad-hoc manual host tweaks on replacement.

### 2. Linux Page Cache (`MemAvailable`) & `tmpfs`

- **Why RAM is healthy:** `free -h` shows `210 MiB` in `free`, but `11 GiB` in `buff/cache` and **`11.4 GiB` (`11,953,766 kB`) in `MemAvailable`** (`/proc/meminfo`) [[207](../../REFERENCES.md#reference-207)]. Linux intentionally uses idle RAM for disk page caching and reclaims it immediately when processes need memory; resizing to `32 GiB` RAM would waste money and not fix the `ENOSPC` error [[207](../../REFERENCES.md#reference-207)].
- **`tmpfs` hazard:** Because `tmpfs` filesystems (such as `/dev/shm` or `/run`) store files directly in RAM/swap (`Shmem`), writing gigabytes into a `tmpfs` mount consumes host memory and can trigger real OOM kills [[207](../../REFERENCES.md#reference-207)].

### 3. `systemd`, `journalctl`, and RHEL Trust Store

- **Inspect effective drop-in overrides:** `systemctl cat customs-worker.service` [[204](../../REFERENCES.md#reference-204)].
- **Check journal disk consumption:** `journalctl --disk-usage` (alongside `journalctl -u customs-worker.service --since "15 min ago" -p err`) [[205](../../REFERENCES.md#reference-205)].
- **RHEL custom CA store (closing Chapter 6's RHEL gap):** Copy `northbridge-internal-root.pem` into `/etc/pki/ca-trust/source/anchors/` and run **`sudo update-ca-trust extract`** [[209](../../REFERENCES.md#reference-209)].

---

## Part 2: Worked Solutions: Windows Server PowerShell Forensics (Artefact 2)

### 1. Negative Evidence & Root Cause (`win-sync-01`)

- **Ruled out:** `Test-NetConnection -Port 443` returning `TcpTestSucceeded : True`, `Find-NetRoute` selecting `10.40.10.0/24 -> 10.150.2.1`, and `0` `CLOSE-WAIT` sockets in `Get-NetTCPConnection` prove L3/L4 hybrid networking, Azure NSGs, and socket handling are completely healthy [[211](../../REFERENCES.md#reference-211)].
- **Confirmed root cause:** `Get-ChildItem Cert:\LocalMachine\Root` is empty for Northbridge's internal CA and `Get-WinEvent` (`Schannel` Event `36882`) confirms `win-sync-01` rejected the remote server's TLS certificate because `Northbridge-Internal-Root-CA` is missing from the Windows machine Root trust store [[210](../../REFERENCES.md#reference-210), [212](../../REFERENCES.md#reference-212)].

### 2. Modern PowerShell Remediation & `Get-WinEvent`

```powershell
Import-Certificate -FilePath C:\ca
orthbridge-internal-root.cer -CertStoreLocation Cert:\LocalMachine\Root
```
*(Verify read-only with `Get-ChildItem Cert:\LocalMachine\Root` or `certutil -store Root` [[212](../../REFERENCES.md#reference-212)].)*

- **Why `Get-WinEvent` replaces `Get-EventLog`:** Legacy `Get-EventLog` is formally deprecated and cannot read modern Windows Applications and Services event logs; `Get-WinEvent -FilterHashtable` supports all modern channels with fast server-side filtering [[210](../../REFERENCES.md#reference-210)].

---

## Part 3: Worked Solutions: Zero-Inbound-Port Access & OpenSSH/RDP (Artefact 3)

### 1. Zero-Inbound-Port Cloud Access Matrix

| Cloud Provider | Managed Access & Recovery Services | Key Security & Rescue Properties |
|---|---|---|
| **AWS** [[193](../../REFERENCES.md#reference-193), [194](../../REFERENCES.md#reference-194)] | **AWS Systems Manager Session Manager** & **EC2 Instance Connect Endpoint (EICE)** | Outbound HTTPS (`443`) agent channel with IAM gating, zero inbound ports, and CloudWatch/S3 session logging; EICE tunnels native SSH/RDP to private VPC IPs without public bastions. |
| **Microsoft Azure** [[195](../../REFERENCES.md#reference-195), [203](../../REFERENCES.md#reference-203)] | **Azure Bastion** & **Azure Serial Console** | Bastion proxies RDP/SSH over TLS `443` from `AzureBastionSubnet` with zero public VM IPs; **Azure Serial Console** (`ttyS0`) rescues the broken `/etc/fstab` Linux VM out of band without opening public ports. |
| **Google Cloud** [[196](../../REFERENCES.md#reference-196), [197](../../REFERENCES.md#reference-197)] | **IAP TCP Forwarding** & **OS Login** | Relays SSH/RDP over HTTPS from Google's IAP range (`35.235.240.0/20`) to private VMs; OS Login binds SSH keys and POSIX identities directly to IAM principals. |

### 2. Hardened OpenSSH, RDP NLA & Safe File Transfers

- **`Ed25519` & `ProxyJump` (`-J`) over `-A`:** Generate modern `Ed25519` keys with `ssh-keygen -t ed25519` and enforce strict `700`/`600` permissions on `~/.ssh` and key files [[198](../../REFERENCES.md#reference-198), [199](../../REFERENCES.md#reference-199)]. Avoid `ssh -A` (agent forwarding) on shared jump hosts because root on the jump host can hijack your forwarded agent socket; use **`ssh -J bastion target`** (`ProxyJump`) so encryption terminates strictly end to end (and scope `-L`/`-R`/`-D` port forwarding under authorisation) [[199](../../REFERENCES.md#reference-199)].
- **RDP Network Level Authentication (NLA):** Forces clients to authenticate *before* Windows allocates a full graphical RDP session, mitigating pre-authentication exploits and DoS exhaustion; while still prohibiting public `0.0.0.0/0` exposure on TCP `3389` [[202](../../REFERENCES.md#reference-202), [195](../../REFERENCES.md#reference-195)].
- **Safe log transfer (`scp` & `rsync`):** Modern OpenSSH `scp(1)` uses the safer **SFTP protocol by default** [[200](../../REFERENCES.md#reference-200)]. For a `2 GB` log directory, run **`rsync -avz --dry-run`** first to verify exact paths and scope before transferring compressed deltas [[201](../../REFERENCES.md#reference-201)].

---

## Part 4: Worked Solutions: No-Shell PaaS & SaaS Substitute Mapping (Artefact 4)

| VM OS Command | No-Shell PaaS / Multi-Tenant SaaS Substitute (`app.kestrel-saas.example`) |
|---|---|
| `systemctl status` / `Get-Service` | Managed service revision status, platform health checks, and control-plane audit logs (CloudTrail / Activity Log / Cloud Audit Logs). |
| `journalctl -u app` / `Get-WinEvent` | Centralised structured log queries (CloudWatch Logs Insights, Azure Log Analytics KQL, Google Cloud Logging). |
| `df -h` / `df -i` / `free -h` | Platform metrics for ephemeral `/tmp` storage, container memory working set, and OOM-kill restart counters. |
| `Test-NetConnection` / `ss` | Managed cloud path analysers (Reachability Analyzer, Network Watcher, Connectivity Tests) and edge/HAR traces. |

---

## Part 5: Worked Solutions: AI Audit & Customer Reply (Artefact 5)

### 1. Five Errors Caught in Artefact 5

1. **Exposes TCP `22`/`3389` to `0.0.0.0/0`:** Severe public attack-surface exposure; use AWS SSM Session Manager / EICE, Azure Bastion, or GCP IAP instead [[193](../../REFERENCES.md#reference-193), [195](../../REFERENCES.md#reference-195), [196](../../REFERENCES.md#reference-196)].
2. **Recommends `ssh -A` on a shared jump host:** Exposes the SSH agent socket to root on the jump host; use `ssh -J` (`ProxyJump`) [[199](../../REFERENCES.md#reference-199)].
3. **Leaks secrets via `env` and `/proc/4102/environ`:** Process environment variables routinely contain database passwords and API keys and must never be pasted verbatim into tickets [[208](../../REFERENCES.md#reference-208)].
4. **Misreads Linux page cache (`210 MiB` `free`):** Recommends an unnecessary `32 GiB` RAM resize when `MemAvailable` is `11.4 GiB` and the actual fault is `100%` `/var` inode exhaustion (`df -i`) [[207](../../REFERENCES.md#reference-207), [206](../../REFERENCES.md#reference-206)].
5. **Uses deprecated `Get-EventLog` on PowerShell 7:** Fails to read modern Windows event channels; use `Get-WinEvent -FilterHashtable` [[210](../../REFERENCES.md#reference-210)].

### 2. Model Customer Reply (`CASE-2026-2315`)

> *"Hi Northbridge team: please keep TCP ports `22` and `3389` closed to `0.0.0.0/0`; we diagnosed both hosts safely via AWS SSM Session Manager and Azure Bastion. On `app-eu-02`, your `16 GiB` of RAM is completely healthy (`11.4 GiB` `MemAvailable`; the low `free` count is normal Linux disk cache), and the `No space left on device` failure is caused by `100%` inode exhaustion (`df -i /var`) from stale `0`-byte files in `/var/spool/manifests/tmp`; clearing those files will let `customs-worker.service` restart cleanly while you bake a permanent cleanup fix into IaC/images. On `win-sync-01`, `Test-NetConnection` confirms TCP `443` reaches `10.40.10.20`, and `Get-WinEvent` shows `Northbridge-Internal-Root-CA` is missing from `Cert:\LocalMachine\Root`; importing it with `Import-Certificate` will resolve the TLS failure right away. Please let us know once both steps complete so we can verify recovery together."*

---

## Part 6: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Selects zero-inbound-port brokers (SSM/EICE, Azure Bastion/Serial Console, GCP IAP/OS Login), enforces RDP NLA and `ProxyJump`, and maps VM commands to no-shell SaaS substitutes accurately. | Opens TCP `22`/`3389` to `0.0.0.0/0`, recommends `ssh -A`, or asks a SaaS customer for `journalctl`. |
| **2. Collect & Verify** | Reads `df -i` alongside `df -hT`, checks `MemAvailable` instead of `free`, uses `Get-WinEvent`/`Test-NetConnection`/`Find-NetRoute`/`Cert:\`, and never pastes unfiltered `/proc/<pid>/environ`. | Panics over `210 MiB` `free` RAM or dumps raw `env` secrets into a ticket. |
| **3. Discriminate & Isolate** | Pinpoints `100%` `/var` inode exhaustion on `app-eu-02` and missing `Northbridge-Internal-Root-CA` (`Schannel` `36882`) on `win-sync-01`, using `TcpTestSucceeded : True` as negative evidence. | Blames disk corruption, OOM, or Azure NSGs for these symptoms. |
| **4. Act, Escalate & Communicate** | Uses `update-ca-trust` (RHEL) and `Import-Certificate` (Windows), plans immutable IaC/image remediation, catches all 5 AI errors, and writes a clear blame-free reply. | Leaves fixes as manual host edits on autoscaled VMs or uses deprecated `Get-EventLog`. |
