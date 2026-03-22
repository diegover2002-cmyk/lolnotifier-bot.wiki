# CI/CD Workflow

All pipelines are fully implemented and active in `.github/workflows/`.

## Branching Strategy

```
main          ← stable, tagged releases only
  └── develop ← integration branch
        ├── feature/<name>
        ├── fix/<name>
        └── docs/<name>
```

## Workflows

### CI (`ci.yml`)
**Trigger:** PR → `main` or `develop`, push to `develop`

| Job | Tool | Blocking |
|---|---|---|
| TruffleHog (secrets) | trufflesecurity/trufflehog | ✅ Yes |
| Lint | ruff check + ruff format | ✅ Yes |
| Unit Tests | pytest + coverage gate 55% | ✅ Yes |
| Security | bandit + checkov (soft-fail) | ⚠️ Non-blocking |
| Post CI Report | github-script (PR comment) | — |

### CodeQL (`codeql.yml`)
**Trigger:** PR → `main`/`develop`, push to `main`/`develop`, weekly Monday 03:00 UTC

Python SAST via GitHub CodeQL. Results in Security tab. Posts comment to PR.

### Terraform PR (`terraform-pr.yml`)
**Trigger:** PR touching `terraform/**` or workflow files

| Job | Blocking |
|---|---|
| `terraform fmt` | ✅ Yes |
| `terraform validate` | ✅ Yes |
| tfsec (soft-fail) | ⚠️ No |
| Checkov (soft-fail) | ⚠️ No |
| `terraform plan` | ✅ Yes (fails if secrets missing — expected on Dependabot PRs) |
| Post Terraform Report | PR comment with plan output |

### Terraform Apply (`terraform.yml`)
**Trigger:** Push to `main`, `workflow_dispatch`

| Job | Notes |
|---|---|
| Checkov IaC Scan | soft-fail |
| Terraform Apply | `auto-approve`, requires ARM secrets |

> Note: merging multiple PRs simultaneously causes state lock failures on all but one apply. This is cosmetic — the winning apply applies all changes correctly.

### Release (`release.yml`)
**Trigger:** Tag push `v*.*.*`

| Job | Notes |
|---|---|
| Package App | zip deployment package |
| Trivy | Docker CVE scan, SARIF upload |
| Deploy → Dev | `azure/login@v3` + `azure/functions-action@v1` |
| Deploy → Prod | Requires manual approval via GitHub Environments |

### Compliance Report (`compliance-report.yml`)
**Trigger:** Push to `main`, weekly Monday 09:00 UTC, `workflow_dispatch`

| Job | Notes |
|---|---|
| Validate Exceptions | checks registry JSON, flags expired exceptions |
| Checkov Annotated | runs Checkov, uploads SARIF to Security tab |
| Post Compliance Report | GitHub Step Summary with full posture report |

## Release Process

```bash
# 1. Merge feature branch to develop
gh pr merge <pr> --squash

# 2. Merge develop to main
gh pr merge <pr> --squash

# 3. Tag the release
git tag -a v5.x.0 -m "Release v5.x.0 — <description>"
git push origin v5.x.0

# 4. GitHub Release is created automatically by the Release workflow
```

## Dependabot

Configured in `.github/dependabot.yml`:
- **pip** — weekly Monday 08:00 Europe/Madrid
- **github-actions** — weekly Monday 08:00 Europe/Madrid

**Ignore rules:**
- `azure/login` major bumps — v3 broke `client-secret` standalone input (EXC-001 remediation pending OIDC)
- `actions/download-artifact` major bumps — Dependabot incorrectly proposes non-existent versions

## Known CI Behaviors

| Behavior | Cause | Action needed |
|---|---|---|
| `terraform plan` fails on Dependabot PRs | Secrets not available to fork PRs | None — expected |
| Multiple Terraform Apply failures on simultaneous merges | State lock contention | None — one apply succeeds |
| Checkov annotations in Terraform workflow | Registered exceptions (EXC-001 to EXC-007) | None — all documented |
