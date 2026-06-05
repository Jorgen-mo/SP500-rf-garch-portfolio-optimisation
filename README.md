# sp500-rf-garch-portfolio-optimisation

Does feeding a Markowitz optimiser better inputs actually matter? Short answer: yes, a lot.

This was my bachelor's thesis at the University of Bergen. We take 475 S&P 500 constituents, train on 2015 to 2019, and test on 2020 to 2025. Three strategies: equal-weight as the naive benchmark, classical Markowitz with historical means and a static covariance matrix, and the same optimisation problem but with Random Forest return predictions and GJR-GARCH variance estimates updated monthly.

GJR-GARCH instead of standard GARCH because the leverage effect is real and ignoring it is just wrong. Negative shocks hit volatility harder than positive ones of the same size, and a symmetric model will systematically underestimate tail risk.

---

### Results

| Metric | 1/N | Markowitz | RF + GJR-GARCH |
|---|---|---|---|
| Sharpe Ratio | 0.704 | 0.595 | 1.477 |
| Sortino Ratio | 0.726 | 0.631 | 1.815 |
| Ann. Return | 16.01% | 11.99% | 22.57% |
| Ann. Volatility | 19.92% | 16.79% | 13.93% |
| Max Drawdown | -23.48% | -21.03% | -14.81% |
| CVaR 5% | -11.53% | -9.28% | -7.14% |

Both Sharpe and Sortino differences significant at 1% under block bootstrap (10,000 simulations, 6-month blocks). The gap widens during the COVID crash and the 2022 rate shock, which is exactly when you want it to. GJR-GARCH gets a mean OOS R2 of 0.494. Random Forest gets 0.282. Volatility is more predictable than returns, which is not surprising but good to confirm empirically.

The 1/N puzzle from DeMiguel et al. (2009) holds against classical Markowitz. It does not hold against RF + GJR-GARCH.

---

### Stack

Python, scikit-learn, arch, scipy, pandas, NumPy, matplotlib, yfinance

---

### Replication

Price data downloads automatically from Yahoo Finance via yfinance on the first cell. No manual setup needed.
