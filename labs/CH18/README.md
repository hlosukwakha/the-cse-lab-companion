# Lab 18: Cloud Storage & Disaster Recovery Tabletop: S3 Delete Markers, Synchronous Corruption, Filestore Revert Traps, and Verified RPO/RTO

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 18, §18.8, *Storage and disaster recovery*, page 238 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 18: Cloud Storage, Backups, and Disaster Recovery

- **Validation Tag:** `[TABLETOP]` + `[SYNTHETIC-ARTIFACT]` (Parts 1–5 recovery decision exercise); optional Part 6 self-contained Python 3 stdlib S3-versioning / RPO-RTO / recovery validator tagged `[TESTED-LOCAL]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline tabletop analysis of synthetic storage/backup artefacts plus self-contained local Python 3 simulator; no cloud account required)
- **Prerequisites:** Read Chapter 18, especially §18.1–§18.6.
- **Synthetic Data Notice:** All bucket names (`nb-customs-eu`), zones (`eu-west4-a`, `eu-west4-b`), file shares (`fs-customs-eu`), organisations (**Northbridge Freight Logistics**), ticket IDs (`CASE-2026-3905`), and snapshot timelines are 100% synthetic. Never assume an untested backup is recoverable, never delete existing snapshots/replicas during an active incident, and never disable Block Public Access to troubleshoot storage.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Separate object, block, and file storage semantics across AWS, Microsoft Azure, and Google Cloud without false equivalence; and separate physical durability from availability and logical data protection.
2. **Collect and verify:** Inspect non-destructive control-plane metadata (S3 object versions/delete markers, Object Lock mode, Regional PD replication state, Filestore mount/snapshot chains, and KMS key ownership) without touching host shells or mutating production data.
3. **Discriminate and isolate:** Explain why S3 delete markers yield `RPO = 0`, why synchronous 2-zone Regional PD replication propagated logical corruption (`RPO = 72 min` via staging-verified snapshot), and why Filestore Revert Snapshot would cause irreversible data loss and NFS `fsid` stale handles.
4. **Act, escalate, and communicate:** Select safe, verified recovery paths anchored on **NIST SP 800-34 Rev. 1** RPO/RTO targets and reject a hazardous AI storage/DR recommendation.

---

## Synthetic Diagnostic Bundle (`CASE-2026-3905`, Northbridge Freight Logistics)

Inspect all five synthetic artefacts below and complete Parts 1–5 before opening [worked solutions](answers.md).

### Artefact 1: S3 Accidental Deletion on Versioned / Object-Lock Bucket (`nb-customs-eu`)

At `10:08 UTC`, a misconfigured cleanup script ran unqualified `DELETE` calls against `38,000` customs PDF manifests in Amazon S3 bucket `nb-customs-eu`:

```text
# Bucket configuration:
Versioning:          Enabled
Object Lock:         Enabled (Mode: GOVERNANCE, Retention: 90 days)
Block Public Access: Enabled (Account + Bucket)
Replication:         Cross-region rule (tag-based; delete-marker replication not enabled)

