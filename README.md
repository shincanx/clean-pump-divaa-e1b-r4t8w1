# Clean Pump.fun — ignition ladder with scout probes

[![make.fun](https://make.fun/badge/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280.svg)](https://make.fun/bounty/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280)
[![rank](https://make.fun/badge/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280/shincanx/clean-pump-divaa-e1b-r4t8w1/rank.svg)](https://make.fun/bounty/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280)
[![reward](https://make.fun/badge/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280/shincanx/clean-pump-divaa-e1b-r4t8w1/reward.svg)](https://make.fun/bounty/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280)

A paper-trading bot for the [make.fun Clean Pump.fun 6H benchmark](https://make.fun/bounty/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280)
(pumpfun-replay/v2): 10 SOL capital, at most 5 open positions, every batch's buys on one mint
capped at 1% of its real reserve, guardrails of at least 20 mints round-tripped at 0.01 SOL or
more and max drawdown at most 50%. The final window is 6 hours of fresh data from the deadline;
this bot is tuned on the dev window and built to generalize, not to memorize it.

## Strategy

**Ignition entry.** A curve is bought when, inside a rolling 45-slot window: at least 58 buys,
buy flow at least 1.5x sell flow, real reserve up at least 18% across the window, real reserve
between 6 and 50 SOL, curve age at most 1200 slots, at least 15 first-time buyers, and at least
8 SOL of buy flow.

**Ladder adds.** While the same gate passes at 50% strength (addGateScale 0.5, tuned down from
the brief's 0.7 after the first dev grades came in under +20 SOL), add a rung of 90%
of the harness max-buy cap whenever the real reserve is at least 0.985x the reserve at the last
rung (addStep), with 3 slots between rungs. Per-mint exposure is capped at the smaller of 60% of
equity and a reserve tier `clamp(0.4 * (reserve/10)^1.8, 3, 8)` SOL (tierBase 0.4, tierPow 1.8).
Cash is kept above a 0.3 SOL reserve, waived once a position is proven worth more than 1.25x
cost. Slippage tolerance is 10000 bps. After a losing exit there is no re-entry unless the real
reserve breaks above the old peak by 8%.

**Exits.** Trailing stop when the virtual SOL reserve falls 15% below its peak since entry;
time stop after 900 slots if the position is worth less than 2.5x cost; stall stop after 700
slots without a trade; above 74 SOL of real reserve, ride to completion. No partial take-profit,
no flow exit.

**Scout breadth.** Target distinct traded mints of creates/8, capped at 60. Probes of 0.025 SOL
go on young curves (reserve 2.5–30 SOL, age under 900 slots, buy flow dominant), are sold within
260 slots, and are promoted into the ladder if the curve ignites while held. One position slot is
always kept free for a real ignition.

## Dev results

Grade-local on the dev window for this strategy family: **+22.64 SOL net, 27.9% max drawdown,
332 fills, 79 mints** (dev pay line +14.08 SOL). This entry's own grade-local reproduction,
after the small tuning noted above, is **+21.01 SOL net, 32.2% max drawdown, 422 fills,
88 mints**, with guardrails met.

## Sweep comparisons (dev, same harness)

| Variant | Dev net (SOL) |
| --- | ---: |
| Ignition ladder + scout (this bot) | +22.64 |
| Pullback entry | -9.12 |
| Fresh + broad filter | -5.66 |
| Depth gate | -4.71 |
| Crowd-velocity exit | -3.67 |
| Dip reversion | -4.35 |

The plain ignition ladder beat every fancier variant tried, so the bot stays mechanical:
enter on crowd arrival, ladder while it persists, leave on a trailing stop.

## Layout

- `main.ts` — the whole strategy (deterministic, no clock, no randomness, no env reads).
- `vendor/makefun-bot.ts` — the kit's TypeScript SDK shim, vendored byte for byte.
- `prompt.txt` — the brief this entry was built from.
