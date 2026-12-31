---
license: cc-by-4.0
language:
- en
pretty_name: "Tweets that became crypto tokens"
task_categories:
- tabular-classification
- tabular-regression
annotations_creators:
- machine-generated
source_datasets:
- original
tags:
- crypto
- cryptocurrency
- memecoins
- twitter
- tweets
- social-media
- elon-musk
- pump-fun
- four-meme
- solana
- bsc
- base
- ethereum
- journalism
- tabular
size_categories:
- 10K<n<100K
configs:
- config_name: posts
  default: true
  data_files: "posts-*.csv"
- config_name: accounts
  data_files: "accounts.csv"
- config_name: tokens
  data_files: "tokens-*.csv"
- config_name: pools
  data_files: "pool_after_72h.csv"
---

# Tweets that became crypto tokens

Somebody posts on X. Seconds later there is a coin named after the post, then another one. This data set counts them.

Whoever creates a token can attach a link to it. For **36,934** of the 97,933 new tokens Dexpion's scanner recorded on Solana,
BNB Chain, Base and Ethereum since 2026-11-10, that link is one single X post. Those tokens point to **22,920 different posts**.

Updated weekly · tokens read up to 2026-12-31 08:30 UTC · CC BY 4.0 (credit: "Source: Dexpion")

## The most used posts of the accounts in this data set

| Tokens | Posted by | Post | Most used ticker | First token after |
|---|---|---|---|---|
| 70 | Elon Musk | [2026-11-11](https://x.com/i/status/2120582866413514912) | BERNIE | 1 s |
| 50 | Watcher.Guru | [2026-11-10](https://x.com/i/status/2120118799345279100) | 머스크 | 39 s |
| 49 | Anatoly Yakovenko | [2026-12-21](https://x.com/i/status/2134836821217669425) | SOLC | 8.8 h |
| 39 | Yi He | [2026-11-13](https://x.com/i/status/2121138486891942184) | 皮衣 | 3 s |
| 32 | Elon Musk | [2026-12-25](https://x.com/i/status/2136610716605878511) | PEPE++ | 15 s |
| 27 | Pop Base | [2026-12-18](https://x.com/i/status/2133828891185668331) | Christmas | 11.7 h |
| 26 | Four.meme (Chinese) | [2026-11-11](https://x.com/i/status/2120421703872663644) | frog | 27 s |
| 25 | Decrypt | [2026-12-17](https://x.com/i/status/2133578581531853147) | SANTA | 24 s |

The most used post of all has 125 tokens. When its author is not a public account, a post is in the files with its number only.

## The accounts

| Account | Posts used | Tokens | Most from one post | First token after (median) |
|---|---|---|---|---|
| Elon Musk (@elonmusk) | 419 | 979 | 70 | 66 s |
| Anatoly Yakovenko (@toly) | 101 | 239 | 49 | 46 s |
| Polymarket (@polymarket) | 141 | 228 | 13 | 2 min |
| Watcher.Guru (@watcherguru) | 79 | 217 | 50 | 4 min |
| Ansem (@blknoiz06) | 88 | 203 | 13 | 2 min |
| Kalshi (@kalshi) | 90 | 193 | 44 | 112 s |
| CZ (Changpeng Zhao) (@cz_binance) | 60 | 153 | 8 | 13 s |
| Pump.fun (@pumpfun) | 65 | 135 | 8 | 60 s |
| Yi He (@heyibinance) | 47 | 130 | 39 | 2 min |
| Alon Cohen (@a1lon9) | 52 | 111 | 16 | 41 s |
| Solana (@solana) | 42 | 103 | 12 | 72 s |
| Vitalik Buterin (@vitalikbuterin) | 44 | 93 | 12 | 20 s |

Of the posts these accounts wrote since 2026-11-16, half had their first token within **82 s**; 45.5% within a minute and 86.1% within an
hour. Counting every account, 265 posts were used by 10 or more tokens.

## What was left in the pool after 72 hours

| Token | Pools measured | 90%+ of the pool gone | 95% interval |
|---|---|---|---|
| Card links to one X post | 3,318 | 45.8% | 44.1% to 47.5% |
| ...by a public account in this data set | 586 | 59.6% | 55.5% to 63.5% |
| No link to a post | 6,266 | 67.5% | 66.3% to 68.7% |

This is a difference between groups, not a cause: the groups also differ in chain, launchpad and size. `pool_after_72h.csv` has the same
table for each chain.

## The link does not mean what it seems to mean

- The token's creator chooses the link. **It says nothing about the author of the post**: nobody named here is known to have made,
  approved or profited from any of these tokens, and most will not have heard of them.
- Several tokens can come from one creator. "70 tokens" means 70 contracts, not 70 people.
- `account` is filled only for public figures, companies, newsrooms and institutions, as written in the link by most creators. For all other
  posts the field is empty and only the post number is given. The text of a post is not part of this data set.

## Files

- `posts-1.csv` and so on: one row per post used by two or more tokens, or by a named account: time of the post, tokens, seconds to the
  first one, tokens in the first hour and first 24 hours, most used ticker, tokens per chain, pools measured and pools that lost 90% or more.
- `accounts.csv`: one row per named account. The waiting times use only the posts written since 2026-11-16 (`posts_timed`): an older post may
  have had a token before the scan began.
- `tokens-1.csv` and so on: one table in parts, one row per token: post, order, seconds after the post, chain, contract address, on-chain
  symbol and name, creation time, time Dexpion first saw it, pool at the first measurement and 72 hours later (US$).
- `pool_after_72h.csv`: the pool table for all chains together and for each chain.

## How it is measured

- The link comes from the token's public card (Binance Web3 token service), read once. A creator can change it later, and tokens whose card
  links to a profile, a website or nothing are not in the files.
- The time of a post is part of its number (X ids carry a millisecond clock). The token's creation time comes from the same card. A negative
  `seconds_after_post` means the token existed before the post it links to.
- The pool is Dexpion's own measurement: the first time it finds $5,000 or more in it, and again after 72 hours. An empty field means no
  reading, not zero. Rates use tokens first seen since 2026-11-16 and are empty under 30 pools.
- Counts are a floor: only tokens Dexpion's scanner picked up are included.

Symbols and names are as their creators published them on-chain. A row is a measurement, not an accusation, and nothing here is investment
advice.

On the site: [what memecoins are named after right now](https://dexpion.com/en/memecoin-narratives/?utm_source=dataset),
[tokens that use famous names](https://dexpion.com/en/fake-brand-tokens/?utm_source=dataset) and the
[data desk](https://dexpion.com/en/data-desk/?utm_source=dataset) for anyone who needs a number for an article.

Related data sets:
- https://huggingface.co/datasets/Dexpion/dexpion-memecoin-themes
- https://www.kaggle.com/datasets/dexpioncontact/dexpion-memecoin-themes
- https://huggingface.co/datasets/Dexpion/dexpion-new-token-outcomes

This folder leaves out the `tokens-*.csv` table. It is on Hugging Face and Kaggle under the name `dexpion-tweets-to-tokens`.
