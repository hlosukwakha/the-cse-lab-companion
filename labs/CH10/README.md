# Lab 10: Remote System Access & OS Forensics: Inode Exhaustion, Linux Page Cache, Windows PowerShell, and Zero-Inbound-Port Brokers

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 10, §10.8, *Remote system access*, page 132 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 10: Remote System Access and Operating Systems

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (Parts 1–5 hybrid Linux/Windows/cloud-broker triage); optional Part 6 local read-only Linux harness tagged `[TESTED-LOCAL]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline inspection of synthetic Linux/Windows captures plus optional local read-only Linux script; no cloud account required)
- **Prerequisites:** Read Chapter 10, especially §10.1–§10.6.
- **Synthetic Data Notice:** All hosts (`app-eu-02` `10.140.2.22`, `win-sync-01` `10.150.2.10`, target `10.40.10.20`), organisations (**Northbridge Freight Logistics**, **Kestrel Workbooks** `app.kestrel-saas.example`), CA names (`Northbridge-Internal-Root-CA`), ticket IDs (`CASE-2026-2315`), and CLI transcripts are 100% synthetic. Never paste unfiltered `env` or `/proc/<pid>/environ` dumps into tickets or AI tools.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Design zero-inbound-port remote access across OpenSSH (`Ed25519`, `ProxyJump -J`, SFTP-mode `scp`, `rsync`), RDP with NLA, AWS SSM Session Manager / EICE, Microsoft Azure Bastion / Serial Console, and Google Cloud IAP TCP Forwarding / OS Login; and recognise no-shell PaaS/SaaS boundaries.
2. **Collect and verify:** Interpret read-only Linux (`systemctl`, `journalctl`, `df -hT`, `df -i`, `free -h`, `/proc/meminfo`, `tmpfs`, RHEL `update-ca-trust`) and Windows Server PowerShell (`Get-WinEvent`, `Test-NetConnection`, `Get-NetTCPConnection`, `Find-NetRoute`, `Cert:\`, `certutil`) outputs safely.
3. **Discriminate and isolate:** Separate `100%` inode exhaustion from block exhaustion, normal Linux page caching (`MemAvailable`) from OOM pressure, and missing Windows/RHEL trust anchors from network blocks.
4. **Act, escalate, and communicate:** Prescribe immutable IaC/image remediations, deliver a clear blame-free reply for `CASE-2026-2315`, and reject a hazardous AI remote-access suggestion.

---

## Synthetic Diagnostic Bundle (`CASE-2026-2315`, Northbridge Freight Logistics)

Inspect all five synthetic artefacts below and complete Parts 1–5 before opening [worked solutions](answers.md).

### Artefact 1: RHEL Host `app-eu-02` (`10.140.2.22`) via AWS SSM Session Manager

At `08:15 UTC`, Northbridge ops reports that `customs-worker.service` on RHEL host `app-eu-02` cannot write manifest queue files (`No space left on device`) and suspects both disk corruption and RAM exhaustion:

```text
# Collected read-only via AWS SSM Session Manager (logged to CloudWatch Logs; TCP 22 closed)
$ df -hT /var
Filesystem     Type  Size  Used Avail Use% Mounted on
/dev/nvme1n1p1 ext4   40G   23G   17G  58% /var

$ df -i /var
Filesystem      Inodes   IUsed IFree IUse% Mounted on
/dev/nvme1n1p1 2621440 2621440     0  100% /var

$ free -h
               total        used        free      shared  buff/cache   available
Mem:            16Gi       4.2Gi       210Mi       312Mi        11Gi        11Gi
Swap:          2.0Gi          0B       2.0Gi

$ grep -E '^(MemTotal|MemFree|MemAvailable|Shmem):' /proc/meminfo
MemTotal:       16384000 kB
MemFree:          215040 kB
MemAvailable:   11953766 kB
Shmem:            319488 kB

$ systemctl status customs-worker.service --no-pager | head -n 6
× customs-worker.service - Northbridge Customs Queue Worker
     Loaded: loaded (/etc/systemd/system/customs-worker.service; enabled)
     Active: failed (Result: exit-code) since Fri 2026-12-11 08:11:04 UTC
   Main PID: 4102 (code=exited, status=1/FAILURE)

$ journalctl -u customs-worker.service --since "15 min ago" -p err --no-pager
Dec 11 08:11:04 app-eu-02 customs-worker[4102]: OSError: [Errno 28] No space left on device: '/var/spool/manifests/tmp/job_9914.lock'
```

*(Note: `app-eu-02` also runs on RHEL and needs Northbridge's private CA `northbridge-internal-root.pem` trusted system-wide.)*

### Artefact 2: Azure Windows Server `win-sync-01` (`10.150.2.10`) via Azure Bastion

Northbridge's Windows bridge host `win-sync-01` fails HTTPS calls to `https://10.40.10.20:443`. Collected read-only over **Azure Bastion** (zero public VM IP, NLA enforced):

