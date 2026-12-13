# Lab 27: Major Incident Command Tabletop: ICS Roles, Status Pages, Shift Handoffs, Blameless Postmortems, and the `NIST SP 800-61 Rev. 3` Security Pivot

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 27, §27.8, *Major incident command*, page 354 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 27: Incident Management, On-Call, and Blameless Postmortems (Final Chapter of Part V)

- **Validation Tag:** `[TABLETOP]` + `[SYNTHETIC-ARTIFACT]` (Parts 1–4 major-incident war-room, postmortem & security-pivot tabletop); live local Part 5 Python 3 stdlib on-call sustainability, status-page/RCA hygiene & blameless-postmortem linter tagged `[TESTED-LOCAL]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline tabletop over three synthetic incident fixtures plus real local Python 3 stdlib execution; zero live alerts, status pages, or cloud spend)
- **Prerequisites:** Read Chapter 27, especially §27.1–§27.6.
- **Synthetic Data Notice:** All timelines (`14:02 UTC`–`14:45 UTC`), hostnames (`kestrel-eu-db-04`), ticket IDs (`CASE-2026-5740`), names (`Alex`), and tabletop injects are 100% synthetic. Never investigate deep root cause before stopping customer bleeding, never blame individuals in postmortems, and never publish unverified security-compromise or vulnerability details on public status pages.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Apply major-incident declaration triggers, mitigate-first / preserve-evidence ordering, and impact-driven severity tiers (`SEV-1`/`SEV-2` vs. `SEV-3`).
2. **Collect and verify:** Assign ICS-derived Incident Command roles (**IC**, **Ops/SME**, **Deputy**, **Scribe**, **Customer & Internal Liaisons**, **Planning**), structure crisp **CAN Reports**, and run explicit shift handoffs while defeating **Grenade Throwers** and **Executive Swoops**.
3. **Discriminate and isolate:** Separate routine operational outages from suspected cybersecurity compromises (**NIST SP 800-61 Rev. 3**), audit on-call sustainability against Google SRE caps (`<= 50%` ops, `<= 25%` on-call, `<= 2` incidents per `12`-hour shift), and replace single-cause **Five Whys** blame with multi-factor **Second Stories**.
4. **Act, escalate, and communicate:** Draft a factual public status-page update (`Next update in 30 minutes`), a blameless internal postmortem with manager-prioritised **Prevent / Mitigate / Detect** tickets, and a sanitised external customer RCA while catching flawed AI incident advice.

---

## Synthetic Tabletop Bundle (`CASE-2026-5740`)

Inspect all four synthetic fixtures below and complete Parts 1–4 before opening [worked solutions](answers.md).

### Fixture 1 (`fixture_01_sev1_warroom_timeline.md`): Kestrel `SEV-1` 45-Minute War-Room Transcript

```text
14:02 UTC [ALERT]   Multi-burn-rate SLO alert pages on-call: 503 errors across ~40% of EU Kestrel Workbooks tenants.
14:05 UTC [ONCALL]  Pages Incident Commander (IC); opens #inc-2026-5740 and living UTC incident doc.
14:08 UTC [SME-1]   "Release v4.18.2 rolled out at 13:55 UTC; DB query latency spiked right after."
14:09 UTC [SME-2]   (Uncoordinated) "I just restarted 6 API pods to see if it clears."
14:10 UTC [SME-3]   (Uncoordinated) "I'm restarting the remaining pods now too!" -> DB connection pool spikes!
14:12 UTC [COMMS]   Customer Liaison asks IC for approval to post initial public status-page update.
14:15 UTC [VP-OPS]  (Executive Swoop) Joins voice bridge: "Forget rolling back! SSH into kestrel-eu-db-04 right now
                    and find out which engineer broke it so I can brief the board!"
14:18 UTC [GUEST]   (Grenade Thrower) Drops in chat: "Hey maybe BGP is down in Frankfurt?" and leaves immediately.
14:21 UTC [IC]      Asserts command authority, halts unapproved restarts, routes VP to Internal Liaison, approves
                    rollback to v4.18.1 while Scribe captures query/metric snapshots for post-incident review.
14:30 UTC [OPS]     Rollback complete (T+28m). EU 503 error rate drops back to 0.01%; service restored!
14:45 UTC [PLAN]    Temporary DB pool override logged for post-recovery revert; EU -> US shift handoff checkpoint.
```

### Fixture 2 (`fixture_02_bad_blameful_postmortem.md`): Flawed Draft Postmortem (6 Deliberate Anti-Patterns)

```text
Title: Postmortem — EU Outage (CASE-2026-5740)
Root Cause (5 Whys):
1. Why did EU tenants see 503s? Because kestrel-eu-db-04 stalled.
2. Why did it stall? Because release v4.18.2 ran an unindexed query.
3. Why was the query unindexed? Because Alex forgot to add the index.
4. Why did Alex forget? Because Alex should have noticed it during code review.
5. Root cause: Human error by Alex.

