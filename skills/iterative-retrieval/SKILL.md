---
name: iterative-retrieval-de
description: Progressive context refinement pattern tailored for Data Engineering repos (SQL + Python + Spark + Automation). Helps agents find the right DAGs, models, schemas, and runbooks without overloading context.
---

# Iterative Retrieval Pattern (DE/SA)

This skill solves the **context discovery problem** in real-world data engineering codebases.

Data repos are messy:
- SQL + Python + Spark mixed together
- Orchestration in Airflow or scripts
- Business logic hidden in dbt models
- Automation flows outside code (Power Automate)

Agents don’t know what context matters until they start.

Iterative retrieval avoids:
- dumping the whole repo into context
- guessing wrong files
- missing critical operational docs

---

## The DE Context Problem

Subagents usually lack:
- where ingestion starts (scheduler/DAG/script)
- what the dataset grain is
- what keys define idempotency
- which SQL model produces the table
- what the backfill/runbook says

Standard failure mode:
"I fixed the SQL" → pipeline still breaks in orchestration.

---

## The Solution: 4-Phase Iterative Retrieval

Repeat up to **3 cycles**:

1. DISPATCH (broad)
2. EVALUATE (relevance + gaps)
3. REFINE (better query)
4. LOOP (stop when sufficient)

---

## Phase 1: DISPATCH (Broad Search)

Start with repo-aware patterns:

### Default DE Search Paths
- `dags/**` (Airflow)
- `pipelines/**`, `jobs/**`
- `models/**`, `macros/**`, `tests/**` (dbt)
- `sql/**`, `spark_sql/**`
- `src/**`, `lib/**` (Python utilities)
- `configs/**`, `schemas/**`
- `scripts/**` (automation helpers)
- `docs/**` (runbooks, contracts)

### Default Keywords by Task Type

**API ingestion**
- pagination, cursor, watermark, retry-after, rate limit

**Warehouse modeling**
- merge, upsert, incremental, partition, dedup

**Spark/PySpark jobs**
- sparkSession, write.format, checkpoint, repartition

**Automation workflows**
- outlook, attachment, sharepoint, sap, power automate

**Reliability/ops**
- backfill, run_id, SLA, alert, dead letter

---

## Phase 2: EVALUATE (Score + Missing Context)

Score each candidate file:

- High (0.8–1.0): Directly implements the pipeline/task
- Medium (0.5–0.7): Contains shared patterns or schema contracts
- Low (0.2–0.4): Related but not critical
- None (0–0.2): Exclude

Also extract gaps:
- missing schema definition
- missing orchestration entrypoint
- missing dedup key
- missing consumer contract

---

## Phase 3: REFINE (Use Repo Terminology)

Update search criteria based on what you found.

Refinement rules:

- Add discovered dataset names (`orders_clean`, `mrp_report`)
- Add business terms (cutoff, snapshot, fiscal week)
- Add orchestration IDs (DAG name, job name)
- Exclude irrelevant folders (frontend/, experiments/)

Focus on:
- grain + keys
- ingestion boundary
- downstream consumers

---

## Phase 4: LOOP (Stop at Good Enough)

Stop when you have:

- 2–4 high relevance files
- no critical gaps remaining
- clear execution entrypoint

Max 3 cycles.
More cycles = diminishing returns.

---

## Practical DE Examples

### Example 1: Fix Duplicate Loads

Task: "Pipeline creates duplicates in warehouse"

Cycle 1:
- Search: merge, upsert, dedup
- Found: `models/orders_clean.sql` (0.9)

Cycle 2:
- Add: primary_key, unique
- Found: `tests/orders_unique.yml` (0.85)

Cycle 3:
- Add: watermark overlap
- Found: `dags/orders_ingestion.py` (0.8)

Result:
- clean model + test + DAG entrypoint

---

### Example 2: API Batch Ingestion Failure

Task: "429 errors from vendor API"

Cycle 1:
- Search: requests.get, pagination
- Found: `scripts/vendor_fetch.py` (0.9)

Cycle 2:
- Add: Retry-After, backoff
- Found: `lib/http_client.py` (0.8)

Cycle 3:
- Add: watermark checkpoint
- Found: `configs/ingestion_state.yaml` (0.75)

Result:
- fetcher + retry policy + state store

---

### Example 3: Spark Job Cost Explosion

Task: "Spark job suddenly 10x slower"

Cycle 1:
- Search: repartition, join
- Found: `jobs/customer_enrichment.py` (0.9)

Cycle 2:
- Add: broadcast, skew
- Found: `docs/performance.md` (0.7)

Stop.

---

## Agent Prompt Integration

When retrieving context:

1. Start broad across SQL + Python + Spark paths
2. Score relevance and identify missing pieces
3. Refine using discovered dataset/job terminology
4. Stop after 2–4 core files
5. Always include orchestration + schema context

---

## Best Practices (DE Edition)

- Always retrieve the DAG/job entrypoint, not just SQL
- Always retrieve schema + key definitions
- Always retrieve tests/runbooks if present
- Prefer 3 strong files over 15 weak ones

---

Remember:
In data engineering, the bug is rarely in one file.
The failure is usually at the boundary: ingestion → transform → load → ops.
Iterative retrieval finds the boundaries fast.

