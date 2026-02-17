# Security Guidelines (Data Engineering)

## Mandatory Security Checks (Before ANY commit)

- [ ] No hardcoded secrets (API keys, passwords, tokens, connection strings)
- [ ] Secrets loaded via env vars or secret manager (Vault, AWS Secrets Manager)
- [ ] No sensitive data (PII) printed in logs
- [ ] SQL queries use parameterization (avoid string concat)
- [ ] Cloud storage permissions follow least privilege (no public buckets)
- [ ] Access control verified for data sources and warehouses
- [ ] Data outputs respect masking/anonymization requirements
- [ ] Error messages do not leak credentials or customer data

## Secret Management

NEVER commit secrets:

```python
# WRONG
SNOWFLAKE_PASSWORD = "xxxxx"

# CORRECT
import os
pwd = os.environ["SNOWFLAKE_PASSWORD"]
