# Fin Risk Analyst

- Symbol: CRWD
- Elapsed: 52.3s

---
I have enough to write the assessment. One data note up front: the quarterly endpoint returned annual rows, and the yield curve feed came back empty — both are flagged as gaps below.

---

# CRWD — Financial Risk Assessment
**CrowdStrike Holdings, Inc.** | Technology — Software Infrastructure | FY2026 ended 2026-01-31
Price $235.24 | Market cap $242.4B | Beta 1.15 (1.44 vs SPY, 756d)

## 1. Credit Risk Assessment — **INVESTMENT GRADE** (on balance-sheet fundamentals)

Despite an **Altman Z-Score of 0.998 ("Distress")**, CRWD is not a credit risk in any conventional sense. The company holds **$5.23B cash & short-term investments against $820M total debt — net cash of $4.41B**. Gross debt is essentially a single instrument: **$750M 3.00% senior unsecured notes due Feb 15, 2029** (verified via IR release), plus ~$70M of lease obligations. **Short-term debt is $0** and there are no maturities before 2029 — no refinancing cliff.

The Z-score is a mechanical artifact of two inputs: negative retained earnings (−$1.28B) and a **book-equity substitution in x4** (book equity $4.47B vs. market cap $242.4B). Restating x4 with market capitalization gives Z ≈ 22 (off-scale safe zone). The only economically meaningful Z component is x3 (EBIT/Assets) at just −0.89% — negligible. I treat the distress reading as a **false positive**, but flag it because it will appear in screens.

The genuine credit-relevant weakness is **GAAP profitability, not solvency**: operating income was **−$293.3M (−6.1% margin)**, widening from −$120.4M, and GAAP EBIT of −$99.0M means **interest coverage is negative (−10.5x on operating income, −3.5x on EBIT)**. Cash coverage is the correct lens here: **FCF covers interest expense 47x**. Annual cash interest on the notes is ~$22.5M.

*No issuer credit rating or CDS spread was available from my data sources — gap noted.*

## 2. Key Financial Risk Metrics

| Metric | FY2026 | FY2025 | Assessment |
|---|---|---|---|
| Revenue | $4,812.0M | $3,953.6M | +21.7% (decel. from +29.4%) |
| Gross margin | 74.7% | 74.9% | Stable, slight decline |
| Operating margin | **−6.1%** | −3.0% | **Deteriorating** |
| EBITDA | $182.5M | $294.8M | −38% |
| Debt / Equity | 0.18 | 0.24 | Low |
| Debt / Assets | 0.07 | 0.09 | Low |
| Net debt / EBITDA | **−24.2x** | −12.0x | Net cash |
| Interest coverage (EBIT) | **−10.5x** | −4.6x | Negative (GAAP) |
| FCF / interest | 46.8x | 40.6x | Strong |
| Current ratio | 1.77 | 1.67 | Improving |
| Quick ratio | 1.77 | 1.67 | No inventory |
| Cash ratio | 1.25 | 1.25 | Very strong |
| Working capital | $3,234.9M | $2,305.3M | +40% |
| Liabilities / Assets | 0.60 | 0.62 | Improving |
| Altman Z | 0.998 (Distress) | — | **Artifact — see §1** |
| Piotroski F | **4 / 9 (Weak)** | — | Flagged |
| FCF | $1,310.2M | $1,067.9M | +22.7% |
| FCF margin | 27.2% | 27.0% | Flat |
| FCF yield | **0.56%** | — | Valuation risk |
| SBC / revenue | **22.8%** | 21.9% | **Key flag** |
| Goodwill + intangibles / assets | 13.5% | 12.0% | Manageable |
| Book equity | $4,472.6M | $3,318.9M | Positive; tangible equity $2,972.6M |

**Piotroski detail (4/9):** fails on positive ROA, ROA improvement, gross margin improvement, asset turnover improvement, and **no-dilution (share count 979.0M → 1,002.3M, +2.4%)**. Passes on positive operating cash flow, accruals quality, lower leverage, and positive equity change. The F-Score is directionally informative: strong cash conversion masking weak earnings quality.

## 3. Market Risk Profile

| Metric | Value | Read |
|---|---|---|
| Annualised volatility (3y) | **52.4%** | Very high |
| Beta vs SPY (756d) | **1.44** | 44% more market-sensitive than profile beta (1.15) |
| Max drawdown (3y) | **−37.2%** | Severe |
| Sharpe (rf = 0%) | 1.32 | Good risk-adjusted return, but 0% rf flatters |
| Sortino | n/a | **Data gap** |

Market risk is the dominant risk for this name, not credit risk. At 52% vol and 1.44 beta, a 20% market drawdown implies roughly a **29% equity decline** on beta alone, and the historical max drawdown confirms losses of that magnitude occur. Idiosyncratic event risk is also material for a security vendor — an operational or reputational incident is a genuine tail scenario for this business model.

