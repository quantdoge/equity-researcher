# Fin Risk Analyst

- Symbol: LSCC
- Elapsed: 74.1s

---
I now have a complete picture, including a material post-statement event. Writing the assessment.

---

# LSCC — Financial Risk Assessment
**Lattice Semiconductor Corp.** | Technology / Semiconductors | Price $114.41 | Mkt cap $16.27B | FYE early-Jan
*Data as of Q3 FY2026 (period ended 2026-10-03), filed 2026-11-03.*

> ⚠️ **Critical framing note:** Every ratio in the packaged ratio tools (`calculate_leverage_ratios`, `calculate_liquidity_ratios`, `calculate_altman_z_score`, `calculate_piotroski_f_score`, `calculate_fcf_yield`) is computed on the **FY2025 annual period (ended 2026-01-03)** — i.e. *before* the AMI acquisition. Those readings (net cash, 58x interest coverage, 3.1x current ratio, Z=3.85 "Safe") are **materially stale and flatter the company**. I have recomputed the post-acquisition position from the Q3 FY2026 10-Q data below and present both for transparency.

---

## 1. Credit Risk Assessment

**Rating: SUB-INVESTMENT GRADE — S&P 'BB', Outlook Stable** (affirmed 2026-06-08 on the planned AMI acquisition; agency rationale is "expected deleveraging"). This is the single most reliable third-party anchor in the dataset. Direction of travel is **negative on the balance sheet, stable on the rating**.

**What changed:** On completing the **$1.65B AMI acquisition** ($1.0B cash + ~$650M stock, funded with ~$950M of debt and a $1.15B credit facility), the balance sheet transformed in one quarter:

| Balance sheet item | Q2 FY26 (2026-07-04) | Q3 FY26 (2026-10-03) | Change |
|---|---|---|---|
| Total assets | $976.2M | $2,609.6M | **+167%** |
| Total debt | $38.1M | $925.3M | **+2,330%** |
| Cash | $173.3M | $128.3M | −26% |
| Goodwill & intangibles | $335.4M | $1,929.2M | +475% |
| Total equity | $787.5M | $1,417.2M | +80% (equity issuance) |
| Net debt | **−$135.2M (net cash)** | **+$797.0M (net debt)** | swing of $932M |

LSCC went from a **net-cash, essentially debt-free** balance sheet to a leveraged one in a single quarter. Credit risk has structurally re-rated and the historical risk profile is no longer representative. The mitigant: the acquisition was ~40% equity-funded, which limits the leverage step-up, and the Stable outlook implies S&P expects EBITDA to grow into the debt.

---

## 2. Key Financial Risk Metrics Table

Post-acquisition metrics are my own computations from Q3 FY2026 statements (TTM = Q4 FY25 + Q1–Q3 FY26).

| Metric | FY2025 (as reported, *stale*) | **Q3 FY2026 (post-AMI)** | Assessment |
|---|---|---|---|
| Debt / equity (gross) | 0.11x | **0.65x** | Manageable |
| Debt / assets | 0.09x | **35.5%** | Elevated |
| **Net debt / EBITDA** | **−0.99x (net cash)** | **6.28x** | 🔴 **High** |
| Net debt / (EBITDA + SBC) | n/a | 2.80x | Moderate (non-cash adj.) |
| **Interest coverage (EBIT/int.)** | 57.9x | **7.1x TTM; ~2.4x on Q3 run-rate** | 🔴 **Deteriorating fast** |
| Current ratio | 3.09x | **1.92x** | Adequate |
| Quick ratio | 2.33x | **1.46x** | Adequate |
| Cash ratio | 1.14x | **0.50x** | Thin vs. leveraged peers |
| Working capital | $246.2M | $238.9M | Stable |
| Equity / assets | 80.8% | 54.3% | Weakened |
| **Tangible book equity** | $394.6M | **−$512.0M** | 🔴 **Negative** |
| Goodwill + intangibles / assets | 36.2% | **73.9%** | 🔴 Concentration risk |
| Altman Z (book equity basis) | 3.85 "Safe" | **~1.36 "Distress zone"** | See note |
| Altman Z (market-cap basis) | — | **~8.85 "Safe"** | See note |
| Piotroski F-Score | 6 / 9 (Moderate) | Not meaningful (pre-deal) | Stale |
| FCF yield | 0.84% (stale FY25 FCF) | **1.57%** (TTM FCF $254.8M) | 🔴 Low |
| SBC / revenue (TTM) | 22.1% | **19.6%** | 🔴 Very high |

