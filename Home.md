# LoLNotifierBot Wiki

Telegram bot that tracks League of Legends matches for personal accounts and pro players. Deployed on **Azure Function App** with secrets in Key Vault, data in CosmosDB, and full CI/CD via GitHub Actions.

**Version:** v5.2.0  
**Tests:** 78 passing · 0 failing  
**Azure:** Function App (Python 3.11, Consumption Y1)

---

## Pages

### 🏗️ Architecture & Design
- [[Architecture]] — Module map, async lifecycle, data flow diagrams
- [[Data-Model]] — SQLite (local) + CosmosDB (Azure) schema
- [[Message-Templates]] — All Telegram message formats with examples

### 🔑 Riot API
- [[Dev-Key-Constraints]] — Rate limits, blocked endpoints, upgrade path

### 🧪 Testing
- [[Test-Coverage]] — 78 unit tests breakdown by file

### ☁️ Deployment
- [[Azure-Deployment]] — Terraform modules, Azure architecture, MCSB posture
- [[CICD-Workflow]] — CI/CD pipelines, branching strategy, release process

---

## Quick Start (local)

```bash
git clone https://github.com/<user>/lolnotifier-bot.git
cd lolnotifier-bot
python -m venv .venv && .venv\Scripts\activate
pip install -r requirements.txt
pip install python-telegram-bot==20.7
cp .env.example .env   # fill in TELEGRAM_TOKEN, RIOT_API_KEY, TELEGRAM_CHAT_ID
python main.py
```

## Bot Commands

| Command | Description |
|---|---|
| `/set_summoner GameName#TAG region` | Link your LoL account |
| `/status` | Show linked account and last poll |
| `/stats` | Aggregated stats from last 5 matches |
| `/toggle` | Enable or pause notifications |
| `/add_pro GameName#TAG region` | Track a pro player |
| `/list_pros` | List all tracked pros |
| `/remove_pro <id>` | Remove a pro by ID |
| `/load_pros` | Load the 28-player official dataset |

## Dev Key Status

| Endpoint | Status |
|---|---|
| `account/v1` — PUUID resolution | ✅ Available |
| `match/v5` — match history & details | ✅ Available |
| `summoner/v4` — summoner profile | ⚠️ 403 on Dev Key |
| `league/v4` — ranked tier/LP | ⚠️ 403 on Dev Key |
| `spectator/v5` — live game | ⚠️ 403 on Dev Key |

All ⚠️ features activate automatically on production key upgrade — no code changes needed.

## Azure Infrastructure

| Resource | Name | Purpose |
|---|---|---|
| Function App | `func-lolnotifier-dev-{suffix}` | Bot runtime |
| Key Vault | `kv-lolnotifier-dev-{suffix}` | Secrets |
| CosmosDB | `cosmos-lolnotifier-dev-{suffix}` | Production database |
| Storage Account | `stlolnotifier-dev-{suffix}` | Function App runtime |
| Logic App | `logic-lolnotifier-scheduler-dev` | Poll trigger every 5 min |
| Log Analytics | `log-lolnotifier-dev` | Logs + audit (90 days) |
| App Insights | `appi-lolnotifier-dev` | Telemetry + alerts |