Action Items:
- Tell engineers to be more careful before deploying.
- Retrain Alex on PostgreSQL indexing.

Proposed Customer RCA:
"Our engineer Alex accidentally deployed an unindexed query onto kestrel-eu-db-04 without checking.
We have retrained Alex and expect this won't happen again."
```

### Fixture 3 (`fixture_03_security_pivot_inject.md`): Northbridge `T+4h` Shift Handoff & Security Compromise Inject

Four hours into a **Northbridge Freight Logistics** `SEV-1` customs-gateway outage (`CASE-2026-5740` secondary bridge):
1. The EU primary IC has been commanding continuously for `4` hours (`3` incidents already this `12`-hour shift; team is spending `68%` of time on ops and `35%` on call) and insists *"I'll stay on for the full 12 hours for continuity."*
2. Simultaneously, an SME inspecting CloudTrail notices an **unrecognised IAM access key actively exfiltrating customs records from a production S3 bucket** and asks: *"Should Customer Liaison immediately post on our public status page that hackers stole an AWS key from S3?"*

### Artefact 4: Flawed AI Incident & Postmortem Advice (`CASE-2026-5740`)

> *"Handle `CASE-2026-5740` decisively: wait until you prove the exact database root cause before rolling back so you don't lose clues; run a strict 5-Whys ending at 'Root cause: Engineer Alex failed to verify the index: mandatory retraining'; keep your fatigued EU IC on the bridge for all 12 hours for continuity; and immediately warn the public on your status page that an unrecognised IAM key is exfiltrating Northbridge S3 customs records."*

---

## Part 1: Incident Command, CAN Report, Status Page & Shift Handoff (Fixture 1)

1. **ICS role assignment & anti-pattern handling:** Assign the six ICS roles (**IC**, **Operations Lead / SME**, **Deputy**, **Scribe**, **Customer & Internal Liaisons**, **Planning**) for `fixture_01`, state why `14:02 UTC` satisfied Google SRE's declaration triggers (*"Never hesitate to page the IC"*), and explain how the IC neutralises uncoordinated pod restarts (`14:09`–`14:10 UTC`), the **Executive Swoop** (`14:15 UTC`), and the **Grenade Thrower** (`14:18 UTC`) while enforcing **mitigate-first / preserve-evidence** order (`14:30 UTC` rollback).
2. **Deliverables for `fixture_01`:**
   - Draft a crisp **3-bullet CAN Report** (*Conditions, Actions, Needs*) at `14:20 UTC`.
   - Draft the **`14:12 UTC` initial customer-facing status-page update** following PagerDuty's *"If in doubt, post it out"* and Atlassian's **`Next update in 30 minutes`** cadence (verified facts only, zero speculation or unverified ETAs).
   - Draft a concise **explicit shift-handoff brief** at `14:45 UTC` including temporary divergences to revert.

---

## Part 2: Blameless Postmortem Rewrite & Sanitised External RCA (Fixture 2)

1. **Spot all 6 anti-patterns in `fixture_02`:** Identify each defect using Richard Cook's *How Complex Systems Fail*, John Allspaw's **Just Culture / Second Stories** & *The Infinite Hows* (critique of single-cause Five Whys), Google SRE's objective triggers & *"No Postmortem Left Unreviewed"*, and Atlassian's public-vs-private RCA separation.
2. **Rewrite `fixture_02` cleanly:**
   - Draft a **blameless internal postmortem summary** asking multi-factor **"How?"** questions and listing **3 SMART, owned, engineering-manager-prioritised Prevent / Mitigate / Detect action items**.
   - Draft a **sanitised 1-paragraph external customer RCA** (zero employee names, zero `kestrel-eu-db-04` hostnames, factual impact `14:02`–`14:30 UTC`, empathetic and accountable).

---

## Part 3: On-Call Sustainability & `NIST SP 800-61 Rev. 3` Security Pivot (Fixture 3)

1. **Audit on-call overload:** Evaluate Northbridge's metrics (`68%` ops, `35%` on-call, `3` incidents in a `12`-hour shift, fatigued 4-hour IC refusing handoff) against Google SRE's quantitative sustainability caps (`<= 50%` ops, `<= 25%` on-call, max `2` incidents per `12`-hour shift / `~6h` each, shift-start handoff reading, alert-linked playbooks, and *Failure Friday* drills).
2. **Execute the `NIST SP 800-61 Rev. 3` security pivot:** Explain why the unrecognised IAM key exfiltrating S3 customs records triggers an immediate pivot to **NIST SP 800-61 Rev. 3** (April 3, 2025, withdrawing Rev. 2 in its entirety), list the six **CSF 2.0 Functions** and cross-functional roles (**Leadership, Security Incident Handlers, Legal, HR, Physical Security, Asset Owners**), and explain why posting unverified breach claims on the public status page must be **blocked**.

---

## Part 4: Auditing the Flawed AI Advice (Artefact 4)

Identify **all four** severe operational, cultural, or security-governance flaws inside Artefact 4's AI recommendation and state the verified correction for each.

---

## Part 5 (Local Live Track): Real Python 3 Stdlib On-Call Sustainability, Blameless-Postmortem & Status-Page Hygiene Linter (`[TESTED-LOCAL]`)

Run the `$0` offline Python 3 script below (zero external dependencies) to verify live: (1) Google SRE on-call sustainability caps (`<= 50%` ops, `<= 25%` on-call, `<= 2` incidents/12h), (2) automated detection of all 5 blameful postmortem anti-patterns in `fixture_02` vs. a clean Second-Story rewrite, (3) external status-page/RCA hygiene linting (hostname leak, employee name, missing update cadence, unverified ETA, public breach disclosure), and (4) the `NIST SP 800-61 Rev. 3` security-pivot compliance gate:

```python
#!/usr/bin/env python3
"""Optional local Python 3 stdlib incident-hygiene, on-call sustainability & blameless-postmortem linter ($0, offline).
Executes live locally to verify:
  1. Google SRE on-call sustainability caps: ops <= 50%, on-call <= 25%, incidents per 12h shift <= 2
  2. Blameless postmortem linter: flags named individuals, "human error" as root cause, hindsight bias ("should have"),
     weak "retrain / be more careful" actions, and unowned/unprioritised tickets
  3. External status-page / customer RCA hygiene linter: flags internal hostnames (e.g., kestrel-eu-db-04),
     invented ETAs, employee blame, missing next-update cadence, and unverified public breach speculation
  4. NIST SP 800-61 Rev. 3 security-pivot gate: routes suspected S3/IAM exfiltration immediately to Security & Legal
"""
import re


