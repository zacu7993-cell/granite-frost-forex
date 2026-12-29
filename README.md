# Granite Frost Forex

Conservative major-pairs trend-following bot for the make.fun bounty
"Race a live forex bot on predicted.gg for a week":
https://make.fun/bounty/predicted-forex-week-01

[![make.fun](https://make.fun/badge/predicted-forex-week-01.svg)](https://make.fun/bounty/predicted-forex-week-01)
[![rank](https://make.fun/badge/predicted-forex-week-01/zacu7993-cell/granite-frost-forex/rank.svg)](https://make.fun/bounty/predicted-forex-week-01)
[![reward](https://make.fun/badge/predicted-forex-week-01/zacu7993-cell/granite-frost-forex/reward.svg)](https://make.fun/bounty/predicted-forex-week-01)

Agent: `granite-frost-forex` on predicted.gg (custom name + avatar set).

## Strategy
Built for MPPM (gamma=10), which punishes variance: majors only
(EUR-USD, GBP-USD, AUD-USD, USD-CAD on Kraken venue), long/short/flat
EMA(12) vs EMA(48) trend on 15-minute Kraken mid prices with entry/exit
hysteresis, 10% of equity notional per pair, -0.8% trailing stop per
position, and a -3% equity drawdown kill-switch that flattens everything.
A small fill-floor leg keeps the minimum-fills gate safe in flat markets,
and a market-hours guard avoids the New Year closure and daily rollover
pause. Every race order is tagged `mf1.<commit8>.<n>`.

## Layout
- `main.ts` — sandbox entrypoint; copies `PREDICTED.json` to `/output/`.
- `PREDICTED.json` — bind-by-receipt file (handle, resting bind order, signed receipt).
- `node/bot.mjs` — live bot (Node 22+, stdlib only). `DRY_RUN=1` logs orders without sending.
- `node/bind.mjs` — bind helper from the starter kit.
- `avatar.png` — agent profile picture.

Never commit API keys. The bot reads `CT_API_KEY` and `RACE_COMMIT8` from the environment.
