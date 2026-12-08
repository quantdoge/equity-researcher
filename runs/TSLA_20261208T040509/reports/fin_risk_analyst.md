# Fin Risk Analyst

- Symbol: TSLA
- Elapsed: 44.2s

---
# TSLA — Financial Risk Assessment

**Company:** Tesla, Inc. (Consumer Cyclical / Auto Manufacturers, US) · Price $368.12 · Market cap ~$1.455T · FY2025 statements (period end 2025-12-31). Market data through 2026-12-07.

**Headline conclusion: this is not a credit-risk story — it is a valuation- and volatility-risk story.** The balance sheet is a fortress (net cash $35.7B, 12.9x interest coverage). The fragility sits almost entirely in the equity: a 0.43% FCF yield, 60% annualised volatility, 2.26 beta, and an operating margin that has collapsed from 16.8% to 4.6% in three years.

---

## 1. Credit Risk Assessment — **Investment Grade (structurally A/A- equivalent), not rated**

| Metric | Value | Read |
|---|---|---|
| Total debt | $8.38B | Down from $13.62B in FY2024 (−38%) |
| Net debt | **−$35.68B** (net cash) | Cash $44.06B vs debt $8.38B |
| Net debt / EBITDA | **−3.03x** | Net cash position; no leverage risk |
| Debt / equity | 0.10 | Very low |
| Debt / assets | 0.06 | Very low |
| Interest coverage (EBIT/interest) | **16.6x** (op. income basis 12.88x) | Comfortable, though EBIT is flattered by interest income on $44B cash |
| Altman Z-Score | **2.445 — Grey zone** | Below 2.99 safe threshold, but *not* for leverage reasons |

**Interpretation:** Tesla could repay its entire debt from cash 5.3x over. There is no covenant risk, no refinancing cliff, and no plausible operating scenario in which debt service is impaired. The grey-zone Z-score is driven entirely by weak profitability, not solvency: x3 (EBIT/TA) = 0.041 and x5 (Sales/TA) = 0.688 are the binding constraints, while x4 (equity/liabilities) = 1.51 is healthy. Note the x4 input uses book equity, so the score materially *understates* Tesla relative to a market-cap version — but it correctly diagnoses that returns on a rapidly growing asset base are poor.

**Refinancing:** only $1.64B (19.6% of debt) is short-term, covered 27x by cash. Long-term debt $6.74B. Yield curve as of 2026-12-08 is upward-sloping and **not inverted** (2Y 4.68%, 10Y 4.97%, 30Y 5.34%, 2s10s +29bp) — a benign refinancing backdrop, though the ~5% long end is a headwind for long-duration equities generally.

---

## 2. Key Financial Risk Metrics

| Metric | FY2025 | FY2024 | FY2023 | FY2022 | Trend |
|---|---|---|---|---|---|
| Revenue ($B) | 94.83 | 97.69 | 96.77 | 81.46 | **Declining (−2.9% y/y)** |
| Gross margin | 18.03% | 17.86% | 18.25% | 25.60% | −7.6pt vs 2022 |
| Operating margin | **4.59%** | 7.24% | 9.19% | 16.76% | **−12.2pt vs 2022** |
| EBITDA margin | 12.41% | 15.06% | 15.29% | 21.42% | Contracting |
| Net margin | 4.00% | 7.30% | 15.50% | 15.45% | Contracting |
| FCF ($B) | 6.22 | 3.58 | 4.36 | 7.56 | FCF **below 2022 on 1.76x the revenue** |
| Capex / revenue | 8.99% | 11.61% | 9.20% | 8.79% | Elevated |
| D&A ($B) | 6.15 | 5.37 | 4.67 | 3.54 | +74% since 2022 → rising depreciation drag |
| SBC ($B) | 2.83 | 2.00 | 1.81 | 1.56 | **74% of net income** |
| Current ratio | 2.16 | — | — | — | Strong |
| Quick ratio | 1.77 | — | — | — | Strong |
| Cash ratio | 1.39 | — | — | — | Strong |
| Working capital | $36.93B | — | — | — | Assets/liabilities 2.51x |
| Equity / assets | 0.60 | 0.60 | 0.60 | 0.56 | Stable |
| **Piotroski F-Score** | **5 (Moderate)** | — | — | — | Fails on ROA improvement, leverage reduction, dilution, turnover |
| **Altman Z** | **2.45 (Grey)** | — | — | — | Borderline |

