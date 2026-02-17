---
name: warehouse-sql-patterns
description: Practical SQL and modeling patterns for cloud data warehouses and lakehouses: partitioning, incremental loads, MERGE/UPSERT, cost control, performance, and correctness.
---

# Warehouse SQL Patterns (DE/SA)

This skill captures patterns that keep warehouse SQL:
- correct (no silent fanout)
- fast (partition pruning)
- cheap (avoid full scans)
- maintainable (clear models + contracts)

Applies to Snowflake/BigQuery/Redshift/Synapse and lakehouse engines (Spark/Databricks).

---

## Core Rules (Non-Negotiable)

1) Never SELECT * in production transforms
- select only needed columns
- protects you from schema drift and cost blowups

2) Always define keys
- primary key (business or surrogate)
- dedup key + tie-breaker

3) Joins are guilty until proven innocent
- assume fanout until you prove cardinality

4) Partition and filter like you pay the bill (you do)
- every large query must have a partition filter or clustering benefit

---

## Partitioning / Clustering / Sorting

### Pick a partition key that matches access patterns
Common choices:
- event_date
- ingestion_date
- updated_at bucketed to date

Guideline:
- Partition by time for append-heavy datasets
- Cluster/sort by high-cardinality filters (customer_id, account_id)

### Anti-patterns
- Partition on user_id (too many partitions)
- Partition on rarely-used columns

---

## Incremental Modeling Patterns

### 1) Append-only + Late Arrivals
Pattern:
- process last N days every run (overlap)
- dedup deterministically

### 2) MERGE/UPSERT (idempotent)
Use when records can update.

Rules:
- match on stable key
- update only changed columns if possible
- track updated_at and load_ts

### 3) Staging + Swap (partition overwrite)
Use when recomputing partitions is simpler than MERGE.

Pattern:
- build staging partition
- validate
- swap/overwrite target partition

---

## Join Safety Patterns (Prevent Fanout)

### Cardinality checks
- Ensure dimension keys are unique
- Pre-aggregate fact tables before joining to another fact

### Fanout detection
Signs you did it wrong:
- rowcount explodes
- sums inflate
- duplicates appear on primary key

Mitigations:
- dedup dimension first (QUALIFY ROW_NUMBER)
- join on correct grain
- aggregate before join

---

## Cost Control Patterns

### Always constrain large tables
- filter on partition key
- use selective predicates early

### Prefer semi-joins for filtering
- EXISTS instead of JOIN when you only need membership

### Avoid repeated scans
- materialize expensive intermediate results
- use incremental models

### Watch cross joins and unbounded explode
- require explicit justification

---

## Correctness Patterns

### Deterministic Dedup
- define ordering
- keep the latest version

### Null and type handling
- coalesce carefully (don’t hide missing data)
- explicit casts

### Timezone correctness
- store timestamps in UTC
- derive local time in serving layer

---

## Testing & Guardrails (dbt-friendly)

Minimum tests for critical models:
- unique + not_null on keys
- accepted_values on enums
- relationships for foreign keys
- freshness on sources

Add “tripwires”:
- rowcount bounds
- sum/metric bounds (no sudden 10x without alert)

---

## Recommended SQL Templates

### Dedup dimension table
- Use ROW_NUMBER over business key ordered by updated_at desc

### Incremental overlap window
- filter: event_date >= current_date - N
- then dedup

### Safe merge columns
- update changed fields + updated_at
- insert new

---

## Anti-Patterns (Hard Block)

- Full refresh on huge tables without cost model
- No partition filters on large scans
- Joining fact-to-fact without pre-aggregation
- SELECT * into downstream mart
- Implicit timezone conversions
- Silent truncation or rounding of money/metrics

---

Remember:
Warehouse SQL is production software.
If you can’t explain the grain, keys, and filters, you don’t understand the query.