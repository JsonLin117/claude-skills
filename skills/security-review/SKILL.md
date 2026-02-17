---
name: security-review-de
description: Security review patterns for Data Engineering + automation workflows on Azure DevOps. Focus on secrets, IAM, data protection, SQL safety, pipeline supply-chain risk, and operability.
---

# Security Review (DE/SA + Azure DevOps)

This skill is a practical security checklist for:
- data pipelines (batch + incremental)
- automation scripts (Power Automate, Python)
- internal services + metadata stores (Postgres)
- Azure DevOps CI/CD

Goal: prevent **secret leaks**, **data exposure**, **unsafe SQL**, and **pipeline supply-chain** incidents.

---

## When to Activate

Use this skill whenever you:
- add/modify ingestion from external APIs
- touch credentials, tokens, connection strings
- write SQL that uses dynamic filters / templating
- change storage access (Blob/SharePoint/DB)
- change CI/CD (Azure DevOps pipelines, service connections)
- add logging, monitoring, or error reporting

---

## Tier-0 Rules (Non-Negotiable)

1) **No secrets in code**
- not in .py/.sql/.ps1
- not in YAML pipelines
- not in config files committed to git

2) **No PII in logs**
- log counts, hashes, masked IDs only

3) **Least privilege by default**
- separate read/write roles
- separate dev/stage/prod identities

4) **Idempotent reruns must not leak or duplicate**
- rerun should not create duplicate records or duplicate file drops

---

## 1) Secrets & Credential Hygiene

### Common DE leak points
- printing env vars on failure
- saving tokens in checkpoint tables
- writing connection strings into generated SQL
- uploading raw files with secrets in filenames

### Controls
- Use Azure DevOps secret variables or Key Vault (preferred)
- Rotate secrets on exposure
- Never echo secrets in pipeline logs (`set -x` is dangerous)
- Prefer Managed Identity / workload identity where possible

### Checklist
- [ ] All secrets stored in Azure DevOps Variable Group (secret) or Key Vault
- [ ] No secrets in repo history (run secret scan if needed)
- [ ] Logs redact tokens, cookies, auth headers
- [ ] Local `.env` excluded via `.gitignore`

---

## 2) Identity, Access, and Environments

### DB Access (Postgres)
- Use separate roles:
  - `svc_ingest_read` (source read)
  - `svc_pipeline_write` (target write)
  - `svc_analyst_read` (read-only marts)

Checklist:
- [ ] Service account cannot create superuser roles
- [ ] No `public` schema wide-open grants
- [ ] Sensitive schemas require explicit grants

### Storage Access (Blob/SharePoint)
- Prefer scoped access per container/site/library
- Separate raw/clean/curated

Checklist:
- [ ] Raw zone not broadly readable
- [ ] Curated zone has least-privilege consumer access
- [ ] Access is audited (who/what/when)

---

## 3) SQL Safety (Injection, Correctness, and Guardrails)

### Injection risks in DE
Even internal pipelines are vulnerable when:
- you pass user-supplied filters
- you use templated SQL
- you build `IN (...)` lists from external input

Rules:
- Use parameterized queries in Python
- If generating SQL, only interpolate **validated identifiers** (table/column) from allowlists

Checklist:
- [ ] No string-concatenated values into SQL
- [ ] Identifiers validated via allowlist (table/column names)
- [ ] Dangerous commands gated (DROP/TRUNCATE) with explicit flags

---

## 4) Data Protection (PII, Retention, Encryption)

### Classification
Tag datasets as:
- Public
- Internal
- Confidential
- Restricted (PII/financial/medical)

Controls:
- Mask in logs and non-prod
- Encrypt at rest (storage + backups)
- Encrypt in transit (TLS)
- Apply retention (delete/compact) on raw zones

Checklist:
- [ ] PII fields documented and masked in non-prod
- [ ] Backups encrypted and access-controlled
- [ ] Retention policy defined (raw vs curated)
- [ ] Data sharing approved (no surprise exports)

---

## 5) External API Ingestion Security

Risks:
- token over-scoping
- SSRF-like behaviors if URLs are user-controlled
- rate-limit bypass causing account bans

Controls:
- domain allowlist for endpoints
- robust retry/backoff honoring Retry-After
- store minimal tokens; use short-lived tokens if available

Checklist:
- [ ] Endpoint host allowlisted
- [ ] TLS verification enabled
- [ ] Retries use exponential backoff + jitter
- [ ] 401/403 triggers token refresh/stop, not infinite retry
- [ ] Sensitive payloads not logged

---

## 6) Azure DevOps CI/CD Security (Supply Chain)

### Pipeline hardening
Checklist:
- [ ] Use service connections with least privilege
- [ ] Separate service connections per environment
- [ ] Protect main branch (PR required, reviewers)
- [ ] Restrict who can edit pipelines
- [ ] Pin action/task versions where possible
- [ ] Scan dependencies (Python: pip-audit; Node: npm audit)

### Artifact integrity
Checklist:
- [ ] Build artifacts are immutable (versioned)
- [ ] Deploy uses signed/verified artifacts when possible
- [ ] No downloading random scripts via curl | bash in pipelines

### Secret boundaries
Checklist:
- [ ] Secrets only available in deploy stage, not build stage
- [ ] Secrets not passed as command-line args (shows in logs/process list)
- [ ] Variable groups scoped to correct pipelines

---

## 7) Logging & Error Reporting Safety

Rules:
- log run_id, dataset, window, counts, durations
- never log raw rows or full payloads for restricted datasets

Checklist:
- [ ] Error messages do not include secrets
- [ ] Logs include correlation id/run_id
- [ ] PII masking applied

---

## Output Format (Security Review Report)

```markdown
# Security Review Report (DE)

**Scope:** <pipeline/job/module>
**Reviewed:** YYYY-MM-DD

## Summary
- Critical: X
- High: Y
- Medium: Z
- Low: W

## Critical
1) <title>
- Location: file:line
- Impact: ...
- Fix: ...

## High
...

## Guardrails Added
- <tests / checks / policy changes>

## Notes
- Secrets storage: <Key Vault / ADO variable group>
- Identity: <service connection / managed identity>
```

---

## DE-Specific Red Flags

- Credentials in Power Automate flow steps or exported flow JSON
- SQL building `WHERE ... = '{value}'` from external input
- Writing raw API payloads into logs
- Single service account used for dev+prod
- Pipelines with broad permissions to subscriptions/resources

---

Remember:
Security incidents in DE are usually boring:
- a token leaked
- a blob container exposed
- a pipeline ran with god-mode permissions

Be paranoid early so you can chill later.

