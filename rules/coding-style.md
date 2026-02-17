# Coding Style (Data Engineering)

## Pragmatic Immutability
Prefer explicit transformations.
Avoid mutating shared configs or global state inside pipelines.

## Pipeline Organization
Structure projects by layer:
- ingestion/
- transforms/
- quality/
- serving/

Keep DAGs modular, not monolithic.

## Error Handling & Reliability
Always include:
- retries/backoff where appropriate
- structured logging (dataset, partition, job_id)
- fail-fast on schema mismatch
- idempotent reruns

Never silently drop bad records.

## Data Validation
Always validate schema and business rules.
Use:
- dbt tests
- Great Expectations / Soda
- Pydantic for config validation

## Production Checklist
- [ ] Clear dataset ownership + docs
- [ ] Versioned schema changes
- [ ] Data quality checks
- [ ] Secrets managed properly
- [ ] Cost/performance awareness
