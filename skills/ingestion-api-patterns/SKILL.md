---
name: ingestion-api-patterns  
description: Batch API ingestion best practices for data engineering: pagination, rate limits, retries, incremental loads, idempotent writes, and safe backfills.

---

# Ingestion API Patterns (Batch)

This skill is for DE workflows that **pull data from external APIs on a schedule** and load into a lake/warehouse.

Goal: reliable ingestion that is safe to rerun, cheap to operate, and easy to debug.

---

## Core Principles

1) Assume APIs are flaky
- Timeouts happen
- 429 rate limits happen
- Partial pages happen

2) Never trust "last_updated" blindly
- Timezones drift
- Late updates happen

3) Treat ingestion as replayable
- Store raw responses or raw tables
- Make writes idempotent

---

## Standard Batch Ingestion Flow

Source API → Fetch (pages) → Raw landing (immutable) → Normalize → Merge/Upsert → Serve

---

## Pagination Patterns

### Cursor-based (preferred)
- Use `next_cursor` / `page_token`
- Persist cursor state per job run

### Offset-based (riskier)
- Can drift when data changes during paging
- Mitigate by using stable ordering + time window

---

## Rate Limit & Retry Patterns

### Retry policy
- Retry only on retryable codes: 429, 500-503, network timeouts
- Use exponential backoff + jitter
- Respect `Retry-After` header

### Circuit breaker
- If repeated failures, stop early and alert
- Don’t brute-force an API into banning you

---

## Incremental Load Patterns

### Watermark
Maintain a durable watermark:
- `updated_at >= watermark` with overlap window (e.g., 5–30 min)
- Always allow overlap to handle late updates

### Snapshot windows
For unstable APIs:
- pull by day/hour partitions
- reconcile duplicates downstream

---

## Idempotent Write Patterns (Most Important)

Pick ONE primary key strategy:

### Natural key
- Use source `id` if stable

### Composite key
- (source_id, updated_at) for versioned records

### Hash key
- Hash of canonical payload for change detection

Write strategy:
- Land raw first
- Normalize
- Merge/Upsert into clean table

Rule:
- A rerun must not create duplicates.

---

## Backfill & Replay

Always define:
- how to re-run last N days
- how to recompute clean tables from raw
- how to rollback if logic changes

Practical approach:
- Partition raw by ingestion_date
- Partition clean by event_date/updated_at

---

## Observability Requirements

At minimum emit:
- request count, success rate
- latency per endpoint
- pages fetched
- records written
- dedup rate
- watermark advanced? (yes/no)

Include a `run_id` and `source_request_id` in logs.

---

## Failure Mode Checklist

Before shipping ingestion, confirm:
- What happens on partial page failure?
- What happens if API returns duplicates?
- What happens if schema changes?
- What happens on 429 for 30 minutes?
- Can we safely rerun yesterday?

---

**Remember**:
Batch ingestion is boring when done right.
If you can’t rerun safely, you don’t have a pipeline—you have a gamble.