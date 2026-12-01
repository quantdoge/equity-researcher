# Fin Risk Analyst

- Symbol: BURL
- Elapsed: 79.2s

---
## BURL — Burlington Stores, Inc. | Financial Risk Assessment
*Data as of Q3 FY2026 (period ended 31-Oct-2026); latest filed annual = FY2025 (31-Jan-2026). Price $240.51, market cap ~$15.0B. Consumer Cyclical / Apparel–Off-Price Retail.*

---

### 1. Credit Risk Assessment — **Sub-Investment Grade (BB+, S&P, stable, affirmed 10-Sep-2025)**

The headline leverage figures are misleading and must be decomposed. The model reports total debt of $6,005M, but only $2,082M is funded debt (current maturities $70.6M + long-term debt $2,011.7M). The residual **~$3,923M is capitalized operating-lease liability** (derived as a residual — consistent with the $2.83B long-term operating lease line disclosed in prior filings, and with BURL's Q1 FY2026 disclosure of "$1,917M in outstanding total debt"). Funded debt is a **$1.7B senior secured term loan (+$500M incremental tranche added 11-Jun-2025) and a $1.0B ABL revolver due 2030**.

- **Funded net debt / TTM EBITDA = 1.1x** (($2,082M − $395M Q3 cash) / $1,490M) — genuinely conservative.
- **Lease-adjusted net debt / EBITDA = 3.2x** on FY-end cash (3.8x using the Q3 cash trough) — appropriate for an off-price retailer, and the model's 3.66x is the right economic number.
- **Interest coverage = 13.7x TTM** (EBIT $1,020M / interest $74.3M); 11.9x on FY2025. Cash interest is only ~0.6% of revenue.
- **No refinancing cliff.** ABL matures 2030, term loan ~2029 per the S&P capital-structure summary; **zero ABL borrowings drawn**.
- **Liquidity = $1,338M** at 31-Oct-2026 ($395M cash + $943M ABL availability).

**Verdict: low probability of distress, but structurally sub-investment-grade.** The BB+ reflects thin margins and lease intensity, not near-term solvency risk.

### 2. Key Financial Risk Metrics

| Metric | Value | Read |
|---|---|---|
| Debt/Equity (book, incl. leases) | 3.32x | Inflated by leases; funded D/E 1.15x |
| Debt/Assets | 0.61 | Lease-heavy asset base |
| Net debt/EBITDA (incl. leases) | 3.66x | Acceptable for sector |
| Net funded debt/EBITDA (TTM) | **1.1x** | Strong |
| Interest coverage | 11.9x FY25 / **13.7x TTM** | Strong |
| Current ratio | 1.23 | Adequate |
| Quick ratio | 0.65 | Thin — inventory-dependent |
| Cash ratio | 0.55 (Jan peak) | Q3 trough is ~0.18 — seasonality artifact |
| Working capital | $522M | Positive |
| Equity/Assets | 18.2% | Eroded by buybacks |
| Altman Z (book equity) | 1.95 — Grey | See adjustment below |
| Altman Z (market-cap x4) | **~2.93 — Grey / near safe** | 15,040/8,112 vs book 0.22 |
| Piotroski F-Score | **8 / 9 — Strong** | Only miss: asset-turnover (F9=0) |
| FCF yield | **1.11%** | Weak (FCF $172M) |
| Gross / operating margin | 43.9% / 7.3% (FY25) | Improving 4 yrs running |

**Trend quality is good, cash conversion is not.** Revenue compounded +11.8% → +9.3% → +8.8% → +7.6% TTM; gross margin 40.6% → 43.9%; operating margin 4.4% → 7.3%. But FCF went $145M → $351M → **−$29M** → $172M as capex rose from 5.2% to **9.2% of revenue ($1,060M)**. Operating cash flow ($1,231M) is healthy; the FCF line is a capex story, not an earnings-quality story.

### 3. Market Risk Profile — **Elevated**

| Metric | Value |
|---|---|
| Annualised volatility (3y) | **40.2%** |
| Beta vs SPY (3y realised) | 0.93 |
| Beta (provider, 5y) | 1.50 |
| Max drawdown (3y) | **−38.9%** |
| Sharpe (rf = 0%) | **0.17** |
| Sortino | *Not available from tools* |

A 40% vol with a 0.17 Sharpe and −39% drawdown means equity holders have absorbed full-cycle risk for near-zero excess return. The **beta divergence (0.93 realised vs 1.50 reported) is a genuine data conflict** — likely a difference in window/frequency (3y daily vs 5y monthly). Realised beta <1 suggests some defensive/trade-down behaviour, but do not rely on it: the −38.9% drawdown shows the stock trades as high-beta consumer discretionary in a real selloff.

### 4. Downside Scenario Analysis — Revenue −20%

Base = FY2025: revenue $11,567M, gross margin 43.9%, SG&A $3,817M (assumed 40% variable / 60% fixed), D&A $418M, interest $74M, capex $1,060M.

| Line | Base | **−20% revenue** | −35% (severe) |
|---|---|---|---|
| Revenue | 11,567 | 9,254 | 7,518 |
| Gross profit | 5,080 | 4,062 | 3,301 |
| SG&A | 3,817 | 3,512 | 3,282 |
| EBITDA | 1,305 | **551 (−58%)** | ~19 |
| EBIT | 887 | 133 | (399) |
| Interest coverage | 11.9x | **1.8x** | 0.3x |
| Net income | 610 | ~46 | ~(370) |
| Capex (discretionary) | 1,060 | 300 | 250 |
| **FCF** | 172 | **~+410** | ~+145 |

**Conclusion: a 20% demand shock is survivable without external funding.** The company cuts growth capex by ~$760M (9.2% of revenue is discretionary), needs no dividend, pays only $74M of cash interest, and releases ~$250M of inventory working capital. FCF turns *more* positive in stress. Liquidity of $1,338M covers ~18x annual interest. **EBITDA breakeven sits near a −35% revenue decline.**

The binding constraint is not solvency but **covenants and lease rigidity**. $3,923M of lease liabilities (~2.6x EBITDA) is contractual fixed cost inside SG&A that cannot be cut in year one. At −35%, EBITDA approaches zero and any leverage covenant on the term loan would be tested — **covenant thresholds and springing terms are not in the retrieved data (gap)**. Historical precedent: FY2020 pandemic revenue fell roughly 20%+ (outside tool coverage; from general knowledge) and the company survived via revolver draws, capex cuts and an equity raise — i.e., stress was funded by the balance sheet, not by cash generation.

### 5. Overall Financial Risk Rating: **MODERATE**

Solvency risk: **Low**. Liquidity/refinancing risk: **Low**. FCF/valuation-buffer risk: **Moderate-to-High**. Market risk: **High**. The balance sheet can absorb a prolonged down-cycle; the *equity* has very little cash-flow margin of safety at a 1.1% FCF yield.

### 6. Key Red Flags

1. **FCF yield 1.1% and a negative FCF year in FY2024.** Capex at 9.2% of revenue and climbing under the store-growth program. Any capex overrun or comp slowdown turns FCF negative again. This is the single biggest risk to the equity.
2. **Book equity eroded to $1.81B (18% of assets)** after ~$1.10B of buybacks FY2022–FY2025 with no dividend. This mechanically depresses the Altman Z (1.95) and leaves thin tangible cushion against $8.1B of liabilities.
3. **$3.9B of lease liabilities (~2.6x EBITDA)** — fixed, non-negotiable, and embedded in the model's 3.66x leverage. In a real downturn, flexibility comes only from store closures (multi-year).
4. **7.3% operating margin.** A 150bp gross-margin miss removes ~20% of EBITDA. Little operating slack.
5. **Inventory-funded working capital** — quick ratio 0.65; Q3 cash fell to $395M from $1,233M at fiscal year-end (seasonal, but it is the trough that matters for stress).
6. **BB+ sub-investment grade** — refinancing access is fine today, but a credit-market shutdown would hit BURL harder than an IG peer.
7. **Equity risk is poor quality**: 40.2% vol, −38.9% max drawdown, 0.17 Sharpe.

**Mitigants:** F-Score 8/9, TTM interest coverage 13.7x, zero ABL drawings, no maturity before ~2029, and an off-price model that historically benefits from trade-down and closeout availability in consumer downturns.

### Data Gaps (explicit)
- **No CDS spread data** available; **Moody's rating not retrieved** (S&P BB+ stable confirmed).
- **Exact debt maturity schedule not line-itemed** — maturities inferred from the S&P capital-structure summary (ABL 2030, term loan ~2029).
- **Covenant levels / springing ABL threshold undisclosed** in retrieved data.
- **Lease liabilities ($3,923M) are a derived residual**, not a directly reported figure.
- **Sortino ratio unavailable.**
- **No valid peer set for off-price comparables** — sector peers returned are mega-caps (AMZN, TSLA, HD); only TJX ($153B) is a true comp, and no peer multiples were pulled.
- Beta conflict (0.93 computed vs 1.50 provider) unresolved.
- Liquidity ratios computed on the 31-Jan-2026 balance sheet reflect **peak seasonal cash** and overstate intra-year liquidity.
