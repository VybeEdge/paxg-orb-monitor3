# PAXGUSD ORB - live forward-test summary
Last updated: 2026-12-04 09:12:01 UTC
**Walk-forward validated on PAXGUSD's own 7+ month history (70/30 train/test split): trend-following breakout entry with a chandelier trailing stop, no fixed target, no time/trade-count cap. Delta Exchange's estimated round-trip fee is deducted from every trade at close (not a toggle) - train +30.3% CAGR, test +29.0% CAGR, both net of fees. Paper trading only, no real money involved. Checked on a schedule (see workflow) - notification lag applies.**
## Early-warning indicator accuracy
- Alerts fired: 4
- Resolved so far: 4 (followed by real breakout: 2, not followed: 2)
- Follow-through rate: 50.0%

## Trades (paper)
- Total: 26  |  Wins: 10  |  Losses: 16
- Win rate: 38.5%
- Total R: 11.04  |  Avg R/trade: 0.425
- Trades WITH a prior alert: 2, win rate 0.0%
- Trades WITHOUT a prior alert: 24, win rate 41.7%

## Simulated account balances (1% risk per trade, compounding)
| Starting balance | Current balance | Return | Max drawdown | Trades | Win rate |
|---|---|---|---|---|---|
| $100 | $106.69 | +6.69% | -5.37% | 26 | 38.5% |
| $1,000 | $1,066.92 | +6.69% | -5.37% | 26 | 38.5% |
| $10,000 | $10,669.23 | +6.69% | -5.37% | 26 | 38.5% |
