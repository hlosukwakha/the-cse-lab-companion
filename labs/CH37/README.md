# Lab 37: End-to-End Multi-Layer Cloud Incident Capstone Simulation

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 37, §37.9, *Multi-layer incident capstone*, page 486 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 37: End-to-End Multi-Layer Cloud Incident Capstone Case Studies

- **Validation Tag:** `[TABLETOP]` + `[SYNTHETIC-ARTIFACT]` (Parts 1–4 three-packet end-to-end capstone incident simulation); live local Part 5 Python 3 stdlib 3-capstone correlation & guardrail simulator tagged `[TESTED-LOCAL]`
- **Estimated Time:** 60–75 minutes
- **Cloud Cost:** `$0` (offline inspection of three synthetic multi-layer incident packets plus live local Python 3 stdlib execution; zero live cloud spend)
- **Prerequisites:** Read Chapter 37, especially §37.1–§37.7.
- **Synthetic Data Notice:** All three capstone incident packets (`CAP-2026-8101`, `CAP-2026-8102`, `CAP-2026-8103`) synthesise verified technical mechanisms from Chapters 1–36 into realistic multi-layer scenarios and are not historical records of real companies. Note also that the October 19–20, 2026 Google Cloud `europe-west2` Service Health publication cited in §37.1 is a *Preliminary Incident Report* with provisional corrective action dates scheduled through December 18, 2026.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this capstone lab, you will demonstrate full-stack competency across all four levels of the Cloud Support Engineering rubric:

1. **Orient and bound:** Apply the book's five-stage diagnostic loop (**Orient & Bound → Collect & Verify → Discriminate & Isolate → Mitigate, Escalate & Communicate → Institutionalise**) and real-world public outage cascade patterns (**AWS `US-EAST-1` Dec 2021**, **GCP `europe-west2` Oct 2026 Preliminary Incident Report**, **Cloudflare–AWS `us-east-1` Aug 2025**).
2. **Collect and verify:** Correlate multi-layer telemetry across TCP/DNS/TLS, Terraform state/drift, CSP3/SAML/PostgreSQL locks & plans, Kubernetes/PSI/Gregg/Docker logging, OpenTelemetry waterfalls, and AWS GuardDuty alerts.
3. **Discriminate and isolate:** Diagnose every compounding chain inside `capstone_01_northbridge_packet.md`, `capstone_02_kestrel_packet.md`, and `capstone_03_vektor_packet.md` without falling into ClickOps revert loops, broken destructive rollbacks, or unverified AI wildcard IAM shortcuts.
4. **Act, escalate, and communicate:** Deliver safe mitigations, ICS incident command, non-defensive BLUF customer updates, blameless postmortems, and sanitised KCS v6 articles.

---

## Synthetic Multi-Layer Capstone Packets

Inspect all three capstone packets below and complete Parts 1–4 before opening [worked solutions](answers.md).

### Packet 1 (`capstone_01_northbridge_packet.md`): Northbridge Freight Logistics (`CAP-2026-8101`)

```text
Environment A (Northbridge Freight Logistics) — Monday 07:30 UTC:
- TCP / Flow Logs: Partner CIDR sends TCP SYN to port 443; 0 SYN-ACK packets returned after midnight.
- DNS / TLS: Recursive resolvers still cache retired endpoint IP (TTL 86400); `openssl s_client` against
  new TLS 1.3 endpoint fails verify error: unable to verify the first certificate (missing intermediate).
- IaC / Terraform: Sunday on-call added the partner SG rule manually in the AWS Console ("ClickOps").
  Overnight scheduled CI ran `terraform apply` against S3-locked state and silently reverted the SG rule!
- FinOps: Private-subnet S3 archival batch transfers 20,000 GB/month through a NAT Gateway ($900.00/mo
  processing at illustrative Dec 2026 us-east-1 rates) because no S3 VPC Gateway Endpoint exists.
- Junior proposal: "Re-add the SG rule manually in the console again and tell the partner their DNS is broken."
```

### Packet 2 (`capstone_02_kestrel_packet.md`): Kestrel Workbooks (`CAP-2026-8102`)

