# Quant Analyst

- Symbol: DOCU
- Elapsed: 41.8s

---
## DOCU (DocuSign, Inc.) — Quantitative Factor Report

### ⚠️ Data Integrity Warning — read first

Three tool outputs are internally inconsistent with the primary OHLCV series and must be discarded or restated:

| Item | Tool output | Reality (from OHLCV) |
|---|---|---|
| Price used | **$87.96** | **$44.48** (close 2026-02-20) — $87.96 matches ~Sep/Oct 2025, i.e. a **stale snapshot** |
| 12-1 momentum | **+21.65%** | **≈ −33% to −35%** |
| Alpha / beta | **+95.0% a, 0.14 β, R²=0.0021** | Regression has **no explanatory power** (R²≈0); profile beta = **0.79** |
| Max drawdown | **−25.5%** | **≈ −55%** (peak close $97.70 → trough $43.74) |

Everything price-derived below is restated off the actual tape. Valuation multiples from `calculate_valuation_ratios` are inflated ~2x because they use the stale $87.96 price.

---

### 1. Factor Scores

| Factor | Score | Sector Rank | Signal |
|---|---|---|---|
| **Value** | P/E 30.1x GAAP; P/B 4.8x; EV/EBITDA 18.6x; **P/FCF 8.6x** (restated at $44.48; tools showed 59.4x/9.4x/38.4x/17.0x) | Top quintile on FCF yield; mid-pack on EBITDA | **Positive (cheap)** |
| **Momentum** | 12-1 = **−33%**; 12M total = **−48.4%**; 3M = −30.5%; 1M = −20.3% | Bottom decile | **Strong Sell** |
| **Quality** | F-Score **6/9** (Moderate); ROIC **14.2%**; GP/Assets **0.60**; accruals **−0.20** (excellent, cash earnings ≫ net income: OCF $1,165M vs NI $309M) | Top tercile on accruals/GP-assets | **Positive** |
| **Low Vol** | 50.3% annualised vol; MDD **−55%**; β measured 0.14 (unreliable) vs profile β 0.79 | Bottom decile — worst-in-class | **Strong negative** |
| **Earnings Revision** | Tool reported +10.3% "upgrade" — **artifact**: it compares FY2029E $5.73 vs FY2028E $5.19, i.e. two *different* fiscal years, not a same-period revision | **Unusable** | **Inconclusive** |

**Revision series (non-GAAP consensus EPS):** FY26E $3.786 → FY27E $4.681 (+23.6%) → FY28E $5.191 (+10.9%) → FY29E $5.727 (+10.3%). Revenue: FY26E $3.21B → FY27E $3.51B (**+9.5%**), decelerating. Analyst count on FY29E is only 5 — thin coverage, low statistical confidence at the long end.

**On the stale price the stock screens as expensive (59x P/E). On the actual price it screens as a deep-value, high-quality, collapsing-momentum name (~12x FY26E non-GAAP EPS, ~9.5x FY27E).** That distinction is the entire investment question.

### 2. Price Statistics (restated, 252-day window to 2026-02-20)

| Metric | Value |
|---|---|
| Alpha (annualised) | **Not estimable** — R² = 0.0021, t-stat ≈ 0; the +95% figure is spurious from series misalignment |
| Beta vs SPY | 0.14 (measured, unreliable) / **0.79** (profile, 5y) — use 0.79 |
| Annualised return | **−48.4%** (tool: +94.5%) |
| Annualised volatility | 50.3% (credible) |
| Sharpe (Rf=0) | **≈ −0.96** (tool: 1.85) |
| Sortino | **≈ −1.2 to −1.4**, worse than Sharpe given clustered downside (tool: 3.47) |
| Max drawdown | **≈ −55%** (tool: −25.5%) |
| Avg daily $ volume | ≈ $130M → **no liquidity flag** |

### 3. Composite Quant Signal: **NEUTRAL (with an active Sell overlay)**

Factor spread is genuinely conflicted: Value **buy**, Quality **buy**, Momentum **strong sell**, Low-Vol **strong sell**. In a multi-factor ranker momentum carries the highest standalone 12-month predictive weight, and a −48% trend with accelerating downside (−20% in the last month alone) is a falling-knife profile that historically persists over 1–6 month horizons. Quality and cheapness provide a valuation floor but are not timing signals. Net: **Neutral** — a value/quality candidate that is not yet investable until price stabilises.

### 4. Key Quant Risk Flags

1. **Momentum reversal / falling knife — highest severity.** −20% in 21 trading days, −30% in 3 months. No sign of basing; new 52-week low $41.53 printed 2026-02-12.
2. **Multiple compression is narrative-driven, not earnings-driven.** The de-rating tracks an AI-disruption scare (Anthropic legal-AI launch reportedly drove a −10% single day; a separate billings miss was attributed to AI-platform transition). This is an existential-moat repricing, which value factors systematically misprice — cheap P/FCF does not protect against terminal-value cuts.
3. **Estimate revision signal is unavailable.** The tool's methodology is broken (cross-fiscal-year comparison). Real revision direction cannot be confirmed — treat as a blank, not a positive.
4. **Factor crowding:** none — stock is under-owned and out of favour. That is a risk in the opposite direction (no marginal buyer).
5. **Volatility/model risk:** 50% vol plus an unreliable beta regression means any risk model built on these outputs will badly understate DOCU's market sensitivity. Use β ≈ 0.79.
6. **Small-sample caveats:** 252-day window only; FY29E EPS backed by 5 analysts; accruals and F-Score are single-period snapshots around a January fiscal year-end.

**Suggested quant action:** exclude from long book on momentum rank; re-screen monthly for a 1-month momentum turn plus a stabilising drawdown as the entry trigger. Earnings catalyst imminent (Q4 FY26 report due early March).
