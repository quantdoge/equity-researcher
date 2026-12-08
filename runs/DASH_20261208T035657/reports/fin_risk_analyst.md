# Fin Risk Analyst

- Symbol: DASH
- Elapsed: 43.4s

---
## DOORDASH, INC. (DASH) — FINANCIAL RISK ASSESSMENT
**Data as of FY2025 (period end 2025-12-31); price $180.59, market cap ~$78.7B**

---

### 1. Credit Risk Assessment

**Rating: INVESTMENT GRADE (structurally) — unrated as a public issuer**

DoorDash has **no traditional bond rating because it has no public senior unsecured debt** — its borrowings are convertible notes (~$2.0B raised May 2025, per press reports, to fund the Deliveroo acquisition) plus assumed target debt. The balance sheet supports a strong credit profile regardless:

- **Net cash position of ~$2.2B** (cash & ST investments $5.506B vs. total debt $3.29B). Net debt/EBITDA = **−1.31x**.
- Gross debt/equity only **0.33x**; debt/assets **0.17x**.
- Total equity $10.05B vs. total liabilities $9.61B (assets/liabilities 2.05x).
- Operating income turned positive in FY2025 ($723M) after −$38M in FY2024 and −$579M in FY2023. The business is **newly profitable but inflecting in the right direction**.

**Caveat on interest coverage:** interest expense is reported as **$0** in the FY2025 income statement (the tool returns `interest_coverage: null`). This is almost certainly netting of interest income against coupon expense on the convertibles. As a floor estimate, servicing $3.29B of debt at a punitive 5% would cost ~$165M against EBIT of $942M → **coverage ≥5.7x**, and convertibles carry far lower coupons, so true coverage is likely >15x. **Data gap: actual cash interest and maturity ladder not disclosed by the tools.**

**Critical caveat on the Altman Z-Score:** the tool reports **Z = 1.33 ("Distress")**, but this is a **false signal** driven by the model's known distortion for high-growth, acquisitive, goodwill-heavy companies:
- The x4 term uses **book equity ($10.0B) instead of market cap ($78.7B)**. Substituting market cap: x4 rises from 1.045 to 8.19, and **Z rises to ≈5.6 — deep in the safe zone**.
- The x2 term (retained earnings/assets) is **−0.22**, purely a legacy of cumulative historical losses (retained earnings −$4.32B) accumulated while the company was unprofitable from 2013–2024. It says nothing about forward solvency.

I would **not** classify DASH as distressed on credit grounds. Piotroski **F-Score = 6/9 (Moderate)** is the fairer read: positive ROA, positive operating cash flow, improving ROA, good accruals quality, positive equity change, improving gross margin — offset by **higher leverage (F5 = 0), dilution (F7 = 0), and declining asset turnover (F9 = 0)**.

---

### 2. Key Financial Risk Metrics

| Metric | FY2025 | FY2024 | FY2023 | Read |
|---|---|---|---|---|
| Revenue ($M) | 13,717 | 10,722 | 8,635 | +27.9% YoY |
| Gross margin | 50.9% | 48.3% | 46.9% | **Improving** |
| Operating margin | 5.27% | −0.35% | −6.7% | **Inflection to profit** |
| EBITDA ($M) / margin | 1,689 / 12.3% | 717 / 6.7% | −68 / −0.8% | Strong expansion |
| Net income ($M) | 935 | 123 | −558 | Positive 2 yrs |
| **Total debt ($M)** | 3,290 | 536 | — | **+$2.75B (Deliveroo)** |
| **Net debt ($M)** | **−2,216 (net cash)** | −3,483 | — | Net cash |
| Debt/Equity | 0.33x | 0.07x | — | Low |
| Net Debt/EBITDA | **−1.31x** | −4.86x | — | Net cash |
| Interest coverage | **N/A** (est. ≥5.7x) | N/A | N/A | ⚠️ data gap |
| Current ratio | 1.41x | 1.66x | — | Adequate |
| Quick ratio | 1.41x | — | — | No inventory |
| Cash ratio | 0.90x | — | — | Strong |
| Working capital | $2,496M | $2,948M | — | Positive |
| **Altman Z** | **1.33** (book) / **≈5.6** (mkt cap) | — | — | ⚠️ distorted |
| **Piotroski F** | **6/9** | — | — | Moderate |
| **Tangible equity** | **$2,267M** | $4,985M | — | ⚠️ 77% of equity is goodwill/intangibles |
| Goodwill + intangibles | $7,779M | $2,825M | — | 40% of total assets |
| **SBC / FCF** | **$1,051M = 48% of FCF** | 61% | 81% | ⚠️ High but improving |
| FCF ($M) | 2,174 | 1,802 | 1,349 | Growing |
| **FCF margin** | **15.8%** | 16.8% | 15.6% | ⚠️ Slight compression |
| FCF yield | **2.74%** | — | — | Thin vs. valuation |

**Internal inconsistency to flag:** the leverage tool reports net debt of **−$2,216M** while the balance sheet tool reports **−$1,088M**. The cash-minus-total-debt arithmetic ($5,506 − $3,290 = $2,216M) supports the former; the balance sheet figure likely treats short-term investments or lease liabilities differently. **Either way the conclusion is identical: net cash, no leverage risk.**

---

### 3. Market Risk Profile

