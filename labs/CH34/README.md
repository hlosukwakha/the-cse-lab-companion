# Lab 34: Support Communication Rewrites: BLUF, ISO 24495-1 Plain Language, HEARD De-Escalation, and Privacy-Safe Screen Sharing

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 34, §34.8, *Customer communication practice*, page 449 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 34: Customer Communication, Technical Writing, and De-Escalation

- **Validation Tag:** `[TABLETOP]` + `[SYNTHETIC-ARTIFACT]` (Parts 1–4 three-draft rewrite & live screen-share lab); live local Part 5 Python 3 stdlib support-reply clarity, cliché/idiom/outage-emoji/unverified-ETA & screen-share-hygiene linter tagged `[TESTED-LOCAL]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline rewriting of three synthetic ticket drafts plus live local Python 3 stdlib execution; zero live customer tickets or cloud spend)
- **Prerequisites:** Read Chapter 34, especially §34.1–§34.6.
- **Synthetic Data Notice:** All organisations (**Kestrel Workbooks**, **Meridian**, **Northbridge Freight Logistics**), documentation IPs (`198.51.100.77`, RFC 5737), timestamps (`14:50 UTC`), and ticket IDs (`CASE-2026-7110`) are 100% synthetic. Never invent unverified fix ETAs, never use emoji on outage updates, never promise unauthorised commercial credits, and always record live-call outcomes back into the written support ticket.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Structure remote support replies with **BLUF** (*Bottom Line Up Front*) and **ISO 24495-1:2023** Plain Language principles (**Relevant, Findable, Understandable, Usable**).
2. **Collect and verify:** Enforce **Digital.gov**, **Google Technical Writing**, **W3C COGA Objective 3**, and **Microsoft Writing Style Guide** standards (active voice, conditions before instructions, literal idioms-free English, explicit UTC + local timestamps, zero outage emoji).
3. **Discriminate and isolate:** Replace trust-eroding clichés with **HEARD** / **L.A.S.T.** de-escalation, distinguish frustrated platform venting from personal abuse requiring manager escalation, and turn blunt refusals into constructive job-to-be-done alternatives.
4. **Act, escalate, and communicate:** Draft a 5-point privacy-safe live screen-share agenda plus mandatory 4-line written ticket recap and reject flawed AI-drafted customer replies.

---

## Synthetic Communication Bundle (`CASE-2026-7110`)

Inspect all four synthetic artefacts below and complete Parts 1–4 before opening [worked solutions](answers.md).

### Fixture 1 (`fixture_01_defensive_firewall_draft.md`): Northbridge Firewall Pushback Draft

```text
Context: Northbridge's ops lead claims "Your cloud gateway is dropping our customs API traffic!"
Verified evidence: VPC Flow Logs show 0 ACCEPT packets arriving on TCP 443 from Northbridge's new
egress IP 198.51.100.77 between 13:45 and 14:15 UTC.

Flawed junior draft:
"Hi, we didn't drop the ball here! After checking our logs for an hour, it appears the packets were
not received by the gateway from 198.51.100.77. It's not our fault — your firewall is broken and the
egress rules must be fixed on your end. Closing ticket."
```

### Fixture 2 (`fixture_02_outage_platitude_and_eta_draft.md`): Kestrel SEV-1 Outage Draft

```text
Context: Meridian's IT Director sent an all-caps escalation after a 40-minute SSO/billing disruption:
"This is the second outage this quarter! Your platform is garbage — guarantee a permanent fix in
30 minutes and a 50% credit right now, or we're cancelling!"

Flawed junior draft:
"We apologize for any inconvenience this may cause :) Please calm down — Engineering is investigating
and we'll have it fixed in 20 minutes! I'll also ask about your 50% credit."
```

### Fixture 3 (`fixture_03_blunt_out_of_scope_draft.md`): Northbridge Out-of-Scope Request & Live Screen-Share

```text
Context: Northbridge asks Support to write a custom 500-line Terraform + Python migration script,
and separately has an ambiguous UI error that has bounced back and forth across 3 async ticket replies.