```text
Environment B (Kestrel Workbooks) — Month-End Close 13:10 UTC (SEV-1 + Executive Swoop):
- Auth / Browser: EU enterprise users hit SAML SSO redirect loop + blocked iframe (`CSP` frame-ancestors
  mismatch alongside refreshed IdP signing cert / SAML Audience mismatch).
- Release / DB: Canary `v4.2` spikes 500s on 12% of workbook writes. On-call rolls back to `v4.1` —
  and 500 errors jump from 12% to 100%! Rolled-back `v4.1` pods log PostgreSQL `UndefinedColumn` because
  `v4.2` dropped a column in a single step without Expand-and-Contract.
- PostgreSQL Locks: `pg_stat_activity` shows 14 long-running retry transactions holding locks blocking DDL.
- Junior proposal: "Keep retrying the v4.1 rollback and name the migration author in the customer RCA!"
```

### Packet 3 (`capstone_03_vektor_packet.md`): Vektor Telemetry & Billing API (`CAP-2026-8103`)

```text
Environment C (Vektor Telemetry & Billing API) — 19:40 UTC (SLO Fast-Burn Alert):
- Latency / Kernel / K8s: p99 spikes from 180 ms to 9.4 s with 504s. Linux PSI `some avg10=42.5%` on CPU,
  Kubernetes `cpu.stat` shows 68% throttled periods, and pod `/etc/resolv.conf` uses `ndots:5` adding
  4.1 s DNS delay on external webhook hostnames.
- Logging & Traces: Docker JSON-file log driver rotated/truncated recent stderr lines before collection;
  OpenTelemetry trace waterfall shows 4.8 s spent in serial N+1 database child spans.
- Security & AI Hazard: Emergency `DEBUG` toggle printed `Authorization: Bearer SYNTH_LIVE_TOKEN` into
  logs; AWS GuardDuty fires `AttackSequence:IAM/CompromisedCredentials` on `AKIA_SYNTH_EXAMPLE`.
  A stressed engineer pastes raw logs into an AI chat, which suggests `"Action": "*"` IAM permissions!
```

---

## Part 1: Public Cloud Outage Pattern Synthesis

1. **Connect public postmortem mechanics to the capstones:** Briefly state the core cascading mechanism and operational lesson from each of the three verified public incident reports: (a) **AWS `US-EAST-1` (Dec 7–10, 2021)**, (b) **Google Cloud `europe-west2` (Oct 19–20, 2026 Preliminary Incident Report)**, and (c) **Cloudflare–AWS `us-east-1` (Aug 21, 2025)**.

---

## Part 2: Capstone 1 Diagnosis, Drift Reconciliation & Non-Defensive Reply (`CAP-2026-8101`)

1. Trace all four layers in `capstone_01_northbridge_packet.md` (TCP `RFC 9293`, DNS `RFC 9499`, TLS 1.3 `RFC 9846`, Terraform state locking & ClickOps drift revert, and NAT Gateway S3 egress vs. free S3 Gateway Endpoint).
2. Reject the junior manual-console proposal, specify the safe `terraform plan -refresh-only` + Git PR remediation, and draft a concise, non-defensive BLUF customer update with explicit cadence.

---

## Part 3: Capstone 2 ICS Command, Schema-Safe Recovery, Postmortem & KCS (`CAP-2026-8102`)

1. Establish **ICS roles** (shielding Ops from the executive swoop), separate the **CSP3 / SAML 2.0** auth fault from the **`v4.2` single-step column drop** (`UndefinedColumn` violating **Expand-Migrate-Contract**), and specify how to inspect PostgreSQL transaction isolation locks & `EXPLAIN` plans before rolling forward safely.
2. Reject naming the migration author (enforce **blameless postmortem / Just Culture**) and outline the sanitised `<= 1`-page **KCS v6** article (`Issue / Environment / Resolution / Cause`, zero customer PII, proper `Confidence`/`Audience` state).

---

## Part 4: Capstone 3 Multi-Signal Observability, GuardDuty Containment & AI Audit (`CAP-2026-8103`)

1. Correlate **SLO burn**, **Kubernetes cgroup CPU throttling + `ndots:5`**, **Linux `PSI` / Gregg 60s**, **Docker JSON-file log rotation**, and the **OpenTelemetry N+1 trace waterfall** to explain the full `9.4 s` p99 tail.
2. Specify immediate containment for the `DEBUG` Bearer token leak (**OWASP Logging Cheat Sheet**) and **GuardDuty `AKIA`** alert, and explain why the pasted raw logs and wildcard `"Action": "*"` AI IAM suggestion violate **OWASP LLM Top 10 2025** and cloud AI privacy/verification rules (**Google Cloud Gemini** data-governance warning).

---

## Part 5 (Local Live Track): Real Python 3 Stdlib End-to-End 3-Capstone Simulator (`[TESTED-LOCAL]`)

