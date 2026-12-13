# Lab 21: Database Forensics: Blocking DDL, Connection Fan-Out, Leftmost-Prefix Indexes, `VACUUM` Bloat, and Keyset Pagination

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 21, §21.8, *Database performance and safety*, page 275 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 21: Database Fundamentals for Cloud Support

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (Parts 1–5 PostgreSQL/InnoDB forensics); live local Part 6 Python 3 stdlib **`sqlite3`** `EXPLAIN QUERY PLAN`, leftmost-prefix / covering-index, keyset-vs-`OFFSET` & SQL-safety harness tagged `[TESTED-LOCAL]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline inspection of synthetic `pg_locks` / `pg_stat_activity` / `EXPLAIN` / `SHOW ENGINE INNODB STATUS` captures plus real local in-memory `sqlite3` execution; no cloud DB required)
- **Prerequisites:** Read Chapter 21, especially §21.1–§21.6.
- **Synthetic Data Notice:** All cluster names (`pg-billing-eu`, `mysql-ledger-eu`), tables (`invoices`, `ledger_rows`), PIDs (`4821`), tenant IDs (`tnt_kestrel_01`), ticket IDs (`CASE-2026-4510`), and query traces are 100% synthetic. Never run `EXPLAIN ANALYZE` on mutating DML (`INSERT`/`UPDATE`/`DELETE`) against production for this exercise; a rollback does not undo every possible side effect. Use a disposable database, never run plain `CREATE INDEX` on hot PostgreSQL tables without `CONCURRENTLY`, and never concatenate untrusted input into SQL strings.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Separate database incidents across relational vs. NoSQL models, ACID MVCC isolation levels (PostgreSQL `Read Committed` vs. InnoDB `Repeatable Read`), DDL/row locking, query plans, vacuum bloat, and connection pooling.
2. **Collect and verify:** Read non-destructive diagnostic views (`pg_locks`, `pg_stat_activity`, `pg_stat_statements`, plain `EXPLAIN`, `SHOW ENGINE INNODB STATUS`, and SQLite `EXPLAIN QUERY PLAN`) without mutating production rows or needing host OS SSH.
3. **Discriminate and isolate:** Diagnose blocking `CREATE INDEX` `SHARE` locks, `30 × 40 = 1,200` HikariCP connection fan-out (`Too many connections`), wrong leftmost-prefix index `(created_at, tenant_id)` + `OFFSET 25000` scans, `16`-hour `idle in transaction` autovacuum bloat (PID `4821`), and opposite-order InnoDB deadlocks.
4. **Act, escalate, and communicate:** Execute safe interventions (`pg_cancel_backend`, `CREATE INDEX CONCURRENTLY`, PgBouncer `transaction` pooling, keyset pagination, and OWASP parameterised SQL) while rejecting dangerous AI SQL shortcuts.

---

## Synthetic Diagnostic Bundle (`CASE-2026-4510`, Kestrel Workbooks)

Inspect all five synthetic artefacts below and complete Parts 1–5 before opening [worked solutions](answers.md).

### Artefact 1: Frozen Billing Writes (`pg-billing-eu`, `pg_locks`)

At `15:10 UTC`, all `INSERT`/`UPDATE` writes to `invoices` on `pg-billing-eu` (PostgreSQL 19) froze immediately after a developer ran `CREATE INDEX idx_invoices_created ON invoices (created_at);`:

```text
# SELECT pid, mode, granted, state, left(query, 65) FROM pg_locks JOIN pg_stat_activity USING (pid) WHERE relation = 'invoices'::regclass;
pid  | mode          | granted | state  | query
-----+---------------+---------+--------+------------------------------------------------------------
9104 | ShareLock     | true    | active | CREATE INDEX idx_invoices_created ON invoices (created_at);
9211 | RowExclusive  | false   | active | INSERT INTO invoices (tenant_id, created_at, amount_cents) ...
9218 | RowExclusive  | false   | active | UPDATE invoices SET status = 'paid' WHERE id = $1
```

### Artefact 2: Connection Exhaustion (`30 × 40 = 1,200` Connections)

After scaling Kestrel's `billing-api` Deployment from `4` to `30` Kubernetes pods; each configured with HikariCP `maximumPoolSize = 40` connecting directly to the database (bypassing PgBouncer); new pods throw `Too many connections` / pool-acquisition timeouts (`30 × 40 = 1,200` direct connections!).

### Artefact 3: `14`-Second Deep Pagination (`OFFSET 25000`) & Wrong Composite Index Order

Fetching page `500` of a tenant's invoices takes `14` seconds even though a composite index `idx_created_tenant` exists on `(created_at, tenant_id)`:

```text
# EXPLAIN (read-only!) SELECT id, created_at FROM invoices WHERE tenant_id = $1 ORDER BY created_at DESC, id DESC OFFSET 25000 LIMIT 50;
Limit  (cost=48210.40..48306.82 rows=50 width=16)
  ->  Sort  (cost=47960.12..48410.55 rows=180172 width=16)
        Sort Key: created_at DESC, id DESC
        ->  Seq Scan on invoices  (cost=0.00..41200.00 rows=180172 width=16)
              Filter: (tenant_id = 'tnt_kestrel_01'::text)
