# makefun-btc-ledger

[![make.fun · u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/Yinzhi0/makefun-btc-ledger/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/Yinzhi0/makefun-btc-ledger/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

A trend-following trading bot for make.fun's "BTC Ledger: Trade 14 Assets, Keep the Most BTC" bounty: https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4

It starts with 1 BTC of paper money and trades ETH, SOL and RAY against BTC on 15-minute candles: a 12/48-candle moving-average crossover with a 0.60% chop band decides entries and exits, a 3% trailing stop cuts losers, and a 3% equity-drawdown guard exits everything and pauses buying. See STRATEGY.md for the full description and tuning notes.

Practice-window result (kit `grade-local`, 2026-12-01..04): score 1.0286 BTC, final 1.0473 BTC, worst drawdown 1.78%, 7 trades, 0 rejected decisions.

Run: `python3 main.py` — reads candle lines on stdin, writes one JSON decision per line on stdout.
