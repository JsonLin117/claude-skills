---
name: data-platform-patterns  
description: Core architecture patterns for data platforms, pipelines, automation workflows, and serving layers (Airflow/dbt/Spark + Power Automate integrations).

---

# Data Platform Patterns (DE/SA)

This skill defines practical patterns for building reliable, scalable data systems.

---

## Layered Architecture (Raw → Clean → Serve)

- Raw/Bronze: immutable source-aligned ingestion
- Clean/Silver: validated + standardized datasets
- Serve/Gold: business-ready marts, aggregates, APIs

Rule: never mix ingestion + business logic in one layer.

---

## Pipeline Reliability Patterns

### Idempotency
Pipelines must be safe to rerun.
- Use MERGE/UPSERT
- Deduplicate with stable keys

### Backfill Strategy
Always define:
- replay window
- historical recompute policy
- rollback plan

---

## Orchestration Patterns

### Airflow
- Keep DAG files lightweight (no heavy compute at import)
- Use retries + exponential backoff
- Separate extract / transform / load tasks

### Power Automate
- Use triggers for email/files
- Keep business rules explicit
- Log every automated action (auditability)

---

## dbt Patterns

- Treat models as contracts
- Add schema + freshness tests
- Use macros to remove duplicate SQL

---

## Data Quality Gates

Critical datasets require:
- freshness checks
- volume anomaly detection
- uniqueness + null constraints
- business rule validation

---

## Observability

Monitor both:
- Job health (runtime, retries)
- Dataset health (freshness, completeness)

Alerts must map to runbook actions.

---

## Security & Governance

- Secrets never committed
- PII never logged
- Least privilege IAM
- External APIs must not receive sensitive fields

---

## Automation + DevEx

- CI validates pipelines (dbt test, DAG parse)
- Docs + runbooks updated with every change
- Prefer boring, repeatable workflows over hero debugging

---

**Remember**:
Good data architecture makes operations boring.
Wrong data is worse than no data.
