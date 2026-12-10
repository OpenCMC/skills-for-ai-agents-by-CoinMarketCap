# Token Unlocks API Reference

Token unlock (vesting) schedules: how much of a coin's max supply is unlocked, still locked or not covered by a schedule, the next unlock with its value, and how the supply splits between allocations such as Investors or Team. This is the data on the [CoinMarketCap Token Unlocks page](https://coinmarketcap.com/token-unlocks/) and on the Token Unlocks tab of a coin page.

All three endpoints are available on the Startup plan and above. Lower plans get error `1006`.

Units used by every endpoint:

- Every `*_amount` field is a number of tokens.
- Every `*_percentage` field is percentage points of the coin's max supply: `41.8721` means 41.8721%.
- Prices and values are in `quotes[]`, one entry per convert currency. `unlocked_market_cap` is `price` × `unlocked_amount`, and `next_unlock_value` is `price` × `next_unlock.amount`.

---

## Token Unlocks List

**Path:** `GET /v5/cryptocurrency/token-unlocks/list`

**Description:** A paginated list of every active cryptocurrency with an unlock schedule that CMC tracks. Without filters it returns coins sorted by their next unlock date, soonest first.

By default the list leaves out coins whose next unlock is a small unlock and coins with no upcoming unlock, like the website with its **Small Unlocks** toggle switched off. Pass `include_small_unlocks=true` to include them. `total_size` counts the coins after this filter.

### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| crypto_id | string | No | Filter to comma-separated CMC IDs, e.g. `37456,29370` |
| crypto_slug | string | No | Filter by comma-separated slugs, e.g. `openledger,ta-da` |
| symbol | string | No | Filter by comma-separated symbols, e.g. `OPEN,TADA` |
| skip_invalid | boolean | No | `true` skips identifiers that don't exist or have no unlock schedule. Default `false`: any such identifier fails the request with `4001` |
| include_small_unlocks | boolean | No | `true` includes coins whose next unlock is small and coins with no upcoming unlock. Default: `false` |
| sort | string | No | `next_unlock_date` (default), `unlocked_percentage`, `next_unlock_amount_percentage`, `cmc_rank`. With `next_unlock_date`, coins with no upcoming unlock come last |
| sort_dir | string | No | `asc` (default) or `desc` |
| start | integer | No | 1-based offset. Default: 1 |
| limit | integer | No | Number of results. Default: 100 |
| convert | string | No | Comma-separated currency symbols, e.g. `EUR,BTC`. Default: `USD` |
| convert_id | string | No | Same as `convert`, by CMC currency ID. Cannot be used with `convert` |

**Note:** Use at most one of `crypto_id`, `crypto_slug` or `symbol`. To look up specific coins without paging, including inactive coins, use Token Unlocks Latest.

### Response Fields

`data.cryptocurrencies` is an array of coin objects (fields below), plus `data.total_size` and `data.has_more` for paging.

| Field | Description |
|-------|-------------|
| crypto_id, name, symbol, slug, cmc_rank | The coin |
| max_supply, infinite_supply, total_supply, circulating_supply, self_reported_circulating_supply | Supply figures |
| unlocked_amount, locked_amount, untracked_amount | Tokens unlocked, still locked, and not covered by the schedule |
| unlocked_percentage, locked_percentage, untracked_percentage | The same as percentage points of max supply |
| self_reported | `true` if the project reported the schedule itself |
| schedule_last_updated | When CMC last updated the coin's schedule |
| next_unlock | The next unlock, or `null` if there is none. By default it skips small unlocks |
| next_unlock.date, amount, amount_percentage, is_small_unlock | When, how many tokens, and the share of max supply |
| next_unlock.allocations[] | `allocation_name`, `vesting_type` (`linear`, `cliff`, `tge`, `non_linear`, `inflationary`, `deflationary`) and `amount` |
| quotes[].crypto_id, symbol | The convert currency |
| quotes[].price, unlocked_market_cap, next_unlock_value, last_updated | Values in that currency |

### Example

```bash
# The 10 soonest unlocks
curl -X GET "https://pro-api.coinmarketcap.com/v5/cryptocurrency/token-unlocks/list?limit=10" \
  -H "X-CMC_PRO_API_KEY: your-api-key"

# Largest upcoming unlocks as a share of supply, small unlocks included
curl -X GET "https://pro-api.coinmarketcap.com/v5/cryptocurrency/token-unlocks/list?sort=next_unlock_amount_percentage&sort_dir=desc&include_small_unlocks=true" \
  -H "X-CMC_PRO_API_KEY: your-api-key"
```

---

## Token Unlocks Latest

**Path:** `GET /v5/cryptocurrency/token-unlocks/latest`

**Description:** The current unlock state of the coins you ask for: the same coin object as Token Unlocks List, in the order you requested, without paging or sorting. Inactive coins are returned too. Up to 100 identifiers per request.

### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| crypto_id | string | Conditional | Comma-separated CMC IDs, e.g. `11841,20947` |
| crypto_slug | string | Conditional | Comma-separated slugs, e.g. `arbitrum,sui` |
| symbol | string | Conditional | Comma-separated symbols, e.g. `ARB,SUI` |
| skip_invalid | boolean | No | `true` skips identifiers that don't exist or have no unlock schedule. Default: `false` |
| include_small_unlocks | boolean | No | `true` makes `next_unlock` the very next unlock, small or not. It never leaves a coin out. Default: `false` |
| convert | string | No | Comma-separated currency symbols. Default: `USD` |
| convert_id | string | No | Same as `convert`, by CMC currency ID |

