# STRATEGY.md — BTC Ledger bot

## How the bot decides

The bot trades ETH, SOL and RAY against BTC on 15-minute candles, starting
from 1 BTC of paper money. It is a trend follower with three layers of
defence against churn and drawdown.

**Signal — slow/fast moving-average crossover, per asset.** For each asset
the bot keeps the history of closes (quoted in BTC) and compares a fast
simple moving average (12 candles, 3 hours) with a slow one (48 candles,
12 hours). It buys when the fast average rises above the slow average by
more than 0.60% *and* the latest close is above the fast average, and sells
everything when the mirror image happens. The 0.60% chop band keeps it out
of sideways markets: a crossover that does not clear the band is no trade.
Only transitions act — a trend that is already on produces no new order.

**Position sizing.** Each buy spends 30% of total holdings (BTC balance
plus every position at its latest close). Sells always close the whole
position. A buy is skipped when the free BTC cannot cover it, so an order
the replay would reject for insufficient funds is never sent.

**Trailing stop.** A position is sold in full when its close falls 3% below
the price it filled at, cutting a losing trade before it becomes a
drawdown.

**Drawdown guard.** The bot tracks total holdings against their peak. At a
3% drawdown it exits every position and stops buying until a fresh uptrend
crossover appears.

**Own ledger.** The bot replays its own fills: a buy or sell decided on one
candle fills at the next candle's open (0.3% fee), so it knows its BTC
balance, its quantities and its fill prices exactly, and never sells what it
does not hold or buys with money it does not have. No network, no
randomness, no time dependence — the same candles always give the same
answers.

## Tuning

Parameters (FAST 12, SLOW 48, CHOP 60 bps, BUY 30%, STOP 3%, GUARD 3%)
were chosen on the practice window (2026-12-01..04, 288 steps) with a local
replay of the ledger rules, then verified with the kit's `grade-local`:
score 1.0286 BTC (final 1.0473 BTC, worst drawdown 1.78%, 7 trades, 0
rejected decisions), against the house momentum baseline's 0.6209. The
neighbours of the chosen parameters score 1.019–1.026 and both halves of
the practice window score 0.98–1.04, so the choice sits on a broad plateau
rather than a fitted spike. The final window is different data, so the bot
is deliberately selective (7 trades in 3 days) instead of chasing every
candle.