**F-Score breakdown (5/9):** positives — positive ROA, positive operating CF, accruals quality, positive equity change, gross-margin improvement. Failures — **no ROA improvement (F3)**, **no leverage reduction (F5, despite the debt paydown, because leverage rose on an asset-base basis)**, **dilution (F7)**, and **no asset-turnover improvement (F9)**. A middling 5 for a company with this balance sheet is a profitability-deterioration signal, not a liquidity signal.

**FCF sustainability:** FCF yield is **0.48%** per the tool (on $1.30T cap); recomputed on the current $1.455T cap it is **0.43%**. FCF/Net income = 1.61x, so cash conversion is fine — the problem is the absolute level of cash generation relative to price. Free cash flow margin 6.56% (up from 3.67%, aided by a $6.7B capex cut, not by operating improvement). This is a company priced on future optionality (autonomy/robotics/energy), not on demonstrated cash flow.

---

## 3. Market Risk Profile — **High to Critical**

| Metric | Value | Context |
|---|---|---|
| Annualised volatility (3yr) | **59.89%** | ~3.1x a typical large-cap; ~3.8% average daily move |
| Beta vs SPY | **2.26** | 1.71 per company profile — either way, highly amplified |
| Max drawdown (3yr) | **−53.77%** | A full halving within the window |
| Sharpe ratio (rf=0) | 0.702 | Implies high return *and* high risk; poor risk-adjusted quality |
| Sortino ratio | **Not available — data gap** | Tool does not compute downside deviation |
| Drawdown from 12-mo closing high | **−26.2%** | $498.83 (2025-12-22) → $368.12 (2026-12-07) |

**Tail/gap risk is the standout feature.** Two single-session moves in the last twelve months exceeded 10%: **−15.3% on 2026-07-23** ($374.01 → $319.69, on 115.6M shares — nearly 3x normal volume) and **−10.3% on 2026-12-07** ($410.65 → $368.12), with 2026-11-05 (−10.8%) close behind. These are event/liquidity-driven gaps, not drift. Standard deviation-based risk models will systematically understate TSLA's true loss distribution — a fat left tail is structurally embedded in this name.

A 2.26 beta means a 20% market drawdown mechanically implies a **~45% TSLA decline** — and the 54% realized max drawdown confirms that amplification is not theoretical.

---

## 4. Downside Scenario Analysis

**Base FY2025 anchors:** Revenue $94.83B · Gross profit $17.09B (18.03%) · SG&A $5.83B · implied R&D $6.91B · Total opex $12.74B · D&A $6.15B · Interest $0.34B · Cash $44.06B · Gross debt $8.38B

### Scenario A — Revenue −20% (recession / EV demand shock): $75.86B
- Gross margin compresses to ~13.5% on volume deleverage and pricing → GP $10.24B
- Opex cut 8% (R&D deferred, not cut to the bone) → $11.72B
- **EBIT ≈ −$1.5B; EBITDA ≈ +$4.7B** (still positive)
- Operating CF ~$4.0B; capex cut to ~$6.0B → **FCF ≈ −$2.0B**
- Coverage: EBIT/interest negative; EBITDA/interest ≈ **13.8x** — debt service never in question
- Gross debt/EBITDA **1.8x**; net cash still ~$33B
- Re-estimated Altman Z ≈ **2.1** — still grey zone, still above the 1.81 distress line
- **Verdict: fully survivable.** Cash runway from $44B against a $2B burn is effectively无限 — 20+ years without touching debt markets.

### Scenario B — Revenue −40% (severe multi-year EV down-cycle): $56.90B
- Gross margin ~8% (severe price war, factory underutilisation) → GP $4.55B
- Opex cut 15% → $10.83B
- **EBIT ≈ −$6.3B; EBITDA ≈ −$0.1B** — the business turns cash-negative at the operating line
- Cash burn from FCF (incl. reduced capex ~$4B) ≈ **−$6B/year**
- Cash runway from $44.06B ≈ **7 years** — but requiring restructuring and capex starvation
- Debt $8.38B still **repayable entirely from cash**; equity remains strongly positive (~$70B+)
- **Verdict: still solvent, but the model breaks.** Earnings power, not solvency, is the casualty.

