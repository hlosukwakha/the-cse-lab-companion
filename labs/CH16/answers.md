# Lab 16 Answer Key & Rubric: Byte-Level Formats, Timestamps, and SPF/DKIM/DMARC Deliverability

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 16, §16.8, *Data, time and email forensics*, page 210.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. ef bb bf is UTF-8 BOM; test decoding with utf-8-sig where appropriate and compare raw bytes/encoding declarations with CSV quoting or JSON grammar. MÃ¼ller suggests misdecoded UTF-8.
2. 2026-12-11T19:04:00+01:00 = 2026-12-11T18:04:00Z. Unix seconds versus milliseconds differ by factor 1,000; inspect the contract, units and plausible date.
3. Read Received chain bottom-to-top cautiously (trust only known hops). Compare envelope MAIL FROM/Return-Path and visible From; inspect Authentication-Results, SPF, DKIM d= and DMARC alignment.
4. Use synthetic minimal rows and redacted headers, retain encoding bytes, error codes, UTC timestamp and relevant authentication results without customer addresses or message contents.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

## Extended lab solutions

- **Chapter:** Chapter 16: Data Formats, Encodings, Timestamps, and Transactional Email

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data; optional Part 6 Python 3 BOM/timestamp/SPF validator `[TESTED-LOCAL]`)


---

## Part 1: Worked Solutions: Data Formats, UTF-8 BOM & XXE Forensics (Artefact 1)

