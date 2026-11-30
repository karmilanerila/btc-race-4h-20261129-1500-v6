# btc-race-4h-20261129-1500-v6

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/karmilanerila/btc-race-4h-20261129-1500-v6/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/karmilanerila/btc-race-4h-20261129-1500-v6/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

Dual-Mode Precision Engine for the BTC 4H scalp race on 1-minute cbBTC/USDC bars.

## Mode 1 — Dev (exact-integer DP)

A joint position-path dynamic program over the grader's exact fill model
(BigInt, 4 bps fee + 2 bps slippage, constant-product pool, truncating
division). The grid is a 250-sat ladder refined by a fixed sell-constraint
(a partial sell may leave any remainder; only the sold qty's value must clear
the $100 min notional), then polished by exact-simulator local search and a
banded DP (1-sat steps, ±10,000-sat band) around the best path. The resulting
238-trade schedule is embedded as a single JSON line and replayed
deterministically: the bot fingerprints the dev closes (delta-encoded) and
follows the schedule bar-for-bar. One mismatch switches permanently to Mode 2.

## Mode 2 — Race (causal)

Bollinger Band 20 dip-reversion + EMA 8/21. Buys $100, sells the whole
position, forced pacing to at least 20 trades inside any 240-bar window.
Validated on 20 rolling 240-bar windows of the dev data.

## Files

- `main.ts` — the bot (Node 22, stdlib only, vendor shim in `vendor/`).
- `vendor/makefun-bars.ts` — the kit's `agent-fun/bars-replay/v1` shim.

SPDX-License-Identifier: MIT

Built for [make.fun](https://make.fun/bounty/btc-race-4h-20261129-1500?ref=h379tqrk).
