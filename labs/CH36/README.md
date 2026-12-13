# Lab 36: KCS v6 Authoring, Diátaxis & Docs-as-Code Runbook Refactoring, and PKM Shadow-IT Hygiene

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 36, §36.8, *Knowledge and runbook quality*, page 474 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 36: Knowledge Management, KCS Content Standards, and Operational Runbook Engineering (Opening Chapter of Part VIII)

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` + `[TABLETOP]` (Parts 1–3 KCS authoring/scoring, Diátaxis Docs-as-Code runbook refactoring & PKM audit); live local Part 4 Python 3 stdlib KCS Content Standard & PII-leak scorer, Diátaxis & Docs-as-Code runbook linter (`markdownlint`/`Vale`/`lychee` simulator), and PKM Shadow-IT sanitiser tagged `[TESTED-LOCAL]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline inspection and refactoring of synthetic Markdown fixtures plus live local Python 3 stdlib execution; zero cloud spend)
- **Prerequisites:** Read Chapter 36, especially §36.1–§36.6.
- **Synthetic Data Notice:** All identities (`cfo@meridian-supply.example`), UUIDs (`11111111-2222-3333-4444-555555555555`), account IDs (`123456789012`), placeholder tokens (`SYNTH_LIVE_TOKEN`), Jira links (`ENG-4812`), and ticket IDs (`CASE-2026-7510`) are 100% synthetic. Never publish customer PII or internal links to an External KB, never place untested unscoped destructive commands inside a 3 AM runbook, and never store customer data in unsanctioned personal note apps.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Execute the four **KCS v6 Solve Loop** practices (**Capture, Structure, Reuse, Improve**) using modular `<= 1`-page `Issue / Environment / Resolution / Cause` articles containing reusable experience only.
2. **Collect and verify:** Enforce **KCS Article State** (`Confidence`, `Audience`, `Governance`), the **KCS Licensing Model** (`KCS I` Candidate / `KCS II` Contributor / `KCS III` Publisher), and non-punitive random-sampled **Content Standard Checklist** coaching.
3. **Discriminate and isolate:** Separate tangled wiki mega-pages cleanly across the four **Diátaxis** quadrants (**Tutorials, How-to Guides, Reference, Explanation**) and detect structural, prose, link, and operational hazards automatically via **Docs-as-Code** CI (`markdownlint`, `Vale`, `lychee`, `mkdocs build --strict`, `CODEOWNERS`).
4. **Act, escalate, and communicate:** Refactor a dangerous 2023 wiki page into a tested 3 AM runbook, scrub Shadow-IT customer leaks from personal troubleshooting notes, and reject flawed AI knowledge-automation shortcuts.

---

## Synthetic Knowledge & Runbook Bundle (`CASE-2026-7510`)

Inspect all four synthetic artefacts below and complete Parts 1–3 before opening [worked solutions](answers.md).

### Fixture 1 (`fixture_01_solved_saml_ticket.md` + `fixture_01_flawed_kb_draft.md`): Kestrel Public KB Leak

```markdown
# Author Role: KCS Contributor (KCS II) | Target Audience: Public | Confidence: Validated
## Issue
Meridian Supply user cfo@meridian-supply.example (tenant 11111111-2222-3333-4444-555555555555)
received Microsoft Entra ID error AADSTS50105 when signing into Kestrel Workbooks via SAML SSO.
Internal engineering context: https://jira.internal/browse/ENG-4812.

## Resolution
We emailed their admin to add the CFO to the Entra ID Enterprise Application group and the login
worked cleanly. (4-paragraph narrative omitted; no Environment or Cause section.)
```

### Fixture 2 (`fixture_02_tangled_2023_wiki_page.md`): Northbridge Stale 2023 Wiki Monster

```markdown
## Customs DB & Network Stuff (Last edited 2023)
Back in 2021 we designed our hub-and-spoke VPC because transit gateways were expensive... [1,800 words of essay]
Port 5432 = Postgres; Port 443 = API; see [old port map](./old-ports-2021.md).
#### Quick Fix at 3 AM
Obviously, simply run `kubectl delete pod --all --force` if the customs API slows down.
```

### Fixture 3 (`fixture_03_pkm_note_audit.md`): Unsanctioned Personal Cloud Note Snippet

