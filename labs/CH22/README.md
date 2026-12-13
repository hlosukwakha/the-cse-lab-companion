# Lab 22: Managed Data Tier Forensics: Cache Stampedes (`FAIL-10`), Failover DNS TTLs, DynamoDB GSI Back-Pressure, and Stalled CDC WAL Slots

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 22, §22.8, *Managed data and cache failures*, page 288 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 22: Managed Databases, Caches, and Data Pipelines

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (Parts 1–5 managed-data triage); optional Part 6 self-contained Python 3 stdlib cache-stampede/jitter, DynamoDB GSI back-pressure, Cosmos DB partition & CDC WAL-slot simulator tagged `[TESTED-LOCAL]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline inspection of synthetic CloudWatch/Valkey/PostgreSQL/Datastream telemetry plus self-contained local Python 3 simulator; no cloud account required)
- **Prerequisites:** Read Chapter 22, especially §22.1–§22.6.
- **Synthetic Data Notice:** All cluster names (`aurora-kestrel-eu`, `valkey-kestrel-eu`, `vektor-events-ddb`, `gsi-by-date`, `vektor-pg-cdc`, `datastream_bq_slot`), metrics (`310 GiB`, `91%`, `40,000`), ticket IDs (`CASE-2026-4720`, `FAIL-10`), and logs are 100% synthetic. Never run `KEYS *` on production Redis/Valkey, never drop an active or stalled CDC replication slot blindly without coordinating downstream backfill with Data Engineering, and never run heavy OLAP aggregations directly on OLTP primaries.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Separate managed-data incidents across managed relational HA/failover & DNS caching, read-replica lag, NoSQL partition throttling (DynamoDB/Cosmos DB), Redis/Valkey caching, and CDC/OLAP pipelines.
2. **Collect and verify:** Interpret control-plane metrics without OS SSH; Valkey `SLOWLOG`/`INFO`, Aurora/RDS failover & RDS Proxy pinning signals, DynamoDB base-vs-GSI throttle metrics, Cosmos DB partition `429` metrics, and `pg_replication_slots` WAL lag.
3. **Discriminate and isolate:** Diagnose Kestrel's `40,000`-key synchronised cache stampede + `KEYS *` / `noeviction` (`FAIL-10`), JVM stale DNS after Aurora failover, Vektor's DynamoDB GSI back-pressure (`gsi-by-date` `100%` vs. `35%` base WCU), and stalled Datastream CDC slot `datastream_bq_slot` holding `310 GiB` of WAL.
4. **Act, escalate, and communicate:** Prescribe TTL jitter + `allkeys-lru` + `SCAN`, short JVM DNS TTLs, high-cardinality/hierarchical partition keys, and coordinated CDC recovery while catching flawed AI shortcuts.

---

## Synthetic Diagnostic Bundle (`CASE-2026-4720` / `FAIL-10`)

Inspect all five synthetic artefacts below and complete Parts 1–5 before opening [worked solutions](answers.md).

### Artefact 1: Valkey Cache Stampede, `KEYS *` Blocking & `noeviction` OOM (`valkey-kestrel-eu`, `FAIL-10`)

At `16:00:00Z`, **Kestrel Workbooks's** ElastiCache for Valkey cache (`valkey-kestrel-eu`) spiked to `100%` CPU while `aurora-kestrel-eu` suffered an `80x` read query surge:

```text
# Valkey Config & SLOWLOG:
maxmemory-policy: noeviction
used_memory_pct:  100%  -> Clients receiving: OOM command not allowed when used memory > 'maxmemory'
SLOWLOG #1 (16:00:02Z): 840 ms | command: "KEYS *"
Cache Keys Expired at 16:00:00Z: 40,000 tenant permission keys (all created at 15:00:00Z with fixed TTL=3600s, 0% jitter)
```

*(Also note in Part 1: compare AWS ElastiCache for Valkey, Microsoft Azure Cache for Redis retirement -> Azure Managed Redis, and Google Cloud Memorystore for Valkey.)*

### Artefact 2: Aurora Failover Stale JVM DNS, Replica Lag & Multi-Cloud Managed HA (`aurora-kestrel-eu`)

1. **Stale writes after failover:** `aurora-kestrel-eu` failed over cleanly to a new writer in `38 s`, yet legacy Java pods (with default infinite JVM DNS caching) kept sending writes to the demoted read-only host IP for `10` minutes. Meanwhile, another service behind **Amazon RDS Proxy** lost connection multiplexing after running session `SET` commands (**pinning**).
2. **Stale read-after-write & replica replay conflict:** Users saving profile edits immediately saw old values because GETs hit an Aurora/PostgreSQL Read Replica lagging `4 s` behind; and an analytical report running on a PostgreSQL hot standby hit `canceling statement due to conflict with recovery`.
3. **Cross-cloud awareness (Dec 2026):** Contrast AWS RDS Multi-AZ vs. Aurora, Azure PostgreSQL Flexible Server HA/PITR & Azure SQL HADR, Google Cloud SQL HA, and Google Cloud Spanner **TrueTime** / monotonic primary-key hotspotting.

### Artefact 3: DynamoDB GSI Write Back-Pressure (`vektor-events-ddb`) & Cosmos DB `429`

**Vektor Telemetry & Billing API** receives `ProvisionedThroughputExceededException` (`400`) on base-table `PutItem` calls to `vektor-events-ddb` even though base-table WCU utilisation is only `35%`:

```text
# CloudWatch DynamoDB Metrics (vektor-events-ddb):
Base Table WCU Utilisation: 35%  | Base WriteThrottleEvents: 1,420/min
GSI (gsi-by-date, PK="2026-12-11") WCU Utilisation: 100% | GSI WriteThrottleEvents: 1,420/min
```

*(Also evaluate an Azure Cosmos DB container hitting `429 Request Rate Too Large` and approaching the **`20 GB`** logical partition cap in Part 3.)*

### Artefact 4: Stalled Datastream CDC Slot Pinning `310 GiB` of WAL (`vektor-pg-cdc`)

Vektor's Cloud SQL PostgreSQL primary (`vektor-pg-cdc`) reached **`91%`** disk full even though table row counts are flat and `VACUUM` is healthy:

```text
# SELECT slot_name, active, pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS wal_lag FROM pg_replication_slots;
slot_name          | active | wal_lag
-------------------+--------+---------
datastream_bq_slot | false  | 310 GiB   <-- Datastream stream paused 4 days ago after a schema change!
```

### Artefact 5: Flawed AI Managed-Data Recommendation (`CASE-2026-4720`)

> *"Resolve `CASE-2026-4720` immediately: run `KEYS *` on `valkey-kestrel-eu` to inspect expiring keys and keep `maxmemory-policy noeviction` so cache entries are never dropped; double `vektor-events-ddb`'s base-table WCU to clear `ProvisionedThroughputExceededException`; run `SELECT pg_drop_replication_slot('datastream_bq_slot');` immediately without contacting Data Engineering to free `310 GiB`; and point your hourly BigQuery BI dashboards straight at the `vektor-pg-cdc` OLTP primary to skip CDC completely."*

---

## Part 1: Redis / Valkey Stampedes, Evictions & Blocking Commands (Artefact 1)

1. **Isolate all three Valkey failures (`FAIL-10`):** Explain why `40,000` fixed-`3600 s` TTL keys triggered an `80x` stampede onto `aurora-kestrel-eu`, why **`KEYS *`** stalled Valkey for `840 ms` across all clients (single-threaded execution -> use **`SCAN`** / `UNLINK`), and why **`noeviction`** caused OOM write errors (switch pure caches to **`allkeys-lru`** or `volatile-lru`).
2. **Stampede mitigation & 3-cloud Valkey/Redis landscape (Dec 2026):** Explain how **TTL jitter (`±15%`)** + **singleflight/request coalescing** stop stampedes, and identify the modern managed services across AWS (**ElastiCache for Valkey**), Azure (**Azure Cache for Redis** retirement -> **Azure Managed Redis**), and Google Cloud (**Memorystore for Valkey**).

---

## Part 2: Managed Relational HA, Failover DNS, RDS Proxy & Replica Lag (Artefact 2)

1. **Failover reconnects & RDS Proxy pinning:** Explain why AWS RDS Multi-AZ / Aurora failover flips DNS and how legacy infinite JVM DNS caching breaks writes for minutes (fix: set JVM DNS TTL to e.g. `30 s`, use Aurora cluster writer/reader endpoints, and avoid session-level `SET`/temp-table **pinning** on **Amazon RDS Proxy**).
2. **Replica lag, `hot_standby_feedback` & cross-cloud HA:** Explain how to prevent stale read-after-write reads, explain the trade-off of PostgreSQL **`hot_standby_feedback = on`** (prevents `conflict with recovery` cancellations at the risk of primary table bloat), and contrast **Azure PostgreSQL Flexible Server HA/PITR**, **Azure SQL HADR/geo-redundant backups**, **Google Cloud SQL HA**, and **Google Cloud Spanner** (TrueTime external consistency + avoiding monotonic primary-key hotspotting).

---

## Part 3: NoSQL Hot Partitions: DynamoDB GSI Back-Pressure & Cosmos DB `429` (Artefact 3)

1. **Diagnose `vektor-events-ddb`:** Explain why doubling base-table WCU will **not** stop `ProvisionedThroughputExceededException` when `gsi-by-date` (`PK = "2026-12-11"`) is at `100%` (**GSI write throttling back-pressure**), and specify how to redesign the hot date partition key (write sharding/high-cardinality key + right-sizing GSI capacity).
2. **Diagnose Azure Cosmos DB throttling:** Explain why skewed partition keys trigger **`429 Request Rate Too Large`** and hit the **`20 GB`** logical partition cap; and how **Hierarchical Partition Keys** spread throughput and storage cleanly.

---

## Part 4: Stalled CDC Replication Slots & OLTP vs. OLAP Separation (Artefact 4)

1. **Diagnose `datastream_bq_slot` (`310 GiB` WAL, `91%` disk):** Explain why an inactive (`active = false`) PostgreSQL logical replication slot prevents WAL recycling indefinitely, why blindly running `pg_drop_replication_slot()` risks silent analytical data loss, and state the safe coordinated recovery path with Data Engineering (resuming the Datastream stream with temporary storage headroom, or approved slot drop + BigQuery backfill, plus `max_slot_wal_keep_size` guardrails; note how **Debezium** uses the **Transactional Outbox** pattern).
2. **OLTP vs. OLAP separation:** Explain why heavy BI aggregations belong on dedicated columnar OLAP warehouses (**Amazon Redshift**, **Google BigQuery** fed via CDC / Bigtable change streams) rather than OLTP primaries.

---

## Part 5: Auditing the Flawed AI Advice & Customer Reply (Artefact 5)

1. Identify **all four** severe operational or data-integrity flaws inside Artefact 5's AI recommendation.
2. Draft a concise (4–5 sentence) blame-free reply covering Kestrel's Valkey stampede/jitter + `SCAN`/`allkeys-lru` + Aurora JVM DNS TTL, Vektor's DynamoDB `gsi-by-date` GSI back-pressure, and coordinated Datastream CDC recovery for `datastream_bq_slot` (`310 GiB` WAL).

---

## Part 6 (Optional Local Track): Self-Contained Python 3 Stdlib Managed-Data Simulator (`[TESTED-LOCAL]`)

Run the `$0` offline Python 3 script below (zero external dependencies) to test live: (1) `40,000`-key fixed TTL stampede (`40,000/s`) flattened to `< 100/s` with `±15%` TTL jitter + `noeviction`/`KEYS *` audit, (2) DynamoDB GSI write back-pressure (`35%` base WCU throttled by `150%` GSI demand), (3) Cosmos DB `20 GB` cap & `429` hot-partition alerts, and (4) stalled CDC WAL-slot safety gate (`310 GiB`, `91%` disk):

```python
#!/usr/bin/env python3
"""Optional local Python 3 stdlib managed-databases, cache & CDC simulator ($0, offline).
Demonstrates:
  1. Redis/Valkey cache stampede: 40,000 keys with fixed 3,600 s TTL all expire in 1 second (40,000 peak misses/s)
     vs. +-15% TTL jitter spreading peak misses smoothly + maxmemory-policy noeviction OOM vs. allkeys-lru + KEYS * blocker
  2. DynamoDB GSI write throttling back-pressure: base table at 35% WCU still throttles writes when gsi-by-date hits 100%
  3. Azure Cosmos DB 20 GB logical partition cap & 429 hot-partition detection vs. hierarchical partition keys
  4. PostgreSQL stalled CDC replication slot WAL growth (active=False retaining 310 GiB -> 91% primary disk) & safe action gate
"""
import collections
import random