1. **UTF-8 BOM (`ef bb bf`), Mojibake, CSV & JSON:**
   - Bytes `0xEF 0xBB 0xBF` are the **UTF-8 Byte Order Mark (BOM)** (**RFC 3629**) prepended by Excel's *"CSV UTF-8"* export [[297](../../REFERENCES.md#reference-297)]. A naive `utf-8` CSV parser reads cell `A1` as `"﻿tenant_id"` instead of `"tenant_id"`, failing column validation; decode with **`utf-8-sig`** (or strip leading BOM) to handle both BOM and non-BOM files cleanly [[297](../../REFERENCES.md#reference-297), [298](../../REFERENCES.md#reference-298)].
   - **Mojibake (`"MÃ¼ller"`):** Occurs when UTF-8 multi-byte characters (`"Müller"`) are decoded as ISO-8859-1 / Windows-1252 [[297](../../REFERENCES.md#reference-297)].
   - **CSV (`RFC 4180`) & JSON (`RFC 8259`):** Wrap fields containing embedded commas (`"Meridian Supply, Ltd."`), double quotes (`""`), or newlines in double quotes (respecting `CRLF` vs. `LF`) [[298](../../REFERENCES.md#reference-298)]; enforce strict UTF-8 JSON with no trailing commas/comments and serialise 64-bit integer IDs (`> 2^53 - 1`) as strings [[223](../../REFERENCES.md#reference-223)].
2. **YAML 1.2.2 & XML XXE Security:**
   - **YAML (`YAML 1.2.2` / `RFC 9512` `application/yaml`):** Uses space-only indentation (no literal tabs); legacy YAML 1.1 parsers coerce unquoted `NO` into boolean `false` (the "Norway problem"); always quote strings like `"NO"` [[301](../../REFERENCES.md#reference-301), [302](../../REFERENCES.md#reference-302)].
   - **XML 1.0 & OWASP XXE Prevention:** Disable Document Type Definitions (`<!DOCTYPE ...>`) and external entity expansion completely in XML 1.0 parsers per the **OWASP XXE Prevention Cheat Sheet** to prevent local file disclosure (`file:///etc/passwd`) and SSRF [[303](../../REFERENCES.md#reference-303), [304](../../REFERENCES.md#reference-304)].

---

## Part 2: Worked Solutions: Timestamps, Epochs & Cloud Time Sync (Artefact 2)

1. **UTC Normalisation (`RFC 3339` / `RFC 9557`) & DST:** `2026-12-11T19:04:00+01:00[Europe/Amsterdam]` normalises to **`2026-12-11T18:04:00Z`** (RFC 3339 UTC; RFC 9557 appends the bracketed IANA zone name for local calendar semantics) [[305](../../REFERENCES.md#reference-305), [306](../../REFERENCES.md#reference-306)]. Naive local cron schedules break during spring DST (skipped/non-existent times like `02:30`) and autumn DST (duplicate/ambiguous times).
2. **Unix Epoch & EC2 Time Sync:** `1765476240` (10 digits) is **Unix seconds** (`2025-12-11T18:04:00Z`); `1765476240000` (13 digits) is **Unix milliseconds** (dividing by `1,000` restores the exact instant). On Amazon EC2, configure `chrony`/NTP against the link-local **Amazon Time Sync Service (`169.254.169.123`)**; requiring zero public internet UDP `123` egress [[307](../../REFERENCES.md#reference-307)].

---

## Part 3: Worked Solutions: Email Protocols, Headers & Bounce Codes (Artefact 3)

1. **Bottom-to-Top RFC 5322 Header Tracing:** Reading `Received:` headers from bottom to top (**RFC 5322**) shows the email originated at **`a8-14.smtp-out.amazonses.com` (`198.51.100.14`)**, hit `mx-in-02.recipient-mail.example`, and was handed to `mailbox-04.recipient-mail.example` [[314](../../REFERENCES.md#reference-314)]. **`Return-Path`** holds the envelope `MAIL FROM` (`01020193syn@amazonses.com`, checked by SPF and used for bounces), whereas **`From:`** (`no-reply@kestrel-saas.example`) is the user-visible sender checked by DMARC alignment; **`Authentication-Results` (`RFC 8601`)** records the recipient MTA's exact SPF/DKIM/DMARC verdicts alongside `Message-ID` [[314](../../REFERENCES.md#reference-314), [315](../../REFERENCES.md#reference-315)].
2. **Ports, Protocols & Status Codes:**
   - **SMTP (`RFC 5321`) & Implicit TLS (`RFC 8314`):** Port `25` = MTA-to-MTA relay; port `587` = submission with `STARTTLS`; **port `465`** = implicit TLS submission (recommended by **RFC 8314** alongside **`993`** IMAPS and **`995`** POP3S to prevent downgrade) [[308](../../REFERENCES.md#reference-308), [309](../../REFERENCES.md#reference-309)].
   - **Mailbox access:** **POP3 (`RFC 1939`)** historically downloads/deletes mail locally; **IMAP4rev2 (`RFC 9051`)** synchronises folders/flags on the server [[311](../../REFERENCES.md#reference-311), [310](../../REFERENCES.md#reference-310)].
   - **Enhanced Status Codes (`RFC 3463`):** `4xx` / `4.x.x` (e.g., `4.7.31`) = temporary deferral / soft bounce (retry); `5xx` / `5.x.x` (e.g., Outlook.com **`550 5.7.515`**) = permanent rejection / hard bounce (do not retry blindly) [[308](../../REFERENCES.md#reference-308), [312](../../REFERENCES.md#reference-312), [313](../../REFERENCES.md#reference-313)].

---

## Part 4: Worked Solutions: SPF `10`-Lookup Limit, DKIM & DMARC Alignment (Artefacts 3 & 4)

1. **SPF Lookup Math (`RFC 7208`):** Top-level `mx` (`1`) + 5 `include:` mechanisms (`5`) + nested lookups (`crm1`: `2`, `crm2`: `2`, `mktg`: `1`, `helpdesk`: `1` = `6`) = **`12` total DNS lookups**, exceeding RFC 7208's hard **`10`-lookup limit** and returning **`spf=permerror`** [[300](../../REFERENCES.md#reference-300), [91](../../REFERENCES.md#reference-91)]. Pruning `crm2.example` (`-3` lookups) and `mktg.example` (`-2` lookups) drops total lookups to **`7 <= 10`** (`spf=pass`).
2. **DKIM, DMARC & Amazon SES Alignment (book reference baseline: December 2026):**
   - Publish the missing DKIM public key `TXT` record (**RFC 6376**, **RFC 1035**) at **`kestrel2026._domainkey.kestrel-saas.example`** [[316](../../REFERENCES.md#reference-316), [91](../../REFERENCES.md#reference-91)].
   - Under **DMARC (`RFC 7489`)**, `From: kestrel-saas.example` must align with *at least one* passing SPF (`MAIL FROM`) or DKIM (`d=`) domain; default `Return-Path: amazonses.com` fails SPF alignment [[317](../../REFERENCES.md#reference-317)]. Configure an **Amazon SES custom `MAIL FROM`** subdomain (`bounce.kestrel-saas.example`, relaxing alignment with `kestrel-saas.example`) **plus** DKIM signing to achieve dual SPF + DKIM DMARC alignment and satisfy **Google Gmail** and **Microsoft Outlook.com (`550 5.7.515`)** bulk-sender authentication mandates [[299](../../REFERENCES.md#reference-299), [318](../../REFERENCES.md#reference-318), [313](../../REFERENCES.md#reference-313)].

---

## Part 5: Worked Solutions: AI Audit & Customer Reply (Artefact 5)

### 1. Three Flaws Caught in Artefact 5

1. **Destroys email security & worsens rejections:** `v=spf1 +all` authorises every IP worldwide to spoof `kestrel-saas.example`, and deleting `_dmarc` directly violates Google Gmail and Microsoft Outlook.com (`550 5.7.515`) bulk-sender requirements [[300](../../REFERENCES.md#reference-300), [317](../../REFERENCES.md#reference-317), [318](../../REFERENCES.md#reference-318), [313](../../REFERENCES.md#reference-313)].
2. **Opens a critical XXE vulnerability:** Enabling external DTD entity expansion violates OWASP XXE prevention and exposes local host files and cloud metadata endpoints [[304](../../REFERENCES.md#reference-304), [303](../../REFERENCES.md#reference-303)].
3. **Breaks distributed timelines on DST shifts:** Dropping RFC 3339/9557 UTC offsets creates ambiguous/non-existent local times during DST changes [[305](../../REFERENCES.md#reference-305), [306](../../REFERENCES.md#reference-306)].

### 2. Model Customer Reply (`CASE-2026-3520`)

> *"Hi Meridian team: we identified and resolved the root causes for both issues in `CASE-2026-3520`. First, Excel's 'CSV UTF-8' export prepends an invisible 3-byte UTF-8 Byte Order Mark (`ef bb bf`) ahead of `tenant_id`; our engineering team is shipping automatic `utf-8-sig` BOM handling today, and re-saving as plain UTF-8 without BOM will import immediately (we also recommend quoting `"NO"` in YAML configs to prevent legacy boolean coercion). Second, the `550 5.7.515` email bounces occurred because `kestrel-saas.example`'s SPF record briefly hit `12` DNS lookups (above RFC 7208's `10`-lookup cap) and DKIM selector `kestrel2026` had a DNS typo. We have pruned SPF to `7` lookups, corrected `kestrel2026._domainkey.kestrel-saas.example`, and enabled an aligned Amazon SES custom `MAIL FROM` (`bounce.kestrel-saas.example`); live test deliveries now show `spf=pass`, `dkim=pass`, and `dmarc=pass`, so please re-trigger your password reset and confirm receipt."*

---

## Part 6: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Accurately distinguishes JSON/CSV/YAML/XML hazards, UTF-8 BOM vs. mojibake, RFC 3339/9557 UTC vs. DST, SMTP ports (`25`/`587`/`465`), POP3 vs. IMAP4rev2, and SPF/DKIM/DMARC roles. | Confuses `Return-Path` (`MAIL FROM`) with visible `From:` or treats `4xx` deferrals as permanent `5xx` hard bounces. |
| **2. Collect & Verify** | Inspects hex bytes (`ef bb bf`), strips PII/bodies while reading redacted RFC 5322 `Received:` headers bottom-to-top and `Authentication-Results`, queries DNS `MX`/`TXT`, and runs Part 6 harness PASS. | Pastes live password-reset links into tickets or reads `Received:` headers top-to-bottom. |
| **3. Discriminate & Isolate** | Verifies `12 > 10` SPF lookup `PermError` (`7` after pruning), catches missing `kestrel2026._domainkey`, detects unaligned `amazonses.com` `Return-Path`, normalises RFC 9557 UTC, and catches 10- vs. 13-digit epochs. | Blames an AWS SES outage for `550 5.7.515` or fails to count recursive SPF `include:` lookups. |
| **4. Act, Escalate & Communicate** | Uses `utf-8-sig`, disables XML DTD/XXE, configures SES custom `MAIL FROM` + DKIM, rejects all 3 AI hazards (`+all`, deleting DMARC, enabling DTDs), and writes a clear blame-free reply. | Recommends `v=spf1 +all`, deleting `_dmarc`, or enabling XML external DTDs. |
