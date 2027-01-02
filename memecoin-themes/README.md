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

**69,053 new tokens** (12,930 with at least one theme) · updated daily · last update 2027-01-02 UTC · CC BY 4.0
(credit: "Source: Dexpion")

Settled weeks (each token at least 7 days old): honeypot or critical risk 13.5% of all new tokens,
liquidity collapsed 19.5%.

| Theme | Tokens (settled weeks) | Honeypot / critical risk | Liquidity collapsed |
|---|---|---|---|
| Dogs | 2,138 | 9.5% | 16.4% |
| Cats | 1,312 | 13.1% | 17.3% |
| Crypto names | 1,179 | 14.4% | 20.3% |
| AI | 1,109 | 11.7% | 23.4% |
| Elon Musk | 799 | 13.9% | 20.8% |
| Christmas | 696 | 14.8% | 17.2% |
| Other animals | 626 | 10.1% | 19.0% |
| Frogs / Pepe | 491 | 12.0% | 18.7% |
| Get-rich slogans | 423 | 9.9% | 22.0% |
| Big companies | 412 | 11.9% | 22.6% |
| Politics | 353 | 7.9% | 32.6% |
| Countries | 321 | 18.1% | 20.2% |
| New Year | 35 | 20.0% | 14.3% |
| Sports | 18 | - | - |

Christmas tokens per week (share of all new tokens): 2026-11-16: 88 (0.8%), 2026-11-23: 78 (0.8%), 2026-11-30: 102 (1.1%), 2026-12-07: 104 (1.1%), 2026-12-14: 324 (3.3%), 2026-12-21: 700 (6.2%), 2026-12-28: 9 (0.1%).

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

On the site, updated through the day: [what memecoins are named after right now](https://dexpion.com/en/memecoin-narratives/?utm_source=dataset),
[meme coin statistics](https://dexpion.com/en/meme-coin-statistics/?utm_source=dataset),
[rug pull statistics](https://dexpion.com/en/rug-pull-statistics/?utm_source=dataset) and the
[data desk](https://dexpion.com/en/data-desk/?utm_source=dataset) for anyone who needs a number for an article.

Related data sets:
- https://huggingface.co/datasets/Dexpion/dexpion-memecoin-themes
- https://www.kaggle.com/datasets/dexpioncontact/dexpion-memecoin-themes
- https://huggingface.co/datasets/Dexpion/dexpion-new-token-outcomes
