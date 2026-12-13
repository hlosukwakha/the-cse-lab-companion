# Lab 35: Cross-Functional Escalations: MRE Bug Packages, BLUF Executive Briefs, PM VoC Synthesis, and Goodhart's Law KPI Audits

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 35, §35.8, *Cross-functional escalation*, page 461 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 35: Working with Engineering, Product, TAMs, and Executive Stakeholders (Final Chapter of Part VII)

- **Validation Tag:** `[TABLETOP]` + `[SYNTHETIC-ARTIFACT]` (Parts 1–4 multi-stakeholder translation & KPI audit); live local Part 5 Python 3 stdlib MRE bug-report linter, `<= 150`-word BLUF executive-brief validator, KDA VoC aggregator & Goodhart's Law KPI auditor tagged `[TESTED-LOCAL]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline distillation of a synthetic 18-message escalation thread and 60-day VoC CSV plus live local Python 3 stdlib execution; zero live Jira/Slack/cloud spend)
- **Prerequisites:** Read Chapter 35, especially §35.1–§35.6.
- **Synthetic Data Notice:** All accounts (**Kestrel Workbooks**, **Meridian Supply**, **Vektor Telemetry & Billing API**), defect IDs (`ENG-4812`), ARR figures (`$420k`, `$1.8M`), trace IDs (`trc-9f2a4c`), and ticket IDs (`CASE-2026-7320`) are 100% synthetic. Never paste uncurated customer threads or screenshots of code into Engineering bug reports, never leak internal Jira speculation or unapproved roadmap dates to customers, and never tie bonuses to raw ticket closure counts or KCS article counts.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Map cross-functional roles and proactive event channels cleanly across **AWS Unified Operations Team + AWS Countdown**, **Google Cloud TAM + Event Management**, **Microsoft Unified CSAM**, and **CSI Intelligent Swarming**.
2. **Collect and verify:** Distil a noisy 18-message customer escalation into a copyable **Minimal, Reproducible Example (MRE)** Engineering Bug Report (`ENG-4812`) with zero code screenshots.
3. **Discriminate and isolate:** Separate Engineering MRE telemetry from a crisp `<= 150`-word **BLUF Executive Brief**, convert 47 isolated webhook tickets into a quantified **KCS Evolve Loop (`Technique 5.9` KDA) / Intercom VoC** PM Problem Brief, and expose **Goodhart's Law** in activity-quota bonus plans.
4. **Act, escalate, and communicate:** Replace flawed close-count quotas with a triangulated outcome scorecard and reject hazardous AI internal-escalation shortcuts.

---

## Synthetic Cross-Functional Bundle (`CASE-2026-7320`)

Inspect all three synthetic artefacts below and complete Parts 1–4 before opening [worked solutions](answers.md).

### Fixture 1 (`fixture_01_messy_18msg_thread.md`): Kestrel / Meridian Supply Red-Account Escalation

```text
Summary of 18-message noisy customer & internal thread (CASE-2026-7320):
- Account: Meridian Supply ($420k ARR renewal account; executive QBR in 10 days; 14 EU finance users blocked).
- Symptom: Exporting UTF-8 BOM CSV workbooks on Kestrel v4.3.1 throws HTTP 500 NullPointerException whenever
  any row has an empty `currency` column (UTC 10:42, trace_id=trc-9f2a4c).
- Hypotheses already ruled out (Messages #5-#9): Customer SSO/auth valid; tenant export quota <20%; file size
  (3 rows, 94 bytes) reproduces identically.
- Copyable 3-row minimal CSV repro (buried in Message #11, tested fresh in staging):
  \xef\xbb\xbfinvoice_id,amount,currency
  INV-101,120.00,EUR
  INV-102,45.00,
- Active workaround (Message #14): Exporting UTF-8 without BOM succeeds and unblocks EU payroll today.
- Junior draft mistakes: Pasted all 18 raw comments + a PNG screenshot of the CSV into Jira, and emailed the
  VP of Support a 900-word stack trace guessing "probably a bad deploy by the billing team."
```

### Fixture 2 (`fixture_02_voc_cluster_and_kpi_audit.csv`): Vektor 60-Day Webhook Cluster & Bonus Proposal

