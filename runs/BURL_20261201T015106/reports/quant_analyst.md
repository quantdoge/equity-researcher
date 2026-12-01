# Quant Analyst

- Symbol: BURL
- Elapsed: 108.2s

---
## BURL — Burlington Stores, Inc. | Quantitative Factor Report
**As-of: 2026-11-30 | Price $240.51 | Mkt cap $15.0B | Consumer Cyclical / Apparel-Retail**

---

### 1. Factor Scores Table

Sector rank is computed against the off-price triad **{BURL, TJX, ROST}** — the only true business comparables. ⚠️ **n=3 is not a statistical cross-section;** ranks are indicative ordering, not quintiles. The broad "Consumer Cyclical" peer list is dominated by AMZN/TSLA and is economically non-comparable.

| Factor | Score | Sector Rank | Signal |
|---|---|---|---|
| **Value** | P/E 25.3x · EV/EBITDA 15.5x · P/B 8.5x · P/FCF 89.9x | **1 / 3** | **Attractive** (FCF caveat) |
| **Momentum** | 12-1 return **−28.85%** | **3 / 3** | **Negative / Sell** |
| **Quality** | ROE 33.8% · GP/Assets 0.512 · Accruals **−6.26%** · Piotroski **8/9** | **2 / 3** | **Positive** (high) |
| **Low Vol** | σ 41.4% · β 0.60 · MaxDD **−38.9%** | **3 / 3** | **Negative** |
| **Earnings Revision** | +12.1% (FY2030E) | 1 / 2 | **Low confidence — effectively Neutral** |

**Value detail (BURL cheapest on 3 of 4 metrics, worst on the 4th):**

| Metric | BURL | TJX | ROST | Rank |
|---|---|---|---|---|
| P/E | **25.3x** | 28.4x | 32.8x | 1 |
| EV/EBITDA | **15.5x** | 19.1x | 20.8x | 1 |
| P/B | **8.5x** | 15.3x | 11.3x | 1 |
| P/FCF | **89.9x** | 31.8x | 31.7x | 3 |

Forward P/E on FY26E (Jan-27) EPS $11.70 = **20.6x**, a **28–37% discount** to TJX/ROST. But the P/FCF outlier is real, not noise: FY OCF $1,231M less capex ≈$1,060M leaves FCF ≈$171M — a **14% cash conversion rate**. Capex consumes **86% of operating cash flow**. Earnings quality is excellent (accruals −6.3%, Piotroski 8/9); it is *cash* conversion that is weak, and the value composite is being penalized for it. This is a heavy-reinvestment story, not an accrual-quality problem.

**Quality nuance:** ROE 33.8% is leverage-inflated — ROA is only 6.15%, implying assets/equity ≈5.5x. The honest number is **ROIC 10.82%**, and it is genuinely improving: 6.97% → 9.45% → 10.61% → 10.82% (FY23–FY26). Modest economic spread, not a wide moat. BURL posts the **best accruals in the group** (−6.26%).

---

### 2. Price Statistics (252 trading days, vs SPY)

| Metric | Value | Note |
|---|---|---|
| **Alpha (annualised)** | **−32.03%** | t ≈ **−0.80 → NOT significant** |
| **Beta** | **0.605** | 1-year daily OLS |
| Beta (profile, longer horizon) | 1.502 | ⚠️ 2.5× the realised beta |
| **R²** | **0.0553** | only **5.5%** of variance is market-explained |
| Correlation vs SPY | 0.234 | low |
| Correlation vs TJX | 0.607 | high for same-industry |
| **Sharpe** | **−0.506** | rf = 0% |
| **Sortino** | **−0.816** | downside dev < total σ |
| Annualised volatility | 41.4% (42.1% ret-series) | |
| **Max drawdown** | **−38.93%** | $372.19 → $227.28, 30-Jul → 15-Sep-26 |
| Annualised return | −21.3% (pipeline) | verified raw 12-mo: **−4.7%** |
| 52-wk range (close) | $227.28 – $372.19 | price at **9th percentile** |

**Statistical caveat on alpha:** with R² = 0.055 and ~250 observations, the standard error on annualised alpha is ≈±40pp. A −32% alpha is **0.8 standard errors from zero** — statistically indistinguishable from noise. Do not underwrite a short thesis on this alpha estimate; the negative Sharpe/Sortino (which are scale statistics, not regression estimates) are the more reliable evidence.