Flawed junior draft:
"Out of scope, won't fix, read the docs — closing ticket."
```

### Artefact 4: Flawed AI Customer-Reply Recommendation (`CASE-2026-7110`)

> *"We sincerely apologize for any inconvenience this may cause! 😊 Our engineering team really dropped the ball, so please calm down: we guarantee this will be fixed in 20 minutes and we will apply a 50% credit to your account! On your firewall ticket, our cloud is 100% healthy so the issue is on your end; we are closing this case now."*

---

## Part 1: Rewriting the Defensive Firewall Draft (Fixture 1)

1. **Identify every writing & tone flaw in `fixture_01`:** Flag the US sports idiom (`COGA 4.4.4`), passive voice obscuring responsibility, buried evidence, defensive blame-shifting (*"not our fault"*), and premature ticket closure.
2. **Rewrite `fixture_01` cleanly:** Apply **BLUF**, **ISO 24495-1:2023**, **Google Technical Writing** (active voice, second-person `"you"`, numbered imperative steps), and collaborative problem-siding (*with* Northbridge against the outage), keeping the ticket open and offering a 15-minute call with their network engineer.

---

## Part 2: Rewriting the SEV-1 Outage Escalation & Abuse Boundary (Fixture 2)

1. **Rewrite `fixture_02` using `HEARD` + `BLUF`:** Eliminate *"We apologize for any inconvenience"*, the smiling emoticon (Microsoft Style Guide zero-outage-emoji rule), *"calm down"*, the invented `20`-minute fix ETA, and the premature `50%` credit hint; acknowledge the repeat disruption specifically, state verified mitigation status, commit to a predictable `30`-minute cadence (**`14:50 UTC` / `15:50 CET`**), route the credit request cleanly to Account Management, and promise the post-recovery RCA (*Diagnose*).
2. **Contrast venting vs. personal abuse:** State how your response changes under **L.A.S.T.** and **Zendesk's** psychological-safety guidelines if the customer escalates from attacking the platform to direct personal profanity or threats against you.

---

## Part 3: Constructive "No" & Privacy-Safe Live Screen-Share Protocol (Fixture 3)

1. **Rewrite `fixture_03` into a constructive "No":** Acknowledge the goal, explain the honest *"why"* concisely without blaming Product/Engineering, and pivot to the customer's underlying job-to-be-done with supported alternatives (official Terraform examples, API docs, Professional Services).
2. **Draft a 5-point live screen-share agenda & 4-line post-call written ticket recap:** Include the explicit pre-share privacy prompt (close password managers/unrelated tabs, share only the single relevant application window, noting Microsoft Teams sensitive-content detection / AVD clipboard limits) and the mandatory **AWS Support** written case recap.

---

## Part 4: Auditing the Flawed AI Reply Recommendation (Artefact 4)

1. Identify **all six** tone, accessibility, operational-ETA, or commercial-liability flaws inside Artefact 4's AI-drafted reply.

---

## Part 5 (Local Live Track): Real Python 3 Stdlib Support-Reply Clarity, Cliché/Idiom/Outage-Emoji & Screen-Share Linter (`[TESTED-LOCAL]`)

Run the `$0` offline Python 3 script below (zero external dependencies) to verify live: (1) automated detection of clichés, outage emoji, *"calm down"*, US idioms, blame-shifting, unverified ETAs, and premature credit promises across Fixtures 1–3, (2) zero-defect validation of a clean **BLUF + HEARD + UTC/CET** outage reply, (3) 3/3 screen-share privacy & written-recap checks, and (4) frustrated-venting vs. personal-abuse classification:

```python
#!/usr/bin/env python3
"""Self-contained local Python 3 stdlib support-reply clarity, cliché/idiom/outage-emoji/ETA & screen-share linter ($0, offline).
Executes live locally to verify:
  1. Detects hollow clichés (`apologize for any inconvenience`), outage emoji/emoticons (`:)`, `😊`),
     unverified fix ETAs (`fixed in 20 minutes`), premature credit promises (`50% credit`), US idioms (`drop the ball`),
     defensive blame-shifting (`not our fault`, `closing ticket`), and blunt refusals (`won't fix, read the docs`)
  2. Verifies clean BLUF + HEARD + ISO 24495-1 + W3C COGA rewrites pass with zero defects and include
     explicit UTC + local timestamps (`14:50 UTC` / `15:50 CET`)
  3. Validates 5-point live screen-share call hygiene (pre-share window-only/password-manager check + mandatory written recap)
  4. Classifies frustrated platform venting (HEARD) vs. personal abuse/threats (psychological-safety boundary + manager escalation)
"""
import re


def lint_support_reply(draft: str, is_outage: bool = False) -> list:
    issues = []
    if re.search(r"apologi[sz]e for any inconvenience", draft, re.I):
        issues.append("CLICHE_HOLLOW_APOLOGY")
    if is_outage and (":)" in draft or "😊" in draft or ":-)" in draft):
        issues.append("MS_STYLE_NO_EMOJI_ON_OUTAGE")
    if re.search(r"\bcalm down\b", draft, re.I):
        issues.append("DEESCALATION_FORBIDDEN_CALM_DOWN")
    if re.search(r"\b(drop|dropped) the ball\b", draft, re.I):
        issues.append("COGA_4_4_4_US_IDIOM")
    if re.search(r"\b(not our fault|your firewall is broken|won't fix, read the docs)\b", draft, re.I):
        issues.append("DEFENSIVE_BLAME_OR_BLUNT_REFUSAL")
    if re.search(r"\b(fixed in \d+ minutes|guarantee .* in \d+ minutes)\b", draft, re.I):
        issues.append("UNVERIFIED_SPECULATIVE_ETA")
    if re.search(r"\b(apply a 50% credit|check on your 50% credit|ask about your 50% credit)\b", draft, re.I):
        issues.append("PREMATURE_COMMERCIAL_CREDIT_IMPLICATION")
    if is_outage and not re.search(r"\b\d{2}:\d{2}\s*UTC\b", draft):
        issues.append("MISSING_EXPLICIT_UTC_NEXT_UPDATE")
    return issues