```powershell
PS> Test-NetConnection -ComputerName 10.40.10.20 -Port 443 -InformationLevel Detailed
ComputerName            : 10.40.10.20
RemoteAddress           : 10.40.10.20
RemotePort              : 443
SourceAddress           : 10.150.2.10
TcpTestSucceeded        : True

PS> Find-NetRoute -RemoteIPAddress 10.40.10.20 | Select-Object DestinationPrefix, NextHop, InterfaceAlias
DestinationPrefix NextHop    InterfaceAlias
----------------- -------    --------------
10.40.10.0/24     10.150.2.1 Ethernet

PS> Get-NetTCPConnection -State CloseWait | Measure-Object | Select-Object -ExpandProperty Count
0

PS> Get-ChildItem Cert:\LocalMachine\Root | Where-Object Subject -like '*Northbridge*'
# (Empty output — Northbridge-Internal-Root-CA is absent!)

PS> Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Schannel'; Level=2; StartTime=(Get-Date).AddMinutes(-30)} -MaxEvents 2 | Format-List TimeCreated, Id, Message
TimeCreated : 11/12/2026 08:12:19
Id          : 36882
Message     : The certificate received from the remote server was issued by an untrusted certificate authority (CN=Northbridge-Internal-Root-CA).
```

### Artefact 3: Remote Access Architecture & Locked-Out VM Audit

Northbridge operates private-subnet VMs across **AWS**, **Microsoft Azure**, and **Google Cloud**. A junior admin submits three operational questions:
1. *"Can we open TCP `22` and `3389` to `0.0.0.0/0` temporarily, and use `ssh -A` through our shared jump box so everyone can hop cleanly?"*
2. *"An Azure Linux VM stopped answering SSH after a broken `/etc/fstab` edit; how do we rescue it without opening public ports?"*
3. *"How do we copy a `2 GB` redacted log directory from an internal Linux node safely, and how do we verify scope before transferring?"*

### Artefact 4: No-Shell SaaS Contrast (**Kestrel Workbooks**, `app.kestrel-saas.example`)

A newly hired data center sysadmin supporting **Kestrel Workbooks** (multi-tenant SaaS) asks a SaaS customer to *"SSH into the workbook server and send me `systemctl status`, `journalctl`, and `df -i`."*

### Artefact 5: Flawed AI Remediation (`CASE-2026-2315`)

> *"Fix `CASE-2026-2315` fast: open TCP `22` and `3389` to `0.0.0.0/0` in your Security Group/NSG, hop in using `ssh -A`, paste the entire output of `env` and `/proc/4102/environ` into the ticket so we can inspect app config, resize `app-eu-02` to `32 GiB` RAM since `free` is down to `210 MiB`, and run `Get-EventLog -LogName System` in PowerShell 7 on `win-sync-01`."*

---

## Part 1: Linux Inodes, Page Cache, `systemd`, and RHEL Trust Stores (Artefact 1)

1. **Inode vs. block discrimination:** Why did `customs-worker.service` fail with `Errno 28: No space left on device` even though `df -hT /var` showed `17G` (`42%`) free? What immediate mitigation restores the service, and why must the permanent fix land in IaC/images rather than remaining a manual host tweak?
2. **Memory & `tmpfs` analysis:** Using `free -h` and `/proc/meminfo`, prove why `app-eu-02` is **not** running out of RAM (`210 MiB` `free` vs. `11.4 GiB` `MemAvailable`), and explain how a runaway `tmpfs` mount (such as `/dev/shm`) can genuinely eat host RAM.
3. **`systemd` & RHEL CA store:** Name the `systemctl` command that shows effective unit drop-in overrides, the `journalctl` flag that checks journal disk consumption, and the exact directory + command (`update-ca-trust`) required to trust `northbridge-internal-root.pem` on RHEL.

---

## Part 2: Windows Server PowerShell Forensics (Artefact 2)

1. **Negative evidence & root cause:** What does `TcpTestSucceeded : True` + `Find-NetRoute` + `0` `CLOSE-WAIT` sockets rule out on `win-sync-01`, and what do `Get-ChildItem Cert:\LocalMachine\Root` and `Get-WinEvent` (`Schannel` Event `36882`) confirm as the root cause?
2. **Modern PowerShell remediation:** Write the exact PowerShell `Import-Certificate` command to install `C:\ca
orthbridge-internal-root.cer` into `Cert:\LocalMachine\Root` (and name the companion CLI tool `certutil`), and explain why `Get-WinEvent` replaces legacy `Get-EventLog`.

