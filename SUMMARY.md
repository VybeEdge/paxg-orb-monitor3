# PAXGUSD ORB - live forward-test summary
Last updated: 2026-12-29 04:11:17 UTC
**Walk-forward validated on PAXGUSD's own 7+ month history (70/30 train/test split): trend-following breakout entry with a chandelier trailing stop, no fixed target, no time/trade-count cap. Delta Exchange's estimated round-trip fee is deducted from every trade at close (not a toggle) - train +30.3% CAGR, test +29.0% CAGR, both net of fees. Paper trading only, no real money involved. Checked on a schedule (see workflow) - notification lag applies.**
## Early-warning indicator accuracy
- Alerts fired: 7
- Resolved so far: 7 (followed by real breakout: 4, not followed: 3)
- Follow-through rate: 57.1%

## Trades (paper)
- Total: 35  |  Wins: 11  |  Losses: 24
- Win rate: 31.4%
- Total R: 4.68  |  Avg R/trade: 0.134
- Trades WITH a prior alert: 4, win rate 0.0%
- Trades WITHOUT a prior alert: 31, win rate 35.5%

## Simulated account balances (1% risk per trade, compounding)
| Starting balance | Current balance | Return | Max drawdown | Trades | Win rate |
|---|---|---|---|---|---|
| $100 | $99.15 | -0.85% | -11.21% | 35 | 31.4% |
| $1,000 | $991.48 | -0.85% | -11.21% | 35 | 31.4% |
| $10,000 | $9,914.81 | -0.85% | -11.21% | 35 | 31.4% |
