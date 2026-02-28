# Charli3 API Reference

SteelSwap uses the **Charli3 Cardano API** for token price data. This API is built in partnership between Charli3 and SteelSwap.

---

## Quick Facts

| | |
|---|---|
| **Base URL** | `https://api.charli3.io/api/v1` |
| **Authentication** | Bearer token required |
| **Free Tier** | Available for testing (no credit card) |
| **Docs** | [docs.charli3.io](https://docs.charli3.io/cardano-price-api) |

---

## Getting Started

### Step 1: Get an API Key

1. Go to [charli3.io/api](https://charli3.io/api)
2. Sign up for the free tier
3. Copy your API key

### Step 2: Make Your First Request

```bash
curl "https://api.charli3.io/api/v1/groups" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

This returns available DEX groups (Minswap, SundaeSwap, etc.).

---

## Core Endpoints

### Get Current Token Price

Fetch the current price of any Cardano token by its policy ID.

```bash
curl "https://api.charli3.io/api/v1/tokens/current?policy=POLICY_ID" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

**Response:**

```json
{
  "current_price": 0.003715,
  "current_tvl": 11282985.91,
  "hourly_price_change": 15.01,
  "daily_price_change": 13.12,
  "hourly_volume": 16410.21
}
```

> **Tip:** For ADA, use an empty string `""` as the policy ID.

---

### Get Historical Prices (OHLCV)

Fetch candlestick data for charting and analysis.

```bash
curl "https://api.charli3.io/api/v1/history?symbol=SYMBOL_ID&resolution=60min&from=1735689600&to=1735776000" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

**Parameters:**

| Parameter | Description |
|---|---|
| `symbol` | Trading pair ID (get from `/symbol_info`) |
| `resolution` | Time interval: `1min`, `5min`, `15min`, `60min`, `1D`, `1W` |
| `from` | Start time (Unix timestamp) |
| `to` | End time (Unix timestamp) |

**Response:**

```json
{
  "s": "ok",
  "t": [1547942400, 1547942460],
  "o": [0.39, 0.40],
  "h": [0.41, 0.42],
  "l": [0.38, 0.39],
  "c": [0.40, 0.41],
  "v": [34733, 24413]
}
```

| Field | Meaning |
|---|---|
| `t` | Timestamps |
| `o` | Open prices |
| `h` | High prices |
| `l` | Low prices |
| `c` | Close prices |
| `v` | Volume |

---

### List Available DEXs

```bash
curl "https://api.charli3.io/api/v1/groups" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

**Response:**

```json
{
  "s": "ok",
  "d": {
    "groups": [
      {"id": "MinswapV2"},
      {"id": "SundaeSwap"},
      {"id": "Minswap"},
      {"id": "Aggregate"}
    ]
  }
}
```

> **Note:** The `Aggregate` group provides combined data across all DEXs.

---

### List Trading Pairs

Get available trading pairs for a specific DEX.

```bash
curl "https://api.charli3.io/api/v1/symbol_info?group=MinswapV2" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

---

## Important Notes

### Authentication Required

All requests must include the `Authorization` header:

```
Authorization: Bearer YOUR_API_KEY
```

### Rate Limits

Rate limits depend on your plan. Check your dashboard for current limits.

### TradingView Compatible

The API response format is compatible with TradingView charting libraries.

---

## SteelSwap Swap Interface

The Charli3 API provides **price data only**. To execute swaps:

1. Visit [steelswap.io/swap](https://steelswap.io/swap)
2. Connect your CIP-30 wallet (Eternl, Nami, Lace, etc.)
3. SteelSwap routes your trade across DEXs for best price

---

## Learn More

- [Charli3 API Docs](https://docs.charli3.io/cardano-price-api)
- [Charli3 Quickstart](https://docs.charli3.io/cardano-price-api/quickstart)
- [Get API Key](https://charli3.io/api)
