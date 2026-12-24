---
license: cc-by-4.0
language:
- en
pretty_name: "Fake brand & celebrity crypto tokens (Elon Musk, Trump, Nvidia ...)"
task_categories:
- tabular-classification
annotations_creators:
- machine-generated
source_datasets:
- original
tags:
- crypto
- cryptocurrency
- scam
- impersonation
- memecoins
- honeypot
- rug-pull
- solana
- bsc
- base
- ethereum
- journalism
- tabular
size_categories:
- 1K<n<10K
configs:
- config_name: monthly
  default: true
  data_files: "brand_tokens_monthly.csv"
- config_name: tokens
  data_files: "brand_tokens.csv"
---

# Fake brand & celebrity crypto tokens

Every day new DEX tokens launch with the name of a famous company or person: Elon Musk, Donald Trump, Tesla, SpaceX,
Nvidia, Binance, Apple, MrBeast and more. **None of them is affiliated with that company or person.** This data set
counts the ones Dexpion's scanner found on **Solana, BNB Chain, Base and Ethereum** and what we measured on them
afterwards: honeypot and critical risk findings, liquidity collapses and the 24 hour price result.

**3,853 tokens** since 2026-11-10 · updated daily · last update 2026-12-24 UTC · CC BY 4.0 (credit: "Source: Dexpion")

| Name used | Tokens | Honeypot / critical risk | Liquidity collapsed | Fell 50%+ in 24 h |
|---|---|---|---|---|
| Elon Musk | 826 | 76 | 101 | 81.5% |
| Donald Trump & family | 597 | 34 | 148 | 89.5% |
| Binance / CZ | 438 | 70 | 70 | 48.1% |
| xAI / Grok | 375 | 21 | 66 | 71.9% |
| Nvidia | 365 | 35 | 71 | 59.5% |
| SpaceX | 277 | 38 | 52 | 70.5% |
| Tesla | 187 | 29 | 32 | - |
| Google | 112 | 6 | 38 | - |
| OpenAI / ChatGPT | 86 | 6 | 20 | - |
| Apple | 85 | 10 | 6 | - |
| MrBeast | 69 | 12 | 3 | - |
| Amazon | 65 | 1 | 7 | - |
| Pokémon | 61 | 5 | 22 | - |
| Coca-Cola | 43 | 2 | 22 | - |
| Microsoft | 38 | 1 | 4 | - |

## Files

- `brand_tokens_monthly.csv`: one row per month and brand: tokens, names claiming to be "official", honeypot,
  critical risk, liquidity collapsed, no market, tokens with a 24 h measurement, share that fell 50% or more (empty
  under 30 measured), tokens per chain.
- `brand_tokens.csv`: one row per token and brand it uses: first seen (UTC day), chain, contract address, on-chain
  name and symbol, `claims_official` (1/0), `dexpion_flag` (honeypot, critical_risk, liquidity_collapsed, no_market
  or none), `change_24h_pct` (empty = not measured).

## How a token is counted

- Its on-chain name or symbol uses the name, with word boundaries ("pineapple" is not Apple, "Muskrat" is not Musk,
  "Cocaine" is not Coca-Cola).
- Issuer-tokenized stocks (xStocks, Ondo, bStocks, Backpack, Coinbase / Robinhood stock tokens, "Inc." names, tickers
  like AAPLc or TSLAB), wrapped assets, Binance-Peg tokens and PayPal USD are real products and are left out.
- `honeypot` / `critical_risk`: our security checks removed the token (GoPlus, Honeypot.is, RugCheck and our own
  sell simulation). `liquidity_collapsed`: retired after its liquidity fell apart. 24 h result: price change from
  our first liquid measurement (at least 5,000 USD liquidity).
- Counts are a floor: we only see tokens our scanner picked up.

Names are as their creators published them on-chain. A row is a measurement, not an accusation against any token or
creator, and nothing here is investment advice. Live page: https://dexpion.com/en/fake-brand-tokens/?utm_source=dataset
Related: [new DEX token outcomes](https://huggingface.co/datasets/Dexpion/dexpion-new-token-outcomes) (all new tokens, 4 / 24 / 72 h).
