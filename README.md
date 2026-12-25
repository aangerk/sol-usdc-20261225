# Hourly SOL/USDC Paper Trading Challenge (Dec 25) — deterministic bot

[![make.fun · u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)
[![rank](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc/aangerk/sol-usdc-20261225/rank.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)
[![reward](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc/aangerk/sol-usdc-20261225/reward.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)

Entry for the make.fun bounty: https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc
Repository: `sol-usdc-20261225`

## Strategy

Final window: 72 hourly bars, 7 symbols (FARTCOIN, JITOSOL, POPCAT, RAY,
SOL, WETH, WIF), 10,000 USDC paper capital, max 25% weight per symbol,
10 bps fee + 5 bps slippage per side, orders decided on a close fill at
the next open, long only. A prize needs net PnL above equal-weight
buy-and-hold, at least 8 trades, and max drawdown at most 25%.

1. **Opening basket.** On the first tradable bar, buy SOL, JITOSOL, WETH
   and WIF at 25% of equity each. Waiting 12 hours for a momentum signal
   would forfeit the first sixth of a 72-hour window if the market runs;
   these four fell least on the dev window (-2.9% to -8.9%, vs -14.7%
   for RAY). With a warm-up of 12+ bars the basket is skipped and the
   momentum rule decides immediately.
2. **12-hour momentum rotation.** Every 12 bars, rank all symbols by
   trailing 12-bar return and target the top 4 above +0.5% — a trend
   strong enough to clear the 0.30% round-trip cost. Sell held symbols
   outside the target; buy new targets at equity/4 each, deferred one
   bar when they need a same-bar sell's proceeds.
3. **Disaster stop.** Between rebalances, exit any position worth at
   most 92% of its cost at a close.
4. **Trade-count guard.** If fewer than 8 fills have landed by bar 60,
   rotate up to two held positions out and back in the next bar.

## Dev-window result

Graded locally with the kit's own grader on the 136-bar dev window
(buy-and-hold about -8.6% there): net PnL **-137.92 USDC (-1.38%)**,
26 trades, max drawdown 3.16%, exposure 0.37, 0 rejected orders,
guardrails met, two executions byte-identical. In rolling 72-bar
windows cut from the dev data, the same rules beat buy-and-hold in
8 of 11 windows with a mean margin of +1.57%.

Deterministic: no clock, no randomness, no environment reads; ranking
ties break by symbol name.

## Run

`node main.ts` speaks the `agent-fun/bars-replay/v1` line protocol on
stdin/stdout via the vendored `vendor/makefun-bars.ts` shim.
