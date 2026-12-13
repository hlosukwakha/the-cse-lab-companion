# Lab 22 Answer Key & Rubric: Managed Databases, Caching Stampedes, NoSQL Partitioning, and CDC Pipelines

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 22, §22.8, *Managed data and cache failures*, page 288.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. Identical expiry can cause many misses and 80-fold burst; add bounded TTL jitter, single-flight/coalescing and safe stale-while-revalidate where correctness permits.
2. Compare Redis/Valkey eviction and memory metrics, command latency/slowlog (KEYS * can block), and DB connections/queue time; use bounded SCAN for inventory.
3. Verify endpoint DNS and connection refresh, replica replay lag and WAL retention/CDC slot metrics. Standby feedback can reduce conflicts but increase primary bloat; check both.
4. Date-only GSI key can concentrate traffic. Test shard/salt or revised key model in staging, bound backfill, compare latency/throttle and correctness, retain rollback route.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

## Extended lab solutions

- **Chapter:** Chapter 22: Managed Databases, Caches, and Data Pipelines

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data; optional Part 6 Python 3 managed-data simulator `[TESTED-LOCAL]`)


---

## Part 1: Worked Solutions: Redis / Valkey Stampedes, Evictions & `KEYS *` (Artefact 1)

1. **Three Valkey root causes (`valkey-kestrel-eu`, `FAIL-10`):**
   - **Synchronised Cache Stampede:** Expiring all `40,000` tenant permission keys at `16:00:00Z` (`0%` jitter) forced concurrent API workers to hammer `aurora-kestrel-eu` simultaneously (`40,000/s` peak misses in Part 6) [[414](../../REFERENCES.md#reference-414)].
   - **Single-Threaded Blocking (`KEYS *`):** Running `KEYS *` stalled Redis/Valkey's single-threaded event loop for `840 ms` across all clients; always use incremental **`SCAN`** (and `UNLINK` for large keys) [[413](../../REFERENCES.md#reference-413)].
   - **Eviction Policy (`noeviction`):** Hitting `100%` `maxmemory` under `noeviction` rejects writes with OOM errors; configure **`allkeys-lru`** (or `volatile-lru`) for pure caches [[413](../../REFERENCES.md#reference-413)].
2. **Stampede mitigation & 3-cloud Valkey/Redis landscape (book reference baseline: December 2026):** Apply random **TTL jitter** (`±15%` flattened peak misses from `40,000/s` to `< 100/s` in Part 6!) paired with **singleflight / request coalescing** [[414](../../REFERENCES.md#reference-414)]. Across clouds, use **Amazon ElastiCache for Valkey** [[410](../../REFERENCES.md#reference-410)], **Azure Managed Redis** (migrating off retiring **Azure Cache for Redis**) [[411](../../REFERENCES.md#reference-411)], and **Google Cloud Memorystore for Valkey** [[412](../../REFERENCES.md#reference-412)].

---

## Part 2: Worked Solutions: Managed Relational HA, Failover DNS & Replica Lag (Artefact 2)

1. **Failover DNS TTLs & RDS Proxy pinning:** **Amazon RDS Multi-AZ** and **Amazon Aurora** update endpoint DNS records during failover; legacy Java apps with infinite DNS caching keep writing to the demoted read-only IP until restarted; set a short JVM DNS TTL (e.g. `30 s`), use Aurora's cluster writer/reader endpoints, and avoid session-level `SET` variables or temp tables that trigger **Amazon RDS Proxy connection pinning** (disabling multiplexing) [[400](../../REFERENCES.md#reference-400), [403](../../REFERENCES.md#reference-403), [404](../../REFERENCES.md#reference-404)].
2. **Replica lag, `hot_standby_feedback` & cross-cloud HA:** Route read-after-write critical reads to the primary writer to prevent `4 s` stale profile views. On PostgreSQL replicas, enabling **`hot_standby_feedback = on`** prevents `canceling statement due to conflict with recovery` during long standby reads; but risks **primary table bloat** if analytical queries run for hours [[405](../../REFERENCES.md#reference-405)]. Across clouds: **Azure Database for PostgreSQL Flexible Server** (Zone-Redundant HA + PITR) [[401](../../REFERENCES.md#reference-401)], **Azure SQL Database** (HADR + geo-redundant backups) [[406](../../REFERENCES.md#reference-406)], **Google Cloud SQL HA** (synchronous standby disk failover) [[402](../../REFERENCES.md#reference-402)], and **Google Cloud Spanner** (**TrueTime** external consistency; avoiding monotonic timestamp/sequential primary keys that cause single-split hotspotting!) [[407](../../REFERENCES.md#reference-407)].

---

## Part 3: Worked Solutions: NoSQL Hot Partitions & GSI Back-Pressure (Artefact 3)

1. **DynamoDB GSI write throttling back-pressure (`vektor-events-ddb`):** Even at `35%` base-table WCU, `gsi-by-date` (`PK = "2026-12-11"`) hit `100%` write throttling and propagated **back-pressure straight back to the base table**, triggering `ProvisionedThroughputExceededException` [[408](../../REFERENCES.md#reference-408)]. Doubling base-table WCU will not help; raise GSI capacity and redesign the GSI partition key with high cardinality / write sharding [[408](../../REFERENCES.md#reference-408)].
2. **Azure Cosmos DB `429` & `20 GB` cap:** Skewed partition keys saturate a single physical partition's RU/s (`429 Request Rate Too Large`) and collide with the **`20 GB`** logical partition cap; remediate with high-cardinality or **Hierarchical Partition Keys** [[409](../../REFERENCES.md#reference-409)].

---

## Part 4: Worked Solutions: Stalled CDC Replication Slots & OLAP Separation (Artefact 4)

1. **Stalled CDC WAL bloat (`datastream_bq_slot`, `310 GiB`, `91%` disk):** Because PostgreSQL logical replication slots retain every WAL segment until acknowledged by the consumer, an inactive (`active = false`) **Google Cloud Datastream** slot paused for `4` days pinned `310 GiB` of WAL on `vektor-pg-cdc` [[416](../../REFERENCES.md#reference-416)]. **Safe recovery:** Coordinate immediately with Data Engineering to either resume/recover the Datastream stream (adding temporary storage headroom) or approve a controlled slot drop paired with a full BigQuery backfill; and enforce `max_slot_wal_keep_size` guardrails going forward (note **Debezium** similarly streams WAL/outbox events cleanly when healthy) [[416](../../REFERENCES.md#reference-416), [415](../../REFERENCES.md#reference-415)].
2. **OLTP vs. OLAP separation:** Never run heavy BI scans directly against an OLTP primary; stream operational changes via CDC / Bigtable change streams into dedicated analytical warehouses (**Amazon Redshift**, **Google BigQuery**) [[417](../../REFERENCES.md#reference-417), [418](../../REFERENCES.md#reference-418)].

---

## Part 5: Worked Solutions: AI Audit & Customer Reply (Artefact 5)

### 1. Four Severe Flaws Caught in Artefact 5

1. **Stalls production Valkey & causes OOM:** `KEYS *` blocks the single-threaded event loop (use `SCAN`), and `noeviction` rejects writes with OOM when cache memory fills (use `allkeys-lru`) [[413](../../REFERENCES.md#reference-413)].
2. **Wastes spend without fixing DynamoDB throttles:** Doubling base-table WCU does not relieve `gsi-by-date` **GSI write throttling back-pressure** [[408](../../REFERENCES.md#reference-408)].
3. **Causes silent analytical data loss:** Dropping `datastream_bq_slot` without Data Engineering coordination permanently skips `4` days of unstreamed WAL changes until backfilled [[416](../../REFERENCES.md#reference-416)].
4. **Starves production OLTP transactions:** Running hourly BI aggregations directly on the PostgreSQL OLTP primary degrades customer workloads; keep analytics on Redshift/BigQuery [[417](../../REFERENCES.md#reference-417), [418](../../REFERENCES.md#reference-418)].

### 2. Model Customer Reply (`CASE-2026-4720`)

> *"Hi team: we isolated all four managed-data alerts in `CASE-2026-4720` cleanly from your cloud metrics. First, on Kestrel's `valkey-kestrel-eu` (`FAIL-10`), `40,000` keys expired simultaneously at `16:00:00Z`, causing a cache stampede onto `aurora-kestrel-eu` while `KEYS *` stalled Valkey's event loop and `noeviction` triggered OOM errors; adding `±15%` TTL jitter + singleflight locking, switching to `allkeys-lru`, using `SCAN` instead of `KEYS *`, routing read-after-write queries to the Aurora writer, and setting JVM DNS TTL to `30 s` resolves the cache and failover issues cleanly. Second, Vektor's DynamoDB `ProvisionedThroughputExceededException` on `vektor-events-ddb` is caused by **GSI write throttling back-pressure** from the hot date key on `gsi-by-date` (`100%` throttled while base WCU is at `35%`); raising GSI capacity and salting/splitting that GSI key clears writes without wasting spend on base WCU. Third, `vektor-pg-cdc` reached `91%` disk because inactive Datastream slot `datastream_bq_slot` (`active = false`) is retaining `310 GiB` of WAL; let's coordinate with Data Engineering right away to resume Datastream (with temporary storage headroom) or approve a controlled slot drop paired with a BigQuery backfill so no warehouse data is lost."*

---

## Part 6: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Accurately separates managed relational HA/failover across AWS/Azure/GCP, read-replica lag, DynamoDB/Cosmos partitioning, Valkey/Redis caching, and CDC/OLAP pipelines. | Expects OS SSH on managed RDS/Cloud SQL or treats asynchronous Read Replicas as zero-lag read-after-write mirrors. |
| **2. Collect & Verify** | Reads Valkey `SLOWLOG`/`INFO`, Aurora failover/RDS Proxy metrics, DynamoDB base-vs-GSI throttles, Cosmos `429` metrics, and `pg_replication_slots` WAL lag; runs Part 6 simulator PASS. | Checks only base-table DynamoDB WCU or skips checking `pg_replication_slots` when primary disk fills with flat table rows. |
| **3. Discriminate & Isolate** | Proves `40,000`-key fixed-TTL stampede + `KEYS *` block, stale JVM DNS after failover, `gsi-by-date` `100%` back-pressure vs. `35%` base WCU, and `310 GiB` inactive CDC slot WAL lag. | Doubles base-table DynamoDB WCU or blames table bloat for `310 GiB` of inactive replication-slot WAL. |
| **4. Act, Escalate & Communicate** | Applies TTL jitter, `allkeys-lru`, `SCAN`, high-cardinality/hierarchical partition keys, and coordinated CDC recovery; rejects all 4 AI hazards cleanly. | Recommends `KEYS *`, blind `pg_drop_replication_slot`, `noeviction` on caches, or OLAP queries directly on OLTP primaries. |
