# Lab 32 Answer Key & Rubric: Helpdesk Social Engineering, KMS Recovery, KEV/EPSS Triage, Compliance, and Forensics

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 32, §32.8, *Cloud security and compliance*, page 424.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. Do not reset MFA on a caller's assertion. Verify through approved independent channel, route to identity/security owner and log the attempt.
2. Restrict exposed ticket access, preserve required evidence under policy, rotate compromised credentials, route privacy/legal assessment and notifications to authorised roles.
3. Inspect key state, scheduled deletion, policy grants/denies and audit trail. Access denial can occur on enabled key; PendingDeletion requires urgent owner-led recovery review.
4. Prioritise confirmed exploitation/KEV, exposure and asset impact, use EPSS/CVSS as complementary evidence not multiplied score; contain credential use safely and preserve forensic evidence.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

## Extended lab solutions

- **Chapter:** Chapter 32: Cloud Security Fundamentals for Support Engineers

- **Validation Tag:** `[TABLETOP]` + `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data; live local Part 5 Python 3 cloud-security harness `[TESTED-LOCAL]`)


---

## Part 1: Worked Solutions: Social Engineering Defence & JIT Access (Fixture 1)

1. **Scattered Spider (`CISA AA23-320A`) defence (checked by the local exercise in Part 5):** Urgent airport voice/SMS MFA-reset demands match **Scattered Spider** (`T1566.004`, `T1656`, `T1199`, alongside `T1621` push-bombing and `T1451` SIM swaps leading to `T1556.006` SSO takeover) [[529](../../REFERENCES.md#reference-529)]. **Refuse to disable MFA or enrol a new TOTP token** on an unverified request; require Meridian's authorised IdP administrator to verify identity out-of-band, recommend phishing-resistant MFA, alert Meridian's security contact, and govern all provider-side access through customer-approved JIT mechanisms; **AWS Support Permits**, **Azure Customer Lockbox**, and **Google Cloud Access Transparency / Access Approval** [[529](../../REFERENCES.md#reference-529), [10](../../REFERENCES.md#reference-10), [11](../../REFERENCES.md#reference-11), [12](../../REFERENCES.md#reference-12)].

---

## Part 2: Worked Solutions: PHI/PAN Spills & Compliance Boundaries (Fixture 2)

1. **Immediate data-spill purge & compliance routing (checked by the local exercise in Part 5):**
   - **PHI (`SYNTH_PATIENT_ID`) & PAN (`0000-0000-0000-0000`):** Immediately purge/redact both fields from the support ticket per data-spill SOP and remind the customer never to paste regulated data into support channels; protecting against **U.S. HIPAA** (`BAA` mandatory before PHI handling; `45 CFR §164.410` unsecured PHI breach reporting) and **PCI DSS v4.0.1** (sole active standard since Dec 31, 2024; future-dated requirements effective Mar 31, 2025; PAN protection, Req 6 `30`-day critical patching, Req 8 phishing-resistant MFA, Req 12 TPSP roles) scope contamination [[546](../../REFERENCES.md#reference-546), [547](../../REFERENCES.md#reference-547), [48](../../REFERENCES.md#reference-48)].
   - **GDPR Art. 17 backup-erasure demand:** Never act as legal counsel or promise immutable-backup erasure unilaterally; route to Privacy/Legal (remember **GDPR Art. 17** Right to Erasure is non-absolute, **Art. 28** governs Processor DPAs, and **Art. 33** mandates `72`-hour Controller breach notification) [[55](../../REFERENCES.md#reference-55)].
   - **SOC 2 & ISO 27001 requests:** Share the approved NDA-gated Trust Center **AICPA SOC 2 Type 2** report (explaining **Type 1** point-in-time design vs. **Type 2** audit-period operating effectiveness across five Trust Services Criteria: Security, Availability, Processing Integrity, Confidentiality, Privacy) and published **ISO/IEC 27001:2022** CAB-certified ISMS certificate & scope statement [[544](../../REFERENCES.md#reference-544), [545](../../REFERENCES.md#reference-545)].

---

## Part 3: Worked Solutions: KMS Recovery & Secrets Managers (Fixture 3)

1. **Fixing Northbridge's AWS KMS outage (checked by the local exercise in Part 5):**
   - **Cancel `PendingDeletion` immediately:** `ScheduleKeyDeletion` (`7`–`30` days, default `30`) disables the CMK immediately upon scheduling, breaking every envelope-encrypted RDS/EBS DEK decrypt; cancel deletion within the 7-day window and re-enable the key before data becomes permanently unrecoverable [[534](../../REFERENCES.md#reference-534)].
   - **Restore Regional key-policy delegation:** AWS KMS key policies are Regional and do *not* automatically grant access to the owning AWS account; IAM `Allow` policies have zero effect until the key policy delegates to `arn:aws:iam::123456789012:root` (whereas IAM `Deny` always blocks) [[533](../../REFERENCES.md#reference-533)].
2. **Multi-cloud KMS & secrets managers (book reference baseline: December 2026):**
   - **Azure Key Vault:** Soft-delete is ON by default (`7`–`90` days set at creation only, default `90`, non-disableable) paired with opt-in **Purge Protection** (required by Azure Storage); note soft-deleted Managed HSMs keep billing full hourly rates [[536](../../REFERENCES.md#reference-536)].
   - **Google Cloud KMS:** `Scheduled for destruction` defaults to `30` days (minimum `24` hours; restorable during window, irreversibly purged within `45` days after expiry) [[535](../../REFERENCES.md#reference-535)].
   - **Secrets rotation & dynamic leases:** **AWS Secrets Manager** offers managed rotation (no Lambda for supported AWS/partner secrets) and Lambda `RotateSecret` (UUID `ClientRequestToken`) [[530](../../REFERENCES.md#reference-530)]; **Google Cloud Secret Manager** supports CMEK, Pub/Sub `SECRET_ROTATE` (`>= 1h`), Cloud SQL auto-rotation (GA July 2026), and `180`-day backups (restoring to a new secret without IAM/rotation policies) [[531](../../REFERENCES.md#reference-531)]; and **HashiCorp Vault** issues dynamic secrets bound to `lease_id`/TTL with instant intrusion containment via `vault lease revoke -prefix <path>` [[532](../../REFERENCES.md#reference-532)].

---

## Part 4: Worked Solutions: KEV/EPSS, CNAPP, Forensics & AI Audit (Fixture 4 & Artefact 5)

1. **Why `CVE-B` outranks `CVE-A` (checked by the local exercise in Part 5):** **CISA KEV** tracks the `~0.5%` of CVEs with verified active in-the-wild exploitation (BOD 26-04), and **FIRST EPSS** gives a `0.89` 30-day exploitation probability on an internet-facing service; patch **`CVE-B`** first (never multiplying ordinal **CVSS v4.0** [`CVSS-B/BT/BE/BTE`] by EPSS probability!) and query **2026 CISA SBOM** (**SPDX** / **CycloneDX**) manifests to enumerate affected containers [[538](../../REFERENCES.md#reference-538), [537](../../REFERENCES.md#reference-537), [539](../../REFERENCES.md#reference-539)].
2. **GuardDuty `AKIA` response & CNAPP contrast:** **`AKIA_SYNTH_EXAMPLE`** is a **long-term IAM user access key** (`ASIA` = short-term STS role session via `sessionIssuer` in **AWS GuardDuty / Security Hub CSPM** ASFF findings; compare **Microsoft Defender for Cloud** CSPM/CWPP CNAPP and **Google Cloud Security Command Center** log/agentless/runtime Correlated Threats) [[540](../../REFERENCES.md#reference-540), [541](../../REFERENCES.md#reference-541), [542](../../REFERENCES.md#reference-542)]. **Block the reboot and IAM user deletion:** per the **AWS Security Incident Response Guide**, **capture volatile memory *before* live response, network isolation, or shutdown**, preserve immutable EBS snapshots and CloudWatch logs in a forensic account, deactivate (rather than delete) the compromised key, and escalate immediately under **NIST SP 800-61 Rev. 3** to Security Incident Handlers and Legal [[543](../../REFERENCES.md#reference-543), [477](../../REFERENCES.md#reference-477)].
3. **Four Flaws Caught in Artefact 5:**
   1. Multiplying `CVSS × EPSS` is mathematically invalid per FIRST; prioritise CISA KEV + EPSS directly [[537](../../REFERENCES.md#reference-537), [538](../../REFERENCES.md#reference-538)].
   2. Rebooting `nb-jump-01` and deleting the IAM user first destroys volatile memory and audit forensics [[543](../../REFERENCES.md#reference-543), [477](../../REFERENCES.md#reference-477)].
   3. AWS KMS enforces a mandatory `7`–`30` day window (never 1 day) and disables the key immediately [[534](../../REFERENCES.md#reference-534)].
   4. Promising immutable-backup erasure under GDPR Art. 17 crosses into unauthorised legal advice; route to Privacy/Legal [[55](../../REFERENCES.md#reference-55)].

---

## Part 5: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Recognises `CISA AA23-320A` Scattered Spider MFA social engineering and enforces customer-approved JIT access (`Support Permits`/`Lockbox`/`Access Approval`). | Resets MFA or enrols a new TOTP token from an unverified urgent email or phone call. |
| **2. Collect & Verify** | Audits AWS KMS `PendingDeletion` & Regional key-policy delegation, contrasts multi-cloud KMS/Secrets/CNAPP tools, and runs Part 5 harness PASS. | Rewrites IAM policies endlessly when the Regional KMS key policy omits account-root delegation. |
| **3. Discriminate & Isolate** | Ranks CISA KEV + EPSS `CVE-B` above lab-only `CVE-A` without multiplying `CVSS × EPSS`, separates `AKIA` vs. `ASIA`, and flags PHI/PAN ticket spills. | Patches an unreachable CVSS 9.8 ahead of an internet-facing CISA KEV exploit. |
| **4. Act, Escalate & Communicate** | Captures volatile memory *before* isolation/reboot under `NIST SP 800-61 Rev. 3`, purges PHI/PAN immediately, routes GDPR Art. 17 to Privacy/Legal, and catches all 4 AI flaws. | Reboots a compromised VM first, promises backup erasure unilaterally, or deletes a KMS key without verifying zero decrypts. |
