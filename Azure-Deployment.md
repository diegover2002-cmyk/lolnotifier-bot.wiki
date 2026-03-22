# Azure Deployment Guide

## Current Architecture (v5.2.0)

```
┌─────────────────────────────────────────────────────────────────┐
│              Azure Resource Group: rg-lolnotifier-dev           │
│                        westeurope                               │
│                                                                 │
│  ┌──────────────────┐    ┌──────────────────────────────────┐   │
│  │   Key Vault      │    │     Function App (Consumption)   │   │
│  │  kv-lolnotifier  │◄───│   func-lolnotifier-dev-h4dx      │   │
│  │  dev-h4dx        │    │                                  │   │
│  │  telegram-token  │    │  System-assigned managed identity│   │
│  │  riot-api-key    │    │  Python 3.11 · Linux             │   │
│  │  telegram-chat-id│    │  HTTPS-only · TLS 1.2            │   │
│  │  cosmosdb-conn   │    └──────────────┬───────────────────┘   │
│  └──────────────────┘                   │                       │
│                                         │                       │
│  ┌──────────────────┐    ┌──────────────▼───────────────────┐   │
│  │  Storage Account │    │     Logic App (Scheduler)        │   │
│  │  stlolnotifier   │    │  logic-lolnotifier-scheduler-dev │   │
│  │  devh4dx         │    │  HTTP trigger every 5 minutes    │   │
│  └──────────────────┘    └──────────────────────────────────┘   │
│                                                                 │
│  ┌──────────────────┐    ┌──────────────────────────────────┐   │
│  │  CosmosDB        │    │  Application Insights            │   │
│  │  cosmos-lolnoti  │    │  appi-lolnotifier-dev            │   │
│  │  fier-dev-h4dx   │    │  Log Analytics workspace         │   │
│  │  Serverless      │    │  Metric alerts                   │   │
│  └──────────────────┘    └──────────────────────────────────┘   │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  Azure Policy Initiative: mcsb-lolnotifier-dev           │   │
│  │  12 controls · Audit-only · 4 exemptions registered      │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

## Terraform Module Structure

```
terraform/
├── main.tf                    # Root: wires all modules, version tag
├── variables.tf               # Input variables
├── outputs.tf                 # Output values
└── modules/
    ├── function_app/          # Azure Function App + App Service Plan (Y1)
    ├── keyvault/              # Key Vault + RBAC + secrets + diagnostics
    ├── storage/               # Storage Account + file share
    ├── cosmosdb/              # CosmosDB serverless + containers + diagnostics
    ├── monitoring/            # App Insights + Log Analytics + metric alerts
    ├── scheduler/             # Logic App workflow (HTTP trigger every 5 min)
    └── policy/                # MCSB policy initiative + assignment
```

## Remote State

| Setting | Value |
|---|---|
| Resource Group | `rg-lolnotifier-tfstate` |
| Storage Account | `stlolnotifiertfstate` |
| Container | `tfstate` |
| Key | `lolnotifier.tfstate` |
| Region | `westeurope` |

## Required GitHub Secrets

| Secret | Used by |
|---|---|
| `ARM_CLIENT_ID` | Terraform init/apply, azure/login |
| `ARM_CLIENT_SECRET` | Terraform init/apply, azure/login |
| `ARM_TENANT_ID` | Terraform init/apply, azure/login |
| `ARM_SUBSCRIPTION_ID` | Terraform init/apply, azure/login |
| `TF_VAR_TELEGRAM_TOKEN` | Terraform apply (initial Key Vault seed) |
| `TF_VAR_RIOT_API_KEY` | Terraform apply (initial Key Vault seed) |
| `TF_VAR_TELEGRAM_CHAT_ID` | Terraform apply (initial Key Vault seed) |

## Deployed Resources

| Resource | Name | SKU |
|---|---|---|
| Resource Group | `rg-lolnotifier-dev` | — |
| Function App | `func-lolnotifier-dev-h4dx` | Y1 Consumption |
| App Service Plan | `asp-lolnotifier-dev` | Y1 |
| Key Vault | `kv-lolnotifier-dev-h4dx` | Standard |
| Storage Account | `stlolnotifierdevh4dx` | Standard LRS |
| CosmosDB | `cosmos-lolnotifier-dev-h4dx` | Serverless |
| Logic App | `logic-lolnotifier-scheduler-dev` | Consumption |
| App Insights | `appi-lolnotifier-dev` | — |
| Log Analytics | `log-lolnotifier-dev` | PerGB2018 |

## Cost Estimate

| Resource | Estimated monthly cost |
|---|---|
| Function App (Y1 Consumption) | ~$0–5 |
| CosmosDB Serverless | ~$0–2 |
| Key Vault Standard | ~$0.03 |
| Storage Account | ~$0.02 |
| Logic App Consumption | ~$0–1 |
| Application Insights | ~$0–2 |
| **Total** | **~$0–10/month** |

## Secret Rotation

Secrets are seeded into Key Vault by Terraform on first apply. To rotate:

```bash
az keyvault secret set \
  --vault-name kv-lolnotifier-dev-h4dx \
  --name riot-api-key \
  --value "<new_key>"
```

The Function App picks up the new value automatically via Key Vault reference — no restart needed.

## Manual Deploy (emergency)

```bash
cd terraform
terraform init \
  -backend-config="resource_group_name=rg-lolnotifier-tfstate" \
  -backend-config="storage_account_name=stlolnotifiertfstate" \
  -backend-config="container_name=tfstate" \
  -backend-config="key=lolnotifier.tfstate"

terraform apply -auto-approve
```
