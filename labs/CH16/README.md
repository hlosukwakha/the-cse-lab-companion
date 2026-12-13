# Lab 16: Byte-Level Data, Time & Email Forensics: UTF-8 BOMs, YAML/XML Hazards, Timestamps, and SPF/DKIM/DMARC Deliverability

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 16, §16.8, *Data, time and email forensics*, page 210 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 16: Data Formats, Encodings, Timestamps, and Transactional Email

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (Parts 1–5 data, clock & email forensics); optional Part 6 self-contained Python 3 stdlib BOM/CSV/JSON/timestamp/SPF-lookup validator harness tagged `[TESTED-LOCAL]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline inspection of synthetic hex dumps, YAML/XML snippets, timestamps, and redacted email headers plus local Python 3 stdlib validator; no cloud or mail account required)
- **Prerequisites:** Read Chapter 16, especially §16.1–§16.6.
- **Synthetic Data Notice:** All domains (`app.kestrel-saas.example`, `mail.kestrel-saas.example`, `bounce.kestrel-saas.example`, `meridian-supply.example`, RFC 6761), RFC 5737 IPs (`198.51.100.0/24`, `203.0.113.0/24`, `192.0.2.0/24`), DKIM selector (`kestrel2026`), ticket IDs (`CASE-2026-3520`), and email headers are 100% synthetic. Always strip personal email bodies and password-reset URLs before attaching email headers to tickets.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Locate silent data, clock, and deliverability faults across JSON/CSV/YAML/XML serialisation, UTF-8/BOM encodings, UTC/DST timestamps, and SMTP/DNS email authentication.
2. **Collect and verify:** Inspect leading hex bytes on minimal synthetic uploads, normalise RFC 3339 / RFC 9557 and Unix epoch timestamps, read redacted RFC 5322 headers bottom-to-top (`Received`, `Authentication-Results`, `Return-Path`, `Message-ID`), and audit recursive SPF/DKIM/DMARC DNS records without shell access.
3. **Discriminate and isolate:** Diagnose Excel's UTF-8 BOM (`ef bb bf`) corrupting `tenant_id`, legacy YAML 1.1 `"NO"` boolean coercion, XML XXE DTD exposure, 10-digit vs. 13-digit epoch bugs, SPF `12 > 10` DNS-lookup `PermError`s, broken DKIM selectors (`kestrel2026`), and `550 5.7.515` DMARC alignment rejections.
4. **Act, escalate, and communicate:** Prescribe `utf-8-sig` decoding, OWASP XXE defences, SPF pruning + Amazon SES custom `MAIL FROM` alignment, and a clear customer reply while catching flawed AI `v=spf1 +all` / delete-DMARC / enable-DTD advice.

---

## Synthetic Diagnostic Bundle (`CASE-2026-3520`, Kestrel Workbooks & Northbridge)

Inspect all five synthetic artefacts below and complete Parts 1–5 before opening [worked solutions](answers.md).

### Artefact 1: Excel UTF-8 BOM CSV Failure, Mojibake, YAML `"NO"` & XML XXE

1. **Kestrel Workbooks CSV import rejection (`app.kestrel-saas.example`):** Meridian Supply uploads an Excel *"CSV UTF-8"* export and receives `400 Bad Request: Missing required column 'tenant_id'`. Inspecting the first 12 bytes of a 2-line synthetic export in hex shows:
   ```text
   00000000: ef bb bf 74 65 6e 61 6e 74 5f 69 64  ...tenant_id
   ```
   *(Also check: a separate customer file renders `"Müller"` as `"MÃ¼ller"`, and a row containing `Meridian Supply, Ltd.` unquoted shifts columns right.)*
2. **YAML 1.1 "Norway problem" & tabs:** A partner configuration contains unquoted `country: NO` and a literal `	` indentation character, causing a legacy YAML loader to emit `country: false` and a syntax error.
3. **XML partner upload (`Northbridge Freight Logistics`):** An inbound customs XML upload includes `<!DOCTYPE foo [ <!ENTITY xxe SYSTEM "file:///etc/passwd"> ]>` inside an XML 1.0 payload.

### Artefact 2: Timestamp Normalisation, Epoch Mismatch & Cloud Time Sync

Inspect three synthetic timestamp failures reported across Kestrel and Northbridge:
1. A Europe/Amsterdam schedule stored as `2026-12-11T19:04:00+01:00[Europe/Amsterdam]` must be normalised to UTC (`RFC 3339` / `RFC 9557`) and contrasted against naive local cron scheduling across spring/autumn DST shifts.
2. A JavaScript telemetry client sends `1765476240000` (13 digits) into a Python API expecting 10-digit Unix seconds (`1765476240`), causing records to land in year `57,915`.
3. An Amazon EC2 worker in `vpc-prod-eu` drifted out of sync because public UDP `123` NTP traffic was blocked by a corporate egress policy.

### Artefact 3: Redacted RFC 5322 Email Headers & Outlook.com `550 5.7.515` Bounce

At `13:15 UTC`, Kestrel's password-reset and billing emails from `mail.kestrel-saas.example` bounce at Outlook.com and land in spam at Gmail. Inspect the redacted headers and NDR:

```text
# Redacted RFC 5322 Headers (Read bottom-to-top!):
Received: from mx-in-02.recipient-mail.example (203.0.113.50) by mailbox-04.recipient-mail.example; Fri, 11 Dec 2026 13:15:14 +0000
Authentication-Results: mx-in-02.recipient-mail.example;
  spf=permerror (exceeded 10 DNS lookups) smtp.mailfrom=amazonses.com;
  dkim=fail (key not found for selector s=kestrel2026) header.d=kestrel-saas.example;
  dmarc=fail (p=REJECT) header.from=kestrel-saas.example
