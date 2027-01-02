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

**4,596 tokens** since 2026-11-10 · updated daily · last update 2027-01-02 UTC · CC BY 4.0 (credit: "Source: Dexpion")

| Name used | Tokens | Honeypot / critical risk | Liquidity collapsed | Fell 50%+ in 24 h |
|---|---|---|---|---|
| Elon Musk | 957 | 88 | 135 | 89.2% |
| Donald Trump & family | 741 | 53 | 179 | 86.4% |
| xAI / Grok | 529 | 30 | 92 | 75.0% |
| Binance / CZ | 515 | 97 | 96 | 50.5% |
| Nvidia | 388 | 39 | 75 | 68.4% |
| SpaceX | 307 | 41 | 57 | 73.9% |
| Tesla | 210 | 29 | 37 | - |
| Google | 130 | 8 | 48 | - |
| The Pope | 110 | 11 | 23 | - |
| OpenAI / ChatGPT | 90 | 6 | 24 | - |
| Apple | 86 | 11 | 6 | - |
| MrBeast | 86 | 13 | 11 | - |
| Amazon | 65 | 1 | 7 | - |
| Pokémon | 65 | 5 | 23 | - |
| Coca-Cola | 47 | 2 | 24 | - |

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

More from the same records: [rug pull statistics](https://dexpion.com/en/rug-pull-statistics/?utm_source=dataset),
[research reports](https://dexpion.com/en/research/?utm_source=dataset) and the
[data desk](https://dexpion.com/en/data-desk/?utm_source=dataset) for anyone who needs a number for an article.
