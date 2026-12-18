# Fin Risk Analyst

- Symbol: CMG
- Elapsed: 55.4s

---
# CMG — Chipotle Mexican Grill, Inc.
## Complete Financial Risk Assessment
**Data as of Q3 FY2026 (period ended 2026-09-30) | Price $36.04 | Market cap $45.59B**

---

## 1. Credit Risk Assessment

**Rating: Investment Grade (strong) — solvency risk is not the issue here**

The single most important finding in this dataset: **CMG carries zero financial debt.** Across four annual periods and six quarters, `interest_expense = 0`, `short_term_debt = 0`, and `long_term_debt = 0`. The $5.60B of "total debt" on the balance sheet is **entirely ASC 842 operating lease liabilities**.

This fundamentally reframes the headline ratios. The reported debt/equity of 1.79x (FY25) and net debt/EBITDA of 1.7x are *lease* metrics, not credit metrics — there is no lender, no maturity wall, no refinancing cliff, no covenant tied to a drawn balance, and no interest burden to cover. Chipotle's lease obligations are non-cancellable but amortise against store-level cash flows that remain strongly positive.

Credit risk is therefore **structurally low**. The genuine deterioration is on the *equity* side and in the *margin structure*, not the solvency side.

---

## 2. Key Financial Risk Metrics

| Metric | FY2022 | FY2023 | FY2024 | FY2025 | Q3'26 (TTM) | Assessment |
|---|---|---|---|---|---|---|
| Revenue ($M) | 8,634.7 | 9,871.6 | 11,313.9 | 11,925.6 | **12,713.5** | Growing |
| Revenue growth | — | +14.3% | +14.6% | +5.4% | +9.7% (Q3 YoY) | Re-accelerating |
| Operating margin | 13.44% | 15.78% | 16.94% | 16.23% | **14.59%** | ⚠️ Compressing |
| Gross margin | 23.88% | 26.20% | 26.67% | 25.38% | **23.84%** | ⚠️ −280bps / 2yr |
| **Financial debt ($M)** | **0** | **0** | **0** | **0** | **0** | ✅ None |
| Lease liabilities ($M) | 3,731.4 | 4,051.6 | 4,540.6 | 5,075.8 | 5,599.0 | +50% since FY22 |
| Net debt / EBITDA (lease-adj.) | 2.23x | 1.79x | 1.63x | 1.70x | **2.21x** | Moderate |
| Debt / equity (lease-adj.) | 1.58x | 1.32x | 1.24x | 1.79x | **2.28x** | ⚠️ Rising |
| **Interest coverage** | **n/a** | **n/a** | **n/a** | **n/a** | **n/a** | ✅ No interest |
| Current ratio | 1.28 | 1.57 | 1.52 | 1.23 | **0.81** | 🔴 Below 1.0 |
| Quick ratio | 1.24 | 1.54 | 1.49 | 1.19 | **0.78** | 🔴 Deteriorating |
| Working capital ($M) | +254 | +590 | +612 | +279 | **−275** | 🔴 Negative |
| Cash ($M) | 899 | 1,295 | 1,423 | 1,045 | **903** | Declining |
| Equity ($M) | 2,368 | 3,062 | 3,656 | 2,831 | **2,455** | 🔴 −33% vs FY24 |
| Equity / assets | 34.2% | 38.1% | 39.7% | 31.5% | **26.0%** | ⚠️ Thinning |
| Retained earnings ($M) | 4,828 | 6,057 | 1,574 | 620 | **154** | 🔴 Near zero |
| **Altman Z (book equity)** | — | — | — | 2.474 | **2.196** | ⚠️ Grey zone |
| **Altman Z (market equity)** | — | — | — | **6.64** | **5.91** | ✅ Safe zone |
| **Piotroski F-Score** | — | — | — | **6/9** | — | Moderate |
| FCF ($M) | 844.0 | 1,222.7 | 1,511.5 | 1,447.6 | **1,509.9** | Stable |
| FCF margin | 9.78% | 12.39% | 13.36% | 12.14% | **11.88%** | Mild erosion |
| Capex / revenue | 5.55% | 5.68% | 5.25% | 5.59% | **6.59%** | ⚠️ Rising |
| FCF yield | — | — | — | 2.99% | **3.31%** | Thin |
| P/E (TTM) | — | — | — | — | **33.1x** | Rich vs growth |

