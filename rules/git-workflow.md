# Git Workflow (Data Engineering)

## Commit Message Format

<type>: <description>

Types:
- feat, fix, refactor, docs, test, chore, perf, ci
- data: schema/model/pipeline changes

## Pull Request Workflow

When creating PRs:
1. Review full diff (`git diff base...HEAD`)
2. Write a clear PR summary:
   - What changed?
   - Why?
   - Data impact (tables, pipelines, consumers)
3. Include a test plan:
   - Unit/integration checks
   - Data quality validation
4. Include rollback/backfill notes if applicable

## Pipeline Implementation Workflow

1. **Plan First**
   - Use **planner** for multi-step ETL/automation work
   - Identify dependencies, risks, SLA impact

2. **Testing (Pragmatic)**
   - Core logic → unit tests
   - Pipelines → integration tests + data quality checks
   - dbt models → schema + freshness tests
   - Avoid forcing blanket coverage targets for glue code

3. **Code Review**
   - Run **code-reviewer** after changes
   - Run **security-reviewer** if secrets/PII/cloud permissions involved

4. **Commit & Push**
   - Use meaningful conventional commits
   - Keep commits small and reviewable
