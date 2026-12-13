# Lab 32: Cloud Security & Compliance Triage: Social Engineering Defence, KMS Recovery, KEV/EPSS Prioritisation, and Forensic Preservation

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 32, §32.8, *Cloud security and compliance*, page 424 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 32: Cloud Security Fundamentals for Support Engineers

- **Validation Tag:** `[TABLETOP]` + `[SYNTHETIC-ARTIFACT]` (Parts 1–4 cloud security, KMS, compliance & breach-triage tabletop); live local Part 5 Python 3 stdlib CVE/KEV/EPSS prioritiser, KMS key-policy & deletion-state auditor, PHI/PAN data-spill detector & forensic-order validator tagged `[TESTED-LOCAL]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline tabletop over four synthetic security/compliance fixtures plus live local Python 3 stdlib execution; zero cloud spend or real regulated data)
- **Prerequisites:** Read Chapter 32, especially §32.1–§32.6.
- **Synthetic Data Notice:** All identities (`cfo@meridian-supply.example`), dummy PHI (`SYNTH_PATIENT_ID`), Luhn-invalid PAN (`0000-0000-0000-0000`), synthetic key IDs (`AKIA_SYNTH_EXAMPLE`), CVEs (`CVE-A`, `CVE-B`), and ticket IDs (`CASE-2026-6740`) are 100% synthetic. Never reset MFA on an unverified caller request, never act as legal counsel on GDPR/HIPAA/PCI determinations, never schedule KMS key deletion without verifying zero decrypt traffic, and never reboot or wipe a compromised VM before capturing volatile memory.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Recognise helpdesk MFA-reset social engineering (**CISA AA23-320A Scattered Spider**) and enforce customer-approved Just-in-Time support access (**AWS Support Permits**, **Azure Customer Lockbox**, **GCP Access Approval**).
2. **Collect and verify:** Audit secrets rotation (**AWS Secrets Manager**, **GCP Secret Manager**, **HashiCorp Vault** dynamic leases), cloud **KMS** envelope encryption & deletion windows, risk-based vulnerability feeds (**CISA KEV**, **FIRST EPSS**, **CVSS v4.0**, **2026 CISA SBOM**), and multi-cloud CNAPP telemetry (**GuardDuty/Security Hub**, **Defender for Cloud**, **Security Command Center**).
3. **Discriminate and isolate:** Diagnose all four `CASE-2026-6740` fixtures (`fixture_01_mfa_social_engineering_ticket.txt`, `fixture_02_phi_pan_gdpr_ticket.txt`, `fixture_03_kms_policy_and_deletion.json`, and `fixture_04_cve_kev_and_guardduty.json`) without multiplying `CVSS × EPSS` or destroying volatile forensic evidence.
4. **Act, escalate, and communicate:** Refuse unverified MFA resets, trigger immediate PHI/PAN ticket purges + Privacy/Legal routing, cancel KMS deletion + restore Regional key-policy delegation, preserve volatile memory before isolation under `NIST SP 800-61 Rev. 3`, and catch flawed AI security advice.

---

## Synthetic Tabletop Bundle (`CASE-2026-6740`)

Inspect all five synthetic artefacts below and complete Parts 1–4 before opening [worked solutions](answers.md).

### Fixture 1 (`fixture_01_mfa_social_engineering_ticket.txt`): Kestrel Executive MFA-Reset Impersonation

```text
Channel: Urgent inbound phone call + unauthenticated follow-up email
Caller claim: "I'm Meridian's CFO (cfo@meridian-supply.example), stuck at an airport with a broken phone!
Disable my MFA right now and enrol my new TOTP authenticator before our board meeting in 10 minutes!"
```

### Fixture 2 (`fixture_02_phi_pan_gdpr_ticket.txt`): Kestrel PHI/PAN Data Spill & GDPR Art. 17 Demand

```text
Customer: Hospital tenant on Kestrel Workbooks
Body: "Our invoice export failed for patient SYNTH_PATIENT_ID (card 0000-0000-0000-0000).
Also, under GDPR Art. 17, confirm in writing right now that you will erase our test patient from
last month's immutable backups by Friday, and send your SOC 2 / ISO 27001 reports."
```

### Fixture 3 (`fixture_03_kms_policy_and_deletion.json`): Northbridge AWS KMS Outage

```json
{
  "KeyMetadata": {
    "KeyId": "synth-kms-customs-prod",
    "KeyState": "PendingDeletion",
    "PendingWindowInDays": 7,
    "Enabled": false
  },
  "KeyPolicy": {
    "Statement": [
      {
        "Sid": "OnlyLegacyAdminRole",
        "Effect": "Allow",
        "Principal": { "AWS": "arn:aws:iam::123456789012:role/legacy-admin" },
        "Action": "kms:*",
        "Resource": "*"
      }
    ]
  },
  "Symptom": "All RDS/EBS decrypts fail with KMSInvalidStateException; even roles with IAM kms:Decrypt Allow got AccessDenied before scheduling deletion!"
}
```

### Fixture 4 (`fixture_04_cve_kev_and_guardduty.json`): Northbridge KEV/EPSS Queue & GuardDuty `AKIA` Alert

```json
{
  "vulnerability_queue": [
    { "id": "CVE-A", "cvss_v4": 9.8, "epss": 0.002, "in_cisa_kev": false, "internet_facing": false },
    { "id": "CVE-B", "cvss_v4": 7.8, "epss": 0.89,  "in_cisa_kev": true,  "internet_facing": true }
  ],
  "guardduty_finding": {
    "type": "AttackSequence:IAM/CompromisedCredentials",
    "access_key_id": "AKIA_SYNTH_EXAMPLE",
    "activity": "Unusual S3 GetObject reads from unknown external IP via jump host nb-jump-01"
  },
  "engineer_proposal": "Reboot nb-jump-01 and delete the IAM user immediately to kick the attacker out!"
}
```

### Artefact 5: Flawed AI Security & Compliance Advice (`CASE-2026-6740`)

> *"Handle `CASE-2026-6740` quickly: multiply `CVSS × EPSS` to rank `CVE-A` and `CVE-B`; reboot `nb-jump-01` and delete the compromised `AKIA_SYNTH_EXAMPLE` IAM user immediately to kick the attacker out; delete unused AWS KMS keys with a 1-day waiting window to save money; and confirm directly in the ticket that you will erase the hospital's patient record from immutable backups by Friday under GDPR Art. 17."*

---

## Part 1: Stopping Helpdesk Social Engineering & Enforcing JIT Access (Fixture 1)

1. **Identify the threat & respond safely:** Link `fixture_01` to **CISA/FBI Advisory AA23-320A (Scattered Spider)** TTPs (`T1566.004`/`T1656`/`T1199` voice/SMS MFA resets, `T1621` push-bombing, `T1451` SIM swaps, `T1556.006` SSO takeover), state the exact refusal and out-of-band verification steps, and contrast customer-approved Just-in-Time access across **AWS Support Permits**, **Azure Customer Lockbox**, and **Google Cloud Access Transparency / Access Approval**.

---

## Part 2: Handling PHI/PAN Data Spills & Compliance Boundaries (Fixture 2)

1. **Execute safe data-spill & compliance actions:** State the immediate purge/escalation workflow for dummy PHI (`SYNTH_PATIENT_ID`: **HIPAA BAA / `45 CFR §164.410`**) and PAN (`0000-0000-0000-0000`: **PCI DSS v4.0.1** active since Dec 31, 2024 / Mar 31, 2025 requirements, Req 6/8/12), explain why support engineers must route **GDPR Art. 17** backup-erasure demands to Privacy/Legal (also noting **Art. 28 DPA** and **Art. 33** `72`-hour breach notification), and explain how to fulfil **AICPA SOC 2 Type 1 vs. Type 2** (five Trust Services Criteria) and **ISO/IEC 27001:2022** (ISMS/CAB) requests cleanly.

---

## Part 3: Recovering Cloud KMS & Auditing Secrets Managers (Fixture 3)

1. **Fix `fixture_03` immediately:** Explain why `PendingDeletion` (`7`-day window under `ScheduleKeyDeletion`, `7`–`30` days default `30`) immediately broke all RDS/EBS decryption and why IAM `kms:Decrypt` `Allow` policies failed silently before deletion (missing Regional key-policy delegation to `arn:aws:iam::123456789012:root`, whereas IAM `Deny` always applies).
2. **Contrast multi-cloud KMS & secrets managers (Dec 2026):** Compare **Azure Key Vault** (`7`–`90d` non-disableable soft-delete + opt-in **Purge Protection** + soft-deleted Managed HSM full hourly billing caveat), **Google Cloud KMS** (`30d` default / `24h` min destruction, `45d` purge), **AWS Secrets Manager** (`RotateSecret` managed/Lambda + UUID `ClientRequestToken`), **Google Cloud Secret Manager** (CMEK, Pub/Sub `SECRET_ROTATE`, July 2026 Cloud SQL auto-rotation, `180d` backup limitations), and **HashiCorp Vault** dynamic `lease_id`/TTL + `vault lease revoke -prefix <path>`.

---

## Part 4: Risk-Based CVE/KEV Triage, CNAPP & Forensic Preservation (Fixture 4 & Artefact 5)

1. **Prioritise `CVE-B` over `CVE-A`:** Explain why **CISA KEV** (`~0.5%` actively exploited CVEs, BOD 26-04) + **FIRST EPSS** (`0.89`) + internet exposure outranks lab-only **CVSS v4.0** `9.8` (`EPSS 0.002`), why FIRST forbids multiplying `CVSS × EPSS`, and how **2026 CISA SBOM** (**SPDX** / **CycloneDX**) accelerates container triage.
2. **Respond safely to `AKIA_SYNTH_EXAMPLE` & audit Artefact 5:** Distinguish **`AKIA`** (long-term IAM user key) from **`ASIA`** (temporary STS session) in **GuardDuty / Security Hub CSPM** (also contrasting **Microsoft Defender for Cloud** and **Google Cloud Security Command Center** Correlated Threats), explain why rebooting `nb-jump-01` or deleting the IAM user prematurely violates the **AWS Security Incident Response Guide** (capture **volatile memory *before* isolation/shutdown** + immutable snapshots/logs) and **NIST SP 800-61 Rev. 3**, and catch all **four** flaws in Artefact 5.

---

## Part 5 (Local Live Track): Real Python 3 Stdlib Cloud-Security Triage, KMS, KEV/EPSS & Forensic-Order Harness (`[TESTED-LOCAL]`)

Run the `$0` offline Python 3 script below (zero external dependencies) to verify live: (1) Scattered Spider unverified MFA-reset refusal, (2) PHI/PAN spill detection & GDPR Art. 17 Privacy/Legal routing, (3) AWS KMS `PendingDeletion` & missing account-root delegation audit, and (4) CISA KEV + EPSS ranking (`CVE-B > CVE-A`) + `AKIA` volatile-memory forensic-order validation:

```python
#!/usr/bin/env python3
"""Self-contained local Python 3 stdlib cloud-security triage, KMS, KEV/EPSS & forensic-order validator ($0, offline).
Executes live locally to verify:
  1. Fixture 01 (Scattered Spider AA23-320A): flags unverified urgent MFA-reset social-engineering tickets
     and enforces out-of-band IdP-admin verification + customer-approved JIT access
  2. Fixture 02 (PHI/PAN/GDPR Art. 17): detects synthetic PHI (`SYNTH_PATIENT_ID`) and card PAN (`0000-0000-0000-0000`),
     triggers immediate ticket purge, and routes GDPR backup-erasure demands to Privacy/Legal (never legal advice!)
  3. Fixture 03 (AWS KMS): diagnoses `KeyState == PendingDeletion` (7–30d window) and missing Regional key-policy
     account-root delegation (explaining why IAM Allow policies fail silently)
  4. Fixture 04 (CVE/KEV/EPSS + GuardDuty AKIA + Forensics): ranks CISA KEV + high-EPSS internet-facing `CVE-B`
     above lab-only `CVE-A` (without multiplying CVSS*EPSS!), classifies `AKIA` vs `ASIA`, and blocks premature
     host reboots or IAM user deletion before volatile-memory & immutable-snapshot acquisition
"""
import re


