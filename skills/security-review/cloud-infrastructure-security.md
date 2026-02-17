---
name: cloud-infrastructure-security-azure-min
description: Minimal cloud + pipeline security checklist for Data Engineering teams on Azure DevOps, with light AKS + Function App coverage. Focus on secrets, identity, storage exposure, and CI/CD guardrails.
---

# Cloud Infrastructure Security (Azure Minimal)

You do NOT need a full SRE playbook.
You need the 20% controls that prevent 80% of incidents in DE automation.

Scope:
- Azure DevOps pipelines
- Key Vault + secrets
- Storage + data zones
- One AKS workload
- One Function App automation service

---

## 1) Identity & Access (Azure RBAC)

### Rules
- Least privilege always
- Separate identities per environment
- Prefer Managed Identity over client secrets

Checklist:
- [ ] No shared "god" service principal
- [ ] AKS uses workload identity / managed identity
- [ ] Function App uses managed identity for storage/DB
- [ ] Access scoped to Resource Group, not whole subscription

---

## 2) Secrets Management (Key Vault First)

### Allowed
- Azure Key Vault as source of truth
- Azure DevOps Variable Groups only as references

Checklist:
- [ ] No secrets in repo or pipeline YAML
- [ ] Key Vault access via service connection
- [ ] Secrets never printed in logs
- [ ] Rotation policy exists for long-lived creds

---

## 3) Azure DevOps Pipeline Guardrails

Biggest DE risk is CI/CD mis-scope.

Checklist:
- [ ] Branch policy: PR required + reviewers
- [ ] Pipelines protected from direct edits
- [ ] Service Connections scoped minimally
- [ ] Secret scanning in CI (gitleaks/trufflehog)
- [ ] Dependency scanning (pip-audit)
- [ ] No curl|bash from random URLs

---

## 4) Data Storage Exposure (Most Common Incident)

Checklist:
- [ ] Raw zone not publicly readable
- [ ] Separate containers: raw / clean / curated
- [ ] SAS tokens short-lived only
- [ ] Encryption at rest enabled (default)
- [ ] Access logging enabled

---

## 5) Function App Security (PDF Automation)

Checklist:
- [ ] No secrets in app settings beyond Key Vault refs
- [ ] Private endpoints if handling sensitive data
- [ ] Input files validated (avoid malicious PDFs)
- [ ] Logs do not store document contents
- [ ] Retry + idempotency for reruns

---

## 6) AKS Security (Lightweight)

You only have one AKS workload, keep it simple:

Checklist:
- [ ] Namespace isolation
- [ ] No privileged pods
- [ ] Network policies if exposed internally
- [ ] Secrets via CSI driver + Key Vault
- [ ] Image sources pinned (no latest)

---

## 7) Incident Defaults

If something leaks or breaks:
1. Rotate secrets immediately
2. Lock down storage access
3. Audit pipeline service connections
4. Add guardrail tests so it never repeats

---

Remember:
Most DE security failures are boring:
- leaked token
- open blob container
- pipeline running with too much power

Fix boring things first.

