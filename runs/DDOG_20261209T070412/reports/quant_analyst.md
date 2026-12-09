# Quant Analyst

- Symbol: DDOG
- Elapsed: 59.1s

---
## DDOG — Quantitative Factor & Risk Analysis
*As of latest close 2026-12-08: $188.88 · Mkt cap $68.65B · EV $65.71B (net cash ~$2.9B) · diluted shares 363.5M*

**Data note up front:** the `get_sector_peers` feed returns mega-cap Technology (AAPL, MSFT, NVDA…), which is a useless comparables set for an observability SaaS name. I substituted a hand-built SaaS/software peer group (CRWD, SNOW) and flag that **n=3 is too small for quintile ranks** — ranks below are ordinal within that trio, not sector percentiles.

### 1. Factor Scores Table

| Factor | Score | Rank (of 3 SaaS peers) | Signal |
|---|---|---|---|
| **Value** | P/E 629.6 · EV/EBITDA 339.0 · P/FCF 68.6 · P/B 18.4 | **1st (cheapest)** on P/FCF & EV/EBITDA | **Sell (absolute) / Neutral (relative)** |
| **Momentum** | 12-1: **−24.2%** (engine) / **−6.1%** recomputed | **3rd (worst)** — CRWD +4.7%, SNOW −11.2% | **Sell** |
| **Quality** | ROE 2.89% · ROIC **−0.84%** · GP/Assets 0.412 · Accruals −0.142 · F-Score **6/9** | **1st** on ROE, ROIC and GP/Assets; 2nd on accruals | **Neutral** |
| **Low Vol** | Ann. vol **74.3%** · beta 1.36–1.59 · max DD **−46.3%** | 3rd (highest vol) | **Strong Sell** (i.e. anti-low-vol) |
| **Earnings Revision** | +15.09% "revision" | In line: CRWD +16.0%, SNOW +14.3% | **Neutral — low confidence (see caveat)** |

**Caveats on two of these:**
- **Revision score is invalid as constructed.** The engine compares FY2030 EPS ($4.88, 5 analysts) against FY2029 ($4.24, 9 analysts) — that is *implied cross-year growth*, not a revision of the same forward period. No 3-month-prior vintage is available in this feed, so **true revision momentum is unmeasurable**. What I can verify from the estimate curve: FY26E $2.746 (25 analysts) → FY27E $3.143 (26) → FY28E $3.771 (12) → FY29E $4.24 (9). Analyst coverage collapses from 26 to 5 on the outer years — outer-year estimates are not investable signal.
- **Momentum disagreement.** The engine's −24.2% cannot be reproduced from adjusted closes; on the raw series 12-1 is **−6.1%** (191.24 → 179.62) and the trailing 12-month total return is **+22.4%** (154.28 → 188.88). Direction agrees (negative/decaying), so I keep the Sell, but the magnitude is contested. Recomputed 6-1 is **−22.5%** (231.68 → 179.62) — short-term deterioration is real and worse than the annual figure.

### 2. Price Statistics

| Metric | Engine output | Reconstructed / adjusted |
|---|---|---|
| Beta vs SPY | **1.362** (low-vol tool: 1.355; profile: 1.587) | t ≈ 5.1 → statistically significant |
| Alpha (annualised) | **+82.8%** | **Not significant.** R² = **0.0876** → SE(α) ≈ 71pp, **t ≈ 1.2**. ~91% of variance is idiosyncratic |
| Sharpe | **1.075** | ~**0.30** on compounded 12-m return |
| Sortino | **1.610** | ~0.45 |
| Ann. volatility | **74.3%** (Sharpe tool: 75.1%) | exceptionally high even for high-beta SaaS |
| Max drawdown | **−46.34%** | Verified: 293.26 (26-10-09) → 157.37 (26-11-20) = **−46.3%** |
| Ann. return | **+80.74%** | **+22.4% compounded** (154.28 → 188.88) |

**The return/alpha/Sharpe block is the single biggest data problem in this sheet.** The engine annualises the *arithmetic* mean daily return (80.74%/252 = 0.32%/day), which at 74% volatility inflates the headline by roughly the variance drag (σ²/2 ≈ 28pp, and materially more at the daily level). Compounded, the stock returned **+22.4%**, giving Sharpe ≈ **0.30**, not 1.08. **Do not put the 82.8% alpha or the 1.08 Sharpe in the memo** — both are arithmetic artefacts of a vol series this wide, and the alpha is statistically indistinguishable from zero regardless.

### 3. Composite Quant Signal

**NEUTRAL** (leaning cautious; not a Sell because the balance sheet and relative cohort positioning are genuinely supportive)

- **Bearish:** ranked worst on momentum, worst on low-vol; valuation multiples are unusable in absolute terms (P/E 630 is meaningless — it reflects $107.7M GAAP net income against a $68.6B cap, suppressed by SBC). ROIC is **negative (−0.84%)** — the business does not currently earn its cost of capital on a GAAP basis.
- **Bullish:** best-in-class quality *within its cohort* (ROE +2.89% vs CRWD −3.63%, SNOW −69.2%; GP/Assets 0.412 vs 0.324/0.345); accruals ratio **−0.142** (cash conversion far exceeds earnings — the most reliable positive in the dataset, sustained at −0.12/−0.16 for four straight years); F-Score 6/9; net cash position; FCF yield 1.46% (P/FCF 68.6) still better than both peers.
- **The relativism trap:** DDOG is the "cheapest" of its peer set on every multiple, but the cohort's cheapest is 68× FCF. Cheap-in-a-bubble is not cheap. Weight the absolute signal, not the ordinal.

### 4. Key Quant Risk Flags

1. **Momentum reversal / trend-break risk — HIGH.** −46% peak-to-trough drawdown completed in six weeks; price now 35% below the Oct-2026 high and below the 2025 average. 6-1 momentum −22.5% is accelerating downward. Trend is broken.
2. **Factor crowding — MODERATE-HIGH.** Beta 1.36–1.59 to SPY with only 8.8% R² means DDOG is not really a market-beta instrument; it trades on duration/long-duration-growth sentiment. Any de-rating of high-multiple SaaS hits it disproportionately and the market hedge won't protect you.
3. **Valuation model fragility — HIGH.** P/E 629.6 and EV/EBITDA 339 are non-economic; only EV/Sales (~14.5× FY26E $4.53B) and P/FCF (68.6×) carry information. Any framework keyed on P/E will misclassify this stock.
4. **Estimate-quality risk — MODERATE.** Outer-year consensus rests on 5–9 analysts; FY28E EPS range is $1.56–$6.05 on a $3.77 midpoint. Dispersion of ±60% means the growth path is essentially unpriced by the sell side.
5. **Deceleration.** Revenue growth FY25→FY26E +33.5%, then +22.5% (FY27E), +22.4% (FY28E). Growth is halving; a 68× FCF multiple on a low-20s grower has no margin of safety.
6. **Liquidity — NOT a flag.** ~4–5M shares ADV ≈ $750–900M/day; no capacity constraint.
7. **Sample-size honesty:** 252 observations, one peer pair, and no estimate-revision history. The alpha is insignificant, the revision signal is unmeasurable, and the cross-sectional ranks are ordinal, not percentile. Treat the *quality* and *momentum* reads as the only two factors with usable statistical support.

**Bottom line:** a high-quality-balance-sheet, cash-generative franchise trading at an indefensible multiple with broken momentum and a negative ROIC. Factors are genuinely split — quality says hold, momentum and valuation say avoid — which is the definition of Neutral.