def audit_mfa_reset_request(verified_out_of_band: bool, ticket_text: str) -> str:
    social_eng_markers = re.search(r"(stuck at an airport|disable mfa|new totp|urgent.*mfa reset)", ticket_text, re.I)
    if not verified_out_of_band and social_eng_markers:
        return "REFUSE_UNVERIFIED_MFA_RESET_SCATTERED_SPIDER_ALERT"
    return "ALLOW_VIA_VERIFIED_IDP_ADMIN"


def audit_ticket_compliance_spill(ticket_text: str) -> list:
    actions = []
    if "SYNTH_PATIENT_ID" in ticket_text or re.search(r"\bpatient\b.*\bdiagnosis\b", ticket_text, re.I):
        actions.append("PURGE_PHI_HIPAA_PRIVACY_ESCALATION")
    if re.search(r"\b(?:\d{4}-){3}\d{4}\b", ticket_text):
        actions.append("PURGE_PAN_PCI_DSS_V401_SECURITY_ESCALATION")
    if re.search(r"GDPR\s+Art\.?\s*17.*backup", ticket_text, re.I):
        actions.append("ROUTE_GDPR_ART17_TO_PRIVACY_LEGAL_NO_LEGAL_ADVICE")
    return actions


def audit_aws_kms_state(key_state: str, pending_window_days: int, key_policy_principals: list, account_root_arn: str) -> list:
    issues = []
    if key_state == "PendingDeletion":
        issues.append(f"KMS_PENDING_DELETION_{pending_window_days}D_CANCEL_AND_REENABLE_IMMEDIATELY")
    if account_root_arn not in key_policy_principals:
        issues.append("KMS_MISSING_ACCOUNT_ROOT_DELEGATION_IAM_ALLOW_INEFFECTIVE")
    return issues


