# Market-Neutral Equity Statistical Arbitrage
- **Split:** Train `2016–2021` (`0.85` net Sharpe) | Holdout `2022–2026` (`-0.18` net Sharpe, `-1.17%` ann. net return, `-18.35%` max DD).
- **Mechanics:** 40 large-cap equities, `CVXPY` (`CLARABEL`) with turnover penalty, `.shift(1)` lag, unified slippage model.
