# Use Cases

Examples of what you can build with the Charli3 API and SteelSwap.

---

## 1. Price Monitoring Bot

Monitor token prices using the Charli3 API.

```python
import time
import requests

API_KEY = "YOUR_API_KEY"  # Get from charli3.io/api
POLICY_ID = "<token_policy_id>"  # Replace with actual policy ID
PRICE_THRESHOLD = 0.01

def get_token_price(policy: str) -> float:
    headers = {"Authorization": f"Bearer {API_KEY}"}
    resp = requests.get(
        f"https://api.charli3.io/api/v1/tokens/current?policy={policy}",
        headers=headers
    )
    return resp.json()["current_price"]

def monitor():
    while True:
        price = get_token_price(POLICY_ID)
        print(f"Price: ${price:.6f}")

        if price < PRICE_THRESHOLD:
            print("Price below threshold! Visit steelswap.io/swap to trade.")

        time.sleep(60)

if __name__ == "__main__":
    monitor()
```

---

## 2. Historical Price Analysis

Fetch OHLCV data and calculate a moving average.

```python
import requests
import pandas as pd

API_KEY = "YOUR_API_KEY"

def get_history(symbol: str, from_ts: int, to_ts: int):
    headers = {"Authorization": f"Bearer {API_KEY}"}
    params = {
        "symbol": symbol,
        "resolution": "1D",
        "from": from_ts,
        "to": to_ts
    }
    resp = requests.get(
        "https://api.charli3.io/api/v1/history",
        params=params,
        headers=headers
    )
    return resp.json()

def analyze(symbol: str):
    # Unix timestamps for date range
    data = get_history(symbol, 1704067200, 1709251200)  # Jan-Feb 2024
    
    if data["s"] == "ok":
        df = pd.DataFrame({
            "timestamp": data["t"],
            "close": data["c"]
        })
        df["SMA_7"] = df["close"].rolling(window=7).mean()
        print(df.tail())

# Get symbol ID from /symbol_info endpoint first
analyze("YOUR_SYMBOL_ID")
```

---

## 3. Price Dashboard (JavaScript)

Display token prices on a webpage.

```javascript
const API_KEY = "YOUR_API_KEY";

async function getTokenPrice(policyId) {
  const res = await fetch(
    `https://api.charli3.io/api/v1/tokens/current?policy=${policyId}`,
    { headers: { "Authorization": `Bearer ${API_KEY}` } }
  );
  return res.json();
}

async function renderDashboard() {
  const tokens = [
    { name: "SNEK", policy: "279c909f348e533da5808898f87f9a14bb2c3dfbbacccd631d927a3f534e454b" },
    // Add more tokens
  ];

  const container = document.getElementById("token-list");

  for (const token of tokens) {
    const data = await getTokenPrice(token.policy);
    const el = document.createElement("div");
    el.innerHTML = `
      <strong>${token.name}</strong>: $${data.current_price.toFixed(6)}
      (${data.daily_price_change.toFixed(2)}% 24h)
    `;
    container.appendChild(el);
  }
}

renderDashboard();
```

---

## 4. Execute Swaps

The Charli3 API provides **price data only**. To execute swaps:

1. **Visit SteelSwap**: Go to [steelswap.io/swap](https://steelswap.io/swap)
2. **Connect wallet**: Use Eternl, Nami, Lace, or any CIP-30 wallet
3. **Swap**: SteelSwap automatically routes across DEXs for best price

> SteelSwap charges **0 ADA** for single-DEX swaps and **1 ADA** when splitting across multiple DEXs.

---

## Summary

| Use Case | Tool |
|---|---|
| Get token prices | Charli3 API `/tokens/current` |
| Historical OHLCV data | Charli3 API `/history` |
| List DEXs | Charli3 API `/groups` |
| Execute swaps | [steelswap.io/swap](https://steelswap.io/swap) |