**Altman Z interpretation.** The grey-zone reading (2.47 → 2.20) is an **artifact of the tool's book-equity convention**, and it is misleading in CMG's case. Recomputing with market equity (X4 = $45.59B / $6.98B = 6.53 instead of 0.35) yields **Z ≈ 5.91 — deep in the safe zone**. The book Z-score has *fallen* not because the business weakened but because $4.2B of cumulative buybacks (FY23–9M26) shrank the equity denominator. Treat the Z-score gap as a capital-allocation signal, not a distress signal.

**Piotroski F-Score 6/9** — points lost exactly where you'd predict: **F5 lower leverage (0)**, **F6 positive equity change (0)**, **F8 gross margin improvement (0)**. Earned full marks on profitability (ROA positive and improving), operating cash flow, accrual quality, no dilution, and asset turnover. A 6 with zero flags on profitability/accruals is a *quality* score, not a warning.

---

## 3. Market Risk Profile

| Metric | Value | Read |
|---|---|---|
| Annualised volatility (3yr) | **39.85%** | Very high for a restaurant |
| Beta vs SPY (3yr daily) | **0.719** | Low market sensitivity |
| Beta (profile, 5yr monthly) | 0.918 | ⚠️ Inconsistent — see note |
| Max drawdown (3yr) | **−58.4%** | Severe |
| Sharpe ratio (3yr, Rf=0%) | **−0.376** | Negative risk-adjusted return |
| Sortino ratio | **not available** | Data gap |

This is the most uncomfortable part of the profile: **a low beta (0.72) alongside a 58% drawdown and 40% volatility.** That combination means CMG's pain is overwhelmingly **idiosyncratic, not market-driven** — the market cannot be blamed, and diversification offers no protection. The mark-to-market risk is entirely company-specific (traffic softness, comp deceleration, multiple compression).

With TTM EPS of ~$1.09 (net income $1,377M / 1,267M diluted shares) and a 33x P/E on a **declining** margin base, the stock carries substantial de-rating risk. A 5.34% 30-year Treasury (curve data as of 2026-12-18, 2s10s +29bps, no inversion) offers a real-yield alternative that pressures long-duration consumer multiples.

*Beta discrepancy flagged: 0.719 (3yr daily) vs 0.918 (profile). I could not reconcile the windows; treat directional market sensitivity as "below 1.0 but unreliable."*

---

## 4. Downside Scenario: −20% Revenue Shock

**Base (TTM):** Revenue $12,713M · EBIT $1,855M (14.6%) · EBITDA $2,245M (17.7%) · FCF $1,510M

I model the cost structure with restaurant-appropriate flex: food & packaging (~29.5% of revenue) 100% variable; restaurant labour (~24%) 70% variable; occupancy/other (~22%) 15% variable — that works out to **~65% of cost of revenue variable, ~35% fixed** (rent and management labour are largely contractual).

| Line item | Base TTM | After −20% revenue | Change |
|---|---|---|---|
| Revenue | 12,713 | 10,171 | −20.0% |
| Cost of revenue | 9,683 | 8,423 | −13.0% |
| Gross profit | 3,030 | 1,748 | −42.3% |
| Gross margin | 23.8% | 17.2% | −660bps |
| SG&A | 740 | 725 | −2.0% |
| **EBIT** | **1,855** | **~978** | **−47%** |
| EBIT margin | 14.6% | **7.7%** | −690bps |
| EBITDA | 2,245 | ~1,368 | −39% |
| Net debt / EBITDA | 2.21x | **3.63x** | Lease-adj. |
| Capex (cut to 4% rev.) | 838 | 407 | Discretionary |
| **FCF (est.)** | **1,510** | **~727** | **−52%** |
| FCF yield | 3.3% | **1.6%** | Still positive |
| Interest coverage | ∞ | **∞** | No debt |

**Findings from the stress test:**

