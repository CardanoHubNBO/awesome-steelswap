# Awesome SteelSwap

> Community documentation for the **SteelSwap** DEX aggregator on Cardano.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Cardano](https://img.shields.io/badge/Blockchain-Cardano-0033AD)](https://cardano.org)

---

## What is SteelSwap?

**SteelSwap** is a DEX aggregator on Cardano. It routes trades across multiple DEXs to find the best price with minimal slippage.

- **0 ADA fee** for single-DEX swaps
- **1 ADA fee** when splitting across multiple DEXs
- Routes through Minswap, WingRiders, SundaeSwap, Splash, and more

---

## How to Use

### Swap Tokens

Visit [steelswap.io/swap](https://steelswap.io/swap) and connect your Cardano wallet.

### Get Price Data (API)

SteelSwap uses the **Charli3 API** for token price data:

```bash
curl "https://api.charli3.io/api/v1/tokens/current?policy=POLICY_ID" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

Get a free API key at [charli3.io/api](https://charli3.io/api).

---

## Documentation

| Guide | Description |
|---|---|
| [Getting Started](docs/getting-started.md) | How to use SteelSwap and the Charli3 API |
| [API Reference](docs/api-reference.md) | Charli3 API endpoints |
| [Use Cases](docs/use-cases.md) | Price bots, dashboards, analysis |
| [Widget Integration](docs/widget-integration.md) | Embed swap UI in your dApp |
| [Charli3 Integration](docs/charli3-integration.md) | Oracle data layer |
| [Glossary](docs/glossary.md) | Key terms |

---

## Links

- [SteelSwap](https://steelswap.io) — Swap interface
- [Charli3 API](https://charli3.io/api) — Price data API
- [Charli3 Docs](https://docs.charli3.io/cardano-price-api) — API documentation
- [@SteelSwap](https://twitter.com/SteelSwap) — Twitter
- [Discord](https://discord.gg/vNGwnkxXxS) — Community

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## License

[MIT](LICENSE)