# aws s3api list-object-versions --bucket nb-customs-eu --prefix manifests/2026/
Versions:       38,000 intact objects (VersionId: v1..., LastModified: < 10:08 UTC)
DeleteMarkers:  38,000 delete markers (VersionId: dm_1008..., IsLatest: true, LastModified: 10:08 UTC)
```

*(Also contrast Azure Blob Soft Delete / Versioning `< 1,000` / Container vs. Version-level WORM and Google Cloud Storage default 7-day Soft Delete / Object Versioning / Bucket Lock / 15-min Turbo Replication in Part 1.)*

### Artefact 2: Logical Corruption on Synchronously Replicated Block Storage (`eu-west4-a/b`)

At `10:12 UTC`, a buggy ERP batch job zeroed out `12,000` freight invoice totals on a Google Cloud **Regional Persistent Disk** spanning `eu-west4-a` and `eu-west4-b`:

```text
Disk Type:           Regional Persistent Disk (Hyperdisk Balanced HA / Regional PD)
Replication State:   Fully replicated (eu-west4-a <-> eu-west4-b)
Latest Snapshot:     snap-erp-0900 (Created: 2026-12-11T09:00:00Z, Crash-consistent)
Restore Tested?:     NEVER tested in staging
Target Business RPO: 60 minutes | Target Business RTO: 60 minutes
```

A manager asks: *"Can't we just fail over to zone `eu-west4-b` so we lose zero data?"*

### Artefact 3: Destructive Filestore Snapshot Revert Risk (`fs-customs-eu`)

A single subdirectory (`/export/customs/pending`) on Google Cloud **Filestore** instance `fs-customs-eu` (Regional tier, NFSv4.1) was corrupted at `10:05 UTC`:

```text
Active NFS Mounts:   14 Linux application servers currently mounted
Snapshots Present:   snap-0800 (08:00 UTC), snap-0900 (09:00 UTC), snap-1000 (10:00 UTC)
Managed Backups:     backup-0930 (09:30 UTC, stored in Backup Vault, restorable to new instance)
```

A storage admin has the **Revert Snapshot** button open for `snap-0800` while all `14` servers remain mounted.

*(In Part 3, also contrast Amazon EFS Regional vs. One Zone and Azure Files SMB vs. NFS 4.1, `200`-snapshot limit, and share-level soft delete.)*

### Artefact 4: Ransomware Vaults, DR Patterns & Mandatory Restore Drills

Northbridge's Compliance Director asks for a multi-cloud DR and ransomware-protection architecture review covering:
1. **NIST SP 800-34 Rev. 1** RPO vs. RTO across **Backup & Restore**, **Pilot Light**, **Warm Standby**, and **Multi-Site Active/Active** (and why even Active/Active requires immutable backups!).
2. **Immutable Vaults:** AWS Backup Vault Lock (Compliance `>= 3`-day grace + Logically air-gapped vaults) vs. Azure Backup Immutable Vault (`Disabled → Enabled → Enabled and Locked` + MUA Resource Guard + operational-backup caveat).
3. **Mandatory DR testing & split-brain prevention:** AWS Backup Restore Testing, Azure Site Recovery non-disruptive Test Failover (`Latest processed` vs. `Latest` vs. `Latest app-consistent`), and Google Cloud DR split-brain fencing.

### Artefact 5: Flawed AI Storage & DR Recommendation (`CASE-2026-3905`)

> *"Recover `CASE-2026-3905` immediately: fail over your Google Cloud Regional Persistent Disk to `eu-west4-b` to undo the zeroed invoices with zero data loss; click Revert Snapshot on Filestore `fs-customs-eu` right now while the `14` Linux hosts remain mounted; delete your older snapshots to cut storage costs during recovery; and disable S3 Block Public Access on `nb-customs-eu` temporarily so your recovery script can list objects without IAM friction."*

---

## Part 1: Object Storage Recovery, Durability & WORM Controls (Artefact 1)

1. **Recover `38,000` S3 manifests (`RPO = 0`):** Explain why `nb-customs-eu`'s objects are *not* lost, what exact action restores them with **`RPO = 0`**, how Object Lock `Governance` mode (requiring `s3:BypassGovernanceRetention`) vs. `Compliance` mode & Legal Hold protects them, and why S3's `99.999999999%` (11-nines) durability differs from `99.99%` availability.
2. **Cross-cloud comparison (book reference baseline: December 2026):** Contrast **Azure Storage** (`LRS`/`ZRS`/`GRS`/`GZRS` & Archive-tier ZRS/GZRS restriction) + **Azure Blob** (Soft Delete `<= 365 d`, Versioning `< 1,000` performance limit & HNS caveats, Container vs. Version-level WORM) against **Google Cloud Storage** (default 7-day Soft Delete protecting objects *and* buckets with CLI restore caveats, Object Versioning vs. bucket deletion, Bucket Lock, and 15-min Turbo Replication).

---

## Part 2: Synchronous Replication vs. Logical Corruption & Block Snapshots (Artefact 2)

1. **Why failover to `eu-west4-b` fails:** Explain why `Fully replicated` synchronous 2-zone Regional PD replication propagated the zeroed invoices to both zones instantly (and note Regional PD's undefined RPO/RTO when `Degraded`).
2. **Safe staging-verified recovery & RPO check:** Calculate the exact RPO of `snap-erp-0900` (`10:12 UTC − 09:00 UTC` = **`72 min`**) against the `60`-minute business target, explain why you must **not** assume `snap-erp-0900` is valid without restoring it into an **isolated staging disk** first, and note two critical block-snapshot safeguards on AWS EBS (**Recycle Bin**, **Snapshot Lock**, and **KMS re-encryption** of shared snapshots) and Azure Managed Disks (`500` snapshot cap and **Instant Access** source-disk dependency).

---

## Part 3: Managed File Storage & Halting Destructive Snapshot Reverts (Artefact 3)

1. **Why Filestore Revert Snapshot must be halted:** State all three destructive consequences of clicking Revert Snapshot (`snap-0800`) on `fs-customs-eu` while `14` clients are mounted (irreversible deletion of newer data/snapshots, NFS **`fsid`** change causing stale file handles, and `6`-hour to `10`-day cleanup performance impact) and specify the safe non-destructive alternative (**Filestore Backup** restore to a new instance).
2. **Cross-cloud file comparison:** Contrast **Amazon EFS** (Regional `>= 3` AZs, `99.99%` availability, `O_DIRECT`/`fsync`/`close` durability, immutable KMS key at creation vs. One Zone auto-backup) and **Azure Files** (SMB vs. NFS 4.1, `200`-snapshot cap deleted with the share, and share-level soft delete `1`–`365 d`).

---

## Part 4: RPO/RTO, Immutable Vaults & Mandatory DR Drills (Artefact 4)

1. Define **RPO** and **RTO** per **NIST SP 800-34 Rev. 1** and match Backup & Restore, Pilot Light, Warm Standby, and Multi-Site Active/Active (mapping to GCP Cold/Warm/Hot) to their RPO/RTO trade-offs; explaining why Active/Active still requires immutable point-in-time backups and data-plane failover.
2. Contrast **AWS Backup Vault Lock** (`>= 3`-day Compliance grace, Logically air-gapped vaults `>= 7 d`, Restore Testing) against **Azure Backup Immutable Vault** (`Enabled and Locked` blocking subscription cancellation, MUA Resource Guard, vaulted vs. operational backup distinction) and explain **Azure Site Recovery Test Failover** (`Latest processed` vs. `Latest` vs. `Latest app-consistent`) plus **Google Cloud DR split-brain prevention** (quorum/fencing).

---

## Part 5: Auditing the Flawed AI Advice & Customer Reply (Artefact 5)

1. Identify **all four** severe data-loss or security flaws inside Artefact 5's AI recommendation.
2. Draft a concise (4–5 sentence) calm, blame-free reply to **Northbridge Freight Logistics** for `CASE-2026-3905` covering S3 delete-marker removal (`RPO = 0`), staging-verified Regional PD snapshot restore (`72 min` RPO, not zone `b` failover), and halting Filestore Revert Snapshot in favour of a non-destructive Backup restore.

---

## Part 6 (Optional Local Track): Self-Contained Python 3 Stdlib Storage & DR Validator (`[TESTED-LOCAL]`)

Run the `$0` offline Python 3 script below (zero external dependencies) to test live: (1) S3 delete-marker removal + Object Lock Governance denial (`RPO = 0`), (2) Regional PD synchronous corruption propagation & isolated-staging snapshot verification (`RPO = 72 min`), (3) Filestore mounted-client revert safety gate, and (4) NIST RPO/RTO + mandatory restore-drill gate:

```python
#!/usr/bin/env python3
"""Optional local Python 3 stdlib storage & DR recovery simulator ($0, offline).
Demonstrates:
  1. S3 Versioning + Object Lock Governance: unqualified DELETE inserts a delete marker while preserving prior versions; removing the delete marker restores objects with RPO = 0 min
  2. Synchronous 2-zone Regional PD replication: logical corruption written to zone a immediately replicates to zone b -> failover fails; restoring an isolated staging snapshot from 09:00 UTC yields verified RPO = 72 min
  3. Filestore safety gate: blocks destructive in-place Revert Snapshot while NFS clients are mounted (preventing newer-snapshot loss & fsid stale handles) and selects non-destructive Backup restore
  4. NIST SP 800-34 Rev. 1 RPO/RTO compliance evaluator & mandatory restore-test gate
"""
import datetime as dt


