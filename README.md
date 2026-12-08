---
license: cc-by-4.0
language:
- en
pretty_name: Dexpion new DEX token outcomes
tags:
- crypto
- defi
- dex
- rug-pull
- memecoins
- solana
- bsc
- base
- ethereum
size_categories:
- 10K<n<100K
configs:
- config_name: default
  data_files: "data/outcomes-*.csv"
---

# Dexpion: what happens to new DEX tokens after 4, 24 and 72 hours

Measured outcomes of newly launched DEX tokens on Solana, BNB Chain, Base and Ethereum, collected by
[Dexpion](https://dexpion.com/en/?utm_source=dataset) since November 2026. Each row is one measurement point: a token with at
least 5,000 USD liquidity measured when it entered one of three groups, then measured again 4, 24 and 72 hours later.

**13,407 rows** · updated weekly · last update 2026-12-08 10:09 UTC.

## Why

Most new DEX tokens lose most of their value within days. This data set lets anyone check how often, how fast, and
which entry conditions (age, liquidity, holder concentration, LP lock, recent pump) go together with a collapse.
Associations only, not causes. Not investment advice.

## Columns

| column | meaning |
|---|---|
| date | UTC day of the entry measurement |
| group | `picks` (shown in the Dexpion Picks list), `watchlist`, `other_liquid` (passed the security checks, not listed) |
| chain | solana, bsc, base, ethereum |
| age_hours | token age at entry (age of its oldest pool) |
| liquidity_usd / volume_24h_usd | at entry, rounded to two significant figures |
| change_1h_before_pct / change_24h_before_pct | price move in the hour / day before entry |
| buys_1h / sells_1h | trades in the hour before entry |
| lp_locked | 1 = at least 95% of LP locked or burned, 0 = not, empty = unknown |
| top10_pct / holders | share of the 10 largest holders, number of holders (provider data) |
| change_4h_pct / change_24h_pct / change_72h_pct | price change from entry |
| liquidity_24h_ratio / liquidity_72h_ratio | liquidity after 24 / 72 h divided by liquidity at entry |

Empty = not measured. A token can appear on more than one day. Token names and contract addresses are left out on
purpose: this is statistics, not a verdict on any project.

`rug_index.csv`: the daily Dexpion Rug Index, the share of that day's new liquid tokens whose price fell 50% or more
within 24 hours ([method](https://dexpion.com/en/risk-index/?utm_source=dataset)).

## Files

- `data/outcomes-2026-11-16.csv` (6312 rows)
- `data/outcomes-2026-11-23.csv` (7095 rows)
- `rug_index.csv`: daily Rug Index
- `findings.csv`: grouped results behind the [findings page](https://dexpion.com/en/findings/?utm_source=dataset) (groups with at
  least 30 entries; associations, not causes)
- `weekly_summary.csv`: one row per week: new tokens scanned, removed for honeypot / critical risk, liquidity
  collapses, per chain, and 24 h results of the three groups ([weekly report](https://dexpion.com/en/report/?utm_source=dataset))
- `risk_daily.csv`: per day and chain, how many tokens got a measured honeypot finding, a critical risk finding or a
  liquidity collapse (at most 250 tokens are recorded per day) ([daily risk reports](https://dexpion.com/en/risk-report/?utm_source=dataset))

## Method and limits

Prices and liquidity come from DEX Screener (Binance Web3 as a second source for later checkpoints); security checks
from GoPlus, Honeypot.is, RugCheck and Dexpion's own sell simulation. Only tokens that passed the security checks at entry
are included, so honeypots are not in this data. Groups are not random samples. Full method:
[research report](https://dexpion.com/en/research/?utm_source=dataset).

## License and citation

CC BY 4.0. Please credit **"Source: Dexpion (dexpion.com)"** with a link to https://dexpion.com.

```
Dexpion (2026). New DEX token outcomes after 4, 24 and 72 hours. https://dexpion.com
```
