# Sentinel — BTC Ledger trend bot

[![make.fun](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/aryatrifebrian423/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/aryatrifebrian423/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

A drawdown-first trend bot for the make.fun bounty
[BTC Ledger: Trade 14 Assets, Keep the Most BTC](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4).
It starts with 1 BTC of paper money, trades ETH, SOL and RAY against BTC on
15-minute candles, and is scored on final BTC × (1 − worst drawdown).

## The idea

The score punishes drawdown as much as it rewards return, so Sentinel trades
rarely and only on confirmed trends — and dumps everything flat the moment its
own equity slips 2% below its peak. Buy 30% of holdings when the 16-candle
return tops +1.2% with a positive 1-hour confirmation and the three-asset basket
agreeing; sell everything on a 2.5% trailing stop or when momentum rolls over.

## Practice-window results (kit grade-local)

| Bot | Score (pBTC) | Final BTC | Worst drawdown | Trades |
| --- | --- | --- | --- | --- |
| **Sentinel** | **1,010,708,103,118** | **1.031 BTC** | **1.97%** | **19** |
| momentum baseline | 620,892,344,722 | 0.788 BTC | 21.2% | 440 |
| hold baseline | 1,000,000,000,000 | 1.000 BTC | 0% | 0 (no prize) |

(Exact Sentinel numbers from the kit grade-local run, process driver, commit
`068719d`; determinism regrade reproduced byte for byte.)

## How it works

- One file, `main.ts` — Node 22 standard library only, no dependencies.
- Reads one JSON candle line per asset on stdin, answers exactly one decision
  (`hold`, `buy pct`, `sell pct`) per line on stdout.
- Keeps its own exact integer ledger (BTC balance, quantities, pending fills,
  latest closes) so it always knows total holdings and its equity peak.
- Fully deterministic: integer math only, no floats, no randomness, no clock.
- Full rules in [STRATEGY.md](STRATEGY.md).

## Run it

```sh
node main.ts < candles.ndjson
```