## 4. Downside Scenario Analysis — Revenue −20%

Model: revenue $4,812.0M → **$3,849.6M (−$962.4M)**; gross margin held at 74.7% (gross profit −$718.7M); opex actions of $250M in year one (headcount/contract flex is slow — S&M alone is 52% of revenue); working capital drag of $150M as renewals and billings slow.

| Line | Base FY26 | Stress (−20% rev) | Severe (−35% rev) |
|---|---|---|---|
| Revenue | $4,812.0M | $3,849.6M | $3,127.8M |
| Gross profit | $3,593.1M | $2,874.4M | $2,335.7M |
| Opex (post-actions) | $3,886.4M | $3,636.4M | $3,186.4M |
| Operating income | −$293.3M | **−$762.0M** | −$850.7M |
| Operating margin | −6.1% | −19.8% | −27.2% |
| EBITDA | $182.5M | ~−$481M | ~−$570M |
| **FCF** | $1,310.2M | **~$692M** | ~$453M |
| Cash & ST inv. | $5,230.1M | ~$5,922M | ~$5,683M |
| Net cash | $4,410.0M | **~$5,102M** | ~$4,863M |
| Net debt/EBITDA | −24.2x | Cash-negative EBITDA (n/m) | n/m |

**Conclusion:** even a 35% revenue collapse leaves CRWD **FCF-positive and holding ~$4.9B net cash**. Net cash equals ~21 months of current revenue. There is no plausible organic scenario in which CRWD breaches a covenant or faces a liquidity event within three years. Cash runway at a hypothetical $1.5B annual burn would still exceed 3.5 years. The downside here is **equity de-rating, not default**: at a 50x revenue multiple, a −20% revenue outcome would compress the multiple toward peer levels and could plausibly halve the stock, with beta and vol amplifying that.

**Peer leverage context** (pure-cyber comparables): PANW net cash $571M, D/E 0.09, operating margin +6.1%; FTNT net cash $2,586M, D/E 0.81, interest coverage 103.7x, operating margin +30.7%. CRWD's **leverage is peer-best in absolute dollars, but its GAAP operating margin (−6.1%) is the weakest of the three** — the competitive differentiation is growth, not profitability.

## 5. Overall Financial Risk Rating: **MODERATE**

Split explicitly:
- **Solvency / credit / liquidity risk: LOW.** Net cash, no pre-2029 maturities, cash ratio 1.25, FCF covers interest 47x. This is a fortress balance sheet.
- **Market / valuation / equity risk: HIGH.** 52% vol, 1.44 beta, −37% max drawdown, 0.56% FCF yield and ~50x sales. The equity is priced for sustained execution.
- **Earnings-quality risk: MODERATE-HIGH.** SBC at 22.8% of revenue and negative GAAP operating leverage.

Blended: **Moderate**, with the explicit caveat that the risk is concentrated in the equity price, not in the company's ability to service obligations.

## 6. Key Red Flags

1. **SBC is 22.8% of revenue ($1,096.7M).** FCF ex-SBC is only **$213.6M (4.4% margin)** vs. reported $1,310.2M (27.2%). Roughly 84% of reported FCF is a non-cash add-back funded by dilution (+2.4% shares/yr). This is the single most important adjustment for any FCF-based valuation.
2. **Negative operating leverage.** Revenue +21.7% but SG&A +24.7% ($2,005.7M → $2,501.6M); operating loss widened 144%. Growth is being bought.
3. **Gross margin erosion** 75.3% (FY24) → 74.9% → 74.7%, consistent with a hardware/cloud-cost mix shift and a Piotroski fail.
4. **Altman Z in "Distress" zone at 0.998** — mechanically false (book-equity artifact), but a screen-level reputational flag worth pre-empting with investors.
5. **Valuation-driven fragility:** 0.56% FCF yield provides essentially no valuation floor. Downside participation is asymmetric to the negative.
6. **Accumulated deficit −$1,283.0M** with no buyback and no dividend; the equity base is built from issuance, not retained earnings.
7. **Idiosyncratic operational/reputational tail risk** inherent to a security platform with 11,706 employees and a concentrated enterprise install base.

## Data Gaps (explicit)
- **Quarterly statements unavailable** — tool returned annual periods only, so intra-year trend/seasonality could not be tested.
- **R&D expense line absent** from the income statement feed (SG&A reported as a combined line), limiting opex flex analysis.
- **Deferred revenue not broken out** — a material omission for a subscription model; billings/RPO quality unverified.
- **No credit rating, CDS spread, or convertible conversion price** available.
- **Yield curve returned nulls** (as-of 2026-12-01); no 2s10s inversion signal to report.
- **Sortino ratio** not computable from available tooling.
- Peer set returned is broad Technology sector, not pure cybersecurity; I hand-selected PANW and FTNT as the meaningful comparables.