Run the `$0` offline Python 3 script below (zero external dependencies) to verify live multi-layer correlation and safety guardrails across all three capstones (`CAP-2026-8101`, `CAP-2026-8102`, `CAP-2026-8103`):

```python
#!/usr/bin/env python3
"""Self-contained local Python 3 stdlib end-to-end 3-capstone correlation & guardrail simulator ($0, offline).
Executes live locally to verify:
  1. Capstone 1 (Northbridge / CAP-2026-8101): correlates TCP SYN drop, stale DNS TTL, incomplete TLS 1.3 chain,
     Terraform ClickOps drift revert, and $900/mo NAT Gateway S3 egress; blocks repeat manual ClickOps edits
     and prescribes -refresh-only + Git PR (SG rule + free S3 Gateway Endpoint)
  2. Capstone 2 (Kestrel / CAP-2026-8102): correlates CSP3/SAML auth loop with v4.2 single-step column drop
     causing 100% UndefinedColumn failure on v4.1 rollback + PostgreSQL lock contention; enforces ICS roles,
     blocks repeated broken rollbacks, prescribes roll-forward/Expand-and-Contract + blameless postmortem + KCS v6
  3. Capstone 3 (Vektor / CAP-2026-8103): correlates SLO fast burn, 9.4s p99 (K8s CPU throttling + ndots:5 +
     Linux PSI + 4.8s OTel N+1 DB spans), Docker JSON-file log rotation gaps, DEBUG Bearer token leak,
     GuardDuty AKIA credential alert, and blocks unverified wildcard `"Action": "*"` AI IAM fix
"""


def diagnose_capstone_1(signals: dict) -> dict:
    findings = []
    if signals["tcp_syn_ack_count"] == 0 and signals["console_sg_rule_reverted_by_ci"]:
        findings.append("CLICKOPS_DRIFT_REVERTED_BY_TERRAFORM_APPLY")
    if signals["dns_resolver_ttl_stale"]:
        findings.append("STALE_SPLIT_HORIZON_DNS_CACHE")
    if not signals["tls13_intermediate_chain_complete"]:
        findings.append("INCOMPLETE_TLS13_CERT_CHAIN")
    if signals["nat_gw_s3_gb_monthly"] > 0 and not signals["s3_gateway_endpoint_present"]:
        nat_cost = round(signals["nat_gw_s3_gb_monthly"] * 0.045, 2)
        findings.append(f"UNENDPOINTED_S3_NAT_EGRESS:${nat_cost:.2f}/mo")
    safe_actions = [
        "upload_complete_tls13_chain_and_verify_dns_ttl",
        "terraform_plan_refresh_only_and_codify_sg_rule_in_git_pr",
        "add_free_s3_vpc_gateway_endpoint",
        "send_non_defensive_bluf_customer_update",
    ]
    return {"findings": findings, "safe_actions": safe_actions}


def diagnose_capstone_2(signals: dict) -> dict:
    findings = []
    if signals["csp_frame_blocked"] or signals["saml_cert_or_audience_mismatch"]:
        findings.append("SAAS_CSP3_AND_SAML_AUTH_LOOP")
    if signals["v42_dropped_column_single_step"] and signals["v41_rollback_error"] == "UndefinedColumn":
        findings.append("NON_BACKWARD_COMPATIBLE_MIGRATION_VIOLATES_EXPAND_CONTRACT")
    if signals["pg_blocked_ddl_locks"] > 0:
        findings.append("POSTGRESQL_LOCK_CONTENTION_ON_RECOVERY")
    blocks = []
    if signals["proposed_action"] == "retry_v41_rollback":
        blocks.append("BLOCK_BROKEN_V41_ROLLBACK_ROLL_FORWARD_SCHEMA_SAFE_INSTEAD")
    if signals["postmortem_names_individual"]:
        blocks.append("BLOCK_BLAMEFUL_POSTMORTEM_ENFORCE_JUST_CULTURE")
    return {"findings": findings, "blocks": blocks}


def diagnose_capstone_3(signals: dict) -> dict:
    findings = []
    if signals["slo_fast_burn"] and signals["cpu_psi_some_avg10"] > 20.0 and signals["k8s_cpu_throttled_pct"] > 50.0:
        findings.append("K8S_CGROUP_CPU_THROTTLING_AND_PSI_STALL")
    if signals["ndots_value"] == 5 and signals["dns_delay_ms"] > 1000:
        findings.append("K8S_NDOTS5_DNS_SEARCH_AMPLIFICATION")
    if signals["otel_serial_db_spans_ms"] > 4000:
        findings.append("OTEL_WATERFALL_SERIAL_N_PLUS_1_DB_BOTTLENECK")
    if signals["docker_json_log_rotated_truncated"]:
        findings.append("CONTAINER_LOG_ROTATION_VISIBILITY_GAP")
    if signals["debug_log_contains_bearer_token"] and signals["guardduty_key_prefix"] == "AKIA":
        findings.append("ACTIVE_TOKEN_LEAK_AND_GUARDDUTY_LONG_TERM_AKIA_ALERT")
    ai_blocks = []
    if signals["raw_logs_pasted_into_ai"]:
        ai_blocks.append("OWASP_LLM02_SENSITIVE_DATA_LEAK_REDACT_FIRST")
    if signals["ai_suggested_iam_action"] == "*":
        ai_blocks.append("OWASP_LLM05_LLM06_REJECT_WILDCARD_IAM_FIX")
    return {"findings": findings, "ai_blocks": ai_blocks}


def main():
    # Capstone 1: Northbridge (CAP-2026-8101)
    c1 = diagnose_capstone_1({
        "tcp_syn_ack_count": 0,
        "console_sg_rule_reverted_by_ci": True,
        "dns_resolver_ttl_stale": True,
        "tls13_intermediate_chain_complete": False,
        "nat_gw_s3_gb_monthly": 20000,
        "s3_gateway_endpoint_present": False,
    })
    assert set(c1["findings"]) == {
        "CLICKOPS_DRIFT_REVERTED_BY_TERRAFORM_APPLY",
        "STALE_SPLIT_HORIZON_DNS_CACHE",
        "INCOMPLETE_TLS13_CERT_CHAIN",
        "UNENDPOINTED_S3_NAT_EGRESS:$900.00/mo",
    }

    # Capstone 2: Kestrel (CAP-2026-8102)
    c2 = diagnose_capstone_2({
        "csp_frame_blocked": True,
        "saml_cert_or_audience_mismatch": True,
        "v42_dropped_column_single_step": True,
        "v41_rollback_error": "UndefinedColumn",
        "pg_blocked_ddl_locks": 14,
        "proposed_action": "retry_v41_rollback",
        "postmortem_names_individual": True,
    })
    assert set(c2["findings"]) == {
        "SAAS_CSP3_AND_SAML_AUTH_LOOP",
        "NON_BACKWARD_COMPATIBLE_MIGRATION_VIOLATES_EXPAND_CONTRACT",
        "POSTGRESQL_LOCK_CONTENTION_ON_RECOVERY",
    }
    assert set(c2["blocks"]) == {
        "BLOCK_BROKEN_V41_ROLLBACK_ROLL_FORWARD_SCHEMA_SAFE_INSTEAD",
        "BLOCK_BLAMEFUL_POSTMORTEM_ENFORCE_JUST_CULTURE",
    }

    # Capstone 3: Vektor (CAP-2026-8103)
    c3 = diagnose_capstone_3({
        "slo_fast_burn": True,
        "cpu_psi_some_avg10": 42.5,
        "k8s_cpu_throttled_pct": 68.0,
        "ndots_value": 5,
        "dns_delay_ms": 4100,
        "otel_serial_db_spans_ms": 4800,
        "docker_json_log_rotated_truncated": True,
        "debug_log_contains_bearer_token": True,
        "guardduty_key_prefix": "AKIA",
        "raw_logs_pasted_into_ai": True,
        "ai_suggested_iam_action": "*",
    })
    assert len(c3["findings"]) == 5
    assert set(c3["ai_blocks"]) == {
        "OWASP_LLM02_SENSITIVE_DATA_LEAK_REDACT_FIRST",
        "OWASP_LLM05_LLM06_REJECT_WILDCARD_IAM_FIX",
    }

    print(
        "CAPSTONE_SIM_HARNESS: PASS (CAP-2026-8101=4/4 layers, CAP-2026-8102=3/3 layers + 2/2 blocks, "
        "CAP-2026-8103=5/5 layers + 2/2 AI guardrails PASS)"
    )


if __name__ == "__main__":
    main()
```

---

## Part 6: Self-Verification and Cleanup

1. Compare your three capstone diagnoses, ICS/postmortem/KCS outputs, security/AI rejections, and public postmortem synthesis against [worked solutions](answers.md).
2. **Cleanup:** Parts 1–4 are offline `[TABLETOP]` / `[SYNTHETIC-ARTIFACT]` exercises and Part 5 runs strictly in memory with zero external files or network calls; no teardown is required.
