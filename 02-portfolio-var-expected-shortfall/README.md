# Portfolio VaR & Expected Shortfall: Seven-Model Comparison

**Course:** FEN 442 · **Modelling:** Angelos Handouka (sole author of the Excel model)
**File:** [`Portfolio_VaR_ES_Model.xlsx`](Portfolio_VaR_ES_Model.xlsx)

## Objective

Measure the 1-day and 10-day 99% Value-at-Risk and Expected Shortfall of a **$100 million** equity portfolio ($25M each in TSMC, NVIDIA, AT&T and Morgan Stanley) using seven different methods, and compare how model choice changes the capital number.

## Methods implemented

| Method | How it works | 1-day 99% VaR | 10-day 99% VaR |
|---|---|---|---|
| Parametric (variance-covariance) | GARCH(1,1) volatility forecasts + correlation matrix | $6.17M | $19.50M |
| Historical simulation | 500 daily scenarios, equal weights | $5.83M | $18.43M |
| Age-weighted historical | Scenario weights decay with λ = 0.995 | $6.51M | $20.58M |
| Volatility-adjusted historical | Each scenario rescaled by current / historical GARCH vol | $7.57M | $23.94M |
| Extreme value theory | Generalised Pareto fitted by maximum likelihood to losses above $2.6M | $4.69M | $14.82M |
| Monte Carlo, normal | 10,000 correlated draws via Cholesky decomposition | $6.13M | $19.40M |
| Monte Carlo, Student-t | 10,000 correlated fat-tailed draws | $6.59M | $20.83M |

![VaR by method](var_by_method.png)

Expected Shortfall is computed alongside VaR for each simulation method (for example, historical 1-day 99% ES of $6.63M and Student-t Monte Carlo ES of $8.57M).

## What the workbook does

- **GARCH(1,1):** estimates ω, α and β for each stock by maximum likelihood, checks persistence (α + β) and long-run variance, and produces next-day volatility forecasts (e.g. NVDA 5.8%, AT&T 1.6% daily).
- **Diversification:** shows the 10-day VaR falls from $25.9M (sum of standalone VaRs) to $19.5M once correlations are taken into account.
- **Simulation engine:** builds the Cholesky matrix from the correlation matrix, generates 10,000 correlated shocks, and includes a correlation check that the simulated TSM–NVDA correlation matches the input.
- **Tail modelling:** ranks the 25 largest losses and fits the GPD tail (ξ = 0.062, β = $1.23M).

## Key takeaways

- Model choice moves the 1-day 99% VaR from $4.7M to $7.6M, a 60% range, on the same portfolio.
- Volatility-adjusted historical simulation gives the highest number because current GARCH volatility sat above its historical average, which plain historical simulation ignores.
- Fat tails matter: the Student-t Monte Carlo ES is 22% higher than the normal Monte Carlo ES.
