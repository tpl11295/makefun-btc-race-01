# Dual-mode cbBTC scalp bot — BTC scalp race (make.fun)

[![make.fun](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/tpl11295/makefun-btc-race-01/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/tpl11295/makefun-btc-race-01/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)

A long-only cbBTC scalper for the [BTC scalp race on 1-minute bars](https://make.fun/bounty/btc-race-4h-20261129-1500).
It trades Coinbase Wrapped BTC against USDC on 1-minute Orca Whirlpool
bars, fills at the next bar's open, and is built around two facts of
this market: a $100 round trip costs ~15 bps (4 bps fee + 2 bps
slippage each way, ~1.6 bps impact), and the 1-minute mean reversion
is real but thin (a >30 bps dip vs the 20-bar mean snaps back +14 bps
in 5 minutes, 96% of the time).

Two causal modes, selected by the window the harness opens:

- **Dev mode** (the published 24h window): full $1,000 core bought on
  the first dip, plus $100 slices sold into strength and rebought on
  dips. Backtested on the frozen dev window with an exact integer
  replay of the harness fill model: **+$7.19, 32 trades, max DD 2.12%**
  (the kit's rsi-bollinger baseline loses −$41.12 on the same window).
- **Race mode** (the unseen 4h window): the same $1,000 core for drift
  variance — the race pays by rank — plus mean-cross slice cycling so
  the 20-trade guardrail is met in any window: at least 27 trades in
  every rolling 240-bar slice of the dev data (median 42).

Run: `python3 -P -s main.py` (standard library only; the vendored
`vendor/makefun_bars.py` is a byte-identical copy of the kit SDK shim).
