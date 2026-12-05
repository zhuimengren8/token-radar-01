# Token Radar

A ranking of protocols that have **no token yet**, scored by the value a token
launch could plausibly carry. The board is built from one sealed DefiLlama
snapshot dated **2026-11-14**, covering **758 protocols with at least $5M of
TVL**. Everything on the board is derived from that snapshot's own figures:
no protocol is hand-picked and no name is special-cased.

## The screen

A protocol is rankable when the snapshot records no token for it — no market
cap, no CoinGecko id, no symbol — and it is not a wrapped, staked or bridged
product of a token that already trades. The derivative screen drops the
Bridge, Canonical Bridge, Liquid Staking, Liquid Restaking, Restaked BTC and
CEX categories, names that carry a version marker (a pool of another
protocol), names containing the words *wrapped*, *staked* or *staking*, and
names that open with an exchange's name.

The board covers the whole screened universe, **178 rows** in all:

- the **40-protocol watchlist** — every pre-token protocol at or above the
  snapshot's $5M TVL floor;
- **138 early protocols** — every rankable pre-token protocol below that
  floor, so nothing in the screened universe is sampled away.

Protocols that already trade are set aside, not ranked: their market caps
are facts, and their market-cap-to-TVL ratios are the comps the model is
calibrated on.

## The model (radar-2)

Each row's implied value is one function of the snapshot figures:

```
implied = max(1, round(tvl_usd × comp(category) × growth × maturity))
```

- **comp(category)** — the median market-cap / TVL of the live-token
  protocols in the same category, shrunk toward the whole market's median
  with a prior weight of 3 and winsorised to 0.02×–2.0×, so a thin category
  borrows strength from the market instead of trusting one peer.
- **growth** — `1 + clamp(change_7d, −60, +120) / 100 × 0.5`, a bounded
  nudge from the last seven days of TVL movement.
- **maturity** — `0.6 + min(age_days, 1095) / 1095 × 0.4`, where age is the
  time since the protocol was first listed (365 days when unlisted): the
  longer a protocol has run with no token, the more of the multiple it earns.

Every row also carries a six-step **farm plan** derived from its own record —
category, chains, TVL and age decide the action, the capital ($50–$250), the
hold (30–60 days) and every step's cost and time.

## Deliverables

- `main.ts` — the entry program (Node 22, standard library only): reads the
  sealed snapshot, scores the board, writes the outputs below.
- `lib/model.ts` — the screen, the comps calibration and the scorer.
- `board.json` — the ranked board: 178 rows with model inputs and farm steps.
- `dossier.json` — the summary the judge reads, rebuilt and compared by the
  scorer.
- `dashboard/` — a static page (no framework, no network) with the ranked
  board, search and category/chain filters, a per-protocol detail view with
  the model's arithmetic and the farm plan, and the comps calibration table.
- `screenshots/` — three captures of the dashboard: the board, a detail
  view and a filtered view.

The public repository is
<https://github.com/zhuimengren8/token-radar-01>.

## Running it

```
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json|directory>
```

This writes `board.json`, `data.js` (the dashboard's dataset), the copied
`dashboard/` and `screenshots/`, and `dossier.json` into the output
directory. Open `out/dashboard/index.html` to read the board.

*Implied values are model estimates for ranking, not prices and not advice.
"No token" means no token on record in the snapshot, never proof a protocol
has none.*
