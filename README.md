# Token Radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar: it reads a sealed DefiLlama snapshot of every protocol
tracked, screens out the ones that already record a token and the wrapped,
staked or bridged products of tokens that already trade, and ranks the rest by
what their launch would be worth — then hands in a web dashboard with the
board, a detail view for each protocol and the steps to farm it.

## The model (radar-2)

Implied value is comps-calibrated, not a flat multiple:

```
implied = round(tvl_usd x comp(category)
                x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
                x (0.6 + min(age_days, 1095) / 1095 x 0.4))
```

`comp(category)` is the median market-cap / TVL of the live-token protocols in
that category, shrunk toward the market median with a prior weight of 3 and
winsorised to 0.02x–2.0x, so a thin category borrows strength from the market
instead of trusting one peer. Age is the time since the protocol was first
listed; an unlisted age uses 365 days. The board covers the whole watchlist
(40 protocols at or above the $50M floor) plus every rankable pre-token
protocol below the floor — 178 rows, nothing sampled, nothing hand-picked, no
protocol name special-cased.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

`main.ts` (Node 22, standard library only) reads the sealed snapshot, writes
`out/board.json` (the ranked board, each row with its implied value and farm
plan), `out/data.js` (the dashboard's dataset), copies `dashboard/` and
`screenshots/` to `out/`, and writes `out/dossier.json` with the vendored
`vendor/makefun-board.ts` library. Open `out/dashboard/index.html` in a browser
— the page is static and makes no network requests.

## Layout

- `main.ts` — the entry program
- `lib/model.ts` — the screen, the comps calibration and the farm plans
- `vendor/makefun-board.ts` — make.fun's dossier library, as the kit ships it
- `dashboard/` — the static page (index.html, app.css, app.js)
- `screenshots/` — the board, a protocol's detail view and a filtered view

" No token" means no token on record in the snapshot, never proof a protocol
has none. Implied values are model estimates for ranking, not prices, not
advice.

---

<sub>Entered on [make.fun](https://make.fun/?ref=sage-comet-40-3344&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
