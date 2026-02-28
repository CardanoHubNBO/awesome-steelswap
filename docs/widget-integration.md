# Widget Integration

Integrate SteelSwap's swap functionality into your Cardano dApp.

---

## Option 1: Link to SteelSwap

The simplest approach — link users to the SteelSwap interface:

```html
<a href="https://steelswap.io/swap" target="_blank">
  Swap on SteelSwap
</a>
```

---

## Option 2: Embed via iframe

Embed SteelSwap directly in your dApp:

```html
<iframe
  src="https://steelswap.io/swap"
  width="420"
  height="600"
  style="border: none; border-radius: 12px;"
  title="SteelSwap"
></iframe>
```

> **Note:** Check [steelswap.io](https://steelswap.io) to confirm iframe embedding is supported.

---

## Supported Wallets

SteelSwap works with any **CIP-30 compliant** Cardano wallet:

- [Eternl](https://eternl.io)
- [Nami](https://namiwallet.io)
- [Lace](https://www.lace.io)
- [Vespr](https://vespr.xyz)
- [Flint](https://flint-wallet.com)
- [GeroWallet](https://gerowallet.io)

---

## How SteelSwap Works

1. User connects their wallet
2. User selects tokens and amount
3. SteelSwap finds the best route across DEXs
4. User signs the transaction in their wallet
5. Transaction is submitted to Cardano

---

## Fees

- **0 ADA** for single-DEX swaps
- **1 ADA** when splitting across multiple DEXs

---

## Security

- Private keys never leave the user's wallet
- All signing happens in the wallet extension
- Every swap requires explicit user approval