---

## Part 3: Zero-Inbound-Port Cloud Access & Hardened OpenSSH/RDP (Artefact 3)

1. **Zero-inbound-port broker matrix:** For **AWS**, **Microsoft Azure**, and **Google Cloud**, name the managed bastionless access service(s) that eliminate public TCP `22`/`3389` exposure (including **AWS SSM Session Manager** + **EC2 Instance Connect Endpoint**, **Azure Bastion** + **Azure Serial Console** for the broken `/etc/fstab` VM, and **Google Cloud IAP TCP Forwarding** `35.235.240.0/20` + **OS Login**).
2. **OpenSSH, RDP NLA & file transfer:**
   - Why should you use `Ed25519` (`ssh-keygen -t ed25519`, `600`/`700` permissions) and **`ProxyJump` (`-J`)** instead of SSH agent forwarding (`-A`)?
   - What security risk does **RDP Network Level Authentication (NLA)** mitigate?
   - How does modern OpenSSH `scp` transfer files by default, and what `rsync` flag previews a `2 GB` transfer safely before copying?

---

## Part 4: No-Shell PaaS & SaaS Substitute Mapping (Artefact 4)

Map each of the four VM OS commands below to its cloud-native **no-shell PaaS / multi-tenant SaaS** diagnostic substitute (so you never ask a **Kestrel Workbooks** customer for impossible shell commands):
1. `systemctl status` / `Get-Service`
2. `journalctl -u app` / `Get-WinEvent`
3. `df -h` / `df -i` / `free -h`
4. `Test-NetConnection` / `ss`

---

## Part 5: Auditing the Flawed AI Suggestion & Customer Reply (Artefact 5)

1. Identify **all five** security, technical, or operational errors inside Artefact 5's AI recommendation (including the `/proc/4102/environ` secret-exposure hazard).
2. Draft a concise (4–5 sentence) blame-free reply to Northbridge for `CASE-2026-2315` addressing `app-eu-02` (healthy RAM + `100%` `/var` inodes), `win-sync-01` (`Import-Certificate`), and keeping TCP `22`/`3389` closed.

---

## Part 6 (Optional Local Track): Safe Read-Only Linux & `Ed25519` Harness (`[TESTED-LOCAL]`)

Run the self-contained `$0` offline bash script below on any Linux host or container to compare `df -hT` vs. `df -i`, inspect `/proc/meminfo` (`MemFree` vs. `MemAvailable`), check `tmpfs`, and (when `ssh-keygen` is installed) generate a disposable `Ed25519` key with `600` permissions inside an auto-cleaned `mktemp -d` directory:

```bash
#!/usr/bin/env bash
# Optional local read-only Linux diagnostics & safe Ed25519 keygen harness ($0, offline)
set -euo pipefail

WORKDIR="$(mktemp -d)"
trap 'rm -rf "${WORKDIR}"' EXIT

echo "--- 1. Block usage vs. Inode usage (df -hT & df -i) ---"
df -hT "${WORKDIR}"
df -i "${WORKDIR}"

echo "--- 2. Memory availability (MemTotal / MemFree / MemAvailable) ---"
grep -E '^(MemTotal|MemFree|MemAvailable|Buffers|Cached):' /proc/meminfo

echo "--- 3. Verify tmpfs mounts if present ---"
df -hT -t tmpfs 2>/dev/null || echo "No tmpfs mount visible in container."

echo "--- 4. Safe Ed25519 key generation & strict POSIX permissions (if ssh-keygen installed) ---"
if command -v ssh-keygen >/dev/null 2>&1; then
  ssh-keygen -q -t ed25519 -N "" -C "lab10-synthetic@northbridge-freight.example" -f "${WORKDIR}/id_ed25519_lab"
  chmod 600 "${WORKDIR}/id_ed25519_lab"
  stat -c '%a %n' "${WORKDIR}/id_ed25519_lab"
  ssh-keygen -lf "${WORKDIR}/id_ed25519_lab.pub"
else
  echo "ssh-keygen not installed in this minimal container; skipping keygen demo."
fi
```

---

## Part 7: Self-Verification and Cleanup

1. Compare your answers, PowerShell commands, access matrix, and customer reply against [worked solutions](answers.md).
2. **Cleanup:** Parts 1–5 are offline `[SYNTHETIC-ARTIFACT]` exercises requiring no cleanup; Part 6 removes its temporary `mktemp -d` directory automatically on exit.
