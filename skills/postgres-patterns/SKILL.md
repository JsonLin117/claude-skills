---
name: postgres-patterns-de
description: PostgreSQL patterns for Data Engineering use cases: metadata stores, internal services, and lightweight OLAP. Focus on correctness, performance, incremental loads, and operability.
---

# PostgreSQL Patterns (DE/SA)

This is a practical PostgreSQL skill for:
- internal services
- metadata stores (job runs, checkpoints, configs)
- lightweight OLAP / staging marts

Goal: correctness + predictable performance + operability.

---

## When to Use

- Designing schemas for pipeline metadata (runs, watermarks, locks)
- Writing incremental loads and UPSERT/MERGE logic
- Troubleshooting slow queries
- Handling concurrency (workers, backfills)
- Building small OLAP marts when a warehouse is overkill

---

## Core Principles

1) **Define keys and grain**
- every table needs a primary key
- analytics tables need a clear grain (e.g., day x customer)

2) **Design for idempotency**
- reruns should not duplicate or corrupt

3) **Index for your WHERE + JOIN**
- your ORDER BY and filter patterns should drive index design

4) **Prefer deterministic time windows**
- store `event_time` vs `ingested_at`
- support late-arriving data

---

## Data Types (DE-Oriented)

### IDs
- Use **bigint** for internal single-DB primary keys (fast, compact).
- Use **UUIDv7 / ULID** when IDs originate outside the DB, across systems, or need offline generation.
- Avoid random UUIDv4 as a clustering key for hot tables (poor locality).

### Timestamps
- Prefer `timestamptz` for anything time-related.
- Store both:
  - `event_time` (when it happened)
  - `ingested_at` (when you got it)

### Money / Metrics
- For currency: prefer **integer minor units** (cents) + currency code.
- For analytics metrics: `numeric` is safe; `double precision` is faster but beware rounding.

---

## Indexing Cheat Sheet

| Pattern | Index | Notes |
|---|---|---|
| `WHERE col = ?` | B-tree | default |
| `WHERE a = ? AND b > ?` | Composite `(a, b)` | equality then range |
| time range scans | BRIN | good for large append-only tables |
| jsonb containment `@>` | GIN | be careful with size |
| text search `tsv @@` | GIN | use tsvector column |

### Composite Index Order
```sql
-- equality columns first, then range
CREATE INDEX idx_orders_status_created ON orders (status, created_at);
```

### Partial Index (Huge win for “active” rows)
```sql
CREATE INDEX idx_users_email_active ON users (email)
WHERE deleted_at IS NULL;
```

### Covering Index (Avoid heap fetch)
```sql
CREATE INDEX idx_events_user_time ON events (user_id, event_time)
INCLUDE (event_type);
```

---

## Incremental Loads & Idempotency

### Pattern 1: Staging → Merge (Recommended)

1) load raw/staging for a window
2) dedup
3) upsert into target

```sql
-- staging table holds one ingestion window
CREATE TABLE IF NOT EXISTS staging_orders (
  source_id text,
  updated_at timestamptz,
  payload jsonb,
  ingested_at timestamptz default now()
);

-- idempotency: enforce uniqueness in staging for the window
CREATE UNIQUE INDEX IF NOT EXISTS uq_staging_orders
ON staging_orders (source_id, updated_at);
```

Upsert into target:
```sql
INSERT INTO orders (source_id, updated_at, payload, ingested_at)
SELECT source_id, updated_at, payload, max(ingested_at)
FROM staging_orders
GROUP BY source_id, updated_at, payload
ON CONFLICT (source_id)
DO UPDATE SET
  updated_at = EXCLUDED.updated_at,
  payload = EXCLUDED.payload,
  ingested_at = EXCLUDED.ingested_at
WHERE orders.updated_at IS NULL OR EXCLUDED.updated_at >= orders.updated_at;
```

Notes:
- The `WHERE` clause prevents older updates from overwriting newer rows.
- If your source is append-only, consider partitioning by date and avoid frequent updates.

### Pattern 2: Watermark Table (Metadata Store)

Store checkpoints per pipeline:
```sql
CREATE TABLE IF NOT EXISTS pipeline_watermarks (
  pipeline_id text PRIMARY KEY,
  watermark timestamptz NOT NULL,
  updated_at timestamptz NOT NULL default now()
);
```

Update watermark only after success:
```sql
UPDATE pipeline_watermarks
SET watermark = $new_watermark, updated_at = now()
WHERE pipeline_id = $pipeline_id;
```

---

## Concurrency Patterns

### Pattern: Worker Queue with SKIP LOCKED

Good for backfills, retries, and parallel ingestion.

```sql
UPDATE jobs
SET status = 'processing', started_at = now()
WHERE id = (
  SELECT id FROM jobs
  WHERE status = 'pending'
  ORDER BY created_at
  LIMIT 1
  FOR UPDATE SKIP LOCKED
)
RETURNING *;
```

### Pattern: Advisory Locks (Prevent Double-Run)

Use when you must ensure only one worker runs a pipeline section.

```sql
SELECT pg_try_advisory_lock(hashtext($pipeline_id));
-- run critical section
SELECT pg_advisory_unlock(hashtext($pipeline_id));
```

---

## Lightweight OLAP in Postgres

When Postgres is used for small OLAP marts:

### Partitioning
- Prefer **range partitioning by date** for append-only fact tables.

### BRIN indexes
- Great for large time-series tables with natural clustering.

### Pre-aggregation tables
- Create `daily_*` tables (day x dimension) to avoid expensive raw scans.

### Materialized Views (Careful)
- Useful, but refresh cost can be high.
- Prefer incremental pre-agg tables if refresh is frequent.

---

## Query Performance & Diagnostics

Enable:
```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
```

Slow query triage:
```sql
SELECT query, mean_exec_time, calls
FROM pg_stat_statements
WHERE mean_exec_time > 100
ORDER BY mean_exec_time DESC
LIMIT 20;
```

Bloat watch:
```sql
SELECT relname, n_dead_tup, last_vacuum, last_autovacuum
FROM pg_stat_user_tables
WHERE n_dead_tup > 10000
ORDER BY n_dead_tup DESC;
```

Explain with buffers:
```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT ...;
```

---

## Security (Internal Services)

- Use least-privilege roles per service.
- Separate read vs write roles if possible.
- Never embed credentials in scripts; use env/secret manager.
- Audit access for tables containing PII.

---

## Common Pitfalls

- OFFSET pagination on large tables (use cursor pagination)
- Missing indexes on foreign keys
- Over-indexing (write amplification)
- Random UUIDv4 PKs on hot write tables
- Using Postgres as a warehouse without partitioning / pre-agg

---

## How This Ties to Your Other Skills

- Use `data-quality-patterns` to define table-level gates (unique, freshness, reconciliation)
- Use `pipeline-reliability` to ensure reruns/backfills are safe
- Use `warehouse-sql-patterns` for modeling conventions when you outgrow Postgres OLAP
- Use `observability-runbooks` for alerts + runbooks when Postgres is the metadata store

