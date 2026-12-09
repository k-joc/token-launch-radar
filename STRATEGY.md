# Token Radar — strategy (model `radar-2`)

## What the board is

A radar for token launches that have not happened yet: every protocol in the sealed
DefiLlama snapshot (2026-11-14) that records no token, ranked by what its token would be
worth if it launched at the multiple its own category's live tokens already trade at.

## The model

```
multiple   = median mcap/TVL of live-token protocols in the same category
             (≥3 comparables), blended 50/50 with the whole-market median (0.169x),
             clamped to [0.05, 0.75]
implied    = round( TVL × multiple
                    × (1 + clamp(change_7d, −60, 120)/100 × 0.5)
                    × (0.6 + min(age_days, 1095)/1095 × 0.4)
                    × (1 + 0.03 × min(chains − 1, 5)) )
```

- **Comparables, not a flat multiple.** A flat 0.25×TVL values every category the same,
  even though the snapshot's own live tokens show categories trade very differently:
  Dexs at ~0.26×, Basis Trading ~0.33×, RWA ~0.22×, Lending ~0.15×, Liquid Staking
  ~0.10×. Valuing a launch at its category's multiple is what a reader can check and
  what the market already says.
- **Growth** rewards protocols whose TVL is rising and penalises shrinking ones, clamped
  so one wild week cannot dominate.
- **Maturity** rewards protocols that have run a long time with no token — a launch after
  years of operation is a bigger event than one after a month.
- **Breadth** gives a small premium for operating on more chains.
- **No name is special-cased.** The multiples are recomputed from the snapshot on every
  run; the same function scores every row.

## What is ranked, and what is left out

- **Ranked (198 rows):** every pre-token protocol the exclusion rule keeps — all 40
  watchlist protocols, plus 158 more the watchlist leaves out. The watchlist is the
  floor, never the ceiling.
- **Left out of the ranking:** wrapped, staked and bridged products of tokens that
  already trade (categories Bridge, Canonical Bridge, Liquid Staking, Liquid Restaking,
  Restaked BTC, CEX; names with a whole word wrapped/staked/staking; names beginning
  with an exchange name; version markers). The starter's flat rule would put WBTC,
  Base Bridge, Coinbase Bridge and Binance staked ETH at the top of the board — ranking
  Bitcoin and ETH as if they had not launched. This board does not.
- **Set aside, not mixed in:** the 24 largest live-token protocols by market cap, shown
  in their own tab with their market caps. Their multiples are what the board is valued
  against, so they are the model's inputs, not its rows.

## The top of the board

| Rank | Protocol | TVL | Implied value |
| --- | --- | --- | --- |
| 1 | Steakhouse Financial | $2.75B | $422M |
| 2 | Sentora Curator | $2.76B | $385M |
| 3 | Gauntlet | $1.58B | $252M |
| 4 | USDD | $1.06B | $153M |
| 5 | Veda | $1.56B | $125M |

Risk curators dominate the top because they hold the largest pre-token TVL and their
category's comparables are thin, so they fall back toward the whole-market multiple —
the model says so in each row's detail view, where every multiplier is shown.

## Farm plans

Each row carries six steps, derived from the protocol's own record (category, chains,
TVL, age) — a category-specific action, a second qualifying action, a weekly routine, a
hold of 30–60 days, and a claim step that names the protocol's own points page. Capital
is $50–$250 by TVL; every step states its cost and its time. Nothing in a plan is
written for a named protocol by hand.

## Honesty notes

- "Records no token" is the snapshot's record, not proof: a protocol on this board may
  still have a token its DefiLlama record does not carry. The dashboard says so.
- Implied value is this entry's own claim, never make.fun's, and never a prediction
  that a token is issued, or when.
- The snapshot is sealed: the board is identical on every run, and the dashboard
  recomputes each row's number in the page so the code and the board can be checked
  against each other.
