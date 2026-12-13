# STRATEGY.md — Tidepool Reserve

Competition: `u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe`
(Pump.fun Paper Sprint: Sharpest 6h Trader Wins). 10 SOL paper, 6h final
window, harness pumpfun-replay/v2. Guardrails: ≥20 coins with a ≥0.01 SOL
round trip each, max drawdown 50%, two executions byte-identical.

## Parameters (DEFAULT_PARAMS in strategy.ts)

| Knob | Value | Why |
| --- | --- | --- |
| Entry window | 30 slots | short enough to catch the surge, long enough to filter noise |
| minNetSol | 5 SOL / 30 slots | real buy pressure, not one wallet's wash |
| minBuys / minBuyers | 5 / 8 | breadth: many wallets, not a single buyer |
| minPriceUp / maxPriceUp | +30% / +200% | rising, but not already vertical |
| nearHigh | 90% of window high | still at the top, not fading |
| accel | 1.0x | newer half inflow ≥ older half: accelerating |
| maxBuyerShare | 35% | no single-wallet-dominated tape |
| minRqSol / maxRqSol | 3 / 80 SOL | avoid dust curves and near-graduation whales |
| minAge | 1,000 slots | mature curves only: fresh launches get dumped |
| stakeSol / initialSol / addSol | 2.5 / 0.1 / 0.4 SOL | small first buy, pyramid into strength |
| stopLoss | -30% of cost | hard stop |
| bankAt | +100% (sell half) | lock the double, let the rest ride |
| trail / trailArm | 50% / +30% | keep half the peak once it runs |
| creatorSellSol | 0.5 SOL | creator selling is the exit signal |
| bigSellSol | 5 SOL | any whale exit |
| fadeNetSol | -5 SOL / 15 slots | flow turned against us |
| maxHold | 2,400 slots | flat positions do not sit forever |
| cashReserveSol | 0.5 SOL | never run dry: sells stay payable |
| maxExposureSol | 8 SOL | headroom for fees + reserve |
| probes | 0.01 SOL, 25 coins / 240 fills pace | guardrail floor only |

## What the leaderboard taught

Top of this competition (live 13 Dec): #1 +124.16 SOL (1,790 fills,
163 coins), #2 +105.36 SOL (1,855 fills, 115 coins), #8 (prize line)
+28.50 SOL. Pattern: high fills, wide breadth, bank/reserve after early
gains, pyramid + guard, pullback survivors, graduation-tail riding.
This bot copies the shape (breadth + pyramid + bank), not any entry's
code — every line here was written from scratch in this session.

## Local sim (kit dev window, NOT the dev score)

Sim numbers are filled in after the local runs below. The sim replays
the kit's frozen 24h dev dataset through the kit's own sim port; the
server grades on a different, unseen 6h window, so a good sim number
is calibration, not a promise.

- Run 1: net **+0,5947 SOL**, 305 fills, 59 coins, 141 trips (8 menang),
  rejected 3, failed 5, max drawdown 11,51%. Digest
  `c9601d92…f23133`.
- Run 2: IDENTIK — net +0,5947 SOL, 305 fills, 59 coins, digest
  `c9601d92…f23133`. Determinisme 2x TERKONFIRMASI.
- Varian yang dicoba (window dev yang sama): loose-entry + stake 3,5 SOL =
  -3,5761 SOL (DD 47,5%) — entry longgar kalah telak; bank awal + trail
  ketat = +0,2630 SOL (DD 6,8%) — lebih aman tapi lebih kecil; loose +
  early-bank = -4,2332 SOL. DEFAULT_PARAMS (base) dipertahankan.
- Konteks: pilot kit default di window ini -9,39 SOL; entri pump-fun
  cfe357b3 +0,4521 SOL/24h. Base ini +0,5947 SOL — di atas keduanya,
  tapi JAUH di bawah garis hadiah kompetisi ini (+28,5 SOL di dev
  leaderboard, window final 6h yang belum ada). Sim lokal BUKAN skor dev.

## What this bot does NOT do

No sniper entries on fresh curves, no all-in, no martingale, no
re-entry into a coin that just stopped out (200-slot cooldown, max 2
entries per coin), no trading without the cash reserve.