| Metric | Value | Interpretation |
|---|---|---|
| Annualised volatility (3Y) | **44.9%** | Very high — ~3x market |
| Beta vs. SPY (3Y, computed) | **1.32** | Amplifies market drawdowns |
| Beta (profile, 5Y) | **1.97** | ⚠️ **Conflict with tool** — flag |
| Max drawdown (3Y) | **−48.0%** | Severe; near-halving |
| Sharpe ratio | **0.42** | Mediocre risk-adjusted return |
| Sortino | Not available | ⚠️ data gap |

DASH is a **high-beta, high-volatility growth equity**, not a defensive holding. A 20% market decline plausibly maps to a **26–40% drawdown** in DASH depending on which beta is used. The realised −48% max drawdown confirms this is not a theoretical risk. Sharpe of 0.42 means investors have been paid modestly for taking ~45% annualised vol — the return profile relies on continued execution, not on risk-adjusted compounding.

**Macro backdrop (as of 2026-12-08):** 2Y 4.68%, 5Y 4.77%, 10Y 4.97%, 30Y 5.34%, **2Y-10Y spread +29bp (not inverted)**. Rates are high and the curve is upward-sloping — a **negative** for long-duration growth equities, since DASH's valuation is heavily weighted to terminal cash flows discounted at elevated rates. Refinancing the convertibles is manageable given net cash, but the cost of capital backdrop is unhelpful.

---

### 4. Downside Scenario Analysis — Revenue −20%

FY2025 revenue falls to **$10,974M** (−$2,743M). Two cost structures modelled:

| Line ($M) | Base | **−20%, opex flexes −8%** | **−20%, opex rigid** |
|---|---|---|---|
| Revenue | 13,717 | 10,974 | 10,974 |
| Gross profit (50.9% held) | 6,979 | 5,583 | 5,583 |
| Total opex ($6,015M base) | 6,015 | 5,534 | 6,015 |
| **Operating income** | 723 | **+49** | **−432** |
| EBITDA (+$747M D&A) | 1,689 | 796 | 315 |
| Capex | (257) | (257) | (257) |
| **FCF (approx.)** | 2,174 | **~+540 (positive)** | **~+350 (positive)** |
| Net cash / (debt) | 2,216 | ~2,750 | ~2,570 |
| Gross Debt/EBITDA | 1.9x | 4.1x | **10.4x** |

**Findings:**
- Even with **fully rigid opex**, a 20% revenue shock pushes operating income to only **−$432M** and **EBITDA stays positive at $315M**. FCF remains positive on working-capital release.
- **Gross leverage spikes to 10.4x** in the rigid case — optically alarming, but the company remains **net cash**, so this is an earnings-quality event, **not a liquidity or solvency event**.
- The **$5.5B cash pile** against a maximum plausible cash burn of ~$1.0–1.5B/yr in a severe downturn implies **3.5–5+ years of runway** before any external funding need. There is **no refinancing cliff** in the near term (no short-term debt on the balance sheet; $0 short-term debt, convertibles due ~2030).

**Severe tail (−35% revenue, opex rigid):** Revenue $8,916M, gross profit $4,538M, operating loss **−$1,477M**, EBITDA **−$730M**, FCF roughly **−$1.0B**. Cash covers ~5 years. Management would cut the $4.1B SGA line well before that point. **Survivability is not in question; earnings power is.**

---

### 5. Overall Financial Risk Rating: **MODERATE**

**Rationale:** Balance-sheet risk is **LOW** (net cash, low gross leverage, no near-term maturities, strong liquidity). Market/valuation risk is **HIGH** (45% vol, beta 1.3–2.0, −48% max drawdown, 2.7% FCF yield). Business-model risk is **MODERATE** (thin 5.3% operating margin, 48% of FCF consumed by stock comp, goodwill-heavy post-acquisition balance sheet). The blended assessment is **Moderate** — a company that would survive almost any plausible downturn but whose equity could halve in one.

---

### 6. Key Red Flags

1. **Goodwill & intangibles = $7.78B = 77% of equity.** Tangible equity is only **$2.27B**. A Deliveroo/Wolt-related impairment would be a direct hit to book equity; the Altman x4 term would deteriorate further. This is the single largest balance-sheet exposure.
2. **Stock-based compensation of $1,051M = 48% of FCF and 112% of net income.** Reported FCF is materially overstated relative to cash available to shareholders. FCF yield of 2.74% becomes ~**1.4% on an SBC-adjusted basis** — the true shareholder cash yield is half the headline.
3. **Gross leverage jumped ~6x in one year** ($536M → $3,290M) to fund M&A. Well-covered by cash today, but it converts a fortress balance sheet into a merely adequate one, and F5 of the Piotroski score confirms deleveraging has reversed.
4. **Dilution:** share count 411.6M → 427.0M (+3.7% YoY); F7 = 0. Convertible notes add latent dilution if the stock recovers.
5. **FCF margin compression** (16.8% → 15.8%) despite 28% revenue growth — growth is being bought, not harvested. Watch whether this is acquisition mix or deteriorating unit economics.
6. **Altman Z of 1.33 will be misread by screens.** Anyone running a mechanical distress filter on DASH gets a false positive. Correct for book-vs-market equity (Z ≈ 5.6).
7. **Thin operating margin (5.3%)** leaves little buffer; the flex-vs-rigid spread in the downside case ($49M vs. −$432M operating income) shows how quickly profitability evaporates if cost discipline slips.

**Data gaps flagged:** interest expense reported as $0 (coverage unverifiable); no public credit rating or CDS spread (no public bonds); Sortino ratio unavailable; debt maturity ladder not disclosed by tools; beta conflict between tools (1.32 vs 1.97); net debt inconsistency between tools ($2,216M vs $1,088M).
