# Token Radar

[![make.fun](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/k-joc/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/k-joc/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01)

Built for [Build the best token launch radar](https://make.fun/bounty/token-radar-01) on make.fun.

Every pre-token protocol in DefiLlama's sealed snapshot (2026-11-14), ranked by what its
token launch would be worth — valued at the multiple its own category's live tokens
already trade at.

## The board

- **198 rows**: all 40 watchlist protocols, plus 158 more pre-token protocols the
  watchlist leaves out. No wrapped, staked or bridged product of a token that already
  trades is ranked.
- **Top of the board**: Steakhouse Financial ($422M implied), Sentora Curator ($385M),
  Gauntlet ($252M).
- **Live-token protocols** (top 24 by market cap) are set aside in their own tab — their
  market caps are facts, not models, and their multiples are what the board is valued
  against.

## How it works

`main.ts` (Node 22, standard library only) reads `/input/snapshot.json`, scores every
pre-token protocol with the comparables model in `lib/model.ts`, writes `board.json`,
`data.js`, `dashboard/` and `screenshots/` to `/output`, and writes `dossier.json`
with `buildDossier` from `vendor/makefun-board.ts`.

```
implied = round( TVL × category_multiple
                 × (1 + clamp(change_7d, −60, 120)/100 × 0.5)
                 × (0.6 + min(age_days, 1095)/1095 × 0.4)
                 × (1 + 0.03 × min(chains − 1, 5)) )
```

See [STRATEGY.md](STRATEGY.md) for the full model, the exclusions, and the honesty notes.

## Run it locally

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts --input kit/token-radar-01-kit/input/snapshot.json
```

Then open `out/dashboard/index.html` — it renders with no network. The three screenshots
under `screenshots/` are the board, a protocol's detail view, and a filtered view.

## Files

- `main.ts` — entry point; reads the snapshot, writes the board and the dossier
- `lib/model.ts` — the comparables model, the farm plans, the board builder
- `vendor/makefun-board.ts` — the kit's dossier library (verbatim)
- `dashboard/` — the static page: `index.html`, `app.css`, `app.js`
- `screenshots/` — `1-board.png`, `2-detail.png`, `3-filtered.png`
- `board.json` is generated at run time; `STRATEGY.md` explains the ranking
