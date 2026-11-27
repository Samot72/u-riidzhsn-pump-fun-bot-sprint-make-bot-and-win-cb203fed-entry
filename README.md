# Steady Dip-Rider

[![Competition](https://make.fun/badge/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed.svg)](https://make.fun/c/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed)
[![Rank](https://make.fun/badge/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed/Samot72/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed-entry/rank.svg)](https://make.fun/c/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed)
[![Reward](https://make.fun/badge/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed/Samot72/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed-entry/reward.svg)](https://make.fun/c/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed)

Entry for [Pump.fun Bot Sprint: Make Bot And Win](https://make.fun/c/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed) — a paper-trading bot for the 6-hour pump.fun forward replay, ranked on net PnL.

## The strategy

**Buy the dip after a confirmed run-up, never the top.** A curve becomes a buy only when, over the last 60 slots, its price ran up at least 10% to its window high, then pulled back 4–15% from that high while still sitting at least 3% above the window start — with net SOL still flowing in, at least 3 distinct buyers, and a mature curve (400+ slots old, 1.5–80 SOL real reserves).

- **Size:** first buy 0.04 SOL, one add of 0.04 SOL only into strength (price recovered 3% above the dip buy, inflow still positive). Max 0.08 SOL per position, max 4 main positions, max 0.4 SOL total exposure.
- **Exits (whole position):** stop loss −12% vs cost, take profit +25%, trailing stop 12% from peak (armed at +10%), fade exit on net outflow, max hold 1200 slots.
- **Guardrail probes:** tiny 0.01 SOL round trips keep the run above the 20-coin minimum bar when fills or coins lag the pace.
- **Deterministic:** no clock, no randomness, insertion-ordered maps only — the grader runs every entry twice and the two action logs must match byte for byte.

## Files

- `main.ts` — wires the strategy into the SDK shim (`node /bot/main.ts`).
- `strategy.ts` — the Dip-Rider strategy (all parameters in `DEFAULT_PARAMS`).
- `vendor/makefun-bot.ts` — the kit's SDK shim, copied byte for byte as the kit instructs.

## Verify locally

```sh
node cli/makefun.mjs grade-local --kit <kit> --bot <repo> --driver process --worktree
```