```

### Artefact 4: `16`-Hour `idle in transaction` Bloat (PID `4821`) & InnoDB Deadlock (`mysql-ledger-eu`)

1. **`pg-billing-eu` bloat:** Storage grew `45%` overnight with flat row counts. `pg_stat_activity` shows:
   ```text
   pid: 4821 | state: idle in transaction | xact_start: 16 hours ago | query: SELECT sum(amount_cents) FROM invoices;
   ```
2. **`mysql-ledger-eu` (MySQL 8.4 InnoDB) deadlock:** `SHOW ENGINE INNODB STATUS` (`LATEST DETECTED DEADLOCK`) shows Transaction 1 holds an exclusive row lock on `ledger_rows.id = 101` and waits for `205`, while Transaction 2 holds `205` and waits for `101` (InnoDB aborts one victim transaction).

### Artefact 5: Flawed AI Database Recommendation (`CASE-2026-4510`)

> *"Fix `CASE-2026-4510` fast: run `EXPLAIN ANALYZE DELETE FROM invoices WHERE status = 'draft';` directly on `pg-billing-eu` to inspect delete speed; fix `Too many connections` by setting `max_connections = 5000` and HikariCP `maximumPoolSize = 150` per pod; rebuild the index during business hours using plain `CREATE INDEX`; and interpolate `f"WHERE tenant_id = '{tenant_id}'"` directly into SQL for faster search parsing."*

---

## Part 1: Blocking DDL Locks & Safe Intervention (Artefact 1)

1. **Why writes froze:** Using Artefact 1's `pg_locks` capture, explain why `CREATE INDEX` without **`CONCURRENTLY`** blocked every `INSERT`/`UPDATE` on `invoices` (`ShareLock` vs. `RowExclusive`), and distinguish **`pg_cancel_backend(9104)`** from **`pg_terminate_backend(9104)`** (including rollback I/O risk on long write transactions).
2. **Non-blocking index build:** Write the exact PostgreSQL command to create the composite index cleanly online (`CREATE INDEX CONCURRENTLY`) and note two operational rules (cannot run inside a transaction block; drop/rebuild if a failed build leaves an `INVALID` index).

---

## Part 2: Connection Fan-Out, HikariCP & PgBouncer Pooling (Artefact 2)

1. **Pool sizing & fan-out math:** Explain why `30 × 40 = 1,200` direct connections causes `Too many connections` and degrades throughput via CPU/RAM thrashing, and explain **HikariCP's** counterintuitive pool-sizing rule (why smaller pools outperform giant pools).
2. **PgBouncer pooling modes:** Contrast **PgBouncer** **`session`**, **`transaction`**, and **`statement`** pooling modes and identify which mode best multiplexes stateless microservices on `pg-billing-eu`.

---

## Part 3: Leftmost-Prefix Indexes, Covering Scans & Keyset Pagination (Artefact 3)

1. **Why `(created_at, tenant_id)` forced a `Seq Scan`:** Explain the B-Tree **leftmost-prefix rule**, write the properly ordered composite covering index for `WHERE tenant_id = $1 ORDER BY created_at DESC, id DESC`, and explain how `INCLUDE` / covering indexes enable **`Index Only Scan`**.
2. **Keyset pagination & safe `EXPLAIN ANALYZE`:** Explain why `OFFSET 25000` degrades linearly (and skips/duplicates rows under live writes), rewrite the query using **keyset / cursor pagination**, and explain why `EXPLAIN ANALYZE` executes its statement. Use plain `EXPLAIN` for non-executing analysis and use a disposable database for execution tests; a transaction rollback is not a universal safety guarantee.

---

## Part 4: MVCC Isolation, `VACUUM` Bloat, InnoDB Deadlocks & Data Models (Artefact 4)

1. **Autovacuum bloat & MVCC isolation:** Explain why PID `4821` stuck **`idle in transaction`** for `16` hours prevents PostgreSQL **`VACUUM` / autovacuum** from reclaiming dead tuples (and threatens transaction-ID wraparound), and contrast PostgreSQL's default **`Read Committed`** against MySQL InnoDB's default **`Repeatable Read`** (with gap/next-key locks).
2. **Deadlocks, observability & NoSQL scope:** Explain how to fix the opposite-order `ledger_rows` (`101`/`205`) deadlock shown in **`SHOW ENGINE INNODB STATUS`**, name the PostgreSQL view that ranks top slow SQL patterns (**`pg_stat_statements`**), and briefly contrast relational OLTP against the five **NoSQL** families (key-value, document, graph, in-memory, search).

---

## Part 5: Auditing the Flawed AI Advice & Customer Reply (Artefact 5)

1. Identify **all four** severe data-loss, availability, or security errors inside Artefact 5's AI recommendation (citing **OWASP SQL Injection Prevention** for string interpolation).
2. Draft a concise (4–5 sentence) blame-free reply to **Kestrel Workbooks** for `CASE-2026-4510` covering cancelling the blocking `CREATE INDEX` + `CONCURRENTLY` rebuild, PgBouncer `transaction` pooling + HikariCP sizing, keyset pagination + parameterised SQL, and clearing PID `4821` + deterministic lock ordering on `mysql-ledger-eu`.

---

## Part 6 (Local Live Track): Real Python 3 Stdlib `sqlite3` `EXPLAIN QUERY PLAN`, Keyset-vs-`OFFSET` & SQL-Safety Harness (`[TESTED-LOCAL]`)

Run the `$0` offline Python 3 script below (uses Python's built-in **`sqlite3`** engine against `30,000` in-memory rows; zero external services!) to verify live: (1) wrong index order `(created_at, tenant_id)` forcing `SCAN invoices` vs. right order `(tenant_id, created_at DESC, id DESC)` achieving `SEARCH invoices USING COVERING INDEX`, (2) `OFFSET 25000` vs. keyset pagination returning identical rows faster, (3) SQL injection string concatenation leaking all `30,000` rows vs. parameterised `?` returning `0`, and (4) HikariCP fan-out (`1,200` → `40`) + DDL/`EXPLAIN ANALYZE` safety linting:

> **Important:** The SQL-safety linter below demonstrates simple pattern checks only. Its transaction-wrapper example is not permission to execute mutating statements against production. A linter pass is not a safety guarantee.

```python
#!/usr/bin/env python3
"""Optional local Python 3 stdlib sqlite3 EXPLAIN QUERY PLAN, keyset-vs-OFFSET & SQL safety harness ($0, offline).
Runs real SQLite in-memory queries to verify:
  1. Leftmost-prefix composite index trap: (created_at, tenant_id) forces full SCAN for WHERE tenant_id = ?
     vs. properly ordered (tenant_id, created_at, id) achieving SEARCH ... USING COVERING INDEX
  2. Keyset (cursor) pagination returning exact same deep page as OFFSET without scanning 25,000 discarded rows
  3. OWASP SQL injection demonstration: string concatenation leaks all tenants vs. parameterised ? binding returning 0 rows
  4. HikariCP x replica connection fan-out (30 x 40 = 1,200) vs. PgBouncer transaction-pooled budget + DDL safety lint
"""
import re
import sqlite3
import time


