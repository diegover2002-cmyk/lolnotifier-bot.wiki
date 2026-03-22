# Security & Compliance

## MCSB Compliance Posture (v5.2.0)

### Policy Initiative

**Name:** `mcsb-lolnotifier-dev`
**Scope:** `rg-lolnotifier-dev`
**Type:** Custom · Audit-only · No Deny effects
**Controls:** 12 policy definitions across 4 resources

### Controls Summary

| Reference ID | Resource | Policy | Effect | Status |
|---|---|---|---|---|
| `kv-soft-delete` | Key Vault | Soft delete enabled | Audit | ✅ Compliant |
| `kv-purge-protection` | Key Vault | Purge protection enabled | Audit | ✅ Compliant |
| `kv-private-endpoint` | Key Vault | Private endpoint | AuditIfNotExists | ⚠️ Exempt (EXC-001) |
| `kv-rbac` | Key Vault | RBAC authorization | Audit | ✅ Compliant |
| `storage-secure-transfer` | Storage | HTTPS-only | Audit | ✅ Compliant |
| `storage-network-rules` | Storage | Network restrictions | Audit | ⚠️ Exempt (EXC-002) |
| `storage-tls` | Storage | TLS 1.2 minimum | Audit | ✅ Compliant |
| `cosmosdb-public-access` | CosmosDB | Public network access | Audit | ⚠️ Exempt (EXC-003) |
| `cosmosdb-local-auth` | CosmosDB | Local auth disabled | Audit | ✅ Compliant |
| `func-https-only` | Function App | HTTPS-only | Audit | ✅ Compliant |
| `func-managed-identity` | Function App | Managed identity | AuditIfNotExists | ✅ Compliant |
| `func-tls` | Function App | TLS 1.2 minimum | AuditIfNotExists | ✅ Compliant |

### Azure Policy Exemptions

| Exemption | Category | Controls | Expires |
|---|---|---|---|
| `EXC-001-kv-public-access` | Waiver | `kv-private-endpoint` | 2026-06-22 |
| `EXC-002-storage-network-rules` | Mitigated | `storage-network-rules` | 2027-03-22 |
| `EXC-003-cosmosdb-public-access` | Mitigated | `cosmosdb-public-access` | 2027-03-22 |
| `EXC-006-func-public-access` | Mitigated | `func-https-only`, `func-managed-identity`, `func-tls` | 2027-03-22 |

Full exception details: [`docs/compliance/exceptions-registry.json`](../blob/main/docs/compliance/exceptions-registry.json)

---

## Exceptions Registry Summary

| ID | Resource | Title | Risk | Status |
|---|---|---|---|---|
| EXC-001 | Key Vault | Public access for CI/CD runners | Low | Active — expires 2026-06-22 |
| EXC-002 | Storage | Open network — Consumption plan | Low | Active — expires 2027-03-22 |
| EXC-003 | CosmosDB | Public access — serverless tier | Medium | Active — expires 2027-03-22 |
| EXC-004 | CosmosDB | Local auth — SDK requirement | Low | **Remediated 2026-03-22** |
| EXC-005 | CosmosDB | CMK not enabled | Low | Active (Checkov-only, no Policy) |
| EXC-006 | Function App | Public access — Consumption plan | Low | Active — expires 2027-03-22 |
| EXC-007 | App Service Plan | Zone redundancy — Y1 limitation | Info | Active (Checkov-only, no Policy) |

---

## CI/CD Security Stack

| Tool | Scope | Trigger |
|---|---|---|
| TruffleHog | Secret scanning (diff) | Every PR |
| CodeQL | Python SAST (dataflow) | Every PR + weekly |
| Bandit | Python SAST (AST) | Every PR |
| Checkov | IaC scan (Terraform) | Every PR + push to main |
| tfsec | Terraform security | Every PR touching terraform/ |
| Trivy | Docker CVE scan | Every release tag |
| Dependabot | Dependency updates | Weekly Monday |

---

## Secrets Compliance

| Check | Status |
|---|---|
| `.env` never committed | ✅ Verified by TruffleHog on every PR |
| All secrets in Key Vault | ✅ telegram-token, riot-api-key, telegram-chat-id, cosmosdb-connection |
| No plaintext secrets in app settings | ✅ KV references only (`@Microsoft.KeyVault(...)`) |
| Riot Dev Key never logged | ✅ SECURITY.md policy enforced |
| PUUIDs truncated in logs | ✅ `puuid[:8]` only |
| ARM credentials in GitHub Secrets | ✅ Never in code or tfvars |