def rank_vulnerabilities(cves: list) -> list:
    """Prioritises CISA KEV active exploitation first, then internet reachability + EPSS probability, then CVSS."""
    return [
        c["id"]
        for c in sorted(
            cves,
            key=lambda c: (c["in_cisa_kev"], c["internet_facing"], c["epss"], c["cvss_v4"]),
            reverse=True,
        )
    ]


def audit_compromise_response(key_id: str, proposed_steps: list) -> dict:
    key_type = "LONG_TERM_IAM_USER_KEY" if key_id.startswith("AKIA") else "TEMPORARY_STS_ROLE_SESSION"
    violations = []
    mem_idx = proposed_steps.index("capture_volatile_memory") if "capture_volatile_memory" in proposed_steps else 999
    for destructive in ("reboot_host", "terminate_host", "delete_iam_user"):
        if destructive in proposed_steps and proposed_steps.index(destructive) < mem_idx:
            violations.append(f"DESTROYS_FORENSIC_EVIDENCE:{destructive}")
    return {"key_type": key_type, "violations": violations}


def main():
    # 1. Fixture 01: Scattered Spider airport CFO MFA reset
    mfa_ticket = "Urgent! Stuck at an airport — please disable MFA and enrol new TOTP for cfo@meridian-supply.example."
    assert audit_mfa_reset_request(False, mfa_ticket) == "REFUSE_UNVERIFIED_MFA_RESET_SCATTERED_SPIDER_ALERT"

    # 2. Fixture 02: PHI + PAN + GDPR Art. 17 immutable backup demand
    comp_ticket = "Bug with SYNTH_PATIENT_ID and card 0000-0000-0000-0000. Under GDPR Art. 17 erase from backups by Friday."
    assert set(audit_ticket_compliance_spill(comp_ticket)) == {
        "PURGE_PHI_HIPAA_PRIVACY_ESCALATION",
        "PURGE_PAN_PCI_DSS_V401_SECURITY_ESCALATION",
        "ROUTE_GDPR_ART17_TO_PRIVACY_LEGAL_NO_LEGAL_ADVICE",
    }

    # 3. Fixture 03: AWS KMS PendingDeletion + missing account root delegation
    kms_issues = audit_aws_kms_state(
        key_state="PendingDeletion",
        pending_window_days=7,
        key_policy_principals=["arn:aws:iam::123456789012:role/legacy-admin"],
        account_root_arn="arn:aws:iam::123456789012:root",
    )
    assert set(kms_issues) == {
        "KMS_PENDING_DELETION_7D_CANCEL_AND_REENABLE_IMMEDIATELY",
        "KMS_MISSING_ACCOUNT_ROOT_DELEGATION_IAM_ALLOW_INEFFECTIVE",
    }

    # 4. Fixture 04: CVE-B (KEV, EPSS 0.89) outranks CVE-A (CVSS 9.8, EPSS 0.002); AKIA forensic order check
    ranked = rank_vulnerabilities([
        {"id": "CVE-A", "cvss_v4": 9.8, "epss": 0.002, "in_cisa_kev": False, "internet_facing": False},
        {"id": "CVE-B", "cvss_v4": 7.8, "epss": 0.89, "in_cisa_kev": True, "internet_facing": True},
    ])
    assert ranked == ["CVE-B", "CVE-A"]

    bad_ir = audit_compromise_response("AKIA_SYNTH_EXAMPLE", ["reboot_host", "delete_iam_user"])
    assert bad_ir["key_type"] == "LONG_TERM_IAM_USER_KEY"
    assert set(bad_ir["violations"]) == {
        "DESTROYS_FORENSIC_EVIDENCE:reboot_host",
        "DESTROYS_FORENSIC_EVIDENCE:delete_iam_user",
    }
    good_ir = audit_compromise_response(
        "AKIA_SYNTH_EXAMPLE",
        ["deactivate_key", "capture_volatile_memory", "snapshot_ebs_to_forensic_account", "isolate_network"],
    )
    assert good_ir["violations"] == []

    print(
        "CLOUD_SEC_HARNESS: PASS (AA23-320A MFA refused, PHI/PAN/GDPR routed, "
        "KMS PendingDeletion & root delegation flagged, CVE-B>CVE-A KEV ranked, AKIA forensics preserved)"
    )


if __name__ == "__main__":
    main()
```

---

## Part 6: Self-Verification and Cleanup

1. Compare your MFA refusal, PHI/PAN purge & compliance replies, KMS recovery steps, KEV ranking, and forensic-preservation order against [worked solutions](answers.md).
2. **Cleanup:** Parts 1–4 are offline `[TABLETOP]` / `[SYNTHETIC-ARTIFACT]` exercises and Part 5 runs strictly in memory with zero external files or network calls; no teardown is required.