### Scenario C — Market shock (SPY −20%), TSLA beta 2.26
- Implied price decline **~−45%**, i.e. toward **$200–210/share** (~$730B market cap)
- Consistent with the realized 3-year max drawdown of −53.8%
- The **balance-sheet floor is far lower**: net cash of $35.7B ≈ $10.6/share; book equity of $82.9B ≈ $24/share. There is a ~$340/share gap between price and tangible-backstop value — **the entire downside is multiple compression, and the credit/asset floor offers no price support.**

---

## 5. Overall Financial Risk Rating: **MODERATE** (split rating)

- **Credit / solvency risk: LOW.** Net cash $35.7B, 0.10 debt/equity, 12.9x coverage, no near-term maturities, benign yield curve. Survives every scenario modeled, including a 40% revenue collapse.
- **Profitability / earnings-quality risk: HIGH.** Revenue shrinking, operating margin down 12.2 points in three years, FCF below its 2022 level on 1.76x the revenue, Piotroski 5, Altman grey zone.
- **Market / equity-valuation risk: CRITICAL.** 60% vol, 2.26 beta, −54% max drawdown, 0.43% FCF yield, repeated >10% single-day gaps.

**Composite: Moderate financial risk with a critical equity-market overlay.** The correct framing for the investment memo: *Tesla cannot go bankrupt, but it can lose half its value — and has, recently.*

---

## 6. Key Red Flags

1. **Margin collapse is the core deterioration.** Operating margin 16.76% → 4.59% (FY22→FY25) while revenue grew 16%. Gross margin fell 7.6 points. This is competitive erosion, not a cyclical dip — average selling prices are falling faster than cost declines.
2. **Revenue is now contracting** (−2.9% y/y in FY2025) after years of growth. A shrinking top line plus a 4.6% operating margin leaves almost no cushion.
3. **FCF yield of 0.43%** at a $1.46T market cap. The market is paying ~230x free cash flow. Any disappointment in the autonomy/robotics narrative is a direct hit to the *only* thing supporting the price.
4. **The FY2025 FCF "improvement" is capex-driven, not operational.** FCF rose from $3.58B to $6.22B only because capex fell from $11.34B to $8.53B. Operating cash flow actually *declined* ($14.92B → $14.75B). Do not read this as a turnaround.
5. **Rising depreciation cliff.** D&A is up 74% since 2022 ($3.54B → $6.15B) and capex continues to exceed D&A. Fixed-cost absorption worsens precisely as volumes soften.
6. **Dilution + SBC of $2.83B = 74% of net income.** F-Score F7 = 0. Share count up from 3,197M to 3,225M. With no dividend and no buyback, shareholders receive zero cash return and bear full dilution.
7. **Gap/tail risk is structural.** Two >10% single-day declines in twelve months, one on 3x normal volume (−15.3%, 2026-07-23). Position sizing and stop assumptions based on normal distributions will fail here.
8. **Altman Z in grey zone (2.45)** with EBIT/TA of just 0.041 — a thin margin for error on a $137.8B asset base.
9. **Stock is −26% off its 12-month high** and in a lower-highs pattern since December 2025 (peak $498.83 → $368.12), with the most recent session a −10.3% break. Momentum and volatility are aligned to the downside.

---

## Data Gaps (explicitly flagged)

- **No credit rating or CDS spread data** — credit assessment is inferred from balance-sheet ratios only.
- **No debt maturity schedule by year** — only the short-term ($1.64B) / long-term ($6.74B) split is available; a year-by-year maturity ladder is unavailable.
- **Sortino ratio and downside deviation not computable** with the available tooling.
- **No quarterly data pulled** — all trend analysis is annual; intra-year inflection points (e.g., whether the Q4-2025 margin was stabilising) are not assessed.
- **Peer credit benchmarking not possible.** The GICS "Consumer Cyclical" peer set returned (AMZN, HD, TM, BABA, MCD, TJX) is a retail/restaurant mix; only Toyota (TM, $255B) is a genuine auto-OEM comparable. Cross-sector peer leverage and coverage medians were not obtained.
- **Beta is inconsistent across sources** (2.263 from the 756-day price tool vs 1.713 in the company profile). Both indicate high market sensitivity; the difference likely reflects window and benchmark methodology.
- Market cap used for the tool's FCF yield ($1.298T) differs from the profile's current market cap ($1.455T) — I have recomputed the yield at 0.43% on the current figure.
