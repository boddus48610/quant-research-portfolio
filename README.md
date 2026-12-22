# Quantitative Research Portfolio

Four Python research notebooks covering event-driven equities, cross-asset carry/trend,
statistical arbitrage, and momentum crash replication. All backtests enforce `.shift(1)`
execution lags and explicit train/validation/holdout splits.

## Resume Headline Projects
1. **Post-Earnings Announcement Drift (PEAD)** (`project-2-pead/`) — `0.68` net Sharpe on `2022–2026` validation (dollar-neutral 12-day tranches; `0.18` on `2015–2021` train).
2. **Cross-Asset Carry & Trend** (`project-4-cross-asset-carry-trend/`) — `0.38` net Sharpe out of sample (`2022–2026`, 5-day rebalance; `0.28` on `2012–2021` train).

## Additional Research Notebooks
3. **Market-Neutral Equity Statistical Arbitrage** (`project-1-stat-arb/`) — `-0.18` net Sharpe on `2022–2026` holdout (`0.85` on `2016–2021` train); documents regime sensitivity and `CVXPY` (`CLARABEL`) turnover penalties.
4. **Momentum Crash & Factor Replication** (`project-3-momentum-crash/`) — `0.23` net Sharpe on `2020–2026` holdout (`0.08` full-sample `2006–2026` across 89 cross-sector tickers).

## Setup
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
*Verification:* `head -n 5 README.md` prints the portfolio title.

### Step 6: Create Each Project's `README.md` (Paste in Terminal)
```bash
cat << 'EOF' > project-2-pead/README.md
# Post-Earnings Announcement Drift (PEAD)
- **Split:** Train `2015–2021` (`0.18` net Sharpe) | Validation `2022–2026` (`0.68` net Sharpe, `8.42%` ann. net return, `12.45%` ann. net vol, `-18.61%` max DD).
- **Mechanics:** Fixed 12-day event tranches, active surprise dispersion scaling, post-release session mapping, `.shift(1)` lag, unified cost model.
