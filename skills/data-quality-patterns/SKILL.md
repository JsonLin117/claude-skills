# Data Quality Patterns (DE/SA)

This skill defines how to ensure datasets are **trustworthy**, not just “successfully loaded”.

In production:
- wrong data is worse than no data
- quality is a system feature, not an afterthought

---

## Core Mindset

1) Pipelines move data
2) Data Quality protects truth
3) Trust is earned through checks + contracts

If you can’t prove correctness, you don’t own the dataset.

---

## Data Quality Dimensions

Every critical dataset should be evaluated on:

- **Freshness**: is it up to date?
- **Completeness**: did we get all records?
- **Uniqueness**: are there duplicates?
- **Validity**: do values make sense?
- **Consistency**: does it match other sources?
- **Accuracy**: is it factually correct?

---

## Minimum Quality Gates (Production Ticket)

For any table used in reporting or downstream decisions:

### 1) Freshness Gate
- dataset must update within SLA window

Example:
- Orders table must be < 2 hours stale

### 2) Volume Gate
- row counts should not suddenly drop to 0
- detect spikes or collapses

### 3) Null Gate
- primary keys must never be null

### 4) Uniqueness Gate
- business keys must be unique

### 5) Business Rule Gate
- revenue cannot be negative
- status must be in allowed values

---

## Practical Implementation Patterns

### dbt Tests (Recommended)

- not_null
- unique
- accepted_values
- relationships
- freshness

Add custom tests for business logic.

---

## Reconciliation Pattern (Source vs Warehouse)

Always compare:
- source API count
- raw landing count
- clean table count

Example:
- If API returned 10,000 records
- Raw has 10,000
- Clean has 9,200 → something is wrong

---

## Anomaly Detection (Lightweight)

Track metrics over time:

- rowcount
- distinct key count
- null percentage
- max(updated_at)

Alert when deviations exceed thresholds.

---

## Data Contracts

Treat datasets like APIs.

A dataset must declare:
- schema
- key
- grain
- SLA
- owner
- downstream consumers

Schema drift without notice is a breaking change.

---

## Quality Ownership

Every dataset must have:

- an owner
- a runbook
- a validation suite
- an escalation path

If nobody owns it, it will rot.

---

## Anti-Patterns

Hard block these:

- “Looks fine” validation
- No tests because “it’s just data”
- Silent null filling
- Full refresh without reconciliation
- Quality checks only after dashboards break

---

## Golden Rule

Data engineering is not about moving bytes.
It’s about producing reproducible truth.

If stakeholders can’t trust the dataset, the pipeline failed.