**Altman Z interpretation (important nuance):** The book-equity version collapses to ~1.36 because the acquisition doubled the asset base with goodwill while EBIT/asset fell to 2.7%. The market-cap version scores ~8.85 because market cap ($16.3B) is ~11x book equity. *Neither is trustworthy here* — the truth is that LSCC's credit quality is now partly **hostage to a very rich equity valuation**. If the stock de-rated sharply, the market-cap-weighted Z would collapse toward the book reading. I treat the Z-score as **uninformative-to-weakly-negative**, not "Safe."

**Interest coverage detail:** Q3 FY2026 interest expense was **$9.640M** versus **$0** in each of the two prior quarters. Annualising at 4x gives $38.6M; if the debt was outstanding only part of the quarter (likely, given the close), the true run-rate is **$45–55M**. Against annualised Q3 EBIT of $93.8M, forward coverage is **~1.7–2.4x**. That is classic BB-/B territory and is the metric I would watch most closely.

---

## 3. Market Risk Profile

| Metric | 3-year (756d) | 1-year (252d) |
|---|---|---|
| Annualised volatility | **63.0%** | **73.0%** |
| Beta vs SPY | **2.43** | **3.18** |
| Max drawdown | **−45.0%** | **−40.1%** |
| Sharpe (0% rf) | 0.90 | 0.64 |
| Sortino | *not computed by tool* | *not computed* |

*(Company profile reports beta 1.894 — likely a 5-yr monthly basis; the shorter windows are materially higher and more relevant to current tail risk.)*

**Assessment: HIGH market risk.** A beta of 3.18 implies a 20% broad-market drawdown would map to roughly a **60–65% drawdown** in LSCC — consistent with the observed −45% 3-year max drawdown. Volatility of 63–73% is at the extreme end even for semiconductors. Risk-adjusted returns are mediocre-to-acceptable (Sharpe 0.64–0.90, i.e. return is being earned, but with very poor return-per-unit-of-tail-risk). Estimated Sortino of ~1.1–1.3 (my approximation from vol and max drawdown — **flagged as an estimate, not tool-sourced**) confirms downside deviation is large.

**Valuation amplifies risk:** EV = $16.27B + $0.80B net debt = **$17.07B**.
- EV / TTM sales (808.8M) = **21.1x**; on pro-forma run-rate revenue (~$1.16B annualised) = **14.7x**
- EV / TTM EBITDA ($126.9M) = **134x**; on annualised Q3 EBITDA ($191.6M) = **~89x**
- P/E on TTM GAAP net income ($44.7M) = **~364x**

The equity is priced on a fast-recovery narrative. Any disappointment compounds with 3.2x beta.

---

## 4. Downside Scenario Analysis: Revenue −20%

**Base (TTM):** Revenue $808.8M, gross margin 67.5%, EBIT $69.3M, EBITDA $126.9M, FCF $254.8M. Note post-deal D&A run-rate is now ~$99M annualised (vs $57.8M TTM) due to acquired intangible amortisation.

**Historical calibration — LSCC has already run this experiment:** FY2023 → FY2024 revenue fell **−30.9%** ($737.2M → $509.4M), gross margin fell only 3.0pts (69.8% → 66.8%), but **operating income fell 83.8%** ($212.3M → $34.5M). Operating leverage factor ≈ **2.7x**. This is the empirically grounded sensitivity, and it is severe.

**A 20% revenue decline (to $647.0M), two variants:**

