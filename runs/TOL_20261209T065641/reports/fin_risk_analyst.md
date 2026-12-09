# Fin Risk Analyst

- Symbol: TOL
- Elapsed: 110.3s

---
## TOL — Toll Brothers, Inc. | Financial Risk Assessment
**Data as of FY2026 (period ended 2026-10-31; 10-K filed 2026-12-07), price $136.71 (2026-12-08), market cap $12.60B**

---

## 1. Credit Risk Assessment — **INVESTMENT GRADE**

Leverage and solvency are unambiguously strong. Total debt $2,855M against $8,623M book equity (D/E 0.33) and $1,200M net debt against $1,514M EBITDA (**0.79x**). The Altman Z-Score of **3.777 ("Safe")** sits comfortably above the 2.99 threshold — and that reading is *conservative*, since the model uses book equity ($8.6B) rather than market cap (~$12.6B); substituting market cap raises Z to roughly **4.4**. Debt/assets is 0.20 and equity/assets 0.60.

The balance sheet is over-capitalised for a cyclical: $1,656M cash versus only **$150M of debt due within one year**. There is no refinancing cliff visible in the near term, and net debt has been *paid down* every year (FY2023 $1,684M → FY2026 $1,200M). This is the profile of a builder deliberately de-risking into a soft cycle.

**However — credit strength here is entirely a function of the balance sheet, not the P&L.** The income statement is deteriorating quickly (§3, §4). Rating is Investment Grade today; momentum is negative.

> ⚠️ **Data gaps:** (a) `interest_expense` is reported as **$0** for FY2026/FY2025/FY2024 — TOL capitalises interest into inventory, so interest coverage is **not computable** from the feed. Estimated: blended ~5.0–5.5% on $2,855M ≈ $145–160M interest incurred → **EBIT/interest ≈ 8.7–9.6x, EBITDA/interest ≈ 9.5–10.4x**. (b) Current agency rating and CDS spread could not be confirmed (search returned stale 2014–2016 filings). Historical positioning is low-BBB/Baa — *unverified*. (c) No debt maturity ladder available; the "no cliff" conclusion rests on $150M current debt vs $1,656M cash, not on a schedule.

---

## 2. Key Financial Risk Metrics

| Metric | FY2026 | FY2025 | FY2024 | Assessment |
|---|---|---|---|---|
| Debt / Equity | 0.33 | 0.35 | 0.39 | ✅ Conservative, improving |
| Net Debt / EBITDA | **0.79x** | 0.89x | 0.77x | ✅ Very low |
| Interest coverage (est.) | ~9.3x EBIT | — | — | ✅ Strong *(estimated)* |
| Current ratio | **4.28** | 4.17 | 4.61 | ✅ Excellent |
| Quick ratio | **0.81** | 0.74 | 0.92 | ⚠️ Low, but inventory *is* the product |
| Cash ratio | 0.53 | 0.41 | 0.52 | ✅ |
| Working capital | $10,189M | $9,836M | $9,059M | ✅ |
| Altman Z-Score | **3.78** | — | — | ✅ Safe zone (>2.99) |
| Piotroski F-Score | **6 / 9** | — | — | ⚠️ Moderate |
| FCF yield | **7.91%** (FY25 FCF) | — | — | ✅ Strong (~6.4% on est. FY26) |
| Gross margin | **22.51%** | 25.96% | 27.87% | 🔴 **−536bps in 2 yrs** |
| Operating margin | **12.66%** | 15.69% | 18.81% | 🔴 **−615bps in 2 yrs** |
| ROE | 13.4% | 16.9% | 21.7% | 🔴 Sharp decline |
| Inventory turns | 0.78x | 0.78x | 0.83x | ⚠️ Stagnant |

**Piotroski decomposition — the misses are diagnostic:** F1 (positive ROA) ✅, F2 (positive OCF) ✅, F5 (lower leverage) ✅, F6 (positive equity change) ✅, F7 (no dilution — share count fell 103.7M→94.3M) ✅, F9 (turnover up) ✅. **Failures: F3 (ROA declined), F8 (gross margin declined), and critically F4 (accruals quality — net income exceeds operating cash flow).** Earnings are outrunning cash generation, which for a homebuilder means profit recognition is front-running inventory conversion.

---

## 3. Market Risk Profile — **HIGH**

| Metric | Value | Reading |
|---|---|---|
| Annualised volatility (3y) | **35.73%** | High — ~2x market |
| Beta vs SPY (3y realized) | **0.879** | Defensive vs market |
| Beta (5y, reported) | **1.30** | ⚠️ Divergence — cycle-dependent |
| Max drawdown (3y) | **−45.97%** | Severe |
| Sharpe ratio (3y, rf=0) | **0.045** | ≈ Zero excess return |
| Price vs 52-wk high ($167.43) | **−18.4%** | Corrective |
| Earnings-day reaction (2026-12-08) | **−5.5% on 2.5x volume** | 🔴 Market rejected FY26 |

