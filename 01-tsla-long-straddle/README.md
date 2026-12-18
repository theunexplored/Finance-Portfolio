# TSLA Long Straddle: Event-Driven Options Trade

**Course:** FEN 455 · **Team:** Angelos Handouka, Gabriel Chalhoub · **Period:** 17–30 November 2026
**File:** [`TSLA_Long_Straddle_Model.xlsx`](TSLA_Long_Straddle_Model.xlsx)

## Objective

Design, price, execute and track a live options position on Tesla (NASDAQ: TSLA) around a period of heavy news flow (SpaceX–Tesla merger reports, post-earnings volatility), then explain the result using option-pricing theory.

## The trade

| | |
|---|---|
| Strategy | Long straddle: buy 1 × Dec 4 2026 $380 call + 1 × $380 put |
| Spot at entry | $380.13 (17 Nov 2026) |
| Premium paid | $35.55 per share, **$3,555 total** (executed at the ask) |
| Break-evens at expiry | $344.45 / $415.55 (±9.35% from spot) |
| Closed | 30 Nov 2026 at $413.61, sold at the bid for $3,586 |
| **Result** | **+$31** after a 13-day holding period |

![Straddle payoff](tsla_straddle_payoff.png)

## What the workbook does

- **Market inputs:** live option chain quotes (bid / ask / mid), 3-month T-bill rate, contract specs and execution conventions.
- **Black-Scholes model:** solves implied volatility for each leg so model price equals market mid (call 51.1%, put 56.0%), then computes d1, d2, delta, gamma, vega and theta for each leg and for the whole position.
- **Payoff analysis:** P&L at expiry across a $290–$470 price grid, plus a Black-Scholes revaluation of the position if closed early, showing how time value cushions losses near the strike.
- **Volatility view:** compares implied volatility (53.6% ATM) with 10-day (76.3%) and 20-day (60.8%) realised volatility. IV was only 0.88× 20-day realised vol, so options looked cheap relative to recent moves, which supported buying volatility.
- **Expected move test:** the 1-sigma move implied by IV was $43.96 (11.6%), so the break-even required a move of only 0.81 sigma.
- **Daily tracker:** marks the position to market every day with the stock price, both legs, cumulative and daily P&L, and a daily Greeks log (delta swung from −54 to +84 shares as TSLA moved between $345 and $414).
- **Alternatives considered:** long strangle, bull call spread and bear put spread priced from the same chain, with break-evens, max loss / max profit and a written assessment of why the straddle was chosen.

## Key takeaways

- The position was down as much as 19% mid-trade as theta (about −$103 per day) eroded value while TSLA stayed near the strike, and was up 23% on 20 Nov after a sharp sell-off. Timing of the exit mattered as much as the direction of the move.
- The trade closed at roughly break-even because the rally to $413.61 almost exactly offset the premium plus 13 days of time decay, which is the core trade-off of being long gamma and short theta.