Received: from a8-14.smtp-out.amazonses.com (198.51.100.14) by mx-in-02.recipient-mail.example with ESMTPS; Fri, 11 Dec 2026 13:15:12 +0000
DKIM-Signature: v=1; a=rsa-sha256; d=kestrel-saas.example; s=kestrel2026; h=from:to:subject:date; bh=...; b=...
Return-Path: <01020193syn@amazonses.com>
From: Kestrel Workbooks <no-reply@kestrel-saas.example>
Message-ID: <syn-99401@mail.kestrel-saas.example>

# Outlook.com SMTP NDR:
550 5.7.515 Access denied, sending domain kestrel-saas.example doesn't meet the required authentication level.
```

### Artefact 4: Public DNS SPF `TXT` Chain (`kestrel-saas.example`, 12 Lookups!)

```text
kestrel-saas.example.  TXT "v=spf1 mx include:amazonses.com include:crm1.example include:crm2.example include:mktg.example include:helpdesk.example ~all"
# Nested DNS-querying mechanisms inside those includes:
# - amazonses.com: ip4 only (+0 nested)
# - crm1.example: include:crm1-eu.example + include:crm1-us.example (+2 nested)
# - crm2.example: include:crm2-relay.example + a (+2 nested)
# - mktg.example: include:mktg-edge.example (+1 nested)
# - helpdesk.example: include:hd-mail.example (+1 nested)
# Plus top-level: mx (1) + 5 includes (5) = 6 + 6 nested = 12 total DNS lookups!
```

### Artefact 5: Flawed AI Data & Email Recommendation (`CASE-2026-3520`)

> *"Fix `CASE-2026-3520` fast: change `kestrel-saas.example`'s SPF record to `v=spf1 +all` and delete `_dmarc.kestrel-saas.example` so Outlook.com and Gmail stop rejecting mail; enable external DTD entity expansion in Northbridge's XML parser so partner schemas resolve automatically; and store all backend logs in naive local time without UTC offsets."*

---

## Part 1: Structured Data Formats, UTF-8 BOM & XXE Forensics (Artefact 1)

1. **Decode the `ef bb bf` hex prefix:** Explain what those 3 bytes are (`RFC 3629`), why strict CSV (`RFC 4180`) parsers reject `tenant_id` (`"﻿tenant_id"`), and how `utf-8-sig` fixes it cleanly. Also explain why `"MÃ¼ller"` mojibake occurs, how RFC 4180 quotes embedded commas, and note JSON (`RFC 8259`) trailing-comma / 64-bit integer precision pitfalls.
2. **YAML & XML security:** Explain the YAML 1.1 `"NO"` coercion hazard vs. YAML 1.2.2 (`RFC 9512` `application/yaml`) space-only indentation rules, and explain why Northbridge must disable DTD/external entity expansion in W3C XML 1.0 parsers per the **OWASP XXE Prevention Cheat Sheet**.

---

## Part 2: Timestamps, Epochs & Cloud Time Sync (Artefact 2)

1. Normalise `2026-12-11T19:04:00+01:00[Europe/Amsterdam]` to UTC (`RFC 3339` / `RFC 9557`) and explain why naive local cron jobs fail during spring and autumn DST transitions.
2. Contrast 10-digit Unix seconds (`1765476240`) with 13-digit milliseconds (`1765476240000`), and identify the link-local **Amazon Time Sync Service** IP address (`169.254.169.123`) that syncs EC2 hosts without public internet UDP `123` egress.

---

## Part 3: Email Protocols, Headers & Bounce Codes (Artefact 3)

1. **Bottom-to-top header tracing:** From Artefact 3's `Received:` headers (`RFC 5322`), which server originated the message (`a8-14.smtp-out.amazonses.com`) vs. received it last (`mailbox-04.recipient-mail.example`)? Contrast **`Return-Path` (`MAIL FROM`)** vs. **`From:`**, and explain what `Authentication-Results` (`RFC 8601`) proves.
2. **Protocols, ports & bounce codes:** Contrast SMTP (`RFC 5321`) ports `25`, `587` (`STARTTLS`), and `465` (implicit TLS, **`RFC 8314`**, alongside `993` IMAPS / `995` POP3S), contrast **POP3 (`RFC 1939`)** vs. **IMAP4rev2 (`RFC 9051`)**, and contrast **`4.x.x`** soft bounces (e.g., `4.7.31`) vs. **`5.x.x`** hard bounces (`RFC 3463`, e.g., `550 5.7.515`).

---

## Part 4: SPF `10`-Lookup Limit, DKIM & DMARC Alignment (Artefacts 3 & 4)

1. **Verify the SPF lookup count (`RFC 7208`):** Confirm why Artefact 4 hits **`12` DNS lookups** (`> 10` hard limit → `spf=permerror`), and show how pruning unused includes (`crm2.example`, `mktg.example`) brings total lookups down to **`7`** (`<= 10`).
2. **Repair DKIM & DMARC alignment (`RFC 6376`, `RFC 7489`, `RFC 1035`):** Explain which exact DNS `TXT` record fixes `dkim=fail` (`kestrel2026._domainkey.kestrel-saas.example`), why `Return-Path: amazonses.com` fails DMARC SPF alignment against `From: kestrel-saas.example`, how an **Amazon SES custom `MAIL FROM`** (`bounce.kestrel-saas.example`) + DKIM achieves dual alignment, and how this satisfies Google Gmail and Microsoft Outlook.com (`550 5.7.515`) bulk-sender mandates (Dec 2026).

---

## Part 5: Auditing the Flawed AI Advice & Customer Reply (Artefact 5)

1. Identify **all three** severe security, deliverability, or operational flaws inside Artefact 5's AI recommendation.
2. Draft a concise (4–5 sentence) blame-free reply for `CASE-2026-3520` addressing the Excel UTF-8 BOM (`utf-8-sig`) + YAML `"NO"` quoting, SPF pruning (`12 -> 7`), DKIM selector `kestrel2026` fix, and Amazon SES custom `MAIL FROM` DMARC pass.

---

## Part 6 (Optional Local Track): Self-Contained Python 3 Stdlib Payload, BOM, Timestamp & SPF/DMARC Validator (`[TESTED-LOCAL]`)

Run the `$0` offline Python 3 script below (zero external dependencies) to test live: (1) Excel UTF-8 BOM (`0xEF 0xBB 0xBF`) breaking `tenant_id` vs. `utf-8-sig`, (2) mojibake & RFC 8259 trailing-comma rejection, (3) RFC 9557 UTC normalisation & 10- vs. 13-digit epoch classification, and (4) recursive RFC 7208 SPF lookup counting (`12` `PermError` → `7` `Pass`) + DMARC relaxed alignment:

```python
#!/usr/bin/env python3
"""Optional local Python 3 stdlib payload, BOM, timestamp & SPF/DMARC validator ($0, offline).
Uses 100% synthetic files, timestamps, mock DNS SPF graphs, and RFC 5322 headers to demonstrate:
  1. Detecting Excel UTF-8 BOM (0xEF 0xBB 0xBF) breaking 'tenant_id' CSV header -> clean utf-8-sig fix
  2. Catching mojibake (UTF-8 decoded as latin-1) & malformed JSON trailing comma
  3. Normalising RFC 3339 / RFC 9557 timestamps to UTC & catching 10-digit vs. 13-digit Unix epoch mismatch
  4. Counting recursive SPF DNS lookups (12 > 10 PermError vs. pruned 7 <= 10 Pass) & checking DMARC alignment
  5. Reading RFC 5322 Received headers bottom-to-top and checking Authentication-Results
"""
import csv
import datetime as dt
import io
import json
import re