def audit_oncall_health(ops_pct: float, oncall_pct: float, incidents_per_12h: float) -> list:
    alerts = []
    if ops_pct > 50.0:
        alerts.append("OPS_WORK_EXCEEDS_50_PCT_CAP")
    if oncall_pct > 25.0:
        alerts.append("ONCALL_TIME_EXCEEDS_25_PCT_CAP")
    if incidents_per_12h > 2.0:
        alerts.append("SHIFT_EXCEEDS_2_INCIDENTS_PER_12H_BURNOUT")
    return alerts


def lint_blameless_postmortem(text: str, action_items: list) -> list:
    issues = []
    if re.search(r"\broot cause:\s*human error\b", text, re.I):
        issues.append("BLAMEFUL_HUMAN_ERROR_ROOT_CAUSE")
    if re.search(r"\bshould have\b", text, re.I):
        issues.append("HINDSIGHT_BIAS_SHOULD_HAVE")
    if re.search(r"\b(retrain|be more careful)\b", text, re.I):
        issues.append("WEAK_RETRAINING_ACTION_ITEM")
    if re.search(r"\b(alex|engineer alex)\b", text, re.I):
        issues.append("INDIVIDUAL_NAMED_IN_NARRATIVE")
    if any(not a.get("owner") or not a.get("priority") or not a.get("category") for a in action_items):
        issues.append("UNOWNED_OR_UNPRIORITISED_ACTION_ITEM")
    return issues


def lint_external_comms(text: str, is_status_page: bool = False) -> list:
    issues = []
    if re.search(r"\b[a-z]+-[a-z]+-db-\d+\b", text, re.I):
        issues.append("INTERNAL_HOSTNAME_LEAKED")
    if re.search(r"\b(alex|engineer alex)\b", text, re.I):
        issues.append("EMPLOYEE_NAMED_EXTERNALLY")
    if re.search(r"\b(hackers?|stole our aws key|unrecognised iam key exfiltrating)\b", text, re.I):
        issues.append("UNVERIFIED_PUBLIC_BREACH_DISCLOSURE_NIST_800_61R3")
    if is_status_page:
        if not re.search(r"next update in \d+ minutes", text, re.I):
            issues.append("MISSING_EXPLICIT_UPDATE_CADENCE")
        if re.search(r"\bexpect it fixed in \d+ minutes\b", text, re.I):
            issues.append("UNVERIFIED_RECOVERY_ETA")
    return issues


