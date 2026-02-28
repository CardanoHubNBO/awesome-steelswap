# Glossary

Key terms used in SteelSwap documentation.

---

## A

**ADA** — Cardano's native cryptocurrency. 1 ADA = 1,000,000 lovelace.

**Asset Unit** — Unique identifier for a Cardano token: `<policy_id><asset_name>` (hex). For ADA, use `lovelace`.

---

## B

**Batcher** — Off-chain service that groups pending DEX orders into efficient on-chain transactions.

---

## C

**Cardano** — Proof-of-stake blockchain using the extended UTXO (eUTXO) model and Plutus smart contracts.

**CBOR** — Concise Binary Object Representation. Serialization format for Cardano transactions (returned as hex string by `/swap/build`).

**Charli3** — Cardano's decentralized oracle network. Provides ADA/USD price feeds. See [Charli3 Integration](charli3-integration.md).

**CIP-30** — Cardano wallet API standard. Defines `signTx()`, `submitTx()`, `getChangeAddress()`, etc.

**CNT** — Cardano Native Token. Any token on Cardano that isn't ADA.

---

## D

**DEX** — Decentralized Exchange. Peer-to-peer trading via smart contracts. Examples: Minswap, WingRiders, SundaeSwap.

**DEX Aggregator** — Service that routes trades across multiple DEXs for best price. SteelSwap is a DEX aggregator.

---

## L

**Liquidity** — Tokens available in a pool for trading. More liquidity = less slippage.

**Liquidity Pool** — Smart contract holding two token reserves, enabling AMM-based trading.

**Lovelace** — Smallest unit of ADA. 1 ADA = 1,000,000 lovelace. API amounts use lovelace.

---

## M

**MCP** — Model Context Protocol. Standard for connecting AI agents to external tools. See [MCP Integration](mcp-integration.md).

---

## O

**OHLCV** — Open, High, Low, Close, Volume. Standard candlestick chart data format.

**Oracle** — System providing off-chain data (e.g., USD prices) to blockchain smart contracts.

---

## P

**Policy ID** — 56-character hex identifier for a token's minting policy.

**Price Impact** — Price change caused by a trade. Larger trades in low-liquidity pools have higher impact.

---

## R

**Route** — Path a swap takes through DEX pools. SteelSwap finds optimal routes across multiple DEXs.

---

## S

**Slippage** — Difference between expected and actual trade price due to market movement.

**Slippage Tolerance** — Maximum acceptable slippage. Transaction fails if exceeded.

**Swap Hop** — Multi-step trade through intermediate tokens (e.g., Token A → ADA → Token B).

---

## U

**UTXO** — Unspent Transaction Output. Cardano's accounting model where balances exist as discrete outputs.

---

## W

**Widget** — Embeddable SteelSwap swap UI for dApps. See [Widget Integration](widget-integration.md).
