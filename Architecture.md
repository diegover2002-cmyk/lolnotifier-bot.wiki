# Architecture

## Module Map

```
┌─────────────────────────────────────────────────────────────┐
│                         main.py                             │
│  - Initializes DB, wires command handlers, starts pollers   │
│  - Owns the aiohttp.ClientSession lifecycle                 │
│  - Runs until KeyboardInterrupt via asyncio.Event().wait()  │
└────────────┬────────────────────────┬───────────────────────┘
             │                        │
     ┌───────▼──────┐        ┌────────▼────────┐
     │  handlers.py │        │   poller.py     │
     │  (commands)  │        │  (background)   │
     └───────┬──────┘        └────────┬────────┘
             │                        │
     ┌───────▼────────────────────────▼────────┐
     │              riot_api.py                │
     │   get_match_history_ids()               │
     │   get_match_info()                      │
     │   parse_match_for_puuid()               │
     │   get_summoner_by_puuid() [prod only]   │
     └───────┬─────────────────────────────────┘
             │
     ┌───────▼──────────┐
     │  riot_account.py │
     │  get_account_by_riot_id()  (account/v1) │
     └──────────────────┘

     ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
     │  database.py │    │   stats.py   │    │ formatter.py │
     │  (aiosqlite) │    │  (pure math) │    │ (pure text)  │
     └──────────────┘    └──────────────┘    └──────────────┘
```

---

## Deployment Target

The bot runs as an **Azure Function App** (Python 3.11, Linux, Consumption Y1).

- Triggered by a **Logic App Scheduler** every 5 minutes via POST `/api/poll`
- Secrets injected via **Key Vault references** — no plaintext in app settings
- **System-assigned Managed Identity** with `Key Vault Secrets User` role
- **CosmosDB** (Serverless) is the production database (`DB_BACKEND=cosmosdb`)
- **SQLite** (`aiosqlite`) is used for local development only

---

## Async Lifecycle

```
asyncio.run(main())
  │
  ├── await init_db()
  ├── Application.builder().build()
  ├── async with aiohttp.ClientSession()
  │     ├── await app.start()
  │     ├── await app.updater.start_polling()
  │     ├── asyncio.create_task(poll_users(...))
  │     ├── asyncio.create_task(poll_pros(...))
  │     └── await asyncio.Event().wait()
  │           └── finally: cancel tasks, stop app
```

---

## Data Flow — Match Notification

```
poll_users() / poll_pros()
  ├── _last_poll_age(record) < 60s?  → skip
  ├── _resolve_puuid()  → account/v1 if not cached
  ├── get_match_history_ids()  → match/v5
  ├── latest_id == stored?  → skip
  ├── get_match_info()  → match/v5
  ├── parse_match_for_puuid()
  ├── format_match_summary_with_stats()
  └── bot.send_message()
```

---

## Concurrency Model

- `asyncio.Semaphore(20)` — caps concurrent Riot API requests
- `RATE_LIMIT_DELAY = 0.06s` — per-request delay (~16 req/s)
- `_MIN_POLL_GAP = 60s` — per-player cooldown

---

## Module Responsibilities

| Module | I/O | Pure | Responsibility |
|---|---|---|---|
| `main.py` | ✅ | ❌ | Entry point, lifecycle |
| `handlers.py` | ✅ | ❌ | Telegram command dispatch |
| `poller.py` | ✅ | ❌ | Background polling loop |
| `riot_api.py` | ✅ | ❌ | HTTP client for Riot API |
| `riot_account.py` | ✅ | ❌ | account/v1 resolution |
| `database.py` | ✅ | ❌ | SQLite read/write (local dev) |
| `stats.py` | ❌ | ✅ | Math over match data |
| `formatter.py` | ❌ | ✅ | String formatting |
| `pro_players.py` | ❌ | ✅ | Static dataset (28 players) |
| `config.py` | ✅ | ❌ | Env var loading |
| `logging_setup.py` | ✅ | ❌ | Logger configuration |
