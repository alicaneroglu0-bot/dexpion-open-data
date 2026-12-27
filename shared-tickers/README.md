---
license: cc-by-4.0
language:
- en
pretty_name: "Same ticker, different token"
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
- ticker
- duplicate-names
- liquidity
- solana
- bsc
- base
- ethereum
- journalism
- tabular
size_categories:
- 10K<n<100K
configs:
- config_name: outcomes
  default: true
  data_files: "pool_after_72h_by_order.csv"
- config_name: tickers
  data_files: "shared_tickers.csv"
- config_name: tokens
  data_files: "tokens_by_ticker-*.csv"
---

# Same ticker, different token

A ticker is not unique on a decentralized exchange: anyone can create another token with the same one. This data set
lists every new token Dexpion's scanner recorded on **Solana, BNB Chain, Base and Ethereum** since 2026-11-10, groups them
by ticker, and adds what was left in each measured pool 72 hours later.

**89,932 tokens, 27,557 tickers** · updated weekly · last update 2026-12-27 UTC · CC BY 4.0 (credit: "Source: Dexpion")

- 72,760 tokens (80.9%) share their ticker with at least one other token.
- 1,549 tickers were used by 10 or more tokens. Together those are 42,941 tokens.
- The second token with a ticker appeared 4.3 hours after the first (median); 28.2% of them came within an hour.

| Place in the order Dexpion saw the ticker | Pools measured | 90%+ of the pool gone after 72 h | 95% interval |
|---|---|---|---|
| Only token with its ticker | 1,515 | 46.5% | 44.0% to 49.0% |
| 1st with its ticker | 1,050 | 43.6% | 40.6% to 46.6% |
| 2nd to 9th | 3,214 | 58.0% | 56.3% to 59.7% |
| 10th to 49th | 2,029 | 72.1% | 70.1% to 74.0% |
| 50th or later | 818 | 77.8% | 74.8% to 80.5% |

This is a difference between groups, not a cause: tokens that arrive late under a popular ticker also differ in chain,
launchpad and size. The file has the same table for each chain.

Most used tickers: SI (375), JENSEN (314), MIHAO (300), DACITYCOIN (271), DCTY (246), TRUMP (244), ROCKSTAR (241), FOMO (239), ANTHROPIC (234), AI (227), SOL (223), ELON (206).

## Files

- `pool_after_72h_by_order.csv`: for all chains together and each chain, pools measured and pools that lost 90% or more,
  by place in the order. Rates are empty under 30 pools.
- `shared_tickers.csv`: one row per ticker used at least twice: tokens, different names, first and last seen, hours to the
  2nd and 10th token, tokens in the first 24 hours, tokens per chain, pools measured.
- `tokens_by_ticker-1.csv`, `-2.csv` and so on: one table in parts, one row per token: ticker, `seen_order`, tokens with the ticker, first seen (UTC), hours after the
  first, chain, contract address, on-chain symbol and name, pool at the first measurement and 72 hours later (US$).

## How it is measured

- Tickers are compared as written, in capitals, without spaces and a leading $. "GTA6" and "GTA" are two tickers. Tokens
  with an empty or placeholder symbol (such as UNKNOWN) are left out (1,144).
- `seen_order` is the order in which Dexpion's scanner saw the tokens. Number 1 is **not** a statement that a token is the
  original one, and later tokens are not called copies of it. Tokens created before 2026-11-10 are not in the record.
- The pool is measured the first time Dexpion finds $5,000 or more in it, and again after 72 hours. An empty field means no
  reading, not zero. Rates use tokens first seen since 2026-11-16, because the first days also hold older tokens.
- Counts are a floor: only tokens Dexpion's scanner picked up are included.

Names and tickers are as their creators published them on-chain. No token is affiliated with any person, company or event it
is named after. A row is a measurement, not an accusation, and nothing here is investment advice.

On the site: [meme coin statistics](https://dexpion.com/en/meme-coin-statistics/?utm_source=dataset),
[what memecoins are named after right now](https://dexpion.com/en/memecoin-narratives/?utm_source=dataset) and the
[data desk](https://dexpion.com/en/data-desk/?utm_source=dataset) for anyone who needs a number for an article.

Related data sets:
- https://huggingface.co/datasets/Dexpion/dexpion-memecoin-themes
- https://www.kaggle.com/datasets/dexpioncontact/dexpion-memecoin-themes
- https://huggingface.co/datasets/Dexpion/dexpion-new-token-outcomes

This folder leaves out the `tokens_by_ticker-*.csv` table. It is on Hugging Face and Kaggle under the name `dexpion-shared-tickers`.
