# Lab 21 Answer Key & Rubric: Database Locking, Connection Pooling, Indexing, `VACUUM`, and SQL Safety

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 21, §21.8, *Database performance and safety*, page 275.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. Inspect pg_locks/pg_stat_activity and blockers. Cancel the specific query before considering session termination under owner approval; evaluate CREATE INDEX CONCURRENTLY and its limitations in staging.
2. 30 × 40 = 1,200 possible connections. Compare peak concurrency, server max_connections, pool queue time, per-instance sizes and reserved capacity; do not simply increase limits.
3. Candidate index (tenant_id, created_at, id), matching filter/order, with stable cursor predicate on (created_at,id). Plain EXPLAIN shows planner estimates, not measured execution.
4. EXPLAIN ANALYZE executes the statement. Use synthetic disposable data and read-only queries; do not run mutating DML in production for diagnosis, even relying on rollback.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

## Extended lab solutions

- **Chapter:** Chapter 21: Database Fundamentals for Cloud Support

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data; live local Part 6 Python 3 `sqlite3` harness `[TESTED-LOCAL]`)


---

## Part 1: Worked Solutions: Blocking DDL Locks & Safe Intervention (Artefact 1)

1. **Why writes froze (`pg_locks`):** Standard PostgreSQL `CREATE INDEX` acquires a **`SHARE`** table lock (`ShareLock`), which conflicts with `ROW EXCLUSIVE` (`RowExclusive`) locks needed by `INSERT`, `UPDATE`, and `DELETE`, queueing all billing writes behind PID `9104` [[393](../../REFERENCES.md#reference-393), [388](../../REFERENCES.md#reference-388)]. Try **`pg_cancel_backend(9104)`** *first* (cleanly cancels the running query without severing the client connection) rather than jumping straight to **`pg_terminate_backend`** (which kills the backend process and forces full rollback; especially risky on multi-hour write transactions) [[395](../../REFERENCES.md#reference-395)].
2. **Online index creation:** Run **`CREATE INDEX CONCURRENTLY idx_invoices_tenant_created ON invoices (tenant_id, created_at DESC, id DESC);`**; remembering it cannot run inside an explicit transaction block and that a failed build leaves an `INVALID` index to drop and rebuild cleanly [[388](../../REFERENCES.md#reference-388)].

---

## Part 2: Worked Solutions: Connection Fan-Out, HikariCP & PgBouncer (Artefact 2)

1. **Fan-out & HikariCP sizing:** `30` pods × `40` HikariCP connections = **`1,200`** direct connections, triggering **`Too many connections`** / pool timeouts and degrading throughput via CPU context-switching and I/O contention [[394](../../REFERENCES.md#reference-394), [390](../../REFERENCES.md#reference-390)]. Per **HikariCP** pool-sizing guidance, keep per-instance pools small and proportional to database CPU cores rather than blindly cranking pool limits upward [[390](../../REFERENCES.md#reference-390)].
2. **PgBouncer pooling modes:** **`session`** holds a server connection for the entire client session; **`transaction`** returns the server connection to the pool immediately upon transaction commit (ideal for stateless web APIs on `pg-billing-eu`, multiplexing `30` pods down to e.g. `40` server connections); **`statement`** returns after every individual statement (disallowing multi-statement transactions) [[389](../../REFERENCES.md#reference-389)].

---

## Part 3: Worked Solutions: Leftmost-Prefix Indexes, Covering Scans & Keyset Pagination (Artefact 3)

1. **Leftmost-prefix & covering index (`EXPLAIN` / SQLite `EXPLAIN QUERY PLAN`):** Composite index `(created_at, tenant_id)` leads with `created_at`, so filtering by `WHERE tenant_id = $1` skips the leading column and can lead to a less efficient scan in this scenario (verified live as `SCAN invoices` in Part 6 SQLite `EXPLAIN QUERY PLAN`) [[388](../../REFERENCES.md#reference-388), [397](../../REFERENCES.md#reference-397), [398](../../REFERENCES.md#reference-398)]. Reordering to **`(tenant_id, created_at DESC, id DESC)`** (and optionally adding `INCLUDE (...)` columns) places the equality predicate first and enables an **`Index Only Scan`** (`USING COVERING INDEX` in SQLite) when visibility maps are current [[388](../../REFERENCES.md#reference-388), [398](../../REFERENCES.md#reference-398)].
2. **Keyset pagination & `EXPLAIN ANALYZE` safety:** `OFFSET 25000` forces scanning and discarding `25,000` rows per page and shifts rows under concurrent writes; switch to **keyset / cursor pagination** (`WHERE tenant_id = $1 AND (created_at, id) < ($2, $3) ORDER BY created_at DESC, id DESC LIMIT 50`) to avoid scanning and discarding an ever-growing offset when an appropriate index is available [[225](../../REFERENCES.md#reference-225)]. Because **`EXPLAIN ANALYZE`** actually *executes* SQL, use plain `EXPLAIN` for production plan inspection and restrict execution tests to disposable databases. A rollback cannot reverse every side effect [[397](../../REFERENCES.md#reference-397)].

---

## Part 4: Worked Solutions: MVCC Isolation, `VACUUM` Bloat, Deadlocks & NoSQL (Artefact 4)

1. **Autovacuum bloat & MVCC defaults:** PID `4821` stuck **`idle in transaction`** for `16` hours pins PostgreSQL's global MVCC visibility horizon, preventing **`VACUUM` / autovacuum** from reclaiming newer dead tuples (causing `45%` storage bloat and risking transaction-ID wraparound if left indefinitely); clear the abandoned session and configure `idle_in_transaction_session_timeout` [[396](../../REFERENCES.md#reference-396), [395](../../REFERENCES.md#reference-395)]. Remember PostgreSQL defaults to **`Read Committed`** (per-statement snapshots; `Serializable` enforces Serializable Snapshot Isolation), whereas MySQL InnoDB defaults to **`Repeatable Read`** using consistent MVCC snapshots + gap/next-key locks on locking reads/writes [[391](../../REFERENCES.md#reference-391), [392](../../REFERENCES.md#reference-392)].
2. **InnoDB deadlocks, observability & NoSQL:** Enforce deterministic lock ordering (always update `ledger_rows` sorted by primary key `id`, e.g., `101` before `205`, and handle deadlock retries in app code) based on **`SHOW ENGINE INNODB STATUS`** [[392](../../REFERENCES.md#reference-392)]. Rank slow SQL aggregates in PostgreSQL with **`pg_stat_statements`** [[395](../../REFERENCES.md#reference-395)]. Contrast relational OLTP against the five **NoSQL** families (**key-value, document, graph, in-memory, search**) matched to access patterns [[387](../../REFERENCES.md#reference-387)].

---

## Part 5: Worked Solutions: AI Audit & Customer Reply (Artefact 5)

### 1. Four Severe Flaws Caught in Artefact 5

1. **Permanently deletes production rows:** Raw `EXPLAIN ANALYZE DELETE ...` *executes* the delete; use plain `EXPLAIN` for production plan inspection and restrict execution tests to a disposable database [[397](../../REFERENCES.md#reference-397)].
2. **Worsens DB thrashing:** Setting `max_connections = 5000` and HikariCP `150`/pod (`4,500` connections!) saturates CPU/RAM; use **PgBouncer** `transaction` pooling and conservative **HikariCP** pools [[390](../../REFERENCES.md#reference-390), [389](../../REFERENCES.md#reference-389), [394](../../REFERENCES.md#reference-394)].
3. **Freezes production writes again:** Plain `CREATE INDEX` takes a write-blocking `SHARE` lock; evaluate **`CREATE INDEX CONCURRENTLY`** with the database owner, including its limitations and remaining lock/IO impact [[388](../../REFERENCES.md#reference-388), [393](../../REFERENCES.md#reference-393)].
4. **Opens critical SQL Injection:** String interpolation (`f"WHERE tenant_id = '{tenant_id}'"`) violates **OWASP SQL Injection Prevention** (proven live in Part 6 leaking all `30,000` rows!); always use **parameterised queries** [[399](../../REFERENCES.md#reference-399)].

### 2. Model Customer Reply (`CASE-2026-4510`)

> *"Hi Kestrel team: we isolated all four database issues in `CASE-2026-4510` from your read-only lock and session captures. First, billing writes froze because `CREATE INDEX` ran without `CONCURRENTLY` (holding a write-blocking `ShareLock` on `invoices`); cancelling PID `9104` cleanly via `pg_cancel_backend` unblocks writes immediately, after which we can build `(tenant_id, created_at DESC, id DESC)` online with `CREATE INDEX CONCURRENTLY`. Second, `30` pods × `40` HikariCP connections opened `1,200` direct sessions; routing `billing-api` through PgBouncer in `transaction` pooling mode and lowering per-pod HikariCP size resolves connection exhaustion without starving DB CPU. Third, replacing `OFFSET 25000` with parameterised keyset pagination against the properly ordered index cuts deep-page latency from `14 s` to milliseconds. Finally, clearing the `16`-hour `idle in transaction` session (PID `4821`) lets autovacuum reclaim dead-tuple bloat on `pg-billing-eu`, and sorting `ledger_rows` update IDs consistently (`101` before `205`) resolves the InnoDB deadlocks on `mysql-ledger-eu`."*

---

## Part 6: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Accurately separates relational ACID/MVCC isolation (PostgreSQL `Read Committed` vs. InnoDB `Repeatable Read`) from NoSQL models, DDL/row locking, `VACUUM` bloat, and pooling. | Assumes PostgreSQL and MySQL share identical default isolation levels or assumes `CREATE INDEX` is non-blocking by default. |
| **2. Collect & Verify** | Reads `pg_locks`, `pg_stat_activity`, `pg_stat_statements`, plain `EXPLAIN`, and `SHOW ENGINE INNODB STATUS` read-only; runs live Part 6 `sqlite3` `EXPLAIN QUERY PLAN` PASS. | Runs `EXPLAIN ANALYZE DELETE/UPDATE` on production as a diagnostic shortcut. |
| **3. Discriminate & Isolate** | Proves `ShareLock` DDL wait, `30 × 40 = 1,200` connection fan-out, `(created_at, tenant_id)` leftmost-prefix miss + `OFFSET 25000` scan, PID `4821` autovacuum block, and `101`/`205` deadlock cycle. | Blames disk IOPS for a `ShareLock` freeze or blames missing RAM for `idle in transaction` dead-tuple bloat. |
| **4. Act, Escalate & Communicate** | Uses `pg_cancel_backend` first, `CREATE INDEX CONCURRENTLY`, PgBouncer `transaction` pooling, keyset pagination, and OWASP parameterised SQL; catches all 4 AI hazards cleanly. | Raises `max_connections` to `5,000`, recommends `VACUUM FULL` during peak traffic, or allows SQL string concatenation. |