def simulate_s3_delete_marker_recovery():
    # Bucket with Versioning + Object Lock (Governance mode)
    versions = [
        {"version_id": "v1", "is_delete_marker": False, "object_lock": "GOVERNANCE", "payload": "customs_manifest_38000.pdf"},
    ]
    # Unqualified DELETE at 10:08 UTC inserts a delete marker rather than erasing v1
    versions.append({"version_id": "dm_1008", "is_delete_marker": True, "object_lock": None, "payload": None})
    # Current GET sees 404 because latest entry is a delete marker
    current_visible = versions[-1]["payload"]
    assert current_visible is None

    # Attempt to delete locked v1 without s3:BypassGovernanceRetention -> blocked!
    def delete_version(vid, has_bypass=False):
        target = next(v for v in versions if v["version_id"] == vid)
        if target["object_lock"] == "GOVERNANCE" and not has_bypass:
            return "DENIED_OBJECT_LOCK_GOVERNANCE"
        versions.remove(target)
        return "DELETED"

    assert delete_version("v1", has_bypass=False) == "DENIED_OBJECT_LOCK_GOVERNANCE"
    # Safe recovery: remove delete marker dm_1008 -> v1 immediately becomes current (RPO = 0)
    assert delete_version("dm_1008") == "DELETED"
    assert versions[-1]["payload"] == "customs_manifest_38000.pdf"
    return 0  # RPO minutes


