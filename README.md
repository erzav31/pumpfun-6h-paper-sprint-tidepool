# Tidepool Reserve — Pump.fun Paper Sprint (5 SOL inflow, 1000-slot maturity, bank half at +100%)

![make.fun](https://make.fun/badge/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe.svg)
![rank](https://make.fun/badge/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe/erzav31/pumpfun-6h-paper-sprint-tidepool/rank.svg)
![reward](https://make.fun/badge/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe/erzav31/pumpfun-6h-paper-sprint-tidepool/reward.svg)

Entry for [Pump.fun Paper Sprint: Sharpest 6h Trader Wins](https://make.fun/bounty/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe) — a paper SOL trading bot on a replay of pump.fun chain data (agent-fun/replay/v2). Starts with 10 SOL paper.

## Strategy in one paragraph

Only buy curves that already proved themselves: mature (1,000+ slots old), at least **5 SOL** net buy inflow in the last 30 slots, up at least **30%** inside that window and still near its window high, spread across 8+ buyers with no single wallet over 35% of the buys. Start small (**0.10 SOL**), pyramid only into strength up to **2.50 SOL** per coin, at most 5 momentum positions at once, max 8 SOL exposure, and always keep a **0.50 SOL** cash reserve so sells stay payable.

Exits: bank half at **+100%**, then a **50%** trailing stop (armed at +30%). Hard stop **-30%**. Exit at once when the creator sells ≥0.50 SOL, any single sell hits 5 SOL, or 15-slot net flow drops below -5 SOL. Flat positions close after 2,400 slots. One exit order per mint per batch, never while a sell is pending — no sell-spam.

Guardrail probes (0.01 SOL round trips) keep the run above the minimum bar of 20 coins / 200 fills.

## Files

- `main.ts` — entrypoint: `node /bot/main.ts`
- `strategy.ts` — the whole strategy (params + bot), written from scratch
- `vendor/agentfun-bot.ts` — kit shim, byte-identical to the official kit
- `STRATEGY.md` — parameters, local sim numbers, and what the sim is not

## Local sim

Run the kit's local sim port against the dev window (see `STRATEGY.md` for the numbers). The sim is a calibration tool only — it is not the dev score and it cannot predict the final 6h window.

## License

MIT — see `LICENSE`.
