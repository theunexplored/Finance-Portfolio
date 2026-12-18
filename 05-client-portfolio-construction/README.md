# Multi-Asset Client Portfolio Construction ($500M)

**Course:** BAF 421 · **Team:** Angelos Handouka (all Excel modelling), Bassam El Hajj, Roudy Tanios
**File:** [`Client_Portfolio_Construction_500M.xlsx`](Client_Portfolio_Construction_500M.xlsx)

## Objective

Act as portfolio managers for a $500 million client mandate: select assets, build the optimal risky portfolio, combine it with bonds and cash to match the client's risk profile, and evaluate risk-adjusted performance.

## Universe

Apple, JPMorgan, Johnson & Johnson, TotalEnergies, Vanguard S&P 500 ETF (VOO), Vanguard Ultra-Short Bond ETF (VUSB) and Tether Gold (XAUT), using five years of monthly prices.

## What the workbook does

- **Return and risk:** monthly returns, annualised means and volatilities, full variance-covariance matrix.
- **Constrained optimisation:** Solver maximises the Sharpe ratio with minimum and maximum weight limits per asset (Sharpe 0.98 under the 5–25% constraint set, 1.12 under a looser 5–30% set).
- **Efficient frontier and capital allocation:** combines frontier portfolios and the risk-free asset to place the client on the capital allocation line.
- **Complete portfolio:** 55% bonds, 5% cash and 40% in the optimal risky portfolio, converted into dollar amounts and share counts on each exchange.
- **Performance evaluation:** Sharpe ratio 1.02, Treynor ratio 0.23, Jensen's alpha 2.9%, M² 0.23, appraisal ratio 1.12, risky-portfolio beta 0.16.
- **Monte Carlo:** 5,000 simulated 30-year paths from the portfolio's mean and volatility; median ending value $4.13B (7.3% CAGR), 5th percentile $3.06B.

## Key takeaways

- Gold and the ultra-short bond ETF hit their upper weight limits: gold for its high return and low correlation with equities, the bond ETF for its near-zero volatility.
- The low portfolio beta (0.16) fits a conservative mandate while still delivering positive risk-adjusted alpha.