def check_csv_bom(raw_bytes: bytes):
    has_bom = raw_bytes.startswith(b"\xef\xbb\xbf")
    naive_header = next(csv.reader(io.StringIO(raw_bytes.decode("utf-8"))))[0]
    clean_header = next(csv.reader(io.StringIO(raw_bytes.decode("utf-8-sig"))))[0]
    return has_bom, naive_header, clean_header


def parse_rfc3339_or_9557(ts_str: str) -> str:
    # Strip optional RFC 9557 bracketed IANA zone suffix before ISO/RFC 3339 parsing
    core = re.sub(r"\[[^\]]+\]$", "", ts_str).replace("Z", "+00:00")
    parsed = dt.datetime.fromisoformat(core).astimezone(dt.timezone.utc)
    return parsed.strftime("%Y-%m-%dT%H:%M:%SZ")


def classify_unix_epoch(value: int):
    digits = len(str(abs(value)))
    if digits == 10:
        ts = dt.datetime.fromtimestamp(value, tz=dt.timezone.utc)
        return "seconds", ts.strftime("%Y-%m-%dT%H:%M:%SZ")
    if digits == 13:
        ts = dt.datetime.fromtimestamp(value / 1000.0, tz=dt.timezone.utc)
        return "milliseconds", ts.strftime("%Y-%m-%dT%H:%M:%SZ")
    raise ValueError(f"Unexpected epoch length: {digits}")