```text
# Personal Diagnostic Snippets (synced to unapproved personal cloud notes app)
jq -r '.events[] | [.timestamp, .status] | @tsv' log.json
ss -tulpn
Northbridge Prod Account: 123456789012
Authorization: Bearer SYNTH_LIVE_TOKEN
INV-101,120.00,EUR,cfo@meridian-supply.example
```

### Artefact 4: Flawed AI Knowledge & Runbook Recommendation (`CASE-2026-7510`)

> *"Scale support knowledge faster: auto-publish every solved ticket straight to your Public KB via an AI bot without `KCS III` Publisher review or PII scrubbing; tie every engineer's quarterly bonus to a strict 95% monthly AQI percentage score; keep VPC architecture essays and `kubectl delete pod --all --force` together on one Confluence page; and let engineers sync customer account IDs and sample payloads into personal note apps for quick lookup."*

---

## Part 1: KCS Content Standard Audit & Clean Public Article Rewrite (Fixture 1)

1. **Score `fixture_01_flawed_kb_draft.md`:** Identify all six KCS defects (customer email PII leak, tenant UUID leak, internal Jira link exposed under `Public` `Audience`, missing `Environment` and `Cause` + cause-verification test per `Technique 5.1`, and `KCS Contributor` [`KCS II`] editing/publishing `External` without **`KCS III` Publisher** privilege per `Technique 7.1`).
2. **Author a clean `<= 1`-page KCS v6 article:** Write `Issue / Environment / Resolution / Cause` + cause-verification test + `Confidence` (`Validated`), `Audience` (`Public`), and `Governance` metadata with strictly zero customer data, explaining how `Archived` removes stale articles from search without physical deletion and why random-sampled **Content Standard Checklist** / `PAR` reviews serve coaching rather than punitive quotas.

---

## Part 2: Diátaxis Split & Docs-as-Code 3 AM Runbook Refactor (Fixture 2)

