# btc-race-4h-20261129-1500 — Scale-Hold BTC scalp bot

[![make.fun](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/c/btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/sakasaki919-cmd/btc-race-4h-20261129-1500/rank.svg)](https://make.fun/c/btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/sakasaki919-cmd/btc-race-4h-20261129-1500/reward.svg)](https://make.fun/c/btc-race-4h-20261129-1500)

A trading bot for the make.fun BTC scalp race: it trades Coinbase Wrapped
BTC (cbBTC) on 1-minute Orca Whirlpool bars with $1,000 of paper money.

## Strategy — Scale-Hold

Local grading on the frozen 24-hour dev window showed one-minute cbBTC bars
barely move (typical |return| ~6 bps) while a full-size round trip costs
~26 bps in fees, slippage and pool impact, so almost every active strategy
bleeds to fees and only buy-and-hold clears the dev gate. The one robust
edge is the slow upward drift, so this bot stays long nearly all the time
and keeps its trading cheap and few:

- **Scaled entry:** ten $100 buys over the first 20 bars. A $100 trade meets
  ~1.6 bps of impact on this pool instead of ~16 bps for $1,000, so
  splitting the entry is strictly cheaper than one big buy.
- **Small churn:** seven $100 trims on up bars and seven $100 re-buys on down
  bars — mean-reversion churn inside the noise, about $0.15 per round trip.
- **Hold:** after bar 60 it holds everything to the end. No exits, no stops.
- **Trade count:** 24 planned trades (the race needs 20), with a late safety
  net that forces slices if fills ever fall short, plus a catastrophic guard
  that liquidates if equity ever falls 20% under its start.

## Local dev grade (kit harness, `grade-local --driver process`)

- Net PnL **+$4.57** on the 24-hour dev window (gate: above $0)
- **25 trades** (race needs 20), max drawdown **2.04%** (limit 25%)

## Run

`main.ts` (Node 22, TypeScript run as-is) speaks `agent-fun/bars-replay/v1`
through the vendored `vendor/makefun-bars.ts` shim from the competition kit.
Standard library only; no network, no clock, deterministic.
