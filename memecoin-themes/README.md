---
license: cc-by-4.0
language:
- en
pretty_name: "What are memecoins named after?"
task_categories:
- tabular-classification
annotations_creators:
- machine-generated
source_datasets:
- original
tags:
- crypto
- cryptocurrency
- memecoins
- culture
- trends
- christmas
- solana
- bsc
- base
- ethereum
- rug-pull
- journalism
- tabular
size_categories:
- 10K<n<100K
configs:
- config_name: weekly
  default: true
  data_files: "memecoin_themes_weekly.csv"
- config_name: tokens
  data_files: "memecoin_theme_tokens.csv"
- config_name: hourly
  data_files: "new_tokens_by_hour.csv"
---

# What are memecoins named after?

Thousands of new crypto tokens launch on decentralized exchanges every week, and their names follow the news and
popular culture: Christmas, Donald Trump, Elon Musk, AI, dogs, cats, frogs. This data set takes every new token
Dexpion's scanner found on **Solana, BNB Chain, Base and Ethereum** since 2026-11-16, matches its on-chain name and
symbol against 14 themes, and adds what Dexpion measured on it afterwards.

**46,336 new tokens** (8,384 with at least one theme) · updated daily · last update 2026-12-19 UTC · CC BY 4.0
(credit: "Source: Dexpion")

Settled weeks (each token at least 7 days old): honeypot or critical risk 12.4% of all new tokens,
liquidity collapsed 20.3%.

| Theme | Tokens (settled weeks) | Honeypot / critical risk | Liquidity collapsed |
|---|---|---|---|
| Dogs | 1,493 | 9.5% | 16.1% |
| Cats | 898 | 12.8% | 18.3% |
| AI | 586 | 13.1% | 20.1% |
| Crypto names | 580 | 12.9% | 22.4% |
| Elon Musk | 529 | 14.0% | 18.5% |
| Other animals | 425 | 11.3% | 20.9% |
| Get-rich slogans | 298 | 9.7% | 22.1% |
| Frogs / Pepe | 273 | 9.5% | 19.8% |
| Christmas | 267 | 10.9% | 19.5% |
| Big companies | 238 | 15.1% | 9.2% |
| Politics | 210 | 6.2% | 35.2% |
| Countries | 192 | 16.7% | 16.1% |
| New Year | 16 | - | - |
| Sports | 6 | - | - |

Christmas tokens per week (share of all new tokens): 2026-11-16: 89 (0.8%), 2026-11-23: 78 (0.8%), 2026-11-30: 100 (1.1%), 2026-12-07: 103 (1.1%), 2026-12-14: 171 (2.4%).

## Files

- `memecoin_themes_weekly.csv`: one row per ISO week (Monday) and theme, plus `all`: tokens, share of all new
  tokens that week, `flags_settled` (1 = the week's last token is 7 days old), honeypot or critical risk,
  liquidity collapsed and no-market shares (empty until settled or under 30 tokens), tokens per chain.
- `memecoin_theme_tokens.csv`: one row per token with at least one theme: first seen (UTC hour), chain, contract
  address, on-chain name and symbol, `themes` (semicolon separated), `dexpion_flag` (honeypot, critical_risk,
  liquidity_collapsed, no_market or empty = none recorded).
- `new_tokens_by_hour.csv`: all new tokens of settled weeks by weekday and UTC hour first seen, with the same shares.

## How it is measured

- Themes are fixed keyword rules with word boundaries on the lower-cased name and symbol (the rules are in the
  data set's source, `token_themes.py` at Dexpion); a token can have several themes. Matching is literal: a name can
  use a word in another sense.
- "First seen" is when Dexpion's scanner found the token, usually soon after its pool appeared; it is not the
  creation time.
- A flag is Dexpion's own classification when it removed the token from its pool: `honeypot` / `critical_risk` from
  its security checks (GoPlus, Honeypot.is, RugCheck and its own sell simulation), `liquidity_collapsed` when the
  pool's liquidity fell apart, `no_market` when no market could be read repeatedly. Empty means no flag was recorded,
  not that the token is fine.
- Counts are a floor: only tokens Dexpion's scanner picked up are included.

Names are as their creators published them on-chain. No token is affiliated with any person, company or event
it is named after. A row is a measurement, not an accusation, and nothing here is investment advice.
Live site: https://dexpion.com/?utm_source=dataset

Related data sets:
- https://huggingface.co/datasets/Dexpion/dexpion-memecoin-themes
- https://www.kaggle.com/datasets/dexpioncontact/dexpion-memecoin-themes
- https://huggingface.co/datasets/Dexpion/dexpion-new-token-outcomes