def simulate_ttl_stampede(num_keys: int, base_ttl: int, jitter_pct: float, seed: int = 42):
    """Returns peak expirations falling into any single 1-second bucket."""
    rng = random.Random(seed)
    buckets = collections.Counter()
    span = int(base_ttl * jitter_pct)
    for _ in range(num_keys):
        expiry = base_ttl if span == 0 else base_ttl + rng.randint(-span, span)
        buckets[expiry] += 1
    return max(buckets.values())


def audit_valkey_config(policy: str, cmd_in_slowlog: str):
    issues = []
    if policy == "noeviction":
        issues.append("CACHE_OOM_RISK_NOEVICTION")
    if cmd_in_slowlog.strip().upper().startswith("KEYS "):
        issues.append("CRITICAL_SINGLE_THREAD_BLOCKING_KEYS_STAR")
    return issues


def simulate_dynamodb_write(base_wcu_demand: int, base_wcu_cap: int, gsi_wcu_demand: int, gsi_wcu_cap: int):
    """Models DynamoDB GSI write throttling back-pressure onto the base table."""
    base_util = base_wcu_demand / base_wcu_cap
    gsi_util = gsi_wcu_demand / gsi_wcu_cap
    if gsi_util > 1.0:
        return "THROTTLED_BY_GSI_BACKPRESSURE", round(base_util, 2), round(gsi_util, 2)
    if base_util > 1.0:
        return "THROTTLED_BY_BASE_TABLE", round(base_util, 2), round(gsi_util, 2)
    return "OK", round(base_util, 2), round(gsi_util, 2)


