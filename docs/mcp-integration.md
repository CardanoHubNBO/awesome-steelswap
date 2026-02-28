# MCP Integration

SteelSwap and Charli3 can be integrated with AI agents using the **Model Context Protocol (MCP)**.

---

## What is MCP?

The [Model Context Protocol](https://modelcontextprotocol.io) is an open standard for connecting AI models to external tools and data. It allows AI agents to:

- Call APIs as tools
- Read structured data
- Execute multi-step workflows

---

## Use Cases

- AI trading assistants that monitor token prices
- Portfolio bots that track holdings
- Chatbots that answer questions about Cardano DeFi

---

## How to Build an MCP Server

Wrap the Charli3 API as MCP tools:

### Tool: Get Token Price

```json
{
  "name": "get_token_price",
  "description": "Get current price of a Cardano token",
  "parameters": {
    "type": "object",
    "properties": {
      "policy_id": {
        "type": "string",
        "description": "Token policy ID"
      }
    },
    "required": ["policy_id"]
  }
}
```

**Implementation:**

```python
def get_token_price(policy_id: str) -> dict:
    response = requests.get(
        f"https://api.charli3.io/api/v1/tokens/current?policy={policy_id}",
        headers={"Authorization": f"Bearer {API_KEY}"}
    )
    return response.json()
```

---

### Tool: Get Historical Prices

```json
{
  "name": "get_price_history",
  "description": "Get historical OHLCV data for a trading pair",
  "parameters": {
    "type": "object",
    "properties": {
      "symbol": { "type": "string" },
      "resolution": { "type": "string", "enum": ["1min", "60min", "1D"] },
      "from": { "type": "integer", "description": "Unix timestamp" },
      "to": { "type": "integer", "description": "Unix timestamp" }
    },
    "required": ["symbol", "resolution", "from", "to"]
  }
}
```

---

## Example Workflow

```
User: "What's the current price of SNEK?"

Agent:
  1. get_token_price(policy_id="279c909f348e533da5808898f87f9a14bb2c3dfbbacccd631d927a3f534e454b")
     → {"current_price": 0.003715, "daily_price_change": 5.2}

Agent: "SNEK is currently $0.0037, up 5.2% today."
```

---

## Limitations

- **Price data only** — The Charli3 API provides market data, not swap execution
- **Swaps require wallets** — To execute trades, users must visit [steelswap.io/swap](https://steelswap.io/swap)

---

## Learn More

- [Model Context Protocol](https://modelcontextprotocol.io)
- [Charli3 API Docs](https://docs.charli3.io/cardano-price-api)
