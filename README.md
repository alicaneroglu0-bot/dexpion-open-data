---
license: cc-by-4.0
language:
- en
pretty_name: "New DEX token outcomes: Solana, BNB Chain, Base, Ethereum (4h / 24h / 72h)"
task_categories:
- tabular-classification
- tabular-regression
- time-series-forecasting
annotations_creators:
- machine-generated
source_datasets:
- original
tags:
- crypto
- cryptocurrency
- blockchain
- web3
- defi
- dex
- onchain
- finance
- tabular
- time-series
- token-security
- rug-pull
- honeypot
- pump-and-dump
- memecoins
- new-tokens
- risk-analysis
- solana
- bsc
- bnb-chain
- base
- ethereum
- uniswap
- pancakeswap
- pump-fun
size_categories:
- 10K<n<100K
configs:
- config_name: outcomes
  default: true
  data_files: "data/outcomes-*.csv"
- config_name: rug_index
  data_files: "rug_index.csv"
- config_name: findings
  data_files: "findings.csv"
- config_name: weekly_summary
  data_files: "weekly_summary.csv"
- config_name: risk_daily
  data_files: "risk_daily.csv"
---

# New DEX token outcomes: what happens to new crypto tokens after 4, 24 and 72 hours

An open, weekly updated data set of **newly launched DEX tokens** on **Solana, BNB Chain (BSC), Base and Ethereum**:
each token's market conditions when it was first measured (age, liquidity, volume, holders, top 10 holder share, LP
lock, recent price move, buy / sell pressure) and its **measured price and liquidity 4, 24 and 72 hours later**.
Collected by [Dexpion](https://dexpion.com/en/?utm_source=dataset), an independent new token scanner, since November 2026.

**46,094 rows** · weeks from 2026-11-16 · updated every week · last update 2027-01-02 10:34 UTC · CC BY 4.0

## Explore this data without code: Dexpion Data Desk

Not a programmer? The same measurements are available in a free, browser-based panel for journalists, researchers and
anyone curious about new crypto tokens: **[open the Data Desk →](https://dexpion.com/en/data-desk/?utm_source=dataset)**

- No login, free, CC BY 4.0
- Ask your own questions: compare chains, token age, liquidity, LP lock, holder concentration, pump.fun vs other launches
- Every number comes with its sample size, period and a 95% range; gaps that are not statistically clear are labelled
  as such
- Download any chart as PNG or the rows as CSV, copy ready-to-use sentences and a citation
- Available in English, Turkish, Spanish, Russian and Portuguese

## What you can do with it

- Measure how often new tokens lose 50% or more of their price within a day (rug pull and pump-and-dump statistics).
- Compare collapse rates by token age, chain, liquidity, holder concentration or LP lock status.
- Train and test models that predict a token's 24 h or 72 h outcome from entry features (tabular classification /
  regression).
- Check claims such as "locked liquidity is a good sign" or "buy after a big pump" against measured data.

## Quick start

```python
from datasets import load_dataset

rows = load_dataset("Dexpion/dexpion-new-token-outcomes", "outcomes", split="train").to_pandas()
crashed = (rows["change_24h_pct"] <= -50).mean()
print(f"{crashed:.0%} of entries fell 50% or more within 24 hours")
```

or with pandas only: `pd.read_csv("hf://datasets/Dexpion/dexpion-new-token-outcomes/data/outcomes-2026-11-16.csv")`.

## Columns (outcomes)

| column | type | meaning |
|---|---|---|
| date | date | UTC day of the entry measurement (YYYY-MM-DD) |
| group | text | `picks` (shown in the Dexpion Highlights list), `watchlist`, `other_liquid` (passed the security checks, not listed) |
| chain | text | solana, bsc, base or ethereum |
| token_address | text | token contract address (EVM in lower case, Solana mint as is); use it with `chain` to join other on-chain data |
| age_hours | number | token age at entry, hours (age of its oldest pool) |
| liquidity_usd | number | pool liquidity at entry, USD, rounded to two significant figures |
| volume_24h_usd | number | trading volume in the 24 h before entry, USD, rounded to two significant figures |
| change_1h_before_pct | number | price change in the hour before entry, % |
| change_24h_before_pct | number | price change in the 24 h before entry, % |
| buys_1h | number | buy transactions in the hour before entry |
| sells_1h | number | sell transactions in the hour before entry |
| lp_locked | 0 / 1 | 1 = at least 95% of LP locked or burned, 0 = not, empty = unknown |
| top10_pct | number | share of supply held by the 10 largest holders at entry, % (provider data); corrected 25 Dec 2026, see below |
| holders | number | holder count at entry (provider data) |
| change_4h_pct | number | price change 4 h after entry, % |
| change_24h_pct | number | price change 24 h after entry, % |
| change_72h_pct | number | price change 72 h after entry, % |
| liquidity_24h_ratio | number | liquidity 24 h after entry divided by liquidity at entry |
| liquidity_72h_ratio | number | liquidity 72 h after entry divided by liquidity at entry |
| entry_hour_utc | number | UTC hour of the entry measurement (0-23), added 19 Dec 2026 |
| insider_pct | number | supply share held by wallets the provider tags as insiders at entry, % (provider data) |
| bundler_pct | number | supply share held by wallets tagged as bundlers (bought in the same block bundle) at entry, % |
| fresh_wallet_pct | number | supply share held by newly created wallets at entry, % (provider data) |
| dev_pct | number | supply share held by the deployer wallet at entry, % (provider data) |
| sniper_pct | number | supply share held by wallets tagged as snipers at entry, % (provider data, often empty) |

**Correction (25 December 2026), `top10_pct` on Solana.** Until 17 December our Solana reading counted the pool's own token
account as a holder, so the share was too high. Entries from before 18 December now carry the Binance reading instead, and are
empty where there is none. Other chains and all other columns are unchanged. If you used this column earlier, please reload it.

Empty = not measured. A token can appear on more than one day (same `chain` + `token_address`). Token names are left
out on purpose, and a row is a measurement, not a verdict on any project: an outcome says what the price did, not why
or who sold.

## Files

- `data/outcomes-2026-11-16.csv` (6,301 rows)
- `data/outcomes-2026-11-23.csv` (7,085 rows)
- `data/outcomes-2026-11-30.csv` (7,981 rows)
- `data/outcomes-2026-12-07.csv` (7,967 rows)
- `data/outcomes-2026-12-14.csv` (8,204 rows)
- `data/outcomes-2026-12-21.csv` (8,556 rows)
- `rug_index.csv`: the daily Dexpion Rug Index, the share of that day's new liquid tokens whose price fell 50% or
  more within 24 hours ([method](https://dexpion.com/en/risk-index/?utm_source=dataset))
- `findings.csv`: grouped results behind the [findings page](https://dexpion.com/en/findings/?utm_source=dataset) (groups with at
  least 30 entries; associations, not causes)
- `weekly_summary.csv`: one row per week: new tokens scanned, removed for honeypot / critical risk, liquidity
  collapses, per chain, and 24 h results of the three groups ([weekly report](https://dexpion.com/en/report/?utm_source=dataset))
- `risk_daily.csv`: per day and chain, how many tokens got a measured honeypot finding, a critical risk finding or a
  liquidity collapse (at most 250 tokens are recorded per day) ([daily risk reports](https://dexpion.com/en/risk-report/?utm_source=dataset))

Each table is a separate subset in the viewer: `outcomes` (default), `rug_index`, `findings`, `weekly_summary`,
`risk_daily`.

## Method and limits

Prices and liquidity come from DEX Screener (Binance Web3 as a second source for later checkpoints); security checks
from GoPlus, Honeypot.is, RugCheck and Dexpion's own sell simulation. Only tokens that passed the security checks at entry
are included, so honeypots are not in this data. Groups are not random samples. Associations only, not causes.
Not investment advice. Full method: [research report "The first 24 hours"](https://dexpion.com/en/research/?utm_source=dataset).

## Related

- What these numbers add up to: [rug pull statistics](https://dexpion.com/en/rug-pull-statistics/?utm_source=dataset) and
  [meme coin statistics](https://dexpion.com/en/meme-coin-statistics/?utm_source=dataset), updated from the same records
- Live list of measured new tokens: [Dexpion Highlights](https://dexpion.com/en/picks/?utm_source=dataset)
- Check any token contract: [token checker](https://dexpion.com/en/check/?utm_source=dataset)
- All open data and embeds: [dexpion.com/en/data/](https://dexpion.com/en/data/?utm_source=dataset)

## License and citation

CC BY 4.0. Please credit **"Source: Dexpion (dexpion.com)"** with a link to https://dexpion.com.
DOI (Zenodo): [10.5281/zenodo.25001554](https://doi.org/10.5281/zenodo.25001554). Method: research report
[10.5281/zenodo.25001548](https://doi.org/10.5281/zenodo.25001548).

```bibtex
@misc{dexpion_new_token_outcomes,
  title  = {New DEX token outcomes after 4, 24 and 72 hours},
  author = {Dexpion},
  year   = {2026},
  doi    = {10.5281/zenodo.25001554},
  url    = {https://doi.org/10.5281/zenodo.25001554},
  note   = {https://dexpion.com}
}
```