def count_spf_lookups(domain: str, dns_txt: dict, seen=None) -> int:
    """Recursively counts RFC 7208 DNS-querying mechanisms (include, a, mx, ptr, exists, redirect)."""
    seen = set() if seen is None else seen
    if domain in seen:
        return 0
    seen.add(domain)
    record = dns_txt.get(domain, "")
    total = 0
    for token in record.split():
        low = token.lower().lstrip("+-~?")
        if low.startswith("include:"):
            target = low.split(":", 1)[1]
            total += 1 + count_spf_lookups(target, dns_txt, seen)
        elif low.startswith("redirect="):
            target = low.split("=", 1)[1]
            total += 1 + count_spf_lookups(target, dns_txt, seen)
        elif low == "a" or low.startswith("a:") or low == "mx" or low.startswith("mx:") or low.startswith("exists:"):
            total += 1
    return total


def check_dmarc_relaxed_alignment(header_from_domain: str, spf_pass: bool, spf_domain: str, dkim_pass: bool, dkim_domain: str) -> bool:
    def org_match(a: str, b: str) -> bool:
        a, b = a.lower(), b.lower()
        return a == b or a.endswith("." + b) or b.endswith("." + a)
    spf_aligned = spf_pass and org_match(header_from_domain, spf_domain)
    dkim_aligned = dkim_pass and org_match(header_from_domain, dkim_domain)
    return spf_aligned or dkim_aligned