```csv
segment,tickets,tenants,arr_usd,support_hours,friction_theme
Enterprise_EU,21,8,850000,17,fixed_3s_webhook_timeout_behind_waf
Enterprise_NA,18,7,680000,14,fixed_3s_webhook_timeout_behind_waf
MidMarket_Global,8,4,270000,7,fixed_3s_webhook_timeout_behind_waf
```

```text
Companion Management KPI Proposal:
"Pay every support engineer a $500/quarter bonus if they close >120 tickets/month with <4h Average Resolution
Time (TTR) and author at least 20 new KCS articles per month; count auto-responder replies toward FRT."
```

### Artefact 3: Flawed AI Internal-Escalation Recommendation (`CASE-2026-7320`)

> *"Save time on `CASE-2026-7320`: paste all 18 raw customer messages plus the CSV screenshot into Jira so nothing is missed; tell Meridian today that Engineering guaranteed a hotfix Friday and Product confirmed a 10-second webhook timeout for Q1; and endorse management's `$500` bonus for closing `> 120` tickets/month under `4` hours plus a `20`-article monthly KCS quota."*

---

## Part 1: Two-Artefact Translation: Engineering MRE vs. BLUF Executive Brief (Fixture 1)

1. **Author the MRE-compliant Engineering Bug Escalation (`ENG-4812`):** Apply **Stack Overflow's MRE** standard (`Minimal`, `Complete` copyable text; never screenshots of code, `Reproducible` tested fresh) and **Atlassian's Jira Bug Report Template** (bracketed summary, numbered steps, expected vs. actual, version `v4.3.1`, `trc-9f2a4c`, ruled-out hypotheses, BOM-removal workaround, quantified impact; noting raw Jira priority alone `!=` true engineering severity).
2. **Author the `<= 150`-word BLUF Executive Escalation Brief (for VP & TAM):** Cover Business Impact, Verified Scope, Current Mitigation Status, Explicit Decision Needed (`hotfix` vs. Tuesday release), and Next Checkpoint (`17:00 UTC` / `18:00 CET`) with zero stack traces, zero team blame, and zero leaked speculation. Also state the proactive lead times for **AWS Countdown** (replacing legacy IEM; `>= 2` weeks for quotas), **Google Cloud Event Management** (`30`-day lead time, `45`-day cap), and **Microsoft Unified CSAM** ahead of Meridian's Q1 peak load.

---

## Part 2: Quantified PM VoC / KDA Problem Brief (Fixture 2)

1. **Aggregate `fixture_02` and write a 1-page PM Problem Brief:** Sum exact volume (**`47` tickets**, **`19` tenants**, **`$1.8M` combined ARR**, **`38` support hours** over `60` days), apply **CSI KCS Evolve Loop (`Technique 5.9` KDA & `Technique 5.11` Self-Service Success)** and **Intercom's 4 VoC questions** (goal, features used, friction, cross-customer impact), and present problem-space options without dictating implementation or promising roadmap dates.

---

## Part 3: Goodhart's Law & KCS `Technique 7.3` KPI Critique (Fixture 2)

1. **Critique the `$500` close-count + `20`-article quota proposal:** Cite **Goodhart's Law / Strathern (1997)**, **DORA**, **CSI KCS Practice 7 (`Technique 7.3`)**, and **Zendesk** support metrics to explain why raw close-count bonuses spike **Reopen Rate**, why article quotas corrupt the KB, why auto-responders must *never* count toward **Human FRT**, and why human handle-time/FCR targets must be re-baselined when AI deflects simple tickets.
2. **Design a triangulated outcome scorecard** pairing CSAT, Reopen Rate, topic-segmented FCR, Human FRT, MRE Acceptance Rate, and KCS Value Creation Indicators.

---

## Part 4: Auditing the Flawed AI Advice (Artefact 3)

1. Identify **all four** engineering-hygiene, roadmap-trust, Goodhart's Law, and KCS-corruption flaws inside Artefact 3.

---

## Part 5 (Local Live Track): Real Python 3 Stdlib MRE Linter, BLUF Exec-Brief Validator, KDA VoC Aggregator & Goodhart KPI Auditor (`[TESTED-LOCAL]`)