**Note:** Exactly one of `crypto_id`, `crypto_slug` or `symbol` is required. Without one, the API returns `400` with error `4002`.

### Example

```bash
curl -X GET "https://pro-api.coinmarketcap.com/v5/cryptocurrency/token-unlocks/latest?crypto_id=38341" \
  -H "X-CMC_PRO_API_KEY: your-api-key"
```

### Example Response

A real response, shortened to two `next_unlock` allocations:

```json
{
  "data": {
    "cryptocurrencies": [
      {
        "crypto_id": 38341,
        "name": "Rain",
        "symbol": "RAIN",
        "slug": "rain",
        "cmc_rank": 207,
        "max_supply": 1142404579039.5525,
        "infinite_supply": false,
        "total_supply": 1142404579039.5525,
        "circulating_supply": 714409616455.9084,
        "self_reported_circulating_supply": 714409616455.91,
        "unlocked_amount": 819880098039.2157,
        "locked_amount": 330119901960.78436,
        "untracked_amount": 0,
        "unlocked_percentage": 71.2939,
        "locked_percentage": 28.7061,
        "untracked_percentage": 0,
        "self_reported": true,
        "schedule_last_updated": "2026-12-10T10:33:14.455Z",
        "next_unlock": {
          "date": "2026-12-10T12:00:00.000Z",
          "amount": 24524313725.490196,
          "amount_percentage": 2.1325,
          "is_small_unlock": false,
          "allocations": [
            {
              "allocation_name": "Private Sale investor 14",
              "vesting_type": "cliff",
              "amount": 115000000
            },
            {
              "allocation_name": "Team",
              "vesting_type": "linear",
              "amount": 4791666666.666667
            }
          ]
        },
        "quotes": [
          {
            "crypto_id": 2781,
            "symbol": "USD",
            "price": 0.001645176517698554,
            "unlocked_market_cap": 1348847484.6225061,
            "next_unlock_value": 40346825.05384882,
            "last_updated": "2026-12-10T10:45:18.020Z"
          }
        ]
      }
    ]
  },
  "status": {
    "timestamp": "2026-12-10T10:45:31.521Z",
    "error_code": "0",
    "error_message": "",
    "elapsed": 5,
    "credit_count": 1
  }
}
```

---

## Token Unlock Allocations

**Path:** `GET /v5/cryptocurrency/token-unlocks/allocations`

**Description:** How each coin's supply is split between its allocations (for example Investors, Team or Treasury) and how much of each has unlocked. Coins come in the order you requested and allocations in the project's own order. Allocation names are the project's own labels and are not normalized across projects. Up to 100 identifiers per request.

### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| crypto_id | string | Conditional | Comma-separated CMC IDs, e.g. `11841,20947` |
| crypto_slug | string | Conditional | Comma-separated slugs, e.g. `arbitrum,sui` |
| symbol | string | Conditional | Comma-separated symbols, e.g. `ARB,SUI` |
| skip_invalid | boolean | No | `true` skips identifiers that don't exist or have no unlock schedule. Default: `false` |

**Note:** Exactly one of `crypto_id`, `crypto_slug` or `symbol` is required. This endpoint returns no prices, so it takes no `convert` or `convert_id`.

### Response Fields

| Field | Description |
|-------|-------------|
| crypto_id, name, symbol, slug, max_supply, schedule_last_updated | The coin |
| allocations[].allocation_name | The project's label for the allocation |
| allocations[].total_amount, total_percentage | Size of the allocation, in tokens and as percentage points of max supply |
| allocations[].unlocked_amount, unlocked_percentage | How much of it has unlocked, in tokens and percentage points of max supply |
| allocations[].unlock_progress | Share of the allocation's own total that has unlocked: `100` means fully vested |

The totals count every unlock, small ones included.

### Example

```bash
curl -X GET "https://pro-api.coinmarketcap.com/v5/cryptocurrency/token-unlocks/allocations?crypto_slug=arbitrum" \
  -H "X-CMC_PRO_API_KEY: your-api-key"
```

### Example Response

A real response, shortened to two allocations:

```json
{
  "data": {
    "cryptocurrencies": [
      {
        "crypto_id": 11841,
        "name": "Arbitrum",
        "symbol": "ARB",
        "slug": "arbitrum",
        "max_supply": 10000000000,
        "schedule_last_updated": "2026-12-10T10:33:08.703Z",
        "allocations": [
          {
            "allocation_name": "Investors",
            "total_amount": 1753992622,
            "total_percentage": 17.5399,
            "unlocked_amount": 1644368083.1666665,
            "unlocked_percentage": 16.4437,
            "unlock_progress": 93.75
          },
          {
            "allocation_name": "Team / future team / advisors",
            "total_amount": 2693961299,
            "total_percentage": 26.9396,
            "unlocked_amount": 2525588717.8333335,
            "unlocked_percentage": 25.2559,
            "unlock_progress": 93.75
          }
        ]
      }
    ]
  },
  "status": {
    "timestamp": "2026-12-10T10:45:26.561Z",
    "error_code": "0",
    "error_message": "",
    "elapsed": 60,
    "credit_count": 1
  }
}
```

---

### Important Notes

1. **Plans**: Startup, Growth, Professional and Enterprise.
2. **Credit usage**: 1 credit per 100 coins returned, rounded up, plus 1 credit per `convert` / `convert_id` value beyond the first (List and Latest).
3. **Freshness**: Updated every 60 seconds or faster. `schedule_last_updated` shows when the coin's schedule last changed.
4. **Small unlocks**: List and Latest skip small unlocks in `next_unlock` unless you pass `include_small_unlocks=true`. Allocations always count every unlock.
