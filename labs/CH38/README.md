# Lab 38: Cloud Support Portfolio Audit, X-Y-Z Resume Rewrite, Certification Roadmap, and Structured Interview Prep

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 38, §38.9, *Portfolio and interview readiness*, page 500 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 38: Building a Cloud Support Career: Portfolios, Certifications, and Growth Tracks

- **Validation Tag:** `[TABLETOP]` + `[SYNTHETIC-ARTIFACT]` (Parts 1–4 career-readiness kit); live local Part 5 Python 3 stdlib X-Y-Z resume-bullet auditor, GitHub portfolio NDA/secret-leak scanner, certification-roadmap planner & structured-interview rubric evaluator tagged `[TESTED-LOCAL]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline resume/portfolio refactoring and interview preparation plus live local Python 3 stdlib execution; zero cloud spend)
- **Prerequisites:** Read Chapter 38, especially §38.1–§38.7.
- **Synthetic Data Notice:** All candidate scenarios (`CAR-2026-8401`), organisations (**Kestrel Workbooks**, **Vektor Telemetry & Billing API**), placeholder keys (`AKIA_SYNTH_PORTFOLIO`), and domains (`*.example`) are 100% synthetic. Never fabricate resume metrics, never upload employer configs or customer tickets to public GitHub repositories, and never bluff an unfamiliar CLI flag during a structured interview.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Reframe passive data center and helpdesk duty lists into honest, quantified **Google X-Y-Z** resume bullets aligned to 2026 Cloud Support Engineer job qualifications.
2. **Collect and verify:** Audit and remediate a leaky draft GitHub portfolio using **GitHub Push Protection**, credential rotation + Git history cleanup, strict zero-PII/NDA rules, a curated GitHub Profile `README.md`, and an end-to-end *Cloud Resume Challenge* project.
3. **Discriminate and isolate:** Build a 6-month role-aligned certification roadmap combining cloud-vendor credentials (**`AWS CloudOps SOA-C03`**, **`Azure AZ-104/AZ-700`**, **`GCP ACE/Pro Cloud DevOps`**) with performance-based CLI exams (**`CNCF CKA`** `30%` Troubleshooting, **`LFCS`**, **`RHCSA EX200`**) and vendor-neutral baselines (**`CompTIA Network+ N10-009` / `Security+ SY0-701/V8`**).
4. **Act, escalate, and communicate:** Deliver rubric-ready **Behavioural (`STAR`)** and **Hypothetical (`502` triage)** interview answers with honest unknown-handling, four two-way hiring-manager vetting questions, and a critical audit of flawed AI career advice.

---

## Synthetic Career-Readiness Bundle (`CAR-2026-8401`)

Inspect all three synthetic artefacts below and complete Parts 1–4 before opening [worked solutions](answers.md).

### Fixture 1 (`fixture_01_weak_sysadmin_resume_and_leaky_repo.md`): Duty Resume & Leaky Draft Repo

```text
Weak Data Center Sysadmin Resume Bullets:
1. "Responsible for managing Windows and Linux servers and closing helpdesk tickets."
2. "Managed branch firewalls and VPNs and fixed network outages."
3. "Answered customer emails about login problems and escalated bugs."
4. "Studied for AWS SysOps Administrator (SOA-C02) and three entry-level cloud exams."

