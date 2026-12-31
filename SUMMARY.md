# PAXGUSD ORB - live forward-test summary
Last updated: 2026-12-31 09:58:17 UTC
**Walk-forward validated on PAXGUSD's own 7+ month history (70/30 train/test split): trend-following breakout entry with a chandelier trailing stop, no fixed target, no time/trade-count cap. Delta Exchange's estimated round-trip fee is deducted from every trade at close (not a toggle) - train +30.3% CAGR, test +29.0% CAGR, both net of fees. Paper trading only, no real money involved. Checked on a schedule (see workflow) - notification lag applies.**
## Early-warning indicator accuracy
- Alerts fired: 7
- Resolved so far: 7 (followed by real breakout: 4, not followed: 3)
- Follow-through rate: 57.1%

## Trades (paper)
- Total: 36  |  Wins: 12  |  Losses: 24
- Win rate: 33.3%
- Total R: 6.35  |  Avg R/trade: 0.176
- Trades WITH a prior alert: 4, win rate 0.0%
- Trades WITHOUT a prior alert: 32, win rate 37.5%

## Simulated account balances (1% risk per trade, compounding)
| Starting balance | Current balance | Return | Max drawdown | Trades | Win rate |
|---|---|---|---|---|---|
| $100 | $100.65 | +0.65% | -11.21% | 36 | 33.3% |
| $1,000 | $1,006.48 | +0.65% | -11.21% | 36 | 33.3% |
| $10,000 | $10,064.85 | +0.65% | -11.21% | 36 | 33.3% |
