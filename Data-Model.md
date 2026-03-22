# Data Model

Persistence is handled by **Azure CosmosDB** (serverless) via `database.py`.
Database: `lolnotifier` · Three containers: `users`, `pro_players`, `match_history`

---

## Container: `users`

Stores Telegram users who have linked a LoL account.
**Partition key:** `/user_id`

| Field | Type | Description |
|---|---|---|
| `id` | string | CosmosDB document ID (= `user_id`) |
| `user_id` | string | Telegram user ID |
| `summoner_name` | string | Full Riot ID: `GameName#TAG` |
| `game_name` | string | GameName portion of Riot ID |
| `tag_line` | string | TAG portion (without `#`) |
| `puuid` | string | Riot PUUID (resolved via `account/v1`) |
| `region` | string | Platform region code (e.g. `euw1`, `kr`) |
| `notifications_enabled` | boolean | Whether to send match notifications (default: true) |
| `last_match_id` | string | Last seen match ID — used for deduplication |
| `last_poll_time` | string | ISO timestamp of last poll |
| `created_at` | string | ISO timestamp of document creation |

### Key behaviors

- One document per Telegram user — upsert on `/set_summoner`
- `get_all_users()` only returns documents where `notifications_enabled = true`
- `last_match_id` is compared against the latest match from `match/v5` to detect new games
- PUUID is resolved lazily on first poll and stored back to CosmosDB

---

## Container: `pro_players`

Stores tracked pro players. Shared across all users — all users receive notifications for all pros.
**Partition key:** `/id`

| Field | Type | Description |
|---|---|---|
| `id` | string | CosmosDB document ID (auto-generated) |
| `summoner_name` | string | Full Riot ID: `GameName#TAG` |
| `game_name` | string | GameName portion |
| `tag_line` | string | TAG portion |
| `puuid` | string | Riot PUUID (resolved lazily on first poll) |
| `region` | string | Platform region code |
| `team` | string | Team name (e.g. `T1`, `G2`) |
| `role` | string | Role code: `TOP`, `JGL`, `MID`, `BOT`, `SUP` |
| `last_match_id` | string | Last seen match ID |
| `last_poll_time` | string | ISO timestamp of last poll |
| `created_at` | string | ISO timestamp of document creation |

### Key behaviors

- Duplicate check on `(game_name, tag_line, region)` before insert
- PUUID resolved lazily: if null, `_resolve_puuid()` calls `account/v1` and upserts
- Notifications for pros are sent to **all** users with `notifications_enabled = true`

---

## Container: `match_history`

Stores processed match IDs to prevent duplicate notifications.
**Partition key:** `/puuid`

| Field | Type | Description |
|---|---|---|
| `id` | string | CosmosDB document ID (`{puuid}_{match_id}`) |
| `puuid` | string | Player PUUID |
| `match_id` | string | Riot match ID |
| `processed_at` | string | ISO timestamp |

---

## CosmosDB Configuration

| Setting | Value |
|---|---|
| Account | `cosmos-lolnotifier-dev-h4dx` |
| API | Core (SQL) |
| Capacity mode | Serverless |
| Database | `lolnotifier` |
| Consistency | Session |
| Local auth | Disabled (`disableLocalAuth = true`) |
| Public network access | Enabled (EXC-003 — serverless limitation) |
| Encryption | AES-256 Microsoft-managed keys |

## Connection

The connection string is stored in **Azure Key Vault** as `cosmosdb-connection` and injected into the Function App via a Key Vault reference in app settings. It is never stored in source code or plaintext configuration.