1. **CMG survives a 20% revenue shock comfortably.** FCF stays positive (~$727M) even with a near-halving of EBIT, because there is no interest, no dividend, and capex is discretionary. No liquidity crisis, no covenant trip, no refinancing need.
2. **Severe sensitivity, though:** a 20% revenue drop destroys ~47% of EBIT. Every 100bps of revenue decline costs roughly 35bps of operating margin. This is the operating-leverage tax on a fixed-cost restaurant model with a 76% cost-of-revenue base.
3. **Extreme case** (labour treated as fully fixed, no cost mitigation): EBIT falls to ~$700M, FCF to ~$500M, and lease-adjusted net debt/EBITDA to ~4.6x. Still solvent — but the equity story breaks.
4. **Liquidity holds:** $903M cash + ~$727M scenario FCF = ~$1.63B against $1.45B current liabilities. Buybacks would be suspended (Q3'26 already showed this — see below).

---

## 5. Overall Financial Risk Rating: **MODERATE**

Split by dimension, because a single label hides the real picture:

| Risk Dimension | Rating | Rationale |
|---|---|---|
| **Credit / Solvency Risk** | **Low** | Zero financial debt, zero interest expense, no maturities, FCF positive in all scenarios |
| **Liquidity Risk** | **Low–Moderate** | FCF-generative, but current ratio 0.81 and working capital now negative |
| **FCF Sustainability** | **Moderate** | FCF stable in $ terms but margin eroding (13.4% → 11.9%) and capex intensity rising |
| **Market / Equity Risk** | **High** | 39.9% vol, −58.4% drawdown, Sharpe −0.376, 33x P/E on compressing margins |
| **Capital Structure Risk** | **Moderate** | Equity −33% in 21 months via buybacks; retained earnings nearly exhausted |

**The core thesis:** CMG is a **financially strong but equity-fragile** company. It cannot go bankrupt in any plausible downturn — it has no debt to default on. But management has spent the balance-sheet cushion: equity is down a third, retained earnings went *negative* at Q2'26 (−$67M), working capital has flipped negative, and cash has fallen $520M from the Dec-2024 peak. The best capitalised restaurant in America has been quietly releveraging its equity base while operations decelerate.

---

## 6. Key Red Flags

1. 🔴 **Retained earnings breached zero.** Fell from $6,057M (FY23) → $1,574M (FY24) → $620M (FY25) → **−$67M (Q2'26)** → $154M (Q3'26). Accumulated deficit territory reached during FY2026 — a first for CMG.
2. 🔴 **Buybacks exceed free cash flow.** FY25: $2,426M repurchased vs $1,448M FCF (1.68x). 9M26: $1,465M vs $1,282M FCF (1.14x). Funded by draining cash: $1,423M (Dec'24) → $1,045M (Dec'25) → **$903M (Sep'26)**. Shareholder returns have been financed partly by liquidation of the liquidity buffer.
3. 🔴 **Working capital flipped negative.** +$279M (FY25) → **−$275M (Q3'26)**. Current ratio 1.23 → **0.81**. Cash covers only 62% of current liabilities.
4. ⚠️ **Margin compression is real and multi-quarter.** Gross margin −120bps to −290bps YoY in each of the last three quarters. Operating margin 16.2% (FY25) → 13.7% (Q3'26). Revenue is accelerating (+9.7% YoY) while profit per dollar is shrinking — the classic signature of traffic bought with price/value investment plus cost inflation.
5. ⚠️ **Capex intensity rising into a margin downturn.** Capex/revenue 5.59% (FY25) → 6.59% (TTM), with PP&E up $1.58B since FY25. Expanding the store base while unit economics compress and leases grow +50% since FY22 raises the fixed-cost hurdle.
6. ⚠️ **Altman Z deteriorated to 2.20** (book basis) — technically grey zone, though market-based Z of 5.91 shows this is a denominator effect from buybacks.
7. ⚠️ **Piotroski F-Score 6/9** with zero credit on leverage, equity change, and gross margin — three of the four "funding quality" questions answered negatively.
8. ⚠️ **Market risk is idiosyncratic and severe:** −58.4% max drawdown with a 0.72 beta. There is no market-hedge for this risk.

**Mitigant worth emphasising:** the Q3'26 buyback collapsed to **$110M from $701M in Q1'26** — a ~85% sequential cut. Management is already responding to the tighter liquidity position. This is evidence of flexibility, not distress, and it is arguably the most constructive data point in the entire dataset.

---

## Data Gaps (explicitly flagged)

- **Interest coverage ratio:** uncomputable — interest expense is $0 in every period. Reported as n/a, not weak. Lease interest is embedded in operating expense under ASC 842 and is not separable from these feeds.
- **Credit rating / CDS spreads:** not available from tools.
- **Revolving credit facility size, drawdown and covenant terms:** not in the dataset. A targeted search returned no relevant results (one retry exhausted). **I cannot verify undrawn committed liquidity or covenant headroom** — this is the most material gap, since it is the one thing that could convert a liquidity *squeeze* into a liquidity *crisis*.
- **Operating lease maturity schedule:** not provided; debt maturity analysis is N/A for financial debt (there is none).
- **Sortino ratio:** not computed by the volatility tool.
- **Beta:** inconsistent across sources (0.719 3yr daily / 0.918 profile 5yr monthly) — unresolved.
- **Peer benchmarking:** not gathered (sector tool returns Consumer Cyclical broadly, not restaurant comparables).
- Balance sheet and cash
