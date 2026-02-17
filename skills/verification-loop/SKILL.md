---
name: verification-loop-de
description: Verification loop for Data Engineering repos (SQL + Python + PySpark) with pytest + sqlfluff. Designed for Azure DevOps CI/CD and safe production reruns.
---

# Verification Loop (DE)

A repeatable verification loop to prevent "looks fine" deploys that silently corrupt data.

Works for:
- SQL + Python batch pipelines
- PySpark/SparkSQL jobs
- incremental loads + backfills
- Azure DevOps pipelines

---

## When to Run

Run this loop:
- before any merge to main
- before any production run / backfill
- after changing SQL transformations, schemas, or ingestion logic

---

## Loop Overview

Order matters: catch cheap failures first.

1) Static checks (fast)
2) SQL lint (fast)
3) Unit tests (fast-ish)
4) Pipeline-level correctness checks (critical)
5) Spark smoke test (if applicable)
6) Secrets/PII scan (critical)
7) Report + decision

---

## 1) Static Checks (Python)

Recommended (pick what exists):

- ruff (lint)
- black (format check)
- mypy/pyright (optional)

Commands:

```bash
# lint
python -m ruff check .

# formatting
python -m black --check .

# optional typing
python -m mypy .
```

If you don't have ruff/black, add them later. Do not block delivery on tool migration.

---

## 2) SQL Lint (sqlfluff)

```bash
# lint all
sqlfluff lint .

# fix (local only, do not auto-fix in CI unless team agrees)
sqlfluff fix .
```

Rules of thumb:
- fail CI on lint errors
- allow warnings only if you document why

---

## 3) Unit Tests (pytest)

```bash
pytest -q

# or with coverage (optional)
pytest -q --maxfail=1 --disable-warnings
```

What to test in DE:
- parsing and normalization logic
- watermark calculation
- schema mapping
- retry/backoff logic (mocked)

Avoid fake "coverage targets" that don’t reduce data risk.

---

## 4) Data Correctness Checks (Critical)

These are the DE equivalent of E2E.

### Minimal gates (must pass)
- row count within expected bounds
- primary key uniqueness
- not-null constraints on business-critical columns
- incremental window sanity (watermark monotonic)

### How to implement
Pick ONE approach and standardize:

A) SQL assertions (simple)
- store queries under `checks/*.sql`
- each query returns 0 rows when PASS

B) pytest + DB connection (flexible)
- run SQL and assert thresholds

C) dbt tests (only if you already use dbt)

Example: uniqueness check (PASS = 0 rows)

```sql
-- checks/orders_pk_unique.sql
SELECT order_id
FROM analytics.orders
GROUP BY order_id
HAVING COUNT(*) > 1;
```

Example: freshness check

```sql
-- checks/orders_freshness.sql
SELECT 1
WHERE (SELECT MAX(ingested_at) FROM analytics.orders) < NOW() - INTERVAL '6 hours';
```

Interpretation:
- If this returns a row => FAIL (too stale)

---

## 5) Spark / PySpark Smoke Test (If Applicable)

Goal: prove the job runs on a small window.

Checklist:
- run a tiny window (e.g., last 1 hour/day)
- validate output schema
- validate counts not zero (unless expected)

Template command examples (adapt to your repo):

```bash
# Example: pass window via env
EXPORT START_DATE=2026-01-01
EXPORT END_DATE=2026-01-02
python jobs/run_spark_job.py --mode smoke
```

If your Spark runs on Databricks/EMR, do not force local execution.
Instead run a mocked unit test + a minimal remote job in staging.

---

## 6) Secrets + PII Scan (Critical)

### Secrets scan (cheap grep is better than nothing)

```bash
# common secret patterns
rg -n "(password\s*=|api[_-]?key|token\s*=|connection string|AccountKey=|SharedAccessKey=|BEGIN PRIVATE KEY)" .
```

### PII logging scan (also cheap)

```bash
# search for logging of sensitive fields
rg -n "(email|phone|ssn|national id|id_number|address)" .
```

Rules:
- Never log raw payloads for restricted datasets
- Never print auth headers
- Never store tokens in checkpoint tables

---

## 7) Verification Report (Required Output)

Produce a short report each time you run the loop.

```markdown
# Verification Loop Report (DE)

**Date:** YYYY-MM-DD
**Branch/Commit:** <ref>
**Scope:** <what changed>

## Results
- Static checks: PASS/FAIL
- SQL lint (sqlfluff): PASS/FAIL
- Unit tests (pytest): PASS/FAIL
- Data correctness gates: PASS/FAIL
- Spark smoke test: PASS/FAIL/N/A
- Secrets + PII scan: PASS/FAIL

## Notes
- Any waived checks (must include reason):
  - <check> waived because ...

## Decision
- ✅ Ready to merge/deploy
- ❌ Blocked (list blockers)
```

---

## Azure DevOps CI Mapping (Suggested)

Stages (keep simple):

1) validate
- ruff/black/mypy (if present)
- sqlfluff
- pytest

2) gates
- run checks/*.sql against staging DB
- secrets scan

3) deploy (only if needed)
- publish artifact
- deploy to Function App / AKS

Key rule:
- secrets only available in deploy stage (not build)

---

## Red Flags (Block Immediately)

- SQL uses string interpolation with external inputs
- backfill changes without reconciliation plan
- schema changes without migration plan
- pipeline can run with prod credentials from feature branches
- logs contain tokens or PII

---

Remember:
In DE, the most expensive bugs are the ones that "succeed".
Verification is how you stop silent failures.

