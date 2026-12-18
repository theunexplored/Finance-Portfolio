# Global Equity Portfolio Optimisation & Black-Litterman

**Course:** Financial Modelling, final project · **Modelling:** Angelos Handouka (sole author of the Excel model)
**File:** [`Global_Portfolio_Optimisation_BL.xlsx`](Global_Portfolio_Optimisation_BL.xlsx)

## Objective

Build a diversified ten-stock portfolio across the US, Japan, France and India, then compare a classic Markowitz allocation with a Black-Litterman allocation that blends market equilibrium with analyst views.

## Process

1. **Screening:** sector universes (US energy, healthcare, consumer and tech; India consumer and industrials; Japan tech; France materials and healthcare) screened on P/E, long-term growth, ROE, ROA and gross margin from LSEG data.
2. **Selection:** Range Resources, AbbVie, Coca-Cola, Oracle, SCREEN Holdings, Daifuku, Constellium, Ipsen, L&T Technology Services and Eicher Motors.
3. **Single-index model:** regression of each stock's monthly returns on its benchmark index to estimate beta and alpha.
4. **Mean-variance optimisation:** variance-covariance matrix, efficient frontier from two frontier portfolios, global minimum-variance portfolio and maximum-Sharpe (tangency) portfolio.
5. **Black-Litterman:** implied equilibrium returns from benchmark weights, then analyst views with confidence levels to produce adjusted expected returns and optimal weights.
6. **Monte Carlo:** 5,000 simulated 20-year paths for a $1M investment.

![Efficient frontier](efficient_frontier.png)

## Key results

| Portfolio | Expected return | Volatility | Sharpe |
|---|---|---|---|
| Global minimum variance (long-only) | 12.5% | 11.7% | 0.69 |
| Maximum Sharpe (long-only) | 15.0% | 13.1% | 0.81 |

- Diversification across four countries brings portfolio volatility down to about 12–13%, while most single stocks sit between 17% and 49%.
- **Black-Litterman** raised the expected monthly portfolio return from 1.04% (equilibrium) to 2.25% after applying views with confidence weights, shifting weight from Oracle and Coca-Cola towards Daifuku, Constellium and Eicher Motors.
- **Monte Carlo:** a $1M investment had a median 20-year value of $17.5M (15.4% CAGR) and a 5th-percentile outcome of $7.3M.
