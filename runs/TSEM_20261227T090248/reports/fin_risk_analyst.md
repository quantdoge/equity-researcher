# Fin Risk Analyst

- Symbol: TSEM
- Elapsed: 68.4s

---
# TSEM — Tower Semiconductor Ltd. | Financial Risk Assessment

**Data as of:** Q3 2026 (period ended 2026-09-30); FY2025 audited annuals; market cap ~$15.1B, price $133.07.
**Business:** Specialty analog foundry (SiGe, SiPho, RF, power, CIS) — Israel HQ, fabs in Israel/US/Japan.

---

## 1. Credit Risk Assessment — **INVESTMENT GRADE**

| Evidence | Reading |
|---|---|
| S&P Maalot rating | **ilAA / stable** (reaffirmed May 2025) — high investment grade on Israeli national scale, ~BBB+/A- globally |
| Net debt / EBITDA (FY2025) | **−1.81x** — net *cash*, not net debt |
| Debt / equity (FY2025) | **0.06x** (5% of assets) |
| Interest coverage | **53.1x** (EBIT/interest); quarterly interest expense reported at $0 |
| Altman Z-Score | **5.79 — "Safe"** (book-equity variant; market-cap variant ≈ 23) |

Net cash position of **$1.32B** (Q3'26: cash+ST investments $1,472.9M less total debt $153.7M). Only **$13.5M** short-term debt — no refinancing cliff, no covenant structure of consequence. This is effectively a near-debt-free balance sheet.

**Caveat:** the rating is national-scale (Israel), not a global IG rating, and the profile is that of a sub-scale foundry (~$2B revenue) facing a very large capital program — see §6.

---

## 2. Key Financial Risk Metrics

| Metric | FY2023 | FY2024 | FY2025 | LTM Q3'26 |
|---|---|---|---|---|
| Revenue ($M) | 1,422.7 | 1,436.1 | 1,566.1 | **1,840.1** |
| Gross margin | 24.8% | 23.6% | 23.2% | **~31%** (Q3'26: 34.0%) |
| EBITDA ($M) | 847.3* | 451.3 | 547.2 | **707.8** |
| EBIT ($M) | 547.3* | 191.3 | 194.2 | 352.8 |
| Net income ($M) | 518.5* | 207.9 | 220.5 | 356.2 |
| Capex ($M) | 444.5 | 436.2 | 436.6 | ~670 (2026 run-rate) |
| **Free cash flow ($M)** | **+232.1** | **+12.5** | **−41.1** | negative est. |
| Total debt ($M) | 231.6 | 180.8 | 161.5 | 153.7 |
| Cash+ST inv. ($M) | 1,235.2 | 1,218.2 | 1,151.9 | **1,472.9** |
| Current ratio | — | — | 6.48x | **3.72x** |
| Quick ratio | — | — | 5.51x | **3.23x** |
| Cash ratio | — | — | 4.37x | **2.72x** |
| Debt/Assets | 0.08 | 0.06 | 0.05 | 0.04 |
| Piotroski F-Score | — | — | **6/9 (Moderate)** | trending better |
| Altman Z | — | — | **5.79 (Safe)** | — |

\*FY2023 is distorted by a large non-operating gain (the $353M Intel merger break fee). **FY2023 operating income of $547M exceeds gross profit of $353M — not a clean operating result.** Do not use 2023 as a margin or earnings benchmark.

**Piotroski detail (6/9):** lost points on ROA improvement (F3), dilution (F7: shares 109.3M → 114.5M diluted, +4.8% over three years), and gross-margin improvement (F8: 27.8% → 23.2% FY22–25). Gained on positive ROA, positive operating CF, accrual quality, lower leverage, positive equity change, asset-turnover improvement. **F8 and F3 should flip positive in FY2026** (GM 23.2% → ~31%), so the trailing score understates current direction.

---

## 3. Market Risk Profile — **VERY HIGH**

| Metric | 3-year (756d) | 1-year (252d) |
|---|---|---|
| Annualised volatility | **74.3%** | **95.9%** |
| Beta vs SPY | **2.30** | **3.44** |
| Max drawdown | **−63.5%** | −63.5% |
| Sharpe (0% rf) | 1.10 | **0.19** |

**This is the dominant risk in the name.** Volatility is ~3–5x a typical large-cap and rising into the *current* window, beta of 2.3–3.4x means a 20% SPY drawdown implies a 45–70% TSEM drawdown, and the stock has already suffered a **63.5% peak-to-trough decline within the trailing 12 months** while still up massively over 3 years (Sharpe 1.10 over 3y vs 0.19 over 1y — the risk-adjusted return quality has *deteriorated sharply*). The 1-year Sharpe of 0.19 says the last twelve months of returns were barely compensation for 96% vol.

**Data discrepancy flagged:** the company profile lists `beta 1.029`, conflicting with the computed 2.30/3.44. The profile beta is likely a stale long-horizon monthly regression; the realised 2025–26 beta is 2–3x. Also, the identical 63.53% drawdown across both windows indicates the peak-trough event sits inside the last 12 months.

Interpretation: TSEM has re-rated from an analog foundry trading on earnings into a **levered AI/silicon-photonics momentum proxy**. Its credit fundamentals and its equity risk are almost entirely decoupled.

---

## 4. Downside Scenario Analysis — Revenue −20%

Anchor: **−15.2% revenue actually occurred in FY2023** (1,677.6 → 1,422.7) with gross margin compressing only 27.8% → 24.8% and the company remaining solidly profitable. A −20% case from the ~$2.0B FY2026E base:

| ($M) | Base FY2026E | −20% Revenue | Severe (−35%) |
|---|---|---|---|
| Revenue | ~1,970 | 1,576 | 1,280 |
| Gross margin | ~31% | 22% | 15% |
| Gross profit | ~610 | 347 | 192 |
| R&D + SG&A | ~360 | 205 | 200 |
| EBIT | ~500 | **~145** | **~−8** |
| D&A | ~370 | 380 | 390 |
| EBITDA | ~770 | **~525** | **~380** |
| Operating cash flow | ~600 | ~535 | ~330 |
| Capex (flexed) | ~670–800 | 600 | 500 |
| **Free cash flow** | **~−200** | **~−65** | **~−170** |
| Net cash at year-end | ~1,300 | ~1,235 | ~1,130 |

**Conclusion: no solvency event in any scenario.** Even at −35% revenue the company has ~$1.1B+ of net cash, zero meaningful maturities, and could add $1.5B of debt and still sit under 0.5x net leverage. The fixed-cost absorption hit to gross margin (roughly −9 to −10pt on −20% volume in a fab with high utilization) is the real earnings sensitivity, not the balance sheet.

**What actually breaks in a downside case is the equity, not the credit.** With EV ≈ $13.8B on LTM EBITDA of $708M (19.5x) and *negative* free cash flow through the build-out, the share price discounts the $2B→$3B+ revenue ramp. A −20% revenue print would likely compress both the multiple and the earnings simultaneously — consistent with the observed 63.5% drawdown.

**Hidden liquidity point:** cash rose from $1,152M (Dec'25) to $1,473M (Sep'26) *despite* ~$500M of 9-month capex and flat debt. That $820M+ of implied inflow is far above 9M EBITDA (~$548M) — consistent with **METI grants and/or customer capacity prepayments**, not organic cash generation. Prepayments are contingent obligations to deliver capacity; verify the split. Total liabilities also jumped $418M → $809M (+94%), with current liabilities nearly doubling to $541M. Current ratio remains a comfortable 3.72x, but the composition is worth confirming.

---

## 5. Overall Financial Risk Rating: **MODERATE**

| Dimension | Rating | Rationale |
|---|---|---|
| Credit / solvency | **Low** | Net cash $1.32B, D/E 0.06, coverage 53x, Z 5.79, ilAA stable |
| Liquidity | **Low** | Current 3.72x, cash ratio 2.72x, only $13.5M ST debt, no cliff |
| FCF sustainability | **Moderate–High risk** | FCF −$41M in FY2025 and deeply negative through the $3B program; capex 28%→40%+ of revenue |
| Market / equity risk | **Critical** | 96% vol, beta 3.4, −63.5% drawdown, 1y Sharpe 0.19 |
| Business/execution | **Moderate–High** | Proven cyclicality (−15% in 2023), thin margins, $4B Japan build-out execution |

**Blended: MODERATE.** A fortress balance sheet carrying an aggressive, cash-consumptive growth bet and a share price with hedge-fund-like risk characteristics.

---

## 6. Key Red Flags

1. **Structurally negative free cash flow during the largest capex cycle in company history.** $3B net investment in Japan SiPho/SiGe 300mm (≈$4B gross, $1B METI grants), against FY2025 FCF of **−$41M** and a 2026 capex run-rate already **+54% YoY** (~$670M annualised). Trailing FCF yield **−0.27%**; forward FCF yield likely **−1.5% to −2.5%**. Valuation rests entirely on the 2028 delivery of that capacity.
2. **Extreme market risk, decoupled from credit.** 96% annualised vol, beta 3.4x, 63.5% drawdown, Sharpe collapsing from 1.10 to 0.19. Position sizing, not credit analysis, is the binding constraint here.
3. **Unexplained cash build.** ~$820M of 9M-2026 inflow vs ~$548M of EBITDA — grants and/or customer prepayments. Prepayments convert into delivery obligations and future margin risk if demand slips. **Not verifiable from available data.**
4. **Margin dilution from depreciation step-up.** D&A is climbing ($303M FY2025 → $390M+ run-rate). New-fab ramp typically drags gross margin before it lifts it — a risk against a stock priced on continued GM expansion from 34%.
5. **Capex commitment vs. balance sheet size.** $3B committed spend is ~2x current cash and ~11x annual EBITDA. Self-fundable *only* if the revenue ramp holds; otherwise it requires a debt raise (feasible, but a new risk factor for an historically conservative, net-cash company).
6. **Cyclicality is not hypothetical.** Revenue fell 15% in 2023 and gross margin fell ~300bp; 2024 revenue was flat. The current +28% growth year is the *exception*, not the base case.
7. **Concentration and geopolitical exposure (unverified).** Israel-based HQ and manufacturing plus a Japan JV restructuring (TPSCo, buying out Nuvoton's interest in Fab 7) add single-geography and execution risk. **Customer concentration was not quantifiable from the tools used — a material data gap**, and a $2B-revenue foundry serving AI optics customers is very likely top-heavy.
8. **Persistent mild dilution:** diluted shares 110.8M → 114.5M (+3.3%) since 2022, and D&A/equity comp is compounding.
9. **Earnings-quality caveat on FY2023:** operating income ($547M) exceeding gross profit ($353M) reflects the Intel break fee, not operations. Any multi-year trend built on 2023 is misleading.

---

## Data Gaps (explicitly flagged)

- **R&D expense not broken out** in the income statement feed; opex derived by residual (FY2025 implied ~$86.5M). Downside model opex is therefore an estimate.
- **Debt maturity schedule** not available from tools; only annual-report fragments ($24.8M/$40.3M in current maturities). Given $13.5M current debt, immaterial either way.
- **CDS spreads / global (non-Israeli) credit rating** unavailable. Only S&P Maalot's ilAA national-scale rating.
- **Customer concentration** not obtainable — cannot quantify top-customer revenue share.
- **Net debt field inconsistency:** balance-sheet tool reports net debt of −$73.9M while the leverage tool reports −$990.4M. I used the leverage-tool definition (total debt less cash and short-term investments = −$990M at FY2025; −$1,319M at Q3'26). Both indicate net cash, but the magnitude differs.
- **Beta conflict:** profile 1.029 vs computed 2.30 (3y) / 3.44 (1y).
- **Peer leverage multiples not computed** — the sector peer list returned mega-caps (NVDA, TSM, AVGO, MU), which are not meaningful comparables for a $15B specialty foundry.
- **Periodicity note:** data extends to Q3 2026 (filed 2026-11-02), i.e., FY2025 is the latest audited annual. LTM figures are my own roll-forward of four quarters.
