# Azure Deployment

## Architecture

```
rg-lolnotifier-dev
├── Function App (Python 3.11, Consumption Y1)
│   ├── System-assigned Managed Identity → Key Vault Secrets User
│   ├── App settings: KV references (no plaintext secrets)
│   └── TELEGRAM_TOKEN, RIOT_API_KEY, TELEGRAM_CHAT_ID, COSMOSDB_CONNECTION_STRING
├── Key Vault (kv-lolnotifier-dev-{suffix})
│   ├── soft delete: 7 days, purge protection: enabled
│   ├── RBAC authorization only
│   └── network ACL: Deny + AzureServices bypass
├── CosmosDB Serverless (cosmos-lolnotifier-dev-{suffix})
│   └── DB: lolnotifier → users, pro_players, match_history (TTL 90d)
├── Storage Account (stlolnotifier-dev-{suffix})
│   └── File Share: lolnotifier-data (Function App runtime)
├── Logic App Scheduler
│   ├── System-assigned Managed Identity
│   └── POST /api/poll every 5 min → Function App (ManagedServiceIdentity auth)
└── Log Analytics + App Insights (90 day retention)

rg-lolnotifier-tfstate (separate)
└── stlolnotifiertfstate / container: tfstate
```

---

## Automated Deploy (GitHub Actions)

Every push to `main` runs `.github/workflows/terraform.yml`:

1. Checkov IaC scan
2. Fetch runner public IP → `TF_VAR_allowed_ip_rules`
3. `terraform init` (remote backend)
4. `terraform apply -auto-approve`

---

## Manual Deploy

```bash
cd terraform/

export ARM_CLIENT_ID="<sp_client_id>"
export ARM_CLIENT_SECRET="<sp_client_secret>"
export ARM_TENANT_ID="<tenant_id>"
export ARM_SUBSCRIPTION_ID="<subscription_id>"
export TF_VAR_telegram_token="<token>"
export TF_VAR_riot_api_key="<key>"
export TF_VAR_telegram_chat_id="<chat_id>"

terraform init \
  -backend-config="resource_group_name=rg-lolnotifier-tfstate" \
  -backend-config="storage_account_name=stlolnotifiertfstate" \
  -backend-config="container_name=tfstate" \
  -backend-config="key=lolnotifier.tfstate"

terraform apply
```

---

## Rotating the Riot Dev Key

```bash
az keyvault secret set \
  --vault-name kv-lolnotifier-dev-<suffix> \
  --name riot-api-key \
  --value "<new_key>"
```

No Terraform re-apply needed.

---

## MCSB Security Posture

| Control | Status |
|---|---|
| Key Vault soft delete + purge protection | ✅ |
| Key Vault RBAC + network ACL Deny | ✅ |
| Key Vault audit logs → Log Analytics | ✅ |
| Secret expiration dates | ✅ |
| Storage HTTPS only + TLS 1.2 | ✅ |
| Function App HTTPS + Managed Identity | ✅ |
| Secrets via KV references (no plaintext) | ✅ |
| TELEGRAM_CHAT_ID via KV reference | ✅ |
| CosmosDB encryption at rest + diagnostic logs | ✅ |
| Logic App Managed Identity auth | ✅ |
| Log Analytics + App Insights 90d retention | ✅ |

---

## Cost Estimate

| Resource | Est. monthly |
|---|---|
| Function App (Y1 Consumption) | ~$0–5 |
| CosmosDB (Serverless) | ~$0–2 |
| Key Vault | ~$0.03 |
| Storage Account | ~$0.02 |
| Log Analytics | ~$0–3 |
| Logic App | ~$0 |
| **Total** | **~$2–10** |
