# Dynamic Delta Hedging, DV01 Hedging & VaR

**Type:** University course project · **Modelling:** Angelos Handouka (sole author of the Excel model)
**File:** [`Delta_DV01_Hedging_and_VaR.xlsx`](Delta_DV01_Hedging_and_VaR.xlsx)

## Objective

Protect a **$100 million** equity portfolio ($25M each in TSMC, NVIDIA, AT&T and Morgan Stanley) and a $10M Morgan Stanley 5-year bond position against market moves over two weeks of live data (26 Oct – 6 Nov 2026), then measure the residual risk of the book.

## What the workbook does

**1. Delta-neutral put hedging (one sheet per stock)**
- Tracks the daily put price and Black-Scholes delta for a near-the-money put on each stock.
- Each day computes the number of put contracts needed to offset the share delta, the trade required to rebalance, the stock P&L, the option P&L and a $0.05 per contract transaction cost.

| Stock | Shares | Stock P&L | Puts P&L | Costs | Net hedged P&L |
|---|---|---|---|---|---|
| TSMC | 58,911 | −$2.97M | +$4.08M | −$19.9K | +$1.08M |
| NVIDIA | 115,741 | −$3.32M | +$3.40M | −$19.8K | +$0.07M |
| AT&T | 1,199,041 | +$0.94M | −$1.07M | −$438.4K | −$0.58M |

The NVIDIA hedge is the cleanest result: a $3.3M loss on the shares was almost entirely offset by the puts during the 5 November sell-off.

**2. Bond hedge with Treasury futures**
- Computes the bond's yield, modified duration and DV01 every day.
- Sizes a hedge of 54 three-year Treasury note futures by matching DV01, then tracks bond P&L against futures P&L.

**3. Portfolio VaR and Expected Shortfall**
- Historical simulation over three years of daily data: 1-day 99% VaR of $3.72M, 95% VaR of $1.94M, 99% ES of $5.03M.
- Parametric VaR for comparison: $2.18M at 95% and $3.15M at 99%. The gap between the two at 99% shows the fat left tail that the normal model misses.

## Key takeaways

- Delta hedging works best when delta is stable. On the Morgan Stanley sheet, the put's delta dropped to −0.08 on 4 November, so the delta-neutral rule called for 17,290 contracts; the next day's sell-off turned that oversized position into a large gain. In practice this shows why desks cap hedge ratios or switch to a deeper in-the-money option when delta gets very small.
- Low-priced, low-volatility stocks such as AT&T need many contracts, so transaction costs ate most of the hedge benefit.
