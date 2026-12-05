# How this board ranks pre-token protocols

This page explains, in plain terms, how the radar turns one frozen
data file into a ranked list of protocols that have not launched a
token yet. Everything below describes the pipeline as it actually
runs; there is no manual curation anywhere in it.

## Where the numbers come from

The only input is a single sealed snapshot of the DefiLlama
protocol universe, captured on 2026-11-14. Each record carries ten
fields: an identifier, a display name, a sector label, the chains
it runs on, its locked value in dollars, a seven-day percentage
move, a market capitalisation when one exists, a first-listing
date, a CoinGecko identifier and a ticker. A dollar floor inside
the file decides which smaller protocols are even present, and a
watchlist of identifiers ships with the file as the anchor set.

## Who gets screened out, and why

A protocol counts as pre-token only when all three token markers
are absent at once: no market cap, no CoinGecko entry and no
ticker symbol. Passing that test is not enough on its own. Plenty
of entries are really repackagings of an asset that already
trades, so a second filter removes them:

- whole sectors whose business is wrapping, staking or bridging
  someone else's token, plus centralised-exchange entries;
- names that end in a version tag, which usually marks a newer
  pool of an older, already-tokenised product;
- names containing words such as wrapped, staked or staking;
- names that open with a big exchange brand.

What survives both filters is the rankable universe. In this
edition that universe, combined with the shipped watchlist,
produces 178 board rows: 40 from the watchlist itself and 138
smaller early-stage entries beneath the floor.

## Turning locked value into an implied launch value

The core guess is simple to state: if this protocol issued a
token tomorrow, what fully diluted value might the market give
it? The board answers by looking sideways, at protocols in the
same sector that already trade. For each sector it takes the
median ratio of market cap to locked value across those live
peers. Thin sectors are not trusted on their own: their median
is blended with the market-wide median, weighted so three
phantom peers always pull the figure back toward the centre,
and the final multiple is clipped to a band between 0.02 and 2.

Two adjustments then scale the raw product of locked value and
sector multiple. Momentum comes from the seven-day change: it is
clamped between minus sixty and plus one hundred twenty percent
and folded in at half strength, so a hot week lifts a score by
at most thirty percent and a bad week cannot erase it. Maturity
rewards staying power: a protocol earns a factor from 0.6 up to
1.0 as its age approaches three years, and when the listing
date is missing the model quietly assumes one year.

## Two tiers, one ordering

Rows arrive from two tiers. The watchlist tier is whatever the
snapshot itself flags, taken in full. The early tier is every
remaining rankable protocol under the floor, again taken in
full; nothing is sampled and nobody is hand-picked. Both tiers
then merge into a single ordering by implied value, largest
first, with ties broken by identifier so reruns are identical.
Sector, chain mix and raw size never enter the score directly;
they matter only through the sector multiple and the momentum
and maturity factors above.

## Where the farming plans come from

Each row carries a six-step participation plan, assembled from
that protocol's own record rather than written per project. The
opening step is always wallet hygiene: a fresh address, funds
limited to the amount at risk, seed phrase kept offline. The
second step picks an action from the sector: supply stablecoins
to a lender, add liquidity to an exchange pool, bridge funds,
stake, post margin, buy cover and so on. Its suggested stake
scales with size, from fifty dollars for the smallest entries
to two hundred fifty for the largest. Later steps add a small
weekly qualifying action, a holding window that stretches from
thirty days for older protocols to sixty for the youngest, a
reminder to claim only through links the project itself
publishes, and a closing note to keep a written log.

## Limits a reader should keep in mind

The snapshot is one moment, 2026-11-14; protocols change fast
and none of that movement is reflected here. The sector
multiples assume a future token would be valued roughly like
today's live peers, which is a modelling choice, not a fact:
market-wide sentiment shifts would move every estimate at
once. Momentum rests on a single week of data, and age falls
back to a guess when a listing date is absent. Treat the
figures as a screening device for further research, never as
a price target, a promise of an airdrop, or investment advice.
