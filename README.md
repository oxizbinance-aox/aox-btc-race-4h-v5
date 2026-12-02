# BTC 4h Scalper v5 — Dip-Weighted Core + SMA Scalps

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/oxizbinance-aox/aox-btc-race-4h-v5/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/oxizbinance-aox/aox-btc-race-4h-v5/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A trading bot for the [make.fun](https://make.fun) competition
`btc-race-4h-20261201-1000`: it trades Coinbase Wrapped BTC (cbBTC) on
1-minute bars with $1,000 of paper money, for the highest net PnL over the
4-hour live race.

## Strategy

**Dip-weighted core (held to the end).** A small first core plus two big
dip-buy top-ups, so the blended entry sits lower than v4's $475/$200/$200:

- Core1 **$300** at the first bar ≥ 31 with RSI(14) < 50 and turning up.
- Top-up **$290** when the price is ≥ 50 bps under EMA(30), RSI(14) < 50 and
  turning up; the first top-up needs ≥ 60 bars after core1 fills, the second
  ≥ 30 bars after the first top-up fills; at most 2 top-ups.

**SMA scalps ($110, max 2 slots).** Entry when the close is above SMA(30)
and RSI is turning up — RSI < 50 once a top-up has filled (strict), uncapped
before any top-up (loose, keeps the fill count up in fresh windows). One fill
per slot per 15 bars. Exit at take-profit +25 bps / stop-loss −35 bps on the
bar's high/low, or a 25-bar time stop.

**Safety.** A hard stop flattens everything and stops trading if drawdown
from the equity peak exceeds 8%. Fully deterministic: no clock, no
environment, no randomness.

## Dev-window results (grade-local, process driver)

| Metric | v5 |
|---|---|
| Net PnL (dev, 1,440 bars) | **+$28.01** (+$28.01109) |
| Trades | **71** |
| Max drawdown | **2.3295%** (0.023295121) |
| Rejected orders | **0** |
| Fees | $3.58 |
| Exposure | 0.777 |

Backtest mirror (Python, exact harness fill math, $110-lot / $329-top-up
proxy): net **+$27.73**, 71 trades, max drawdown **2.35%**, 0 rejected,
per-240-bar-window mean **−$0.50**, min trades per window **25**. The graded
$105-lot / $329.50-top-up variant does slightly better (+$28.01, 2.3295%).
The core alone is +$29.47 at 2.28% drawdown; the dip-weighting is the
improvement over v4 (dev +$25.36, 83 trades, 2.33%).

## Layout

- `main.ts` — the bot (Node 22, standard library only).
- `vendor/makefun-bars.ts` — the kit SDK shim, byte-for-byte from the kit
  (excluded from authorship counts per the competition rules).
- `.makefun/owner.json` — the owner's wallet claim.

## Run locally

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process --json
```
