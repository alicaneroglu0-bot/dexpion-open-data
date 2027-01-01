---
license: cc-by-4.0
language:
- en
pretty_name: Dexpion Rug Pull Benchmark
size_categories:
- 10K<n<100K
task_categories:
- tabular-classification
- time-series-forecasting
tags:
- crypto
- cryptocurrency
- defi
- dex
- rug-pull
- fraud-detection
- onchain
- solana
- benchmark
- tabular
configs:
- config_name: default
  data_files: "data/benchmark-*.csv"
---
# Dexpion Rug Pull Benchmark

Labelled entries of new DEX tokens on Solana, BNB Chain, Base and Ethereum: what we measured when we first recorded a
token, and what happened to it next. Built for research on early detection of collapsing tokens.

- 36,834 entries in 5 weeks, updated weekly (last week: 2026-12-14), generated 2027-01-01
- Labels: crashed 50%+ by 72 h 38.2%, dead by 72 h 25.1%, flagged within 7 days: critical risk 11.9%, honeypot 0.0%, liquidity collapse 4.2%, no market 4.1%
- Source: Dexpion, [rug pull statistics](https://dexpion.com/en/rug-pull-statistics/?utm_source=dataset) · licence CC BY 4.0 (credit "Source: Dexpion")

The weekly outcome tables without labels are a separate dataset: [Dexpion/dexpion-new-token-outcomes](https://huggingface.co/datasets/Dexpion/dexpion-new-token-outcomes).

## What is one row?

One token on one UTC day, the first time that day it entered one of our groups (Dexpion Picks, the watchlist or other
liquid tokens). Every entry had at least $5,000 liquidity and had passed our security check at that moment (no honeypot
or critical risk found). The same token can appear on several days: **split by `token_address`, not by row**, or a model
will memorise tokens. We recommend a time split: train on earlier weeks, test on the latest ones.

## Features (known at entry)

`chain`, `age_hours` (age of the token's oldest pool), `liquidity_usd`, `volume_24h_usd`, `volume_liquidity_ratio`,
`liquidity_trend_ratio` (liquidity now / at our first observation), `change_1h_before_pct`, `change_6h_before_pct`,
`change_24h_before_pct`, `buys_1h`, `sells_1h`, `buys_24h`, `sells_24h`, `lp_locked` (1 locked, 0 partial or unlocked),
`lp_locked_pct`, `top10_pct` (share of supply in the ten largest wallets), `holders`, `rsi_14`, `from_24h_high_pct`,
`ema20_gap_pct`, `green_candles_12h` (from hourly candles), `dexpion_score` (our opportunity score, 0–100), `group`.
Empty means not measured; never read an empty value as zero.

**Correction (25 December 2026):** `top10_pct` on Solana was too high until 17 December, because the pool's own token account was
counted as a wallet. Entries from before 18 December now use the Binance reading, or are empty where there is none.

## Labels (measured later)

| Column | Meaning |
|---|---|
| `change_4h_pct`, `change_24h_pct`, `change_72h_pct` | Price change from the entry price |
| `liquidity_24h_ratio`, `liquidity_72h_ratio` | Pool liquidity / liquidity at entry |
| `crashed_24h`, `crashed_72h` | 1 when the price was 50% or more below entry |
| `dead_72h` | 1 when the price was 90% or more below entry, or liquidity under 10% of entry |
| `flag_7d` | Strongest flag our clean-up wrote within 7 days: `honeypot`, `critical_risk`, `liquidity_collapsed`, `no_market` or `none` |
| `flag_hours` | Hours from entry to that flag |

`critical_risk` and `honeypot` come from our security review (our own sell simulation and contract checks combined
with public security scanners). `liquidity_collapsed`: liquidity under $1,000 while our market gate was blocked.
`no_market`: no market data on any provider after repeated reviews.

## Limits

- Prices are read at about 4, 24 and 72 h by our workers, not at exact times; a missing reading is left out.
- A flag is our classification, not a legal finding. A token can be flagged and still trade.
- Entries are tokens that passed our checks at entry, so this is not a random sample of all new tokens.
- Past outcomes do not predict any single token. Not investment advice.

## Files

- `data/benchmark-2026-11-16.csv` (6,151 rows)
- `data/benchmark-2026-11-23.csv` (7,002 rows)
- `data/benchmark-2026-11-30.csv` (7,837 rows)
- `data/benchmark-2026-12-07.csv` (7,771 rows)
- `data/benchmark-2026-12-14.csv` (8,073 rows)

## Citation

Dexpion (2026). *Dexpion Rug Pull Benchmark*. https://dexpion.com/en/data/ · CC BY 4.0
