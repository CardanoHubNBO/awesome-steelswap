# Getting Started

SteelSwap is a DEX aggregator on Cardano. For price data, it uses the **Charli3 API**.

---

## Two Ways to Use SteelSwap

### 1. Swap Tokens (No Code)

Visit [steelswap.io/swap](https://steelswap.io/swap) and connect your Cardano wallet.

### 2. Access Price Data (API)

Use the Charli3 API to get real-time and historical prices for 17,000+ Cardano tokens.

---

## Charli3 API Quick Start

| | |
|---|---|
| **Base URL** | `https://api.charli3.io/api/v1` |
| **Authentication** | API key required |
| **Free Tier** | Available (no credit card) |

### Step 1: Get an API Key

1. Go to [charli3.io/api](https://charli3.io/api)
2. Sign up for free
3. Copy your API key

### Step 2: Test It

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
      {"id": "Aggregate"}
    ]
  }
}
```

---

## Code Examples

### Python

```python
import requests

headers = {"Authorization": "Bearer YOUR_API_KEY"}
response = requests.get(
    "https://api.charli3.io/api/v1/tokens/current?policy=POLICY_ID",
    headers=headers
)
print(response.json())
```

### JavaScript

```javascript
const response = await fetch(
  "https://api.charli3.io/api/v1/tokens/current?policy=POLICY_ID",
  { headers: { "Authorization": "Bearer YOUR_API_KEY" } }
);
const data = await response.json();
console.log(data);
```

---

## Next Steps

- [API Reference](api-reference.md) — Full Charli3 endpoint documentation
- [Use Cases](use-cases.md) — Price dashboards and analysis
- [Charli3 Docs](https://docs.charli3.io/cardano-price-api) — Official API documentation