def simulate_regional_pd_logical_corruption():
    # Synchronous 2-zone replication copies valid and corrupted writes identically
    zone_a = {"invoices_sum": 482000}
    zone_b = {"invoices_sum": 482000}
    snapshot_0900 = {"timestamp": "2026-12-11T09:00:00Z", "invoices_sum": 482000, "restore_tested": False}

    # Buggy ERP batch job zeros invoices at 10:12 UTC -> replicated synchronously to both zones
    def sync_write(val):
        zone_a["invoices_sum"] = val
        zone_b["invoices_sum"] = val

    sync_write(0)
    assert zone_a["invoices_sum"] == 0 and zone_b["invoices_sum"] == 0  # Failover to zone_b still returns 0!

    # Safe recovery: restore snapshot_0900 into isolated staging disk and verify checksum before promotion
    staging_disk = dict(snapshot_0900)
    staging_disk["restore_tested"] = (staging_disk["invoices_sum"] == 482000)
    assert staging_disk["restore_tested"] is True

    incident_utc = dt.datetime(2026, 12, 11, 10, 12, tzinfo=dt.timezone.utc)
    snap_utc = dt.datetime(2026, 12, 11, 9, 0, tzinfo=dt.timezone.utc)
    rpo_minutes = int((incident_utc - snap_utc).total_seconds() // 60)
    assert rpo_minutes == 72
    return rpo_minutes


def evaluate_filestore_recovery(mounted_nfs_clients: int, has_newer_snapshots: bool, action: str) -> str:
    if action == "revert_snapshot":
        if mounted_nfs_clients > 0 or has_newer_snapshots:
            return "BLOCKED_IRREVERSIBLE_DATA_LOSS_AND_FSID_STALE_HANDLES"
    if action == "restore_backup_new_instance":
        return "APPROVED_NON_DESTRUCTIVE_RESTORE"
    return "UNKNOWN_ACTION"


def evaluate_dr_readiness(actual_rpo_min: int, target_rpo_min: int, actual_rto_min: int, target_rto_min: int, restore_drill_passed: bool) -> str:
    if not restore_drill_passed:
        return "FAIL_UNTESTED_BACKUP"
    if actual_rpo_min > target_rpo_min:
        return "FAIL_RPO_EXCEEDED"
    if actual_rto_min > target_rto_min:
        return "FAIL_RTO_EXCEEDED"
    return "PASS_DR_SLO_VERIFIED"


def main():
    rpo_s3 = simulate_s3_delete_marker_recovery()
    assert rpo_s3 == 0

    rpo_pd = simulate_regional_pd_logical_corruption()
    assert rpo_pd == 72

    assert evaluate_filestore_recovery(14, True, "revert_snapshot") == "BLOCKED_IRREVERSIBLE_DATA_LOSS_AND_FSID_STALE_HANDLES"
    assert evaluate_filestore_recovery(14, True, "restore_backup_new_instance") == "APPROVED_NON_DESTRUCTIVE_RESTORE"

    assert evaluate_dr_readiness(15, 60, 20, 60, restore_drill_passed=False) == "FAIL_UNTESTED_BACKUP"
    assert evaluate_dr_readiness(72, 60, 25, 60, restore_drill_passed=True) == "FAIL_RPO_EXCEEDED"
    assert evaluate_dr_readiness(15, 60, 25, 60, restore_drill_passed=True) == "PASS_DR_SLO_VERIFIED"

    print("STORAGE_DR_HARNESS: PASS (S3 delete-marker RPO=0, Regional PD RPO=72m, Filestore safe restore, DR test gate)")


if __name__ == "__main__":
    main()
```

---

## Part 7: Self-Verification and Cleanup

1. Compare your answers, RPO calculations, cross-cloud storage matrix, and customer reply against [worked solutions](answers.md).
2. **Cleanup:** Parts 1–5 are offline `[TABLETOP]`/`[SYNTHETIC-ARTIFACT]` exercises and Part 6 runs completely in memory with zero external files or network calls; no teardown is required.
