# LoLNotifierBot Wiki

Telegram bot that tracks League of Legends players — personal accounts and pro players — using the Riot Games API. Sends rich match notifications with KDA, CS, gold, damage, and vision stats.

**Repo:** https://github.com/diegover2002-cmyk/lolnotifier-bot  
**Version:** v3.0.0  
**Tests:** 78 passing · 0 failing

---

## Pages

### 🏗️ Architecture & Design
- [[Architecture]] — Module map, async lifecycle, data flow diagrams
- [[Data-Model]] — SQLite schema v2, all fields and behaviors
- [[Message-Templates]] — All Telegram message formats with examples

### 🔑 Riot API
- [[Dev-Key-Constraints]] — Rate limits, blocked endpoints, upgrade path to production key

### 🧪 Testing
- [[Test-Coverage]] — 78 unit tests breakdown by file, what's covered and what's not

### ☁️ Deployment
- [[Azure-Deployment]] — Terraform modules, step-by-step Azure deploy, Checkov security checks
- [[CICD-Workflow]] — Conceptual CI/CD pipeline, branching strategy, release tagging
- [[Release-Plan]] — Pre-release checklist, migration phases, rollback plan

### 🔮 Roadmap
- [[Future-Improvements]] — Short/medium/long term roadmap, production key upgrade path

---

## Quick Start

```bash
git clone https://github.com/diegover2002-cmyk/lolnotifier-bot.git
cd lolnotifier-bot
python -m venv .venv && .venv\Scripts\activate
pip install -r requirements.txt
pip install python-telegram-bot==20.7
cp .env.example .env   # fill in TELEGRAM_TOKEN and RIOT_API_KEY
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
