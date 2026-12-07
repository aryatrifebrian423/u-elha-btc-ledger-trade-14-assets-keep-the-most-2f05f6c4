# STRATEGY.md — Sentinel

A BTC-ledger trend bot for "BTC Ledger: Trade 14 Assets, Keep the Most BTC".

## The score, and what it rewards

Score = final BTC × (1 − worst drawdown). A bot that gains 10% and gives back 8%
scores ~1.012; a bot that gains 4% with a 1% drawdown scores ~1.03 and wins. So
this bot is built **drawdown-first, return second**: it trades rarely, only on
confirmed trends, and cuts everything flat the moment its own equity slips.

## How it decides

The bot keeps its own exact ledger in integers (BTC balance, quantities, pending
fills, latest closes), so it always knows its total holdings E and its equity peak.
All comparisons are integer cross-multiplications — no floats, no randomness, no
clocks — so two runs on the same candles give identical decisions.

Per asset line, in order:

1. **Settle the pending order.** An order decided on the previous line fills at
   this candle's open (0.3% fee); if this line is later than the next step, the
   order was rejected and is dropped.
2. **Refresh the drawdown guard.** If total holdings E fall more than **2% below
   their peak**, the bot is guarded: it sells every position (100%) on each asset's
   line and buys nothing until E recovers to within 1% of the peak.
3. **Exit a holding** (sell 100%) when any of these fires:
   - the close falls **2.5% below the position's peak close** (trailing stop);
   - the **16-candle return** (4 hours) drops below **−0.3%**;
   - the **4-candle return** (1 hour) is below **−0.5%** while the 16-candle
     return is under **+0.2%** (short reversal, flat longer trend).
4. **Enter** (buy **30% of total holdings**) only when all of these hold:
   - the 16-candle return tops **+1.2%**;
   - the 4-candle return is positive (the move is still going, not spent);
   - the three-asset basket's average 16-candle return is positive (the move is
     broad, not one noisy asset);
   - the drawdown guard is off;
   - the step is no later than 283 of 288 (a later buy would barely fill).
5. Otherwise **hold**.

## Why these numbers

- **30% sizing** keeps at most ~90% invested across the three assets, so a later
  opportunity can still be taken and no single asset can sink the run. 35% per
  entry was tested and is worse: three 35% buys exceed the BTC balance, so fills
  get rejected.
- **1.2% over 4 hours** is high enough to filter 15-minute noise (a single step
  moves ~0.3–0.5%) and low enough to catch real multi-hour trends. Lower
  thresholds (0.6–0.8%) were tested and lose more to churn in flat markets.
- **2.5% trailing stop** lets winners run through normal pullbacks while cutting
  real reversals. 1.5% stops out too early; 2–4% all score within a hair of each
  other, so 2.5% sits in the middle of a broad plateau, not on a tuned peak.
- **Few trades by design:** 19 trades on the practice window, against 440 for the
  shipped momentum baseline. Each round trip costs 0.6% in fees, so churn is the
  enemy — the baseline pays 0.23 BTC in fees alone.

## Practice-window results (kit grade-local, process driver)

| Bot | Score (pBTC) | Final BTC | Worst drawdown | Trades |
| --- | --- | --- | --- | --- |
| Sentinel (this entry) | 1,010,708,103,118 | 1.031 BTC | 1.97% | 19 |
| momentum baseline | 620,892,344,722 | 0.788 BTC | 21.2% | 440 |
| hold baseline | 1,000,000,000,000 | 1.000 BTC | 0% | 0 (no prize) |

(Kit grade-local, process driver; determinism regrade reproduced byte for byte.)

Robustness checks done offline with the same rules: the flat first half of the
practice window scores 0.983 (loses under 1% while mostly flat), the rallying
second half scores 1.026; on an inverted (falling) mirror of the window the bot
scores 0.960 with a 2.2% drawdown while the momentum baseline collapses to 0.558.
The parameters sit on a broad plateau — neighbouring values score within ~1% —
so the edge does not depend on the practice window's exact shape.

## What it does not do

No network, no files, no environment, no randomness, no clock. It reads candle
lines on stdin, answers one decision per line on stdout, and exits at end of
input. Pure Node 22 standard library (one file, `main.ts`).