| Line item | No cost action | 12% opex cut |
|---|---|---|
| Revenue | $647.0M | $647.0M |
| Gross margin | 65.0% (−250bp) | 65.0% |
| Gross profit | $420.6M | $420.6M |
| Opex (from $470.9M TTM) | $470.9M | $414.4M |
| **EBIT** | **−$50.3M** | **+$6.2M** |
| EBITDA (add ~$99M D&A) | ~$48.7M | ~$105.2M |
| Cash interest | ~$50M | ~$50M |
| **Interest coverage** | **Negative** | **~0.1x** |
| **Net debt / EBITDA** | **~16.4x** | **~7.6x** |
| FCF (est.) | **≈ −$40M to −$60M** | ≈ 0 to +$20M |

**Conclusions:**
1. **Covenant breach is likely.** A standard acquisition term loan carries a ~4.0–4.5x net leverage maintenance covenant (stepping down). A 20% revenue decline pushes leverage to **7.6x–16.4x** — a clear breach in both variants, and interest coverage approaches or falls below 1.0x.
2. **Not a liquidity crisis, though.** Cash of $128.3M plus (presumably largely undrawn) revolver availability covers an annual burn of $40–60M for well over a year. **Short-term debt is $0** — there is **no near-term maturity wall**, so this is a *covenant and downgrade* risk, not a refinancing cliff.
3. **The real risk is the goodwill.** With $1.93B of goodwill/intangibles (73.9% of assets) and tangible equity of **−$512M**, a prolonged downturn would trigger an impairment that wipes out a large share of the $1.42B equity book. This is the mechanism by which a moderate operating miss becomes a severe balance-sheet event.
4. Recovery math: at the current TTM FCF of ~$255M and zero dividends, net debt of $797M could be retired in ~3.2 years organically — **provided** revenue holds. That is why S&P has a Stable outlook. The downside case is entirely about *growth persistence*, not about current solvency.

---

## 5. Overall Financial Risk Rating: **HIGH** (not Critical)

| Sub-dimension | Rating |
|---|---|
| Credit / solvency risk | **Moderate-High** (BB / Stable; 6.3x net leverage) |
| Liquidity risk | **Low-Moderate** (1.9x current, $128M cash, no near-term maturities) |
| Market / equity risk | **High** (beta 3.18, vol 73%, DD −45%, 134x EV/EBITDA) |
| FCF sustainability | **Moderate** (31.5% FCF margin, but SBC = 62% of FCF) |

**Survivability verdict:** LSCC can survive a prolonged downturn. It has positive FCF, no maturity wall, an investment-grade-like liquidity profile and a genuine, high-margin franchise (67.5% gross margin). What it cannot survive intact is a **20% revenue decline concurrent with its new debt load** — that scenario breaches covenants, likely drops the rating to 'B' territory, and risks a goodwill impairment against negative tangible equity. The *business* is durable; the *balance sheet* has just become the binding constraint.

---

## 6. Key Red Flags

1. 🔴 **Leverage re-rating ignored by standard screens.** Net debt/EBITDA went from **−0.99x to 6.28x** in one quarter. Any model using the annual-period ratio tools will materially underestimate LSCC's risk.
2. 🔴 **Negative tangible book equity (−$512M)** with goodwill/intangibles at **73.9% of total assets**. Impairment risk is the transmission channel from an earnings miss to an equity event.
3. 🔴 **Forward interest coverage ~1.7–2.4x** — Q3 FY2026 interest expense of $9.64M appeared from zero. This is the most likely covenant tripwire, alongside leverage.
4. 🔴 **Stock-based compensation at 19.6% of revenue / 62% of TTM FCF.** SBC-adjusted TTM FCF is only **$96.7M** (0.59% yield vs the 1.57% headline). GAAP net income of $44.7M versus ~$158M of SBC means reported profitability badly understates the real cost of the business and overstates cash available for deleveraging.
5. 🟠 **Severe operating leverage.** FY2025 operating margin collapsed to **2.9%** (op income $34.5M → $15.3M) on *growing* revenue (+2.7%), driven by SG&A +31.4% and SBC +118%. FY2025 also carried an anomalous ~77% effective tax rate on ~$13.3M pre-tax income. Cost discipline is unproven just as debt service begins.
6. 🟠 **Valuation-dependent credit quality.** At 21x EV/sales and 134x EV/EBITDA, the
