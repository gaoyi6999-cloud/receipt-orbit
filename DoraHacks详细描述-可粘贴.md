# Receipt Orbit

**Payment requests and verifiable on-chain receipts for small merchants on Stellar — no custody, no trading.**

## The problem

Small merchants and freelancers who accept on-chain payment still settle disputes with screenshots: wrong amount, missing memo, or "I already paid." A screenshot proves nothing, and checking a block explorer by hand is slow and error-prone.

## How it works

1. **Create a request.** The merchant enters a Stellar address, an amount and an order memo. Receipt Orbit generates a SEP-7 `web+stellar:pay` link carrying all three, so the payer cannot mistype the amount or forget the memo.
2. **Verify on-chain.** Paste the transaction hash. The app reads Stellar Horizon, finds the payment operation, and checks the amount and memo against what was requested.
3. **Issue a receipt.** A clean, printable receipt shows amount, payer, payee, memo, time, ledger and tx hash, linked to Stellar Expert for independent verification.

The interface is bilingual (English / 中文）, mobile-friendly, and ships as one static HTML file — no backend, no accounts, no custody, and it never asks for or stores anyone's keys.

## Stellar integration

- **SEP-7** payment URI generation (`web+stellar:pay`)
- **Horizon testnet REST**: `/transactions/{hash}` and its `/operations`
- **`@stellar/stellar-sdk`** for the demo: Friendbot-funded throwaway testnet accounts and a memo-tagged payment
- **Verification artifact**: `demo-tx.json` in the repo records our own testnet transaction hash, accounts, amount and memo. Paste that hash into the Verify panel with expected amount `12.5` and memo `RO-DEMO-001` to see a verified receipt.

**Testnet tx hash:** `9455a6c66326dcf18ad8b35c281cd00866d487287e16a9699ccebcfb33581100`

**Explorer:** https://stellar.expert/explorer/testnet/tx/9455a6c66326dcf18ad8b35c281cd00866d487287e16a9699ccebcfb33581100

## Run it

```bash
npm install
npm run demo   # creates throwaway testnet accounts + one real testnet payment, writes demo-tx.json
npx serve .    # or open index.html directly
```

Testnet only. No real funds move, no user keys are requested or stored; demo secret keys exist only in memory during the script run.

## Roadmap

QR rendering for the request link, shareable receipt URLs, multi-asset (USDC) receipts, SEP-10 merchant sign-in, and a mainnet mode behind explicit confirmation.

Built for Stellar Hacks: Full Orbit. AI-assisted development, human-reviewed.