**Interpretation:** The realized beta of 0.88 understates risk. The −45.97% max drawdown is empirically verified in the price series: the stock fell from ~$158 to **$85.46 (2025-04-09)** during the rate/tariff shock — a genuine halving. A later peak-to-trough of −26.1% occurred Feb→May 2026 ($167.43 → $123.68). **This equity can lose 45% without the company missing a single debt payment** — a pure multiple/inventory-valuation de-rating. A Sharpe of 0.045 means three years of holders earned essentially nothing for that volatility. The −5.5%, 2.57M-share selloff on the FY2026 print confirms the market is now trading *earnings trajectory*, not book value.

---

## 4. Downside Scenario: Revenue −20% (to $8,776M)

| | Base FY26 | **A: Static margin** | **B: Margin compression** | **C: B + 5% impairment** |
|---|---|---|---|---|
| Revenue | 10,970 | 8,776 | 8,776 | 8,776 |
| Gross margin | 22.5% | 22.5% | **19.0%** | 19.0% |
| SG&A | 1,080 | 1,080 (0%) | 972 (−10%) | 972 (−10%) |
| EBIT | 1,389 | 895 | 695 | **156** |
| Interest (est.) | ~150 | 150 | 150 | 150 |
| Pretax | — | 745 | 545 | **6** |
| **Net income** | 1,133 | **566** | **414** | **~5** |
| **EPS** | $11.94 | **$5.97** | **$4.37** | **$0.05** |
| Net debt/EBITDA | 0.79x | 1.2–1.6x | 1.5–2.0x | >8x |
| Dividend ($0.25/qt ≈ $98M/yr) | covered | covered | covered | **at risk** |

**Key mechanics:**
- **SG&A is only 9.85% of revenue** — the cost base is flexible, but not flexible enough to offset a 20% top-line decline. Fixed absorption loss is the killer.
- **Liquidity is not the problem; earnings are.** In a downturn homebuilders *release* working capital — stop land acquisition, sell spec inventory. OCF should *rise*, not fall. With $1,656M cash plus a large unsecured revolver, TOL self-funds through a 2-year downturn without touching capital markets.
- **The real tail risk is inventory impairment.** Inventory is **$10,784M — 74.7% of total assets.** Each **5% writedown = $539M pre-tax ≈ $4.34/share**, which alone erases Scenario B's entire profit. A 2007-08-style 15% impairment ($1.6B) would produce a *multi-year loss* despite the fortress balance sheet. Note inventory has grown **+11.0% over two years ($9,713M→$10,784M) on +1.1% revenue** — land/inventory is accumulating ~10x faster than sales. That is the single largest latent risk on this balance sheet.
- **Covenant risk: LOW.** Even Scenario B (~1.5–2.0x net debt/EBITDA) sits inside typical 3.0x maintenance covenants. No breach plausible short of an impairment spiral.

---

## 5. Overall Financial Risk Rating: **MODERATE**
*(Solvency risk: LOW. Earnings/market risk: HIGH. Weighted → Moderate, with negative trajectory.)*

The company will survive a prolonged downturn — the balance sheet is genuinely fortress-grade. But shareholders will not: a 20% revenue decline cuts EPS by roughly half even under benign margin assumptions, and a 5% inventory writedown can erase earnings entirely. **Do not confuse balance-sheet safety with equity safety.**

---

## 6. Key Red Flags

1. 🔴 **Margin collapse on flat revenue — the core problem.** Revenue was flat ($10,967M → $10,970M) while gross margin fell 536bps and operating income fell **19.3%** ($1,721M → $1,389M). TOL is buying volume with incentives/mortgage buydowns. This is *structural*, not merely cyclical, and it is the reason the stock fell 5.5% on the FY2026 print.
2. 🔴 **Earnings down three straight years.** Net income $1,571M (FY24) → $1,347M → **$1,133M**; diluted EPS $15.01 → $13.49 → **$11.94** (−20% from peak). ROE 21.7% → 13.4%.
3. 🔴 **Inventory build vs. sales stagnation.** Inventory +11% in two years against +1.1% revenue; turns stuck at 0.78x. Direct exposure to impairment.
4. ⚠️ **Accruals quality failure (Piotroski F4 = 0).** Net income exceeds operating cash flow. FY2026 9-month OCF was only **$392M** vs $751M of net income; 9-month FCF $318M, down sharply from FY2025's $1,026M.
5. ⚠️ **Shareholder returns still running at ~$500M+/yr** (9M FY26: $435M buybacks + $74M dividends) *while* FCF compresses ~20%+. Funded comfortably from cash today, but the payout is being defended against a deteriorating earnings base — the classic late-cycle misstep.
6. ⚠️ **Liquidity optics.** Quick ratio 0.81 and receivables of **$0** (all inventory on balance sheet) mean *cash-flow liquidity depends entirely on homes closing*. If absorption stalls, the "cash" is unsold houses.
7. ⚠️ **Rate sensitivity / policy exposure.** A luxury homebuilder is a leveraged bet on mortgage rates and high-end consumer confidence — both outside management control. This drives the −46% drawdown history.

**Data gaps flagged:** interest coverage (capitalised interest), agency rating & CDS (unavailable), debt maturity ladder (no schedule in tools), FY2026 full-year cash flow statement (annual feed stopped at FY2025; reconstructed from Q1–Q3), and peer multiples (sector taxonomy returned non-comparable mega-caps). Conclusions on covenant headroom and refinancing are therefore **indicative, not verified**.