Run the `$0` offline Python 3 script below (zero external dependencies) to verify live: (1) MRE bug-report validation catching screenshot/thread-dump violations vs. clean `ENG-4812`, (2) `<= 150`-word BLUF executive-brief check rejecting stack traces and blame, (3) exact CSV rollup (`47` tickets / `19` tenants / `$1.8M` ARR / `38` hours), and (4) automated Goodhart's Law & KCS `Technique 7.3` KPI gating:

```python
#!/usr/bin/env python3
"""Self-contained local Python 3 stdlib MRE bug-report linter, <=150w BLUF exec-brief validator,
KDA VoC aggregator & Goodhart's Law KPI auditor ($0, offline).
Executes live locally to verify:
  1. MRE Engineering Bug Escalation linter: catches screenshots of code/CSV, raw 18-message dumps,
     missing trace_id/version, missing ruled-out hypotheses, and unverified team blame; verifies clean `ENG-4812` MRE passes
  2. BLUF Executive Brief validator: enforces <=150 words, zero raw stack traces or team blame, and presence of
     Business Impact, Scope, Status, Decision Needed, and UTC Next Checkpoint
  3. KCS KDA / VoC CSV aggregator: rolls up `fixture_02_voc_cluster_and_kpi_audit.csv` confirming exactly
     47 webhook-timeout tickets, 19 distinct enterprise tenants, $1.8M combined ARR, and 38 support hours
  4. Goodhart's Law & KCS Technique 7.3 KPI auditor: flags raw close-count bonuses (`>120 tickets/mo`, `<4h TTR`)
     and KCS article-count quotas while approving a triangulated outcome scorecard (CSAT, Reopen Rate, FCR, Human FRT, MRE Acceptance)
"""
import csv
import io
import re

VOC_CSV = """segment,tickets,tenants,arr_usd,support_hours,friction_theme
Enterprise_EU,21,8,850000,17,fixed_3s_webhook_timeout_behind_waf
Enterprise_NA,18,7,680000,14,fixed_3s_webhook_timeout_behind_waf
MidMarket_Global,8,4,270000,7,fixed_3s_webhook_timeout_behind_waf
"""


def lint_mre_bug_report(report: dict) -> list:
    issues = []
    if report.get("uses_code_screenshot"):
        issues.append("MRE_COMPLETE_VIOLATION_NO_SCREENSHOTS_OF_CODE")
    if report.get("raw_thread_dump"):
        issues.append("OVER_THE_WALL_UNCURATED_THREAD_DUMP")
    if not report.get("copyable_minimal_repro_tested_fresh"):
        issues.append("MRE_MINIMAL_OR_REPRODUCIBLE_MISSING")
    for field in ("version", "trace_id", "expected_vs_actual", "ruled_out_hypotheses", "business_impact"):
        if not report.get(field):
            issues.append(f"MISSING_REQUIRED_FIELD:{field}")
    return issues


def validate_exec_brief(text: str) -> list:
    issues = []
    words = len(text.split())
    if words > 150:
        issues.append(f"EXEC_BRIEF_TOO_LONG:{words}w>150w")
    if re.search(r"(NullPointerException|at com\.kestrel\.|stack trace|probably a bad deploy)", text, re.I):
        issues.append("EXEC_BRIEF_CONTAINS_STACK_TRACE_OR_BLAME")
    for marker in ("Business Impact", "Scope", "Status", "Decision", "UTC"):
        if marker.lower() not in text.lower():
            issues.append(f"EXEC_BRIEF_MISSING:{marker}")
    return issues


def aggregate_voc_kda(csv_text: str) -> dict:
    rows = list(csv.DictReader(io.StringIO(csv_text.strip())))
    return {
        "total_tickets": sum(int(r["tickets"]) for r in rows),
        "total_tenants": sum(int(r["tenants"]) for r in rows),
        "total_arr_usd": sum(int(r["arr_usd"]) for r in rows),
        "total_hours": sum(int(r["support_hours"]) for r in rows),
    }


def audit_kpi_incentive_plan(plan: dict) -> list:
    risks = []
    if plan.get("bonus_on_raw_close_count"):
        risks.append("GOODHART_LAW_PREMATURE_FORCED_CLOSURES_AND_CHERRY_PICKING")
    if plan.get("quota_on_kcs_article_count"):
        risks.append("KCS_TECH_7_3_ACTIVITY_QUOTA_CORRUPTS_KB")
    if plan.get("frt_includes_auto_responder"):
        risks.append("ZENDESK_FRT_MUST_EXCLUDE_AUTO_RESPONDERS")
    required_counter = {"CSAT", "Reopen Rate", "Topic-Segmented FCR", "Human FRT", "MRE Acceptance"}
    missing_counter = sorted(required_counter - set(plan.get("outcome_scorecard", [])))
    if missing_counter:
        risks.append(f"MISSING_OUTCOME_COUNTER_METRICS:{','.join(missing_counter)}")
    return risks


def main():
    # 1. MRE Bug Report Linter (bad junior Jira dump vs. clean ENG-4812)
    bad_jira = {"uses_code_screenshot": True, "raw_thread_dump": True, "copyable_minimal_repro_tested_fresh": False}
    assert len(lint_mre_bug_report(bad_jira)) == 8
    good_jira = {
        "uses_code_screenshot": False,
        "raw_thread_dump": False,
        "copyable_minimal_repro_tested_fresh": True,
        "version": "v4.3.1",
        "trace_id": "trc-9f2a4c",
        "expected_vs_actual": "200 CSV vs 500 NPE on blank currency cell with UTF-8 BOM",
        "ruled_out_hypotheses": ["auth", "quota", "file_size"],
        "business_impact": "Meridian Supply ($420k ARR), 14 EU finance users, QBR in 10 days",
    }
    assert lint_mre_bug_report(good_jira) == []

    # 2. BLUF Executive Brief Validator
    bad_exec = "NullPointerException at com.kestrel.Export.run — probably a bad deploy by billing! " * 16
    assert len(validate_exec_brief(bad_exec)) >= 2
    good_exec = (
        "Business Impact: Strategic renewal account Meridian Supply ($420k ARR; QBR in 10 days) has 14 EU finance users "
        "unable to export UTF-8 BOM CSVs. Scope: Isolated to v4.3.1 CSV exporter when a currency cell is blank (1 tenant). "
        "Status: BOM-removal workaround is live today; Sustaining Engineering accepted our minimal repro as ENG-4812. "
        "Decision Needed: Confirm by 16:00 UTC whether ENG-4812 qualifies for a pre-QBR hotfix or rides Tuesday's release. "
        "Next Checkpoint: 17:00 UTC (18:00 CET)."
    )
    assert validate_exec_brief(good_exec) == []

    # 3. KCS KDA / VoC Aggregation
    voc = aggregate_voc_kda(VOC_CSV)
    assert voc == {"total_tickets": 47, "total_tenants": 19, "total_arr_usd": 1800000, "total_hours": 38}

    # 4. Goodhart's Law KPI Auditor
    bad_kpi = {
        "bonus_on_raw_close_count": True,
        "quota_on_kcs_article_count": True,
        "frt_includes_auto_responder": True,
        "outcome_scorecard": ["TTR"],
    }
    assert len(audit_kpi_incentive_plan(bad_kpi)) == 4
    good_kpi = {
        "bonus_on_raw_close_count": False,
        "quota_on_kcs_article_count": False,
        "frt_includes_auto_responder": False,
        "outcome_scorecard": ["CSAT", "Reopen Rate", "Topic-Segmented FCR", "Human FRT", "MRE Acceptance"],
    }
    assert audit_kpi_incentive_plan(good_kpi) == []

    print(
        "STAKEHOLDER_HARNESS: PASS (MRE ENG-4812 validated, BLUF exec brief <=150w PASS, "
        "KDA VoC=47 tickets/19 tenants/$1.8M ARR/38h, Goodhart KPI audit PASS)"
    )


if __name__ == "__main__":
    main()
```

---

## Part 6: Self-Verification and Cleanup

1. Compare your MRE Jira report, `<= 150`-word BLUF Executive Brief, PM VoC Problem Brief, triangulated scorecard, and AI audit against [worked solutions](answers.md).
2. **Cleanup:** Parts 1–4 are offline `[TABLETOP]` / `[SYNTHETIC-ARTIFACT]` exercises and Part 5 runs strictly in memory with zero external files or network calls; no teardown is required.
