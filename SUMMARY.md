# PAXGUSD ORB - live forward-test summary
Last updated: 2026-12-18 02:29:57 UTC
**Walk-forward validated on PAXGUSD's own 7+ month history (70/30 train/test split): trend-following breakout entry with a chandelier trailing stop, no fixed target, no time/trade-count cap. Delta Exchange's estimated round-trip fee is deducted from every trade at close (not a toggle) - train +30.3% CAGR, test +29.0% CAGR, both net of fees. Paper trading only, no real money involved. Checked on a schedule (see workflow) - notification lag applies.**
## Early-warning indicator accuracy
- Alerts fired: 6
- Resolved so far: 6 (followed by real breakout: 3, not followed: 3)
- Follow-through rate: 50.0%

## Trades (paper)
- Total: 30  |  Wins: 10  |  Losses: 20
- Win rate: 33.3%
- Total R: 7.04  |  Avg R/trade: 0.235
- Trades WITH a prior alert: 3, win rate 0.0%
- Trades WITHOUT a prior alert: 27, win rate 37.0%

## Simulated account balances (1% risk per trade, compounding)
| Starting balance | Current balance | Return | Max drawdown | Trades | Win rate |
|---|---|---|---|---|---|
| $100 | $102.16 | +2.16% | -8.51% | 30 | 33.3% |
| $1,000 | $1,021.61 | +2.16% | -8.51% | 30 | 33.3% |
| $10,000 | $10,216.11 | +2.16% | -8.51% | 30 | 33.3% |
