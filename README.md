> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

# Brent–WTI Spread Trading: Cointegration and a Kalman-Filter Hedge Ratio

![Python](https://img.shields.io/badge/python-3.13-blue) ![License: MIT](https://img.shields.io/badge/license-MIT-green) ![Notebook](https://img.shields.io/badge/jupyter-notebook-orange)

A statistical-arbitrage study of the **Brent–WTI crude oil futures spread** on daily data from January 2021 to October 2026. It tests whether the spread is mean-reverting, compares three ways of estimating the hedge ratio (**static OLS, rolling OLS and a Kalman filter**), and backtests each with transaction costs and **walk-forward parameter selection**. The Augmented Dickey–Fuller and Engle–Granger tests are written from scratch, with p-values from Monte Carlo simulation.

## Key results

Daily front-month closes (`BZ=F`, `CL=F`) from Yahoo Finance, 1,458 trading days. P&L is in US dollars for one spread unit (1,000 bbl Brent against β × 1,000 bbl WTI), after costs of \$0.02/bbl per leg.

**The spread is strongly cointegrated.** Brent = 1.96 + 1.028 × WTI; Engle–Granger ADF statistic **−7.44** (p < 0.001), half-life **6.7 trading days**, Hurst exponent 0.15.

| Model | Total P&L | Sharpe (ann.) | Max drawdown | Trades | Hit rate |
|---|---|---|---|---|---|
| Static OLS *(uses future data)* | \$62,930 | 1.16 | −\$17,249 | 34 | 79% |
| Rolling OLS (60 days) | **\$88,228** | **1.34** | **−\$7,856** | 57 | 82% |
| Kalman filter | \$45,135 | 0.71 | −\$13,394 | 136 | 71% |
| Kalman, walk-forward tuned | \$27,934 | 0.48 | | | |

**What the numbers say**
* Simple rolling OLS beat the Kalman filter on this pair. The Kalman signal traded 2.4× as often, and its Sharpe falls from 0.92 with zero costs to 0.01 at \$0.10/bbl per leg.
* The walk-forward result is **concentrated in one episode**: one quarter (from 31 Mar 2026), when the spread dislocated sharply, contributed about \$25,100 of the \$27,900. Without it, the strategy made only about \$2,800.
* The rolling one-year cointegration p-value rises above 5% in several periods (notably late 2023 to early 2024, and late 2025 to early 2026), so the relationship is not stable everywhere.

<p align="center">
  <img src="figures/prices_and_spread.png" width="90%" alt="Brent and WTI prices and spread">
</p>
<p align="center">
  <img src="figures/hedge_ratio.png" width="90%" alt="Hedge ratio over time">
</p>
<p align="center">
  <img src="figures/equity_curves.png" width="90%" alt="Equity curves">
</p>
<p align="center">
  <img src="figures/walk_forward.png" width="90%" alt="Walk-forward equity curve">
</p>

## Methods

| Step | Implementation |
|---|---|
| Unit-root test | Augmented Dickey–Fuller; null distribution simulated from random walks of the same length |
| Cointegration | Engle–Granger two-step test with simulated critical values; also on rolling one-year windows |
| Mean-reversion speed | AR(1) half-life and Hurst exponent |
| Hedge ratio | Full-sample OLS (look-ahead benchmark), 60-day rolling OLS, and a Kalman filter with random-walk β and α (Vₑ set from the warm-up period only) |
| Trading rule | Enter at ±1σ (rolling OLS: ±1.5σ), exit at 0, stop at ±4σ; β frozen for the life of each trade; signals at day t's close and P&L from t to t + 1 |
| Robustness | Kalman parameter grid, walk-forward re-tuning of the entry threshold every quarter (one-year train / one-quarter test), cost sensitivity |

## Repository structure

```
brent-wti-spread-kalman/
├── brent_wti_spread_kalman.ipynb   # full analysis, with saved outputs
├── figures/                         # charts used in this README
├── requirements.txt
└── LICENSE
```

## Getting started

```bash
git clone https://github.com/Gautam-25mm06004/brent-wti-spread-kalman.git
cd brent-wti-spread-kalman
python -m venv .venv
# Windows: .venv\Scripts\activate     macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter lab brent_wti_spread_kalman.ipynb
```

Data is downloaded from Yahoo Finance's public chart endpoint and cached in `data/`, which is git-ignored. The notebook also accepts your own CSV (`date, y, x`), for example two delivery months of the same contract for a calendar-spread study. If no data source is available, it falls back to a simulated cointegrated pair.

## References

1. Engle, R. F. & Granger, C. W. J. (1987). *Co-integration and error correction: representation, estimation, and testing.* Econometrica 55(2), 251–276.
2. Dickey, D. A. & Fuller, W. A. (1979). *Distribution of the estimators for autoregressive time series with a unit root.* JASA 74(366), 427–431.
3. Gatev, E., Goetzmann, W. N. & Rouwenhorst, K. G. (2006). *Pairs trading: performance of a relative-value arbitrage rule.* Review of Financial Studies 19(3), 797–827.
4. Chan, E. P. (2013). *Algorithmic Trading: Winning Strategies and Their Rationale.* Wiley, ch. 3.
5. Kalman, R. E. (1960). *A new approach to linear filtering and prediction problems.* Journal of Basic Engineering 82(1), 35–45.
6. Bertram, W. K. (2010). *Analytic solutions for optimal statistical arbitrage trading.* Physica A 389(11), 2234–2243.

## Limitations

* Continuous front-month series include roll jumps that are not real P&L; Brent and WTI roll on different dates.
* Daily closes for the two contracts are not perfectly synchronous (they settle at different times).
* Costs are a flat per-barrel estimate. Slippage in stressed markets, such as the 2026 dislocation, is likely to be higher.
* The entry threshold differs between rolling OLS (1.5σ) and the other models (1.0σ).

## License

MIT. See [LICENSE](LICENSE).

*Research and educational project. Nothing here is investment advice; backtested results do not predict future performance.*


---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