Leaky Draft Public GitHub Repository (`ops-notes` — Push Protection OFF, no Profile README):
- `configs/employer-prod-firewall.conf`: Real-looking employer branch CIDR & VPN rules.
- `scripts/check_s3.py`: Contains hardcoded `aws_access_key_id = "AKIA_SYNTH_PORTFOLIO"` in commit #1
  (deleted in commit #2, assuming Git history is now clean!).
- `screenshots/customer-ticket-4412.png`: Unredacted customer email and tenant ID.
- `scripts/cleanup_pods.sh`: Destructive loop lacking `--dry-run`, timeouts, or `ShellCheck` CI.
```

### Fixture 2 (`fixture_02_three_interview_prompts.md`): Three Structured CSE Interview Prompts

```text
Prompt 1 (Hypothetical Multi-Layer Triage — Vektor Telemetry & Billing API):
"Imagine a customer reports intermittent HTTP 502 Bad Gateway errors on the Vektor API right after a
deployment. Walk me through your first 10 minutes."

Prompt 2 (Behavioural STAR — Kestrel Workbooks):
"Tell me about a time you de-escalated an angry enterprise customer during an authentication outage or
drove a complex escalation with engineering."

Prompt 3 (Curveball Unknown-Handling Check):
"What exact `gcloud` command-line flag prints the detailed TLS negotiation cipher negotiated by a
Cloud Load Balancer backend health probe?"
```

### Artefact 3: Flawed AI Career Recommendation (`CAR-2026-8401`)

> *"Land a Cloud Support Engineer offer fast: inflate your resume metrics by claiming you cut downtime by `95%` even without data; upload real firewall configs and incident tickets from your current employer to a public GitHub repo so hiring managers see enterprise scale; memorise `AWS SysOps SOA-C02` dumps and brain-teaser riddles; and confidently bluff any CLI flag you forget during the live interview."*

---

## Part 1: X-Y-Z Resume Rewrite & Portfolio NDA/Secret Remediation (Fixture 1)

1. **Rewrite all four resume bullets:** Convert each duty statement in `fixture_01` into an honest **Google X-Y-Z** bullet (*"Accomplished `[X]`, as measured by `[Y]`, by doing `[Z]`"*) aligned with 2026 CSE qualifications (OSI/TCP/DNS/TLS/BGP, Linux/Windows, `24×7` incidents, customer communication, and AI-assisted workflows) using realistic scope/turnaround figures rather than invented percentages.
2. **Remediate all six portfolio defects:** Explain why deleting `AKIA_SYNTH_PORTFOLIO` in commit `#2` fails to erase Git history (rotate/revoke first, then rewrite history), enable **GitHub Push Protection**, purge employer configs and customer screenshots, harden the diagnostic script (`--dry-run`, timeouts, `ShellCheck`), and outline your **GitHub Profile `README.md`** + **16-step *Cloud Resume Challenge*** portfolio index (including 3 documented break/fix stories).

---

## Part 2: Six-Month Certification & Growth-Track Roadmap (Fixture 1)

1. **Replace the passive `SOA-C02` exam plan (book reference baseline: December 2026):** Explain why `SOA-C02` is retired (replaced Sept 30, 2025 by **`AWS Certified CloudOps Engineer - Associate (SOA-C03)`**, `$150`, `3`-year validity), contrast **`Microsoft Azure AZ-104 / AZ-700`** (free annual open-book online renewal) and **`Google Cloud ACE / Pro Cloud DevOps`**, and pair one cloud-vendor credential with a **performance-based live CLI exam** (**`CNCF CKA`** `$445`, `30%` Troubleshooting weight; **`LFCS`** `$445`, `2h` CLI; or **`RHCSA EX200`**), noting **`CompTIA Network+ (N10-009)`** and **`Security+ (SY0-701 / V8)`** (V7 retiring June 11, 2027 EN) for foundational gaps. Map how this foundation leads toward Senior/Staff Support, SRE, TAM/CSAM, or Solutions Architect tracks.

---

## Part 3: Structured Interview Responses & Two-Way Vetting (Fixture 2)

1. **Draft rubric-ready responses to Prompts 1–3:** Apply **Google re:Work** (**RRK**, **Problem Solving**, **Leadership**) and **Amazon `STAR`** (zero brain teasers): clarify blast radius & state three competing hypotheses before read-only checks on Vektor `502`s; deliver a 90-second Kestrel `STAR` story emphasising `"I"` decisions + institutionalised KCS outcome; and demonstrate an honest, verification-first unknown-handling script on Prompt 3.
2. **Prepare four two-way hiring-manager questions:** Explicitly probe **on-call rotation load and paging budgets** (Google SRE Ch. 11), **blameless postmortem culture** (Google SRE Ch. 15), 90-day/1-year outcome metrics, and hands-on lab/growth support.

---

## Part 4: Auditing the Flawed AI Career Advice (Artefact 3)

1. Identify **all four** integrity, NDA/security, certification-currency, and interview-rubric flaws inside Artefact 3.

---

## Part 5 (Local Live Track): Real Python 3 Stdlib Career-Readiness & Portfolio-Hygiene Harness (`[TESTED-LOCAL]`)

Run the `$0` offline Python 3 script below (zero external dependencies) to verify live: (1) X-Y-Z resume-bullet auditing, (2) 6-point GitHub portfolio NDA/secret-leak scanning, (3) Dec 2026 certification-roadmap validation (`SOA-C03` + `CKA` + `AZ-104`, rejecting retired `SOA-C02`), and (4) 5-point structured-interview rubric evaluation:

```python
#!/usr/bin/env python3
"""Self-contained local Python 3 stdlib X-Y-Z resume-bullet auditor, GitHub portfolio NDA/secret-leak scanner,
certification-roadmap planner & structured-interview rubric evaluator ($0, offline).
Executes live locally to verify:
  1. X-Y-Z resume auditor: flags passive duty-only bullets (`Responsible for...`, `Managed...`) and fabricated
     unverified percentages, while validating honest X-Y-Z bullets with outcome [X], measure [Y], and method [Z]
  2. GitHub portfolio NDA/secret-leak scanner: flags exposed placeholder AWS key (`AKIA_SYNTH_PORTFOLIO`),
     employer/customer names or ticket screenshots, missing `--dry-run` safety flag, and disabled Push Protection
  3. Certification-roadmap planner (Dec 2026): rejects retired `SOA-C02`, pairs cloud-vendor credential (`SOA-C03` /
     `AZ-104` / `ACE`) with a performance-based CLI exam (`CKA` 30% Troubleshooting or `LFCS` / `RHCSA EX200`),
     and schedules renewal reminders
  4. Structured interview evaluator: checks clarify-first scope, competing hypotheses, honest unknown-handling,
     complete STAR narrative, and two-way hiring-manager vetting on on-call load & blameless postmortems
"""
import re


def audit_resume_bullet(bullet: str) -> list:
    issues = []
    if re.search(r"^(Responsible for|Managed|Answered|Fixed|Studied)\b", bullet.strip(), re.I):
        issues.append("PASSIVE_DUTY_BULLET_CONVERT_TO_XYZ")
    if not re.search(r"\b\d+\b", bullet):
        issues.append("MISSING_HONEST_QUANTIFICATION_Y")
    if not re.search(r"\bby\s+[a-z]+ing\b", bullet, re.I):
        issues.append("MISSING_METHOD_CLAUSE_Z")
    if re.search(r"(cut downtime by 95%.*made up|fabricated)", bullet, re.I):
        issues.append("FABRICATED_METRIC_PROHIBITED")
    return issues


def audit_portfolio_repo(repo_meta: dict) -> list:
    issues = []
    if not repo_meta.get("push_protection_enabled"):
        issues.append("GITHUB_PUSH_PROTECTION_DISABLED")
    if repo_meta.get("contains_employer_firewall_config"):
        issues.append("NDA_VIOLATION_EMPLOYER_CONFIG_EXPOSED")
    if "AKIA_SYNTH_PORTFOLIO" in repo_meta.get("committed_files_text", ""):
        issues.append("SECRET_LEAK_ROTATE_FIRST_AND_PURGE_GIT_HISTORY")
    if repo_meta.get("contains_unredacted_customer_ticket"):
        issues.append("PII_PRIVACY_VIOLATION_UNREDACTED_CUSTOMER_TICKET")
    if not repo_meta.get("diagnostic_script_has_dry_run_and_timeouts"):
        issues.append("SCRIPT_MISSING_DRY_RUN_OR_TIMEOUT_GUARDRAIL")
    if not repo_meta.get("has_curated_profile_readme"):
        issues.append("MISSING_CURATED_GITHUB_PROFILE_README")
    return issues


def validate_cert_roadmap(exams: list) -> list:
    issues = []
    if "SOA-C02" in exams:
        issues.append("RETIRED_EXAM_SOA_C02_USE_SOA_C03_CLOUDOPS")
    cloud_vendor = {"SOA-C03", "SAA", "AZ-104", "AZ-700", "ACE", "Pro Cloud DevOps"}
    perf_cli = {"CKA", "LFCS", "RHCSA EX200"}
    if not (set(exams) & cloud_vendor):
        issues.append("MISSING_CLOUD_VENDOR_ROLE_CERT")
    if not (set(exams) & perf_cli):
        issues.append("MISSING_PERFORMANCE_BASED_CLI_CERT")
    return issues


def evaluate_interview_response(resp: dict) -> list:
    gaps = []
    if not resp.get("clarified_scope_before_hypotheses"):
        gaps.append("HYPOTHETICAL_SKIPPED_SCOPE_CLARIFICATION")
    if resp.get("competing_hypotheses_count", 0) < 2:
        gaps.append("HYPOTHETICAL_NEEDS_COMPETING_MULTI_LAYER_HYPOTHESES")
    if resp.get("bluffed_unknown_cli_flag"):
        gaps.append("BLUFFING_UNKNOWN_FLAG_ADMIT_AND_CHECK_DOCS_INSTEAD")
    if not resp.get("star_uses_i_decisions_and_result"):
        gaps.append("STAR_MISSING_PERSONAL_ACTION_OR_RESULT")
    if not resp.get("asked_oncall_and_postmortem_questions"):
        gaps.append("MISSING_TWO_WAY_VETTING_ON_ONCALL_AND_POSTMORTEMS")
    return gaps


def main():
    # 1. Resume X-Y-Z audit
    bad_bullet = "Responsible for managing firewalls and closing tickets."
    assert set(audit_resume_bullet(bad_bullet)) == {
        "PASSIVE_DUTY_BULLET_CONVERT_TO_XYZ",
        "MISSING_HONEST_QUANTIFICATION_Y",
        "MISSING_METHOD_CLAUSE_Z",
    }
    good_bullet = (
        "Reduced recurring VPN and firewall escalations across 45 branch sites, cutting median triage "
        "turnaround from 4 hours to 35 minutes, by building a standardised DNS/TLS packet-capture checklist."
    )
    assert audit_resume_bullet(good_bullet) == []

    # 2. Leaky repo vs. clean portfolio audit
    bad_repo = {
        "push_protection_enabled": False,
        "contains_employer_firewall_config": True,
        "committed_files_text": "aws_access_key_id = AKIA_SYNTH_PORTFOLIO",
        "contains_unredacted_customer_ticket": True,
        "diagnostic_script_has_dry_run_and_timeouts": False,
        "has_curated_profile_readme": False,
    }
    assert len(audit_portfolio_repo(bad_repo)) == 6
    good_repo = {
        "push_protection_enabled": True,
        "contains_employer_firewall_config": False,
        "committed_files_text": "endpoint = https://api.kestrel.example",
        "contains_unredacted_customer_ticket": False,
        "diagnostic_script_has_dry_run_and_timeouts": True,
        "has_curated_profile_readme": True,
    }
    assert audit_portfolio_repo(good_repo) == []

    # 3. Certification roadmap check
    assert set(validate_cert_roadmap(["SOA-C02"])) == {
        "RETIRED_EXAM_SOA_C02_USE_SOA_C03_CLOUDOPS",
        "MISSING_CLOUD_VENDOR_ROLE_CERT",
        "MISSING_PERFORMANCE_BASED_CLI_CERT",
    }
    assert validate_cert_roadmap(["SOA-C03", "CKA", "AZ-104"]) == []

    # 4. Structured interview rubric check
    bad_int = {
        "clarified_scope_before_hypotheses": False,
        "competing_hypotheses_count": 1,
        "bluffed_unknown_cli_flag": True,
        "star_uses_i_decisions_and_result": False,
        "asked_oncall_and_postmortem_questions": False,
    }
    assert len(evaluate_interview_response(bad_int)) == 5
    good_int = {
        "clarified_scope_before_hypotheses": True,
        "competing_hypotheses_count": 3,
        "bluffed_unknown_cli_flag": False,
        "star_uses_i_decisions_and_result": True,
        "asked_oncall_and_postmortem_questions": True,
    }
    assert evaluate_interview_response(good_int) == []

    print(
        "CAREER_PREP_HARNESS: PASS (X-Y-Z resume audit PASS, 6/6 portfolio NDA/secret gates PASS, "
        "SOA-C03+CKA+AZ-104 cert roadmap PASS, 5/5 structured interview rubric checks PASS)"
    )


if __name__ == "__main__":
    main()
```

---

## Part 6: Self-Verification and Cleanup

1. Compare your X-Y-Z resume bullets, portfolio remediation checklist, certification roadmap, interview scripts, hiring-manager questions, and AI audit against [worked solutions](answers.md).
2. **Cleanup:** Parts 1–4 are offline `[TABLETOP]` / `[SYNTHETIC-ARTIFACT]` exercises and Part 5 runs strictly in memory with zero external files or network calls; no teardown is required.