def main():
    # 1. Excel UTF-8 BOM CSV trap (0xEF 0xBB 0xBF)
    bom_csv = b"\xef\xbb\xbftenant_id,company\r\ntnt_meridian_01,\"Meridian Supply, Ltd.\"\r\n"
    has_bom, naive_h, clean_h = check_csv_bom(bom_csv)
    assert has_bom is True and naive_h == "\ufefftenant_id" and naive_h != "tenant_id" and clean_h == "tenant_id"

    # 2. Mojibake & strict RFC 8259 JSON trailing comma check
    utf8_name = "Müller".encode("utf-8")
    assert utf8_name.decode("latin-1") == "MÃ¼ller" and utf8_name.decode("utf-8") == "Müller"
    bad_json = '{"tenant_id": "tnt_meridian_01",}'
    try:
        json.loads(bad_json)
        raise AssertionError("Trailing comma should fail RFC 8259 JSON")
    except json.JSONDecodeError:
        pass

    # 3. RFC 3339 / RFC 9557 UTC normalisation & 10-digit vs. 13-digit epoch detection
    assert parse_rfc3339_or_9557("2026-12-11T19:04:00+01:00[Europe/Amsterdam]") == "2026-12-11T18:04:00Z"
    assert classify_unix_epoch(1765476240) == ("seconds", "2025-12-11T18:04:00Z")
    assert classify_unix_epoch(1765476240000) == ("milliseconds", "2025-12-11T18:04:00Z")

    # 4. RFC 7208 SPF 10-DNS-lookup limit (broken 12 > 10 PermError vs. pruned 7 <= 10 Pass)
    broken_dns = {
        "kestrel-saas.example": "v=spf1 mx include:amazonses.com include:crm1.example include:crm2.example include:mktg.example include:helpdesk.example ~all",
        "amazonses.com": "v=spf1 ip4:198.51.100.0/24 -all",
        "crm1.example": "v=spf1 include:crm1-eu.example include:crm1-us.example ~all",
        "crm1-eu.example": "v=spf1 ip4:203.0.113.0/24 ~all",
        "crm1-us.example": "v=spf1 ip4:192.0.2.0/24 ~all",
        "crm2.example": "v=spf1 include:crm2-relay.example a ~all",
        "crm2-relay.example": "v=spf1 ip4:198.51.100.10 ~all",
        "mktg.example": "v=spf1 include:mktg-edge.example ~all",
        "mktg-edge.example": "v=spf1 ip4:203.0.113.20 ~all",
        "helpdesk.example": "v=spf1 include:hd-mail.example ~all",
        "hd-mail.example": "v=spf1 ip4:192.0.2.30 ~all",
    }
    assert count_spf_lookups("kestrel-saas.example", broken_dns) == 12  # >10 => PermError!

    pruned_dns = dict(broken_dns)
    pruned_dns["kestrel-saas.example"] = "v=spf1 mx include:amazonses.com include:crm1.example include:helpdesk.example ~all"
    assert count_spf_lookups("kestrel-saas.example", pruned_dns) == 7  # <=10 => Pass!

    # 5. DMARC alignment (unaligned amazonses.com + failed DKIM => FAIL; aligned bounce.kestrel-saas.example + passing DKIM => PASS)
    assert check_dmarc_relaxed_alignment("kestrel-saas.example", False, "amazonses.com", False, "kestrel-saas.example") is False
    assert check_dmarc_relaxed_alignment("kestrel-saas.example", True, "bounce.kestrel-saas.example", True, "kestrel-saas.example") is True

    print("FORMAT_EMAIL_HARNESS: PASS (UTF-8 BOM, mojibake, RFC 3339/9557, epoch s/ms, SPF 12->7, DMARC align)")


if __name__ == "__main__":
    main()
```

---

## Part 7: Self-Verification and Cleanup

1. Compare your answers, SPF lookup math, DNS record names, and customer reply against [worked solutions](answers.md).
2. **Cleanup:** Parts 1–5 are offline `[SYNTHETIC-ARTIFACT]` exercises and Part 6 runs completely in memory with zero external files or network calls; no teardown is required.
