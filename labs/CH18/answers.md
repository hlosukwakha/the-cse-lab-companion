# Lab 18 Answer Key & Rubric: Cloud Storage Models, WORM Immutability, and Verified Disaster Recovery

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 18, §18.8, *Storage and disaster recovery*, page 238.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. List object versions and delete markers, retention/lock and permissions; restore selected versions in a test prefix first. Delete markers do not necessarily imply destroyed data.
2. 10:12 minus 09:00 = 72 min, 12 min beyond the 60-min RPO; actual recoverable data depends on subsequent recovery sources.
3. Synchronous replication can replicate corruption. Restore a known-good point into isolation and verify checksums, application consistency and recovery objectives.
4. Prefer new-instance restore, preserve original evidence and rollback path; require owner approval and validated restore before any destructive revert.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

## Extended lab solutions

- **Chapter:** Chapter 18: Cloud Storage, Backups, and Disaster Recovery

- **Validation Tag:** `[TABLETOP]` + `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data; optional Part 6 Python 3 storage/DR validator `[TESTED-LOCAL]`)


---

## Part 1: Worked Solutions: Object Storage Recovery, Durability & WORM (Artefact 1)

1. **Recovering `nb-customs-eu` (`38,000` manifests, `RPO = 0`):**
   - Because S3 Versioning is enabled, unqualified `DELETE` requests inserted **delete markers** (`dm_1008...`) while preserving all `38,000` original object versions (`v1...`) intact as noncurrent versions [[341](../../REFERENCES.md#reference-341)].
   - **Recovery:** Delete the `10:08 UTC` delete markers; all `38,000` manifests immediately return as current with **`RPO = 0`** (and because delete-marker replication is opt-in and unsupported on tag-based rules, replicated copies were not even marked deleted) [[341](../../REFERENCES.md#reference-341)].
   - **Object Lock & Durability vs. Availability:** **Governance mode** blocks version deletion unless a caller explicitly holds `s3:BypassGovernanceRetention`, while **Compliance mode** (cannot be bypassed even by root) and **Legal Hold** enforce strict WORM [[341](../../REFERENCES.md#reference-341)]. Amazon S3's **`99.999999999%` (11-nines) annual durability** protects against physical disk/facility loss (distinct from **`99.99%` availability** on S3 Standard / `99.9%` on Intelligent-Tiering and strong read-after-write consistency), *not* accidental logical deletion [[333](../../REFERENCES.md#reference-333)].
2. **Cross-cloud object comparison (book reference baseline: December 2026):**
   - **Microsoft Azure Storage & Blob:** Contrasts **LRS** (`3` local copies), **ZRS** (`3` synchronous AZ copies), **GRS** (`6` copies with async secondary RPO risk), and **GZRS** (Archive tier unsupported on ZRS/GZRS/RA-GZRS) [[337](../../REFERENCES.md#reference-337)]. Blob **Soft Delete** (`<= 365 d`, non-readable until undeleted; HNS protects deletes only, not overwrites) complements **Versioning** (unavailable on HNS; stay `< 1,000` versions/snapshots per blob) and **Immutable Storage** (Container vs. Version-level WORM, precedence `Blob → Container → Account`, blocking lifecycle deletes) [[342](../../REFERENCES.md#reference-342)].
   - **Google Cloud Storage:** **Soft delete** is enabled by default (`7` days, protecting objects *and* buckets; though CLI/API bucket restore leaves objects needing separate restore and cannot restore deleted managed-folder IAM policies), whereas **Object Versioning** retains readable noncurrent versions without protecting against bucket deletion; **Bucket Lock** and **15-min Turbo Replication** govern compliance retention and dual-region RPO [[338](../../REFERENCES.md#reference-338)].

---

## Part 2: Worked Solutions: Synchronous Replication & Block Snapshots (Artefact 2)

1. **Why failing over to `eu-west4-b` fails:** Google Cloud **Regional Persistent Disk / Hyperdisk Balanced HA** synchronously replicates writes across `2` zones; so when the ERP batch job wrote zeroed invoice totals, both `eu-west4-a` and `eu-west4-b` received the identical logical corruption instantly (also note Regional PD has undefined RPO/RTO while `Degraded`, with ~15-min replica recovery checkpoints when synced) [[336](../../REFERENCES.md#reference-336)].
2. **Safe staging-verified restore & RPO math:**
   - **RPO:** `10:12 UTC − 09:00 UTC` = **`72 min`** (exceeding Northbridge's `60`-minute business RPO target; requiring business-owner sign-off and tighter future snapshot cadence) [[345](../../REFERENCES.md#reference-345)].
   - **Mandatory staging verification:** Because `snap-erp-0900` was never restore-tested, stop the ERP job, preserve current volumes for forensics, and restore `snap-erp-0900` into an **isolated staging disk** to verify filesystem and SQL row integrity *before* promoting it to production [[336](../../REFERENCES.md#reference-336), [347](../../REFERENCES.md#reference-347)].
   - **AWS EBS & Azure Managed Disk safeguards:** AWS EBS does *not* auto-back up volumes (use DLM/AWS Backup), protects deleted volumes/snapshots/AMIs with **Recycle Bin** and WORM **Snapshot Lock**, and requires **re-encrypting shared encrypted snapshots** with your own KMS key so source-key revocation cannot brick them [[334](../../REFERENCES.md#reference-334)]. Azure Managed Disk incremental snapshots (`max 500/disk`) require background copy completion on Premium SSD v2 / Ultra Disks unless **Instant Access** (`60`–`300 min`) is enabled; during which the snapshot still depends on the source disk and does **not** protect against source-disk failure [[339](../../REFERENCES.md#reference-339)].

---

## Part 3: Worked Solutions: Managed File Storage & Filestore Revert Trap (Artefact 3)

1. **Why Filestore Revert Snapshot must be halted (`fs-customs-eu`):** On Google Cloud **Filestore** (`max 240` snapshots/instance), reverting to `snap-0800` is **irreversible**; it permanently deletes all newer data *and* newer snapshots (`snap-0900`, `snap-1000`), changes the NFS **`fsid`** (causing immediate **stale file handle** errors across all `14` mounted servers unless unmounted first), and can degrade performance for `6` hours to `10` days [[340](../../REFERENCES.md#reference-340)]. **Safe fix:** Restore **`backup-0930`** non-destructively to a new Filestore instance and copy back only `/export/customs/pending` [[340](../../REFERENCES.md#reference-340)].
2. **Cross-cloud file comparison:**
   - **Amazon EFS (NFS):** **Regional** (`>= 3` AZs, `99.99%` availability, 11-nines durability on `O_DIRECT`/`fsync`/`close`, single VPC, immutable KMS key at creation) vs. **One Zone** (`1` AZ, automatic AWS Backup enabled by default) [[335](../../REFERENCES.md#reference-335)].
   - **Azure Files:** **SMB** (`3.1.1`/`3.0`/`2.1`, Win32 ACLs, LRS/ZRS/GRS/GZRS) vs. **NFS 4.1** (POSIX, LRS/ZRS SSD); share snapshots capped at **`200`/share** (deleted if the share is deleted), plus **share-level soft delete** (`1`–`365 d`, restoring whole shares rather than individual files) [[339](../../REFERENCES.md#reference-339)].

---

## Part 4: Worked Solutions: RPO/RTO, Immutable Vaults & DR Drills (Artefact 4)

1. **NIST SP 800-34 Rev. 1 & Cloud DR Patterns:**
   - **RPO** bounds acceptable data loss (recovery point in time); **RTO** bounds acceptable downtime (recovery duration) [[345](../../REFERENCES.md#reference-345)].
   - **Backup & Restore** *(GCP Cold)* = hours RPO/RTO; **Pilot Light** *(GCP Warm, data replicated, compute off)* = minutes RPO / tens-of-minutes RTO; **Warm Standby** *(GCP Warm, scaled-down live stack)* = seconds–minutes RPO / minutes RTO; **Multi-Site Active/Active** *(GCP Hot)* = near-zero RPO/RTO with data-plane failover; yet **still requires immutable point-in-time backups** because Active/Active replicates logical corruption immediately [[346](../../REFERENCES.md#reference-346), [347](../../REFERENCES.md#reference-347)].
2. **Immutable Vaults, Restore Drills & Split-Brain Prevention:**
   - **AWS Backup Vault Lock** enforces a mandatory `>= 3`-day Compliance grace period (irreversible even to AWS once locked), **Logically air-gapped vaults** (`>= 7 d` min retention, cross-account RAM/MPA restore), and automated **Restore Testing** [[343](../../REFERENCES.md#reference-343)].
   - **Azure Backup Immutable Vault** transitions `Disabled → Enabled → Enabled and Locked` (irreversible WORM blocking subscription cancellation) + soft delete (`> 35 d`) + **MUA Resource Guard** (applies to *vaulted* backups, not operational blob/file/disk backups) [[344](../../REFERENCES.md#reference-344)].
   - **DR Drills & Split-Brain:** **Azure Site Recovery Test Failover** validates recovery points (**Latest processed** = lowest RTO, **Latest** = lowest RPO, **Latest app-consistent**) non-destructively in an isolated VNet [[348](../../REFERENCES.md#reference-348)]; **Google Cloud DR** mandates testing IAM permissions, alternate access paths, CI/CD artefacts, and **split-brain prevention** (quorum or fencing the original primary before promoting a new primary) [[347](../../REFERENCES.md#reference-347)].

---

## Part 5: Worked Solutions: AI Audit & Customer Reply (Artefact 5)

### 1. Four Severe Flaws Caught in Artefact 5

1. **Fails over into replicated corruption:** Synchronous 2-zone Regional PD replication already copied the zeroed invoices to `eu-west4-b`; restore and verify `snap-erp-0900` in staging instead [[336](../../REFERENCES.md#reference-336)].
2. **Causes irreversible data loss & NFS outages:** Filestore Revert Snapshot permanently deletes `snap-0900`/`snap-1000` and changes the NFS `fsid`, crashing all `14` mounted Linux hosts [[340](../../REFERENCES.md#reference-340)].
3. **Destroys fallback evidence:** Deleting existing snapshots during an active incident eliminates forensic and recovery fallback options.
4. **Creates a public data-breach risk:** Disabling **S3 Block Public Access** on `nb-customs-eu` risks exposing regulated customs records publicly [[333](../../REFERENCES.md#reference-333)].

### 2. Model Customer Reply (`CASE-2026-3905`)

> *"Hi Northbridge team: please hold any in-place snapshot reverts or snapshot deletions while we recover all three datasets safely in `CASE-2026-3905`. First, on `nb-customs-eu`, S3 Versioning and Object Lock preserved all `38,000` customs manifests behind the `10:08 UTC` delete markers; removing those delete markers will restore them cleanly with `RPO = 0` while keeping Block Public Access enabled. Second, because Google Cloud Regional Persistent Disk replicates writes synchronously, both `eu-west4-a` and `eu-west4-b` contain the zeroed invoices; let's preserve the current disk for forensics and restore `snap-erp-0900` (`RPO = 72 min`, noting this exceeds your `60`-minute target for sign-off) into an **isolated staging disk** to verify checksums before promoting it. Third, please do **not** run Filestore Revert Snapshot on `fs-customs-eu`, as that irreversibly deletes newer snapshots and changes the NFS `fsid` across your `14` mounted servers; restoring `backup-0930` to a new instance lets us copy back only `/export/customs/pending` safely. Let's review the staging disk checksum together as our next step."*

---

## Part 6: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Accurately separates object, block, and file storage across AWS/Azure/GCP, separates 11-nines durability from availability & logical protection, and defines NIST SP 800-34 Rev. 1 RPO/RTO. | Assumes 11-nines durability or synchronous replication protects against accidental deletion or buggy batch writes. |
| **2. Collect & Verify** | Uses non-destructive `list-object-versions`, checks Regional PD replication state and Filestore mounts, verifies KMS key ownership, and insists on isolated staging restore tests; runs Part 6 harness PASS. | Assumes an untested snapshot works or deletes existing snapshots during an active recovery. |
| **3. Discriminate & Isolate** | Proves S3 delete-marker removal (`RPO = 0`), proves `snap-erp-0900` `72 min` RPO > `60 min` target, and catches Filestore irreversible revert + `fsid` stale-handle hazard. | Recommends failing over Regional PD to `eu-west4-b` or clicking Filestore Revert Snapshot with `14` mounted clients. |
| **4. Act, Escalate & Communicate** | Rejects all 4 AI hazards, enforces Block Public Access, WORM vaults, and split-brain fencing, and drafts a calm, accurate customer reply. | Disables Block Public Access or executes destructive in-place reverts without staging validation. |