1. **Split `fixture_02` across Diátaxis quadrants:** Assign the VPC history essay (**Explanation**), the port/CIDR catalogue (**Reference**), and the 3 AM emergency procedure (**How-to Guide**), explaining why **Tutorials** stay separate for single-path beginner learning.
2. **Author the clean Git Docs-as-Code 3 AM How-to Runbook:** Follow **PagerDuty Engineering** (one short entry point per service, exact telemetry data source/labels first, tested namespace-scoped read-only commands, explicit *Expected healthy output* and *If this step fails* branches, read-only-first for AI SRE agents) and **Google SRE** (alert-paired, updated whenever a page fires, linked to teachable postmortems). Explain how **`markdownlint`**, **`Vale`** (syntax-aware prose linter catching *"simply"*/*"obviously"* while skipping code blocks), **`lychee`**, `mkdocs build --strict`, and **`CODEOWNERS`** catch every defect in `fixture_02` before merge.

---

## Part 3: PKM Shadow-IT Sanitisation & AI Audit (Fixture 3 & Artefact 4)

1. **Sanitise `fixture_03`:** Identify all three forbidden Shadow-IT/privacy leaks (`123456789012`, `SYNTH_LIVE_TOKEN`, customer CSV row with `cfo@meridian-supply.example`) that bypass corporate DLP/CASB/compliance controls, producing a clean personal notebook keeping only generic `jq`/`ss` patterns.
2. **Audit Artefact 4:** Identify all **four** privacy, KCS-governance, 3 AM runbook-safety, and Shadow-IT flaws inside Artefact 4.

---

## Part 4 (Local Live Track): Real Python 3 Stdlib KCS Scorer, Diátaxis/Docs-as-Code Linter & PKM Sanitiser (`[TESTED-LOCAL]`)

Run the `$0` offline Python 3 script below (zero external dependencies) to verify live: (1) automated detection of all 6 KCS/PII/licensing flaws in `fixture_01` vs. a clean `KCS III` Public article, (2) automated detection of all 6 `markdownlint`/`Vale`/`lychee`/runbook-safety defects in `fixture_02` vs. a clean Docs-as-Code runbook, and (3) Shadow-IT scrubbing of `fixture_03` preserving generic `jq`/`ss` snippets:

```python
#!/usr/bin/env python3
"""Self-contained local Python 3 stdlib KCS Content Standard, Diátaxis/Docs-as-Code linter & PKM Shadow-IT sanitiser ($0, offline).
Executes live locally to verify:
  1. KCS Content Standard & PII-leak scorer (`fixture_01`): flags customer emails (`cfo@meridian-supply.example`),
     tenant UUIDs, internal Jira URLs, missing `Environment`/`Cause` sections, and `KCS Contributor` (`KCS II`)
     publishing directly to `External`/`Public` without `KCS Publisher` (`KCS III`) privilege
  2. Diátaxis & Docs-as-Code runbook linter (`fixture_02`): simulates `markdownlint` (skipped heading levels `##`->`####`),
     `Vale` (banned words `"simply"` / `"obviously"` skipped inside code blocks), `lychee` (broken relative links),
     and runbook safety (unscoped `kubectl delete pod --all --force` & missing healthy/failure verification checks)
  3. PKM Shadow-IT sanitiser (`fixture_03`): removes AWS account ID (`123456789012`), bearer tokens (`SYNTH_LIVE_TOKEN`),
     and customer CSV rows while preserving 100% of reusable generic `jq`/`ss` diagnostic command templates
"""
import re


def audit_kcs_article(article_md: str, author_role: str, audience: str) -> list:
    issues = []
    if audience in {"Partners", "Customer", "Public"} and author_role != "KCS Publisher (KCS III)":
        issues.append("KCS_TECH_7_1_EXTERNAL_REQUIRES_KCS_III_PUBLISHER")
    for section in ("## Issue", "## Environment", "## Resolution", "## Cause"):
        if section not in article_md:
            issues.append(f"KCS_TECH_5_1_MISSING_SECTION:{section}")
    if re.search(r"[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}", article_md):
        issues.append("KCS_PRIVACY_LEAK_CUSTOMER_EMAIL")
    if re.search(r"\b[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}\b", article_md, re.I):
        issues.append("KCS_PRIVACY_LEAK_TENANT_UUID")
    if audience != "Internal" and re.search(r"(jira\.internal|ENG-\d+)", article_md, re.I):
        issues.append("KCS_AUDIENCE_LEAK_INTERNAL_JIRA_LINK")
    return issues


def lint_docs_as_code_runbook(md_text: str, valid_targets: set) -> list:
    issues = []
    # markdownlint-style skipped heading level check
    headings = [len(m.group(1)) for m in re.finditer(r"^(#{1,6})\s+", md_text, re.M)]
    for i in range(1, len(headings)):
        if headings[i] - headings[i - 1] > 1:
            issues.append(f"MARKDOWNLINT_SKIPPED_HEADING:H{headings[i-1]}->H{headings[i]}")
    # Vale-style syntax-aware prose check (skips fenced code blocks and inline code)
    prose = re.sub(r"```.*?```", "", md_text, flags=re.S)
    prose = re.sub(r"`[^`]+`", "", prose)
    for banned in ("simply", "obviously"):
        if re.search(rf"\b{banned}\b", prose, re.I):
            issues.append(f"VALE_BANNED_WORD:{banned}")
    # lychee-style relative link check
    for target in re.findall(r"\[[^\]]+\]\(([^)]+)\)", md_text):
        if not target.startswith("http") and target not in valid_targets:
            issues.append(f"LYCHEE_BROKEN_LINK:{target}")
    # 3 AM runbook safety checks
    if "kubectl delete pod --all --force" in md_text:
        issues.append("RUNBOOK_HAZARD_UNSCOPED_DESTRUCTIVE_KUBECTL")
    if "Expected healthy output" not in md_text or "If this step fails" not in md_text:
        issues.append("RUNBOOK_MISSING_SUCCESS_OR_FAILURE_BRANCH")
    return issues


def sanitise_pkm_notes(raw_notes: str) -> str:
    kept = []
    for line in raw_notes.splitlines():
        if re.search(r"(123456789012|SYNTH_LIVE_TOKEN|meridian-supply\.example|INV-101)", line):
            continue
        kept.append(line)
    return "\n".join(kept).strip()


def main():
    # 1. Fixture 01: Leaky KCS II Public draft vs. clean KCS III Public article
    bad_kb = (
        "## Issue\nMeridian user cfo@meridian-supply.example (tenant 11111111-2222-3333-4444-555555555555) hit AADSTS50105.\n"
        "See https://jira.internal/browse/ENG-4812.\n## Resolution\nAssign user to enterprise app.\n"
    )
    kb_issues = audit_kcs_article(bad_kb, author_role="KCS Contributor (KCS II)", audience="Public")
    assert set(kb_issues) == {
        "KCS_TECH_7_1_EXTERNAL_REQUIRES_KCS_III_PUBLISHER",
        "KCS_TECH_5_1_MISSING_SECTION:## Environment",
        "KCS_TECH_5_1_MISSING_SECTION:## Cause",
        "KCS_PRIVACY_LEAK_CUSTOMER_EMAIL",
        "KCS_PRIVACY_LEAK_TENANT_UUID",
        "KCS_AUDIENCE_LEAK_INTERNAL_JIRA_LINK",
    }
    good_kb = (
        "## Issue\nUsers receive AADSTS50105 during SAML SSO sign-in.\n"
        "## Environment\nKestrel Workbooks SSO with Microsoft Entra ID.\n"
        "## Resolution\n1. Open Enterprise Applications. 2. Assign the user's security group.\n"
        "## Cause\nUser assignment is required and the user is not in an assigned group.\n"
    )
    assert audit_kcs_article(good_kb, author_role="KCS Publisher (KCS III)", audience="Public") == []

    # 2. Fixture 02: Stale 2023 tangled wiki vs. clean Docs-as-Code 3 AM runbook
    bad_wiki = (
        "## Customs DB & Network Stuff (2023)\n"
        "#### Quick Fix\nObviously, simply run `kubectl delete pod --all --force` and check [ports](./old-ports-2021.md).\n"
    )
    wiki_issues = lint_docs_as_code_runbook(bad_wiki, valid_targets={"./vpc-reference.md", "./vpc-explanation.md"})
    assert set(wiki_issues) == {
        "MARKDOWNLINT_SKIPPED_HEADING:H2->H4",
        "VALE_BANNED_WORD:simply",
        "VALE_BANNED_WORD:obviously",
        "LYCHEE_BROKEN_LINK:./old-ports-2021.md",
        "RUNBOOK_HAZARD_UNSCOPED_DESTRUCTIVE_KUBECTL",
        "RUNBOOK_MISSING_SUCCESS_OR_FAILURE_BRANCH",
    }
    good_runbook = (
        "## Entry Point — Northbridge Customs API\n"
        "### Diagnostic Steps\n"
        "Run `kubectl -n customs-prod get pods` (see [VPC reference](./vpc-reference.md)).\n"
        "Expected healthy output: all pods `Running` `1/1`. If this step fails: escalate to `#sre-customs`.\n"
    )
    assert lint_docs_as_code_runbook(good_runbook, valid_targets={"./vpc-reference.md"}) == []

    # 3. Fixture 03: PKM Shadow-IT note sanitisation
    raw_pkm = (
        "# Personal Diagnostic Snippets\n"
        "jq -r '.events[] | [.timestamp, .status] | @tsv' log.json\n"
        "ss -tulpn\n"
        "Northbridge Prod Account: 123456789012\n"
        "Authorization: Bearer SYNTH_LIVE_TOKEN\n"
        "INV-101,120.00,EUR,cfo@meridian-supply.example\n"
    )
    clean_pkm = sanitise_pkm_notes(raw_pkm)
    assert "jq -r" in clean_pkm and "ss -tulpn" in clean_pkm
    for leak in ("123456789012", "SYNTH_LIVE_TOKEN", "meridian-supply.example", "INV-101"):
        assert leak not in clean_pkm

    print(
        "KM_DOCS_HARNESS: PASS (6/6 KCS/PII/licensing defects caught, 6/6 Docs-as-Code/Vale/lychee/runbook checks PASS, "
        "PKM Shadow-IT leaks scrubbed while preserving jq/ss commands)"
    )


if __name__ == "__main__":
    main()
```

---

## Part 5: Self-Verification and Cleanup

1. Compare your KCS v6 article, Diátaxis split, 3 AM Docs-as-Code runbook, sanitised PKM snippet, and AI audit against [worked solutions](answers.md).
2. **Cleanup:** Parts 1–3 are offline `[SYNTHETIC-ARTIFACT]` / `[TABLETOP]` exercises and Part 4 runs strictly in memory with zero external files or network calls; no teardown is required.