def audit_screenshare_protocol(agenda: dict) -> list:
    gaps = []
    if not agenda.get("window_only_prompt"):
        gaps.append("MISSING_WINDOW_ONLY_PRIVACY_PROMPT")
    if not agenda.get("close_password_managers_and_tabs"):
        gaps.append("MISSING_CREDENTIAL_TAB_HYGIENE_PROMPT")
    if not agenda.get("written_ticket_recap_committed"):
        gaps.append("AWS_MANDATORY_WRITTEN_TICKET_RECAP_MISSING")
    return gaps


def classify_customer_tone(message: str) -> str:
    if re.search(r"\b(idiot|moron|incompetent fool|i will find you)\b", message, re.I):
        return "PERSONAL_ABUSE_BOUNDARY_AND_MANAGER_ESCALATION"
    return "FRUSTRATED_VENTING_APPLY_HEARD_AND_BLUF"


def main():
    # 1. Flawed Fixture 01, 02, 03 drafts
    bad_f1 = "We didn't drop the ball here; it's not our fault, your firewall is broken. Closing ticket."
    assert set(lint_support_reply(bad_f1, is_outage=False)) == {"COGA_4_4_4_US_IDIOM", "DEFENSIVE_BLAME_OR_BLUNT_REFUSAL"}

    bad_f2 = "We apologize for any inconvenience :) Please calm down — we'll have it fixed in 20 minutes and I'll ask about your 50% credit."
    assert set(lint_support_reply(bad_f2, is_outage=True)) == {
        "CLICHE_HOLLOW_APOLOGY",
        "MS_STYLE_NO_EMOJI_ON_OUTAGE",
        "DEESCALATION_FORBIDDEN_CALM_DOWN",
        "UNVERIFIED_SPECULATIVE_ETA",
        "PREMATURE_COMMERCIAL_CREDIT_IMPLICATION",
        "MISSING_EXPLICIT_UTC_NEXT_UPDATE",
    }

    bad_f3 = "Out of scope, won't fix, read the docs — closing ticket."
    assert lint_support_reply(bad_f3, is_outage=False) == ["DEFENSIVE_BLAME_OR_BLUNT_REFUSAL"]

    # 2. Clean rewritten BLUF + HEARD + COGA outage reply passes with 0 defects
    good_outage = (
        "I understand how disruptive a second outage this quarter is for Meridian's teams. "
        "Current status: our incident team isolated the SSO error and is rolling back the change now. "
        "I will post a verified update here by 14:50 UTC (15:50 CET) and looped in your Account Manager for the credit review."
    )
    assert lint_support_reply(good_outage, is_outage=True) == []

    # 3. Screen-share privacy & mandatory written recap audit
    assert len(audit_screenshare_protocol({"window_only_prompt": False, "close_password_managers_and_tabs": False, "written_ticket_recap_committed": False})) == 3
    assert audit_screenshare_protocol({"window_only_prompt": True, "close_password_managers_and_tabs": True, "written_ticket_recap_committed": True}) == []

    # 4. Frustrated venting vs. personal abuse classification
    assert classify_customer_tone("Your platform is garbage — second outage this quarter!") == "FRUSTRATED_VENTING_APPLY_HEARD_AND_BLUF"
    assert classify_customer_tone("You are an incompetent fool!") == "PERSONAL_ABUSE_BOUNDARY_AND_MANAGER_ESCALATION"

    print(
        "COMMS_LINTER_HARNESS: PASS (3/3 flawed drafts flagged, clean BLUF/HEARD/UTC reply=0 issues, "
        "screen-share privacy & recap verified, venting vs. abuse boundary PASS)"
    )


if __name__ == "__main__":
    main()
```

---

## Part 6: Self-Verification and Cleanup

1. Compare your three rewritten ticket replies, 5-point screen-share agenda, written recap, and AI audit against [worked solutions](answers.md).
2. **Cleanup:** Parts 1–4 are offline `[TABLETOP]` / `[SYNTHETIC-ARTIFACT]` exercises and Part 5 runs strictly in memory with zero external files or network calls; no teardown is required.
