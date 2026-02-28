# Charli3 Integration

SteelSwap partners with [Charli3](https://charli3.io), Cardano's decentralized oracle network, to provide reliable and tamper-resistant price data.

---

## What is Charli3?

Charli3 is Cardano's native oracle solution. Oracles bridge the gap between blockchain smart contracts and real-world data by:

- Fetching off-chain data (prices, events, etc.)
- Aggregating it across multiple sources
- Delivering verified data on-chain for smart contracts to consume

Charli3 uses a decentralized network of node operators, eliminating single points of failure that centralized data providers introduce.

---

## How SteelSwap Uses Charli3

### ADA/USD Price Feed

SteelSwap uses the Charli3 ADA/USD oracle feed to convert ADA-denominated prices into USD:

```
USD Price = Token Price (in ADA) × ADA/USD Oracle Rate
```

This approach anchors USD estimates to a decentralized, on-chain source rather than relying on a single centralized exchange API.

### Token Price Data

Charli3's oracle infrastructure supports SteelSwap's real-time and historical price data by providing:

- **Aggregated market data** from multiple Cardano DEXs
- **Block-by-block price updates** for accurate, current pricing
- **Historical price records** for charting and analytics

---

## Why Decentralized Oracles Matter

| Centralized API | Decentralized Oracle |
|---|---|
| Single source of truth | Aggregates multiple sources |
| Can be manipulated or go offline | Resilient to single-node failures |
| Requires trust in one provider | Trustless, verifiable on-chain |
| Data is off-chain only | Data is recorded on the blockchain |

For a DEX aggregator like SteelSwap, accurate price data is critical — incorrect prices lead to bad trades and lost funds. Decentralized oracles reduce this risk.

---

## Data Quality Mechanisms

Charli3 maintains data reliability through:

- **Multi-node aggregation** — data is collected from multiple independent node operators
- **Deviation thresholds** — feeds update automatically when prices move beyond a set percentage
- **Heartbeat updates** — periodic updates ensure data freshness even during stable markets
- **On-chain auditability** — all data submissions are recorded on Cardano and publicly verifiable

---

## Learn More

- [Charli3 Website](https://charli3.io)
- [Charli3 Documentation](https://docs.charli3.io)
