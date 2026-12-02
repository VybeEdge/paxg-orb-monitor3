# PAXGUSD ORB - live forward-test summary
Last updated: 2026-12-02 15:05:25 UTC
**Walk-forward validated on PAXGUSD's own 7+ month history (70/30 train/test split): trend-following breakout entry with a chandelier trailing stop, no fixed target, no time/trade-count cap. Delta Exchange's estimated round-trip fee is deducted from every trade at close (not a toggle) - train +30.3% CAGR, test +29.0% CAGR, both net of fees. Paper trading only, no real money involved. Checked on a schedule (see workflow) - notification lag applies.**
## Early-warning indicator accuracy
- Alerts fired: 4
- Resolved so far: 4 (followed by real breakout: 2, not followed: 2)
- Follow-through rate: 50.0%

## Trades (paper)
- Total: 24  |  Wins: 9  |  Losses: 15
- Win rate: 37.5%
- Total R: 9.90  |  Avg R/trade: 0.412
- Trades WITH a prior alert: 2, win rate 0.0%
- Trades WITHOUT a prior alert: 22, win rate 40.9%

## Simulated account balances (1% risk per trade, compounding)
| Starting balance | Current balance | Return | Max drawdown | Trades | Win rate |
|---|---|---|---|---|---|
| $100 | $105.66 | +5.66% | -5.37% | 24 | 37.5% |
| $1,000 | $1,056.60 | +5.66% | -5.37% | 24 | 37.5% |
| $10,000 | $10,565.98 | +5.66% | -5.37% | 24 | 37.5% |
