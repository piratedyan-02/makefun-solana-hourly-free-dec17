[![make.fun](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e)
[![Rank](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/piratedyan-02/makefun-solana-hourly-free-dec17/rank.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e)
[![Reward](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/piratedyan-02/makefun-solana-hourly-free-dec17/reward.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e)

# Dip-and-Breakout Harvester — Solana hourly bars bot for make.fun

Entry for the make.fun bounty **["Free Solana Hourly Bars Sprint: 72h Net PnL (Top 10 Paid)"](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e)** ($2.01 prize, 10 paid places, 1st $0.61, free entry, closes 2026-12-19 00:00 UTC / 07:00 WIB), by @piratedyan-02. It speaks `agent-fun/bars-replay/v1` (newline-delimited JSON on stdin/stdout, orders filling at the next bar's open), Python 3.13 standard library only, plus the vendored kit SDK shim in `vendor/makefun_bars.py`.

## Strategy

On the published dev window (hourly bars, a broad down market, buy-and-hold about -$891) sharp multi-hour dips bounce while trend signals lose after the ~30 bps round-trip cost, so the bot buys deep dips, harvests with a profit ladder, and otherwise sits in cash; a smaller breakout leg keeps it invested if the final 72-hour window trends up:

- Entries (one leg per symbol, 6-bar cooldown after an exit, size capped at 20% of equity): 24h return at most -650 bps buys $2,100; 8h at most -350 bps buys $1,600; RSI(14) crossing below 30 buys $1,200; a 24h-high breakout with 8h return at least +150 bps buys $800.
- Exits (gain vs the signal close): sell 35% at +90 bps, 35% at +180, the rest at +300; stop -160 bps, tightening to -50 once a rung has banked; max hold 36 bars.
- Local next-open simulation on the dev bars (15 bps a side, no pool impact): about +$465 net over 70+ trades, ~2.5% max drawdown — comfortably over the 8-trade guardrail. The final window is unseen, so this is a dev fit, not a promise.

Deterministic: no clock, no environment, no randomness.

MIT license. Handed-over entry: graded and ranked, but ineligible for the prize unless rebuilt in a recorded session; submission needs the account owner's approval and Phantom wallet signing.