def explain_plan(conn: sqlite3.Connection, sql: str, params=()):
    rows = conn.execute(f"EXPLAIN QUERY PLAN {sql}", params).fetchall()
    return " | ".join(r[3] for r in rows)


def audit_sql_safety(sql_stmt: str):
    findings = []
    s = sql_stmt.strip()
    if re.search(r"EXPLAIN\s+ANALYZE\s+(DELETE|UPDATE|INSERT)\b", s, re.I) and "ROLLBACK" not in s.upper():
        findings.append("CRITICAL_UNGUARDED_EXPLAIN_ANALYZE_DML")
    if re.search(r"^CREATE\s+INDEX\b", s, re.I) and "CONCURRENTLY" not in s.upper():
        findings.append("HIGH_BLOCKING_CREATE_INDEX_MISSING_CONCURRENTLY")
    if re.search(r"f[\"'].*SELECT.*\{.+\}", s, re.I):
        findings.append("CRITICAL_SQL_INJECTION_STRING_INTERPOLATION")
    return findings


def main():
    conn = sqlite3.connect(":memory:")
    conn.execute("CREATE TABLE invoices (id INTEGER PRIMARY KEY, tenant_id TEXT NOT NULL, created_at INTEGER NOT NULL, amount_cents INTEGER NOT NULL)")
    # Populate 30,000 synthetic rows across 3 tenants (tnt_kestrel_01 has 26,000 rows)
    rows = []
    for i in range(1, 26001):
        rows.append((i, "tnt_kestrel_01", 1765000000 + i, 5000 + (i % 900)))
    for i in range(26001, 30001):
        rows.append((i, "tnt_other_02", 1765000000 + i, 1200))
    conn.executemany("INSERT INTO invoices VALUES (?, ?, ?, ?)", rows)

    # 1. Wrong leftmost-prefix composite index (created_at, tenant_id) -> cannot seek WHERE tenant_id = ?
    conn.execute("CREATE INDEX idx_wrong_order ON invoices (created_at, tenant_id)")
    q_filter = "SELECT id, created_at FROM invoices WHERE tenant_id = ? ORDER BY created_at DESC, id DESC LIMIT 50"
    plan_wrong = explain_plan(conn, q_filter, ("tnt_kestrel_01",))
    assert "SCAN invoices" in plan_wrong, f"Expected full SCAN with wrong index order, got: {plan_wrong}"

    # 2. Properly ordered covering index (tenant_id, created_at DESC, id DESC) -> USING COVERING INDEX
    conn.execute("DROP INDEX idx_wrong_order")
    conn.execute("CREATE INDEX idx_right_covering ON invoices (tenant_id, created_at DESC, id DESC)")
    plan_right = explain_plan(conn, q_filter, ("tnt_kestrel_01",))
    assert "SEARCH invoices USING COVERING INDEX idx_right_covering" in plan_right, f"Expected covering index search, got: {plan_right}"

    # 3. Deep OFFSET 25000 vs. keyset pagination equivalence & speed check
    t0 = time.perf_counter()
    offset_page = conn.execute(
        "SELECT id, created_at FROM invoices WHERE tenant_id = ? ORDER BY created_at DESC, id DESC LIMIT 50 OFFSET 25000",
        ("tnt_kestrel_01",),
    ).fetchall()
    dt_offset = time.perf_counter() - t0

    # Cursor from the row immediately preceding row 25,001 in descending order (row id=1001, created_at=1765001001)
    cursor_ts, cursor_id = 1765001001, 1001
    t1 = time.perf_counter()
    keyset_page = conn.execute(
        "SELECT id, created_at FROM invoices WHERE tenant_id = ? AND (created_at < ? OR (created_at = ? AND id < ?)) ORDER BY created_at DESC, id DESC LIMIT 50",
        ("tnt_kestrel_01", cursor_ts, cursor_ts, cursor_id),
    ).fetchall()
    dt_keyset = time.perf_counter() - t1
    assert offset_page == keyset_page and len(keyset_page) == 50

    # 4. OWASP SQLi: string concatenation vs. parameterised query
    evil_input = "' OR '1'='1"
    leaked = conn.execute(f"SELECT COUNT(*) FROM invoices WHERE tenant_id = '{evil_input}'").fetchone()[0]
    safe = conn.execute("SELECT COUNT(*) FROM invoices WHERE tenant_id = ?", (evil_input,)).fetchone()[0]
    assert leaked == 30000 and safe == 0

    # 5. HikariCP connection fan-out & DDL / EXPLAIN ANALYZE safety linter
    pods, hikari_before, hikari_after, pgbouncer_server_pool = 30, 40, 10, 40
    assert pods * hikari_before == 1200
    assert pods * hikari_after == 300 and pgbouncer_server_pool == 40
    assert audit_sql_safety("EXPLAIN ANALYZE DELETE FROM invoices WHERE id = 1;") == ["CRITICAL_UNGUARDED_EXPLAIN_ANALYZE_DML"]
    assert audit_sql_safety("BEGIN; EXPLAIN ANALYZE DELETE FROM invoices WHERE id = 1; ROLLBACK;") == []
    assert audit_sql_safety("CREATE INDEX idx_inv ON invoices (tenant_id);") == ["HIGH_BLOCKING_CREATE_INDEX_MISSING_CONCURRENTLY"]
    assert audit_sql_safety("CREATE INDEX CONCURRENTLY idx_inv ON invoices (tenant_id);") == []
    assert audit_sql_safety('f"SELECT * FROM invoices WHERE tenant_id = \'{tid}\'"') == ["CRITICAL_SQL_INJECTION_STRING_INTERPOLATION"]

    conn.close()
    print(f"SQLITE_DB_HARNESS: PASS (SCAN->COVERING INDEX, keyset==OFFSET [{dt_keyset*1000:.2f}ms vs {dt_offset*1000:.2f}ms], SQLi 30000->0, fan-out 1200->40)")


if __name__ == "__main__":
    main()
```

---

## Part 7: Self-Verification and Cleanup

1. Compare your answers, SQL queries, index ordering, and customer reply against [worked solutions](answers.md).
2. **Cleanup:** Parts 1–5 are offline `[SYNTHETIC-ARTIFACT]` exercises and Part 6 runs strictly in a `:memory:` SQLite database closed on exit; no teardown is required.
