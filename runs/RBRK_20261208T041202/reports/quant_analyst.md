# Quant Analyst

- Symbol: RBRK
- Elapsed: 85.7s

---
## RBRK (Rubrik, Inc.) — Quantitative Factor Report
**Price $110.47 (close 2026-12-07) · Mkt cap ≈$21.7B · Diluted shares 196.5M · Technology / Software–Infrastructure · IPO 2024-04-25**

> **Data-integrity flag (read first).** The price-history endpoint is row-capped and truncates at 2026-02-20 ($50.20) on a full-history pull; the *current* price of $110.47 is confirmed independently by `company_profile`, `valuation_ratios`, and `price_targets` (`price_when_posted` $101–117 in late Nov/Dec 2026). The derived **momentum** and **max-drawdown** tool outputs appear computed on that truncated series and are **contradicted by the raw closes I pulled**. I report both below and lead with hand-computed values from raw data. This is itself a quant red flag: momentum and drawdown inputs must be re-verified before this name enters any systematic book.

---

### 1. Factor Scores

| Factor | Score (0–100) | Sector Rank | Signal |
|---|---|---|---|
| **Value** | **~5** | Bottom quintile (worst decile) | **Strong negative** — P/E −62.1 (GAAP loss), EV/EBITDA −77.8, P/FCF 85.7, book value **−$2.64/sh** (P/B n/a). Negative denominator means no valuation anchor; enterprise value $21.2B vs EBITDA ≈ −$0.27B |
| **Momentum** | **~45 (mixed)** | Middle quintile | **Neutral, deteriorating.** Tool: 12-1 = **−1.19%**, 6-1 = −10.82%, 3-1 = −12.15%. Hand-computed 12-1 from raw closes (2025-12-05 $86.27 → 2026-11-05 $105.74) = **+22.6%**; 6-1 (≈2026-06-11 $71.45 → $105.74) = **+48.0%**. Underlying trend is strongly up but momentum has **rolled over hard** since the 2026-10-28 peak (−18.8%) |
| **Quality** | **~55** | Second/third quintile | **Model says "HIGH", I temper to moderate.** GP/Assets **0.381** (strong, Novy-Marx), accruals **−0.228** (excellent earnings quality — OCF $283M vs NI −$349M). But ROA **−12.6%**, ROIC **−56.5%**, ROE 67% is **artificially inflated by negative equity** (not a quality signal), F-Score **6/9** (F1 fails: no positive ROA; **F7 fails: dilution**) |
| **Low Vol** | **~10** | Bottom quintile | **Strong negative.** Annualised vol **71.6–72.7%**, beta vs SPY **1.51** (1.68 on 504d window), R² only **0.12** — i.e. mostly idiosyncratic, not diversifiable market risk. Beta-hedging will not protect the position |
| **Earnings Revision** | **~65** | Top tercile *on face value* — **low confidence** | **Positive but unreliable.** Reported revision **+28.2%** ($1.638 → $2.10), but this compares **FY2031 vs FY2030**, not same-period revisions, and the FY2031 EPS cell has **n = 2 analysts**. Consensus *path* is genuinely upward sloping (FY26 −$0.17 → FY27 +$0.71 → FY28 +$0.87 → FY29 +$1.36), revenue $1.28B→$3.42B (~22% CAGR), with **16–22 analysts** on FY27/28 — that's the credible signal |

**Composite factor read:** cheap-looking factors are traps here (negative revenue/EBITDA/equity denominators). The name scores on **growth and gross profitability**, not on any classic long-short factor.

---

### 2. Price Statistics

| Metric | 252d | 126d | 504d |
|---|---|---|---|
| Annualised return | **+114.2%** | +109.8% | 12.6% alpha |
| Annualised vol | 72.7% (71.6% alt) | 78.5% | — |
| Beta vs SPY | **1.51** | — | **1.68** |
| Alpha (annualised) | **+106.0%** | — | **+12.6%** |
| R² vs SPY | **0.117** | — | 0.120 |
| Sharpe | **1.57** (tool alt: 1.67) | 1.40 | — |
| Sortino | **2.49** | 2.13 | — |
| Max drawdown | **−25.97%** *(tool)* / **≈−47%** *(hand-computed, 2025-12-09 $91.31 → 2026-02-05 $48.34)* | — | — |

**Statistical significance — this matters more than the point estimates:**
- R² ≈ 0.12 means beta explains only ~12% of RBRK's variance. Residual vol = 72.7% × √(1−0.117) ≈ **68.3%**.
- 252d alpha t-stat ≈ 106.0 / 68.3 ≈ **1.55 → NOT significant** (needs |t| > 1.96). The "+106% alpha" is an artefact of a two-year-old IPO with enormous idiosyncratic drift, not evidence of skill-driven excess return.
- 504d alpha t-stat ≈ 12.6 / (68.3/√2) ≈ **0.26 → economically and statistically indistinguishable from zero**.
- Sharpe/Sortino are **not trustworthy at n≈1 year of usable history** post-IPO; Sortino 2.49 alongside a ~−47% drawdown shows why. Sample size is the binding constraint on every risk statistic here.

---

### 3. Composite Quant Signal: **NEUTRAL** (high-dispersion, position-size-constrained)

Not a factor buy. Zero value support, bottom-decile low-vol score, mixed-but-decelerating momentum, and a revision signal built on n=2 analysts. What it *does* have is real gross profitability (GP/Assets 0.38), excellent accrual quality (−0.23), positive operating cash flow ($283M) and accelerating consensus revenue. That is a **growth-quality** profile, not a quant-factor profile — so it should be sized off volatility, not off a factor tilt.

---

### 4. Key Quant Risk Flags

1. **Momentum reversal risk — active and live.** Peak $136.00 (2026-10-28) → $110.47 = **−18.8%** in 28 trading days; 3-1 momentum −12.2%, 6-1 −10.8%. Price sits below the $110–118 zone where 6 sell-side targets cluster.
2. **Drawdown understatement / data truncation.** Tool max-DD of −25.97% vs hand-computed **≈−47%** on a 52-week basis. Any risk model fed the tool value will understate tail risk by ~2x.
3. **Extreme idiosyncratic vol, low R² (0.12).** 72% annualised vol and beta 1.5 with near-zero explanatory power → **no reliable hedge ratio**; correlation-based risk budgeting will fail.
4. **Factor crowding (momentum/growth) + event gap risk.** Two ±20–40% single-day earnings gaps inside 18 months (2025-12-05 +22.4%, 2025-09-10 −18.1%). Options-based sizing is appropriate.
5. **Dilution & negative equity.** Book value −$2.64/share; F-Score fails on dilution; ROE of 67% is a **negative-equity artefact and must not be used** as a quality input — flag any screen that ranks RBRK top-decile on ROE.
6. **Estimate-revision sample too thin.** FY2031 consensus rests on 2 analysts; the +28.2% revision score fails any reasonable significance screen. Do not act on it.
7. **Liquidity: acceptable.** ADV ≈$300–500M; no constraint. *Peer multiples unavailable* — the returned sector set (AAPL, MSFT, NVDA, TSM) is not a valid comparable group, so **no genuine cross-sectional z-scores** were computed; sector ranks above are qualitative estimates vs. infrastructure-software peers (e.g. PANW/CRWD-class multiples) and should be treated as indicative only.
