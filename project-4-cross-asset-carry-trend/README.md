# Cross-Asset Carry & Trend
- **Split:** Train `2012–2021` (`0.28` net Sharpe) | Holdout `2022–2026` (`0.38` net Sharpe, `+2.08%` ann. net return, `5.44%` ann. net vol, `-6.70%` max DD).
- **Mechanics:** 15 FX, Treasury, and commodity ETFs, 5-day rebalance, covariance shrinkage + turnover aversion, `.shift(1)` lag, `2.5 bps` unified cost model.
