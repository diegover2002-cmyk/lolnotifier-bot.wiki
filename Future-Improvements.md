# Future Improvements

## P1 — OIDC Federation (High Priority)

Replace `client-secret` authentication with **workload identity federation** (OIDC) for GitHub Actions → Azure.

**Benefits:**
- Eliminates `ARM_CLIENT_SECRET` from GitHub Secrets
- Enables Key Vault firewall `default_action = "Deny"` (resolves EXC-001)
- Unblocks `azure/login` upgrade to v3 native OIDC
- Reduces attack surface — no long-lived credentials

**Implementation:**
```bash
az ad app federated-credential create \
  --id <app-id> \
  --parameters '{"name":"github-actions","issuer":"https://token.actions.githubusercontent.com","subject":"repo:diegover2002-cmyk/lolnotifier-bot:ref:refs/heads/main","audiences":["api://AzureADTokenExchange"]}'
```

Then update `release.yml` and `terraform.yml` to use `client-id` + `tenant-id` + `subscription-id` without `client-secret`.

---

## P2 — Production Key Upgrade

When a production Riot API key is obtained, these features activate with **no code changes**:

| Feature | Endpoint | Status |
|---|---|---|
| Summoner level | `summoner/v4` | Implemented, returns `None` on dev key |
| Ranked tier / LP | `league/v4` | Needs `/rank` command handler |
| Live game detection | `spectator/v5` | Needs `/live` command handler |
| Champion mastery | `champion-mastery/v4` | Needs `/mastery` command handler |

**Key rotation:**
```bash
az keyvault secret set \
  --vault-name kv-lolnotifier-dev-h4dx \
  --name riot-api-key \
  --value "<prod_key>"
```

No restart needed — Key Vault reference picks up the new value automatically.

---

## P3 — Premium Plan Migration

Upgrade to **Function App EP1** + **provisioned CosmosDB** to resolve platform exceptions:

| Exception | Resolved by |
|---|---|
| EXC-002 (storage network) | EP1 VNet integration |
| EXC-003 (CosmosDB public) | Private endpoint on provisioned tier |
| EXC-006 (func public access) | EP1 VNet integration |
| EXC-007 (zone redundancy) | EP1 zone-redundant deployment |

**Estimated cost increase:** +$150-200/month — not justified for dev portfolio.

---

## P4 — Database Integration Tests

`database.py` has no unit tests. Add tests using CosmosDB emulator or mocked client:

```python
from unittest.mock import AsyncMock, patch
from database import get_user, set_user_summoner

async def test_set_and_get_user():
    with patch("database.get_container") as mock_container:
        mock_container.return_value.upsert_item = AsyncMock()
        mock_container.return_value.read_item = AsyncMock(return_value={
            "user_id": "123", "game_name": "Caps", ...
        })
        await set_user_summoner("123", "Caps#EUW", "euw1", ...)
        user = await get_user("123")
        assert user["game_name"] == "Caps"
```

---

## P5 — `/rank` Command

Aggregate stats for all tracked pros and display a ranked leaderboard:

```
/rank → fetch last 5 matches for each pro → aggregate → rank_players() → format_player_ranking()
```

---

## P6 — Multi-language Support

Add a `language` field to the `users` container and a `locale` parameter to all formatter functions to support English alongside Spanish.

---

## P7 — Rate Limit Budget Tracking

Track remaining rate limit budget using Riot API response headers (`X-Rate-Limit-Count`, `X-App-Rate-Limit`) and dynamically adjust `RATE_LIMIT_DELAY` instead of using a fixed value.