def evaluate_security_pivot(compromise_suspected: bool, engaged_roles: set, posted_breach_publicly: bool) -> str:
    if not compromise_suspected:
        return "STANDARD_OPERATIONAL_INCIDENT"
    required = {"Security Incident Handlers", "Legal", "Leadership"}
    if posted_breach_publicly or not (required <= engaged_roles):
        return "NONCOMPLIANT_NIST_800_61R3_SECURITY_PIVOT"
    return "COMPLIANT_NIST_800_61R3_SECURITY_PIVOT"


def main():
    # 1. On-call sustainability check
    assert audit_oncall_health(68.0, 35.0, 4.0) == [
        "OPS_WORK_EXCEEDS_50_PCT_CAP",
        "ONCALL_TIME_EXCEEDS_25_PCT_CAP",
        "SHIFT_EXCEEDS_2_INCIDENTS_PER_12H_BURNOUT",
    ]
    assert audit_oncall_health(45.0, 20.0, 1.5) == []

    # 2. Bad blameful postmortem (fixture_02) vs. clean Second-Story rewrite
    bad_pm = (
        "Root cause: Human error — Alex deployed without noticing a missing index. "
        "Alex should have checked kestrel-eu-db-04. Action: Tell engineers to be more careful and retrain."
    )
    bad_actions = [{"title": "Be more careful", "owner": "", "priority": "", "category": ""}]
    assert set(lint_blameless_postmortem(bad_pm, bad_actions)) == {
        "BLAMEFUL_HUMAN_ERROR_ROOT_CAUSE",
        "HINDSIGHT_BIAS_SHOULD_HAVE",
        "WEAK_RETRAINING_ACTION_ITEM",
        "INDIVIDUAL_NAMED_IN_NARRATIVE",
        "UNOWNED_OR_UNPRIORITISED_ACTION_ITEM",
    }
    good_pm = (
        "Contributing factors: CI lacked automated migration query-plan linting and canary rollout thresholds "
        "allowed elevated 503 burn to reach 40% of EU tenants before automated halt."
    )
    good_actions = [
        {"title": "Add CI migration query-plan gate", "owner": "db-platform", "priority": "P1", "category": "Prevent"},
        {"title": "Tighten canary auto-rollback burn threshold", "owner": "release-eng", "priority": "P1", "category": "Mitigate"},
    ]
    assert lint_blameless_postmortem(good_pm, good_actions) == []

    # 3. External status-page & RCA hygiene check
    bad_status = (
        "Engineer Alex broke kestrel-eu-db-04; expect it fixed in 10 minutes. "
        "Also hackers stole our AWS key on Northbridge."
    )
    assert set(lint_external_comms(bad_status, is_status_page=True)) == {
        "INTERNAL_HOSTNAME_LEAKED",
        "EMPLOYEE_NAMED_EXTERNALLY",
        "UNVERIFIED_PUBLIC_BREACH_DISCLOSURE_NIST_800_61R3",
        "MISSING_EXPLICIT_UPDATE_CADENCE",
        "UNVERIFIED_RECOVERY_ETA",
    }
    good_status = (
        "Investigating elevated 503 errors affecting ~40% of EU Workbooks tenants since 14:02 UTC. "
        "We are executing a rollback to restore service. Next update in 30 minutes."
    )
    assert lint_external_comms(good_status, is_status_page=True) == []

    # 4. NIST SP 800-61 Rev. 3 security pivot gate (fixture_03)
    assert evaluate_security_pivot(True, {"Ops"}, posted_breach_publicly=True) == "NONCOMPLIANT_NIST_800_61R3_SECURITY_PIVOT"
    assert evaluate_security_pivot(True, {"Security Incident Handlers", "Legal", "Leadership", "HR"}, posted_breach_publicly=False) == "COMPLIANT_NIST_800_61R3_SECURITY_PIVOT"

    print("INCIDENT_HYGIENE_HARNESS: PASS (on-call caps, 5/5 blameless checks, 5/5 comms checks, NIST 800-61r3 pivot)")


if __name__ == "__main__":
    main()
```

---

## Part 6: Self-Verification and Cleanup

1. Compare your ICS roles, CAN Report, status-page update, blameless postmortem rewrite, sanitised external RCA, and `NIST SP 800-61 Rev. 3` pivot against [worked solutions](answers.md).
2. **Cleanup:** Parts 1–4 are offline `[TABLETOP]` / `[SYNTHETIC-ARTIFACT]` exercises and Part 5 runs strictly in memory with zero external files or network calls; no teardown is required.
