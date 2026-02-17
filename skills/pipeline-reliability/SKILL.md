---
name: pipeline-reliability  
description: Reliability patterns for data pipelines: idempotency, dedup, retries, backfills, schema evolution, exactly-once illusions, and operational readiness.
---

# Pipeline Reliability (DE/SA)

This skill is about making pipelines **boring and trustworthy**.

If a pipeline can’t be rerun safely, it’s not production-grade.

---

## Reliability Contract (What “Good” Means)

A reliable pipeline should satisfy:
- Deterministic results for the same input window
- Safe reruns (idempotent)
- Backfillable (replay historical ranges)
- Observable (you know it’s broken before users do)
- Recoverable (clear rollback / fix-forward path)

---

## Idempotency Patterns

### 1) Idempotent Writes (preferred)
Choose one:
- MERGE/UPSERT into target using stable primary key
- Insert into staging + swap/overwrite partition

### 2) Exactly-once Reality Check
“Exactly once” is marketing.
Your real goal:
- At-least-once ingestion + idempotent sink

### 3) Deterministic Dedup
- Use stable keys
- Define tie-breaker rules (latest updated_at, highest version, etc.)

---

## Retry, Backoff, and Failure Policy

### Retryable vs Non-retryable
Retryable:
- network timeouts
- 429
- 5xx

Non-retryable:
- schema/contract violations
- auth failures (usually)
- 4xx validation errors

### Backoff
- exponential backoff + jitter
- respect Retry-After

### Escalation
- after N retries: fail fast + alert + preserve context

---

## Checkpointing / Watermarks

### Durable State
Persist checkpoint state in a durable store:
- table (recommended)
- key-value store
- file in a controlled bucket

### Overlap Window
Always process with overlap (e.g., last 30 minutes) to handle late arrivals.
Then dedup deterministically.

---

## Backfills and Reprocessing

### Two Backfill Types
1) Source replay (re-fetch API/events)
2) Transform replay (recompute clean/serve from raw)

Preferred strategy:
- store raw immutably
- make transforms replayable

### Backfill Playbook (must exist)
- parameters: start_date, end_date
- safety: limited concurrency
- validation: row counts, checksums, key metrics
- communication: announce impact to consumers

---

## Schema Evolution

### Treat Schema Changes as Breaking by Default
- Additive changes: usually safe
- Rename/drop/type change: breaking

### Tactics
- versioned tables/views
- “contract tests” (dbt tests, schema checks)
- deprecation windows

---

## Data Quality as Reliability

Reliability without DQ is fake.
Minimum gates for critical datasets:
- freshness
- volume anomaly
- null constraints
- uniqueness
- referential integrity (where possible)

---

## Observability Requirements

### Job-level
- duration
- retries
- error category
- processed record counts

### Dataset-level
- freshness timestamp
- completeness metrics
- dedup rate
- anomaly signals

Every alert should map to:
- a runbook step
- an owner
- a clear action

---

## Release Safety

Before changing production pipelines:
- run in shadow mode on a small window
- compare outputs (diff checks)
- staged rollout
- rollback plan

---

## Anti-Patterns (Things That Will Burn You)

- “Just rerun it” without idempotency
- No raw landing, only final tables
- Silent exception handling
- Schema changes without consumer notice
- Full refresh in prod with no cost/impact model

---

**Remember**:
In data systems, bugs ship as facts.
Your job is to make the truth reproducible.
