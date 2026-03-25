# CI/CD Workflow

## Branching Strategy

```
main          ← stable, auto-deploys to Azure on push
  └── develop ← integration branch
        ├── feature/<name>
        ├── fix/<name>
        └── docs/<name>
```

---

## Active Workflows

### CI (`ci.yml`)
Triggers: PR to `main` or `develop`, push to `develop`.

| Job | Tool | Notes |
|---|---|---|
| `lint` | ruff | PEP8 + formatting |
| `unit-tests` | pytest + pytest-cov | 78 tests, coverage gate ≥ 55% |
| `security` | bandit + checkov | Python SAST + IaC scan (soft-fail) |

### Terraform (`terraform.yml`)
Triggers: push to `main` on `terraform/**`, or manual dispatch.

```
checkov (soft-fail)
  └── apply (push or workflow_dispatch only)
        ├── Get runner public IP → TF_VAR_allowed_ip_rules
        ├── terraform init (remote backend: stlolnotifiertfstate)
        └── terraform apply -auto-approve
```

### Release (`release.yml`)
Triggers: push of `v*.*.*` tag.

```
build → Docker image → ghcr.io
  └── deploy-dev → Function App dev
        └── deploy-prod → Function App prod (manual approval)
```

---

## Release Process

```bash
python -m pytest tests/ -v
python functional_test_suite.py

# Update CHANGELOG.md and pyproject.toml
git add CHANGELOG.md pyproject.toml
git commit -m "chore: release vX.X.X"
git tag -a vX.X.X -m "Release vX.X.X"
git push origin main --tags
```

---

## Functional Tests (manual only)

```bash
python functional_test_suite.py
# Expected: Passed: 10  Failed: 0  Warn: 2
```

Excluded from CI — require live Riot Dev Key and send real Telegram messages.

---

## Monitoring Queries (KQL)

```kql
// API errors in last hour
traces
| where timestamp > ago(1h)
| where message contains "403" or message contains "401"
| summarize count() by bin(timestamp, 5m)
| render timechart

// Rate limit hits
traces
| where message contains "429"
| order by timestamp desc
```