**Data discrepancy flagged:** the momentum tool returns −28.85% while raw OHLCV gives 12-month return **−4.7%** and 12-1 momentum **≈−6.0%**. The pipeline's −21.3% annualised return is likewise inconsistent with verified prices (−4.7%). The tool's max drawdown (−38.93%) *does* reconcile exactly with the Jul→Sep peak-to-trough, so the vol/drawdown figures are sound. **The relative ranking (BURL −28.9% vs TJX −0.3%, ROST −0.1%, i.e. −28.6pp of underperformance) is valid because all three use the same method** — but treat the absolute momentum/return level as unreliable.

---

### 3. Composite Quant Signal: **NEUTRAL**

**Constructive (2 of 5 factors):** cheapest name in its peer group on P/E, EV/EBITDA and P/B; high-quality earnings (best accruals, 8/9 Piotroski, rising ROIC); forward P/E of 20.6x against a ~15% EPS CAGR path.

**Vetoing (2 of 5 factors, and they are the empirically stronger ones):** worst-in-class momentum (−28.6pp vs peers) and worst-in-class risk (41.4% vol, −38.9% drawdown, negative Sharpe *and* Sortino). Beta 0.60 makes BURL *screen* as defensive while it is in fact the highest-volatility, highest-idiosyncratic-risk name in the group — a factor-model misclassification that will systematically mis-size any sector-neutral or low-vol overlay.

Value, quality and revision all lean positive; **momentum and risk carry the veto.** Not a top-quintile-on-all-factors setup. For a momentum-aware process this is a falling knife with a good balance sheet; for a patient value process it is an early-stage entry. Hence Neutral, with a positive value/quality tilt.

---

### 4. Key Quant Risk Flags

1. **Revision signal is statistically invalid — and contradicted by the tape.** The +12.1% "upgrade" rests on **one analyst's FY2030 (Jan-2031) estimate** ($19.68 vs $17.555). I would not trade this. Independent check of sell-side behaviour shows **9 of the 10 most recent actions were price-target *cuts*** — six on 28-Aug-26 (MS 438→432, GS 394→382, WF 375→370, Bernstein 365→355, DB →323) and three on 25-Nov-26 (MS 432→**359**, Truist →285, Cantor →269) — against a single raise (Evercore 375→400, 17-Aug). Per the framework, *direction* beats *level*, and direction is down. The near-term estimate ladder (9–11 analysts) is the credible series: FY26E $9.78 → FY27E $11.70 (+19.6%) → FY28E $13.14 (+12.3%) — decelerating.
2. **Beta instability / factor misclassification.** Realised β 0.605 vs profile β 1.502 (2.5×). R² of 5.5% means ~94% of BURL's variance is idiosyncratic. Beta-based hedging or low-vol screening will badly mis-handle this position.
3. **Idiosyncratic gap risk is demonstrated, not theoretical.** Single-day moves of −12.1% (25-Nov-25), −7.9% (28-May-26), −7.3% and −5.9% (27–28-Aug-26). Sortino (−0.816) worse than Sharpe (−0.506) confirms downside skew.
4. **FCF/reinvestment risk.** 89.9x P/FCF vs 31.7x peers; 14% cash conversion. Growth is capex-financed and therefore discretionary — a spend slowdown flatters FCF but damages the growth case.
5. **Leverage-inflated ROE.** 33.8% ROE on 6.15% ROA. ROIC 10.82% is the true figure — a thin spread over cost of capital.
6. **Momentum reversal risk is not prospective — momentum is already broken.** −35.4% from the July peak, near the bottom of the 52-week range. The mean-reversion trade here requires a catalyst; the only bullish technical datum is a tentative basing (+5.8% off the 15-Sep low, +1.4% in the last month).
7. **Peer-sample and estimate-coverage thinness.** Sector ranks from n=3; FY29E covered by 3 analysts, FY30E by 1. Long-dated consensus is not investable-grade.

**Sell-side (context, not a factor):** median PT $357.50 vs $240.51 = **+48.6% implied upside**; even the lowest target ($269, Cantor) implies +11.8%. Large level-versus-direction contradiction — treat the level with skepticism given the uniform cut cycle.