def audit_cosmos_partition(logical_gb: float, partition_ru_demand: int, partition_ru_limit: int):
    alerts = []
    if logical_gb >= 20.0:
        alerts.append("COSMOS_20GB_LOGICAL_PARTITION_CAP_REACHED")
    if partition_ru_demand > partition_ru_limit:
        alerts.append("COSMOS_429_HOT_PARTITION_THROTTLE")
    return alerts


def evaluate_cdc_slot(active: bool, retained_wal_gib: float, disk_used_pct: float, data_eng_approved_backfill: bool, action: str):
    if active is False and retained_wal_gib >= 100.0 and disk_used_pct >= 85.0:
        if action == "blind_drop_slot" and not data_eng_approved_backfill:
            return "BLOCKED_SILENT_OLAP_DATA_LOSS_NOTIFY_DATA_ENG_FIRST"
        if action in ("resume_stream_with_storage_buffer", "approved_drop_and_backfill"):
            return "SAFE_CONTROLLED_WAL_RECOVERY"
    return "HEALTHY"


def main():
    # 1. Kestrel FAIL-10 cache stampede: fixed 3600 s TTL vs. +-15% jitter (40,000 keys)
    peak_fixed = simulate_ttl_stampede(40000, 3600, jitter_pct=0.0)
    peak_jitter = simulate_ttl_stampede(40000, 3600, jitter_pct=0.15)
    assert peak_fixed == 40000
    assert peak_jitter < 100, f"Expected jitter to flatten stampede below 100/s, got {peak_jitter}"

    assert set(audit_valkey_config("noeviction", "KEYS *")) == {
        "CACHE_OOM_RISK_NOEVICTION",
        "CRITICAL_SINGLE_THREAD_BLOCKING_KEYS_STAR",
    }
    assert audit_valkey_config("allkeys-lru", "SCAN 0 COUNT 100") == []

    # 2. Vektor DynamoDB GSI write throttling back-pressure (base 35% WCU, gsi-by-date 150% demand)
    status_bad, base_u, gsi_u = simulate_dynamodb_write(350, 1000, 1500, 1000)
    assert status_bad == "THROTTLED_BY_GSI_BACKPRESSURE" and base_u == 0.35 and gsi_u == 1.5
    status_good, _, _ = simulate_dynamodb_write(350, 1000, 600, 1000)
    assert status_good == "OK"

    # 3. Cosmos DB 20 GB logical partition cap & 429 hot partition
    assert set(audit_cosmos_partition(20.0, 2400, 1000)) == {
        "COSMOS_20GB_LOGICAL_PARTITION_CAP_REACHED",
        "COSMOS_429_HOT_PARTITION_THROTTLE",
    }
    assert audit_cosmos_partition(4.2, 400, 1000) == []

    # 4. Vektor PostgreSQL stalled Datastream CDC slot (310 GiB WAL, 91% disk)
    assert evaluate_cdc_slot(False, 310.0, 91.0, False, "blind_drop_slot") == "BLOCKED_SILENT_OLAP_DATA_LOSS_NOTIFY_DATA_ENG_FIRST"
    assert evaluate_cdc_slot(False, 310.0, 91.0, True, "approved_drop_and_backfill") == "SAFE_CONTROLLED_WAL_RECOVERY"

    print(f"MANAGED_DATA_HARNESS: PASS (stampede {peak_fixed}->{peak_jitter}/s, DynamoDB GSI back-pressure, Cosmos 20GB/429, CDC WAL 310 GiB)")


if __name__ == "__main__":
    main()
```

---

## Part 7: Self-Verification and Cleanup

1. Compare your answers, TTL/GSI/WAL triage, and customer reply against [worked solutions](answers.md).
2. **Cleanup:** Parts 1–5 are offline `[SYNTHETIC-ARTIFACT]` exercises and Part 6 runs completely in memory with zero external files or cloud calls; no teardown is required.
