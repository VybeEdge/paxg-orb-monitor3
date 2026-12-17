# PAXGUSD ORB - live forward-test summary
Last updated: 2026-12-17 08:40:59 UTC
**Walk-forward validated on PAXGUSD's own 7+ month history (70/30 train/test split): trend-following breakout entry with a chandelier trailing stop, no fixed target, no time/trade-count cap. Delta Exchange's estimated round-trip fee is deducted from every trade at close (not a toggle) - train +30.3% CAGR, test +29.0% CAGR, both net of fees. Paper trading only, no real money involved. Checked on a schedule (see workflow) - notification lag applies.**
## Early-warning indicator accuracy
- Alerts fired: 6
- Resolved so far: 6 (followed by real breakout: 3, not followed: 3)
- Follow-through rate: 50.0%

## Trades (paper)
- Total: 29  |  Wins: 10  |  Losses: 19
- Win rate: 34.5%
- Total R: 8.04  |  Avg R/trade: 0.277
- Trades WITH a prior alert: 2, win rate 0.0%
- Trades WITHOUT a prior alert: 27, win rate 37.0%

## Simulated account balances (1% risk per trade, compounding)
| Starting balance | Current balance | Return | Max drawdown | Trades | Win rate |
|---|---|---|---|---|---|
| $100 | $103.29 | +3.29% | -7.50% | 29 | 34.5% |
| $1,000 | $1,032.87 | +3.29% | -7.50% | 29 | 34.5% |
| $10,000 | $10,328.67 | +3.29% | -7.50% | 29 | 34.5% |
