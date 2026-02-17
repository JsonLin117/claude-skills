# Observability & Runbooks (DE/SA)

This skill defines how to make pipelines **observable** and **operable**.

A pipeline is not “done” when it runs once.
It’s done when you can:
- detect failures fast
- diagnose quickly
- recover safely

If you can’t operate it, you don’t own it.

---

## Observability = 3 Pillars (for Data)

1) **Metrics** (numbers)
- volumes, latencies, error rates

2) **Logs** (context)
- what happened, where, why

3) **Traces** (flow)
- which step caused the downstream issue

You don’t need fancy tracing to start.
Metrics + structured logs get you 80%.

---

## Minimum Metrics (Production Ticket)

### Job-level metrics
Emit per run:
- run_id
- start/end time, duration
- status (success/fail)
- retries count
- error_category

### Data-level metrics
Emit per dataset output:
- records_read / records_written
- distinct_key_count
- null_rate on key fields
- dedup_rate
- max(updated_at) (freshness signal)

### Cost signals (warehouse)
Track:
- bytes scanned
- slots/credits used (if available)

---

## Logging Patterns (Structured)

Every log entry should include:
- run_id
- job/dag_id
- task_name
- dataset_name
- partition/window (date range)
- source system

Never log:
- secrets
- raw PII payloads

Log payloads only as:
- counts
- hashes
- masked identifiers

---

## Alerting Principles

1) Alerts must be actionable
- if you can’t act, don’t alert

2) Avoid alert storms
- dedup repeated failures
- alert on symptoms + root causes

3) Use SLO thinking
- freshness SLA broken
- volume anomaly
- repeated task failures

---

## Standard Alerts (Recommended)

### Pipeline failed
- any critical DAG/job failure

### Freshness SLA breach
- dataset stale beyond threshold

### Volume anomaly
- rowcount deviates beyond bounds

### Duplicate spike
- dedup_rate suddenly increases

### Cost anomaly
- bytes scanned or credits spikes

---

## Runbooks (Must Exist)

Every alert must map to a runbook.

Runbook answers:
- What does this alert mean?
- Impacted datasets/consumers?
- Immediate mitigation (stop/rollback/backfill)?
- Root cause investigation steps
- Fix-forward steps
- Validation steps
- Communication template

---

## Runbook Template

Runbook: <Alert Name>

1) Summary
- What broke and why it matters

2) Impact
- Which datasets
- Which consumers (dashboards, downstream jobs)

3) Immediate Actions
- Stop/disable job?
- Rollback?
- Notify stakeholders?

4) Diagnose
- Check last successful run
- Compare input/output metrics
- Review logs by run_id
- Identify failing task

5) Fix
- Common causes + fixes

6) Recover
- Rerun safely (idempotent)
- Backfill range

7) Validate
- DQ tests
- freshness updated
- reconciliation checks

8) Prevent
- add guardrails/tests/alerts

---

## Airflow-Specific Patterns

- Use task retries + exponential backoff
- Use clear task names
- Emit XCom only for small metadata
- Don’t compute heavy work at DAG import
- Tag DAGs by domain + owner

---

## Power Automate Observability

Power Automate is easy to build and easy to lose track of.
Minimum requirements:
- log every action: file name, source email, destination path
- include correlation id (date + sender + subject hash)
- handle duplicates (same email attachment reprocessed)
- store failures in a retry queue or a “dead letter” folder

---

## Anti-Patterns

- Alerts with no runbook
- Logging full payloads (PII leak)
- No run_id / no correlation ID
- “Just rerun” without idempotency
- No owner listed on critical pipelines

---

Remember:
Observability is how you buy sleep.
Runbooks are how you stop being the only person who can fix it.