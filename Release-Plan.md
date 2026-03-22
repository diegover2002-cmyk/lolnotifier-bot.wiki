# Release Plan

## Version History

### v5.2.0 — MCSB Compliance Enforcement
- Azure Policy initiative with 12 MCSB controls (Audit-only)
- 7 registered exceptions (EXC-001 to EXC-007) with full metadata
- 4 Azure Policy exemptions registered in Azure (EXC-001/002/003/006)
- EXC-004 remediated — CosmosDB local auth now disabled
- Checkov skip annotations on all Terraform modules
- Compliance Report workflow (weekly + push to main)
- `docs/compliance/exceptions-registry.json` + `mcsb-posture.md`

### v5.1.0 — Comprehensive PR Reporting
- CI workflow with TruffleHog, ruff, pytest, bandit, checkov
- CodeQL SAST workflow
- Terraform PR workflow (fmt, validate, tfsec, checkov, plan)
- PR comment reports for all workflows
- Coverage gate at 55%

### v4.0.0 — Full Azure IaC
- Complete Terraform module structure (function_app, keyvault, storage, cosmosdb, monitoring, scheduler)
- Remote state in Azure Storage
- Release workflow with Trivy CVE scan + Azure Functions deploy
- GitHub Environments (dev, prod) with manual approval for prod

### v3.0.0 — Production-Ready (pre-Azure)
- 78 unit tests passing
- Full documentation suite
- Dockerfile + docker-compose
- Conceptual CI/CD pipeline

---

## Current State (v5.2.0)

| Area | Status |
|---|---|
| Unit tests | ✅ 78 passing |
| CI/CD | ✅ 6 active workflows |
| Infrastructure | ✅ Deployed to `rg-lolnotifier-dev` (westeurope) |
| MCSB Compliance | ✅ 12 controls, 4 exemptions, 1 remediated |
| Secrets | ✅ All in Key Vault, no plaintext |
| Dependabot | ✅ pip + github-actions weekly |

---

## Roadmap

### P1 — OIDC Federation (resolves EXC-001)
Replace `client-secret` auth with workload identity federation. Eliminates need for Key Vault public access for CI runners. Unblocks `azure/login` upgrade to v3 native OIDC.

### P2 — CosmosDB Managed Identity (EXC-004 already remediated)
Refactor `database.py` to use `DefaultAzureCredential` instead of connection string. Set `local_authentication_disabled = true` in Terraform. ~~Estimated effort: 2-4 hours.~~ **Done in v5.2.0.**

### P3 — Production Key Upgrade
When a production Riot API key is obtained:
1. Update Key Vault secret `riot-api-key`
2. No code changes needed — all 403-guarded endpoints activate automatically
3. Increase `POLL_INTERVAL` as needed

### P4 — Premium Plan Migration (resolves EXC-002, EXC-003, EXC-006, EXC-007)
Upgrade to Function App EP1 + provisioned CosmosDB to enable:
- VNet integration (storage firewall, private endpoints)
- Zone redundancy
- Estimated cost: +$150-200/month — not justified for dev portfolio
