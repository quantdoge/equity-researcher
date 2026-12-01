# Fin Risk Analyst

- Symbol: LULU
- Elapsed: 65.0s

---
## LULU — Financial Risk Assessment
*As of 2026-09-30 (price $96.19) | FY2025 = year ended 2026-02-01 | Q2 FY2026 = quarter ended 2026-08-02*

---

## 1. Credit Risk Assessment — **INVESTMENT GRADE** (balance-sheet basis; unrated-equivalent)

The central finding of this review: **LULU does not have a solvency problem. It has an earnings-deterioration and equity-impairment problem.** These are being conflated by the market (stock −81% from its Dec-2023 peak of $511.29).

- **No funded debt.** Interest expense is **$0** in every annual and quarterly period. Total debt of $1.798B (FY25) / $2.141B (Q2 FY26) is almost entirely **operating lease liabilities** (`long_term_debt` field reports $0 in all periods). There is therefore **no refinancing wall, no maturity ladder, and no covenant-breach exposure** on funded debt.
- **Net debt ≈ zero at FYE.** Cash $1,807M vs. debt $1,798M → net debt **−$8.8M**. Net debt/EBITDA **−0.0x**.
- **Net debt has turned positive during FY2026** — $751M at Q2 FY26 — but this is voluntary, driven by buybacks, not by cash burn. Still **~0.3x EBITDA**; de minimis.
- Leverage: D/E **0.36**, D/A **0.21**, equity/assets **0.59**, assets/liabilities **2.42**.
- Altman Z **4.124 (Safe)** — and this is the *conservative* variant (x4 uses book equity, 1.42). Substituting the ~$10.9B market cap lifts x4 to ~3.0 and Z well above 5. Note x4 is the weakest component on a book basis.
- **Liquidity backstop confirmed:** $600M committed revolver, **$593.7M undrawn/available** at Q2 FY26 (per 10-Q/Q2 supplement). Total liquidity ≈ **$1.98B**.

**Verdict: Investment Grade on credit fundamentals.** The gap between credit quality and equity performance is the entire story here.

---

## 2. Key Financial Risk Metrics

| Metric | FY2023 | FY2024 | FY2025 | Q2 FY26 (latest) | Assessment |
|---|---|---|---|---|---|
| Revenue ($M) | 9,619 | 10,588 | 11,103 | 2,416 (qtr) | +4.9% FY25, then **−4.3% YoY** |
| Gross margin | 58.3% | 59.2% | 56.6% | 60.5% *(54.9% ex-tariff refund)* | **Impaired** |
| Operating margin | 22.2% | 23.7% | **19.9%** | 18.8% (11.2% in Q1) | −380bps FY25 |
| EBITDA ($M) | 2,587 | 3,023 | 2,735 | 610 (qtr) | Declining |
| **Debt/Equity** | 0.33 | 0.36 | **0.36** | ~0.45 | Low; rising via buybacks |
| **Net debt/EBITDA** | net cash | net cash | **−0.0x** | **~0.3x** | **No concern** |
| **Interest coverage (EBIT/int.)** | n/a | n/a | **n/a (int. = $0)** | n/a | **No funded debt** |
| **Current ratio** | 2.49 | 2.16 | **2.26** | 2.19 | Strong |
| **Quick ratio** | 1.68 | 1.38 | **1.36** | 1.24 | Adequate |
| Cash ratio | 1.38 | 1.08 | **0.96** | 0.77 | Adequate |
| Working capital ($M) | 2,429 | 2,141 | **2,375** | 2,144 | Positive |
| **Altman Z-Score** | — | — | **4.12 (Safe)** | ~4.0 | Safe zone |
| **Piotroski F-Score** | — | — | **6 / 9** | trailing ↓ | Moderate |
| FCF ($M) | 1,644 | 1,583 | **922** | TTM ~1,354 | −42% in FY25 |
| **FCF yield** | — | — | **7.66%** | **~12.5%** (TTM) | Very high |
| Inventory days | 120.5 | 121.9 | **128.8** | ~145 (est.) | **Deteriorating** |
| Diluted shares (M) | 127.1 | 123.9 | 119.1 | 112.9 | −11% since FY23 |

**Piotroski breakdown (6/9):** positive ROA ✓, positive operating CF ✓, accruals quality ✓, lower leverage ✓, positive equity change ✓, no dilution ✓ — **but ROA improvement ✗, gross-margin improvement ✗, asset-turnover improvement ✗.** All three deterioration flags are firing. Note F5 (lower leverage) will likely *flip to zero* in FY2026 given the swing to net debt and shrinking book equity ($4,962M → $4,791M). Forward F-score likely 5.

---

## 3. Market Risk Profile — **SEVERE**

| Metric | Value |
|---|---|
| Annualised volatility (756d) | **48.24%** |
| Beta vs SPY (756d) | **1.046** (5Y monthly profile beta: 0.841) |
| **Max drawdown (3Y)** | **−78.18%** |
| Sharpe ratio | **−0.714** |
| Peak close → current | $511.29 (2023-12-29) → $96.19 = **−81.2%** |
| Trailing P/E (FY25 EPS $13.27) | **7.2x** |
| Market cap | ~$10.9B |

**The most important market-risk fact: catastrophic single-day gap risk.** Three ~20% one-day gaps in 16 months, all on earnings:
- 2025-06-06: $330.78 → $265.27 (**−19.8%**)
- 2025-09-05: $206.09 → $167.80 (**−18.6%**)
- 2026-09-04: $121.77 → $98.15 / close $100.61 (**−17.4%**)

A −0.71 Sharpe with 48% vol and 78% drawdown means **risk-adjusted return has been destroyed**; the stock is in a persistent downtrend with lower highs. Beta of ~1.0 understates the risk here — this is idiosyncratic (execution/brand/tariff) risk, not market beta. A 7.2x P/E signals the market is pricing permanent impairment, not a cyclical dip.

---

## 4. Downside Scenario Analysis — Revenue −20%

Base cost structure (FY25, as % of revenue): gross margin 56.6%, SG&A 36.6%, D&A 4.5%, capex 6.1%. Key rigidity: **store occupancy and D&A are largely fixed**, so gross margin and SG&A both deleverage hard on volume loss (already visible: Q1 FY26 operating margin collapsed to 11.2%).

| | Base FY25 | −10% rev | **−20% rev** | −20% + GM 50% |
|---|---|---|---|---|
| Revenue ($M) | 11,103 | 9,992 | **8,882** | 8,882 |
| Gross margin | 56.6% | 55.5% | **54.0%** | 50.0% |
| Gross profit | 6,284 | 5,546 | **4,796** | 4,441 |
| SG&A (8% cut assumed) | 4,067 | 3,900 | **3,741** | 3,741 |
| **Operating income** | 2,211 | 1,646 | **1,055** | 700 |
| Operating margin | 19.9% | 16.5% | **11.9%** | 7.9% |
| EBITDA | 2,735 | 2,120 | **1,551** | 1,196 |
| **Net debt / EBITDA** | net cash | 0.4x | **0.5x** | 0.6x |
| Interest coverage | ∞ | ∞ | **∞** | ∞ |
| FCF (capex cut to ~$450M) | 922 | ~1,050 | **~740** | ~400 |
| FCF yield on $10.9B cap | 8.5% | 9.6% | **6.8%** | 3.7% |
| **Altman Z (book)** | 4.12 | ~3.7 | **~3.3** | ~3.2 |

**Conclusion: LULU survives a 20% revenue decline comfortably.** No covenant to breach, no maturities, infinite interest coverage, FCF remains positive (~$740M), and Altman Z stays in the safe zone. Even the severe case (−20% revenue *and* 300bps of gross-margin compression to 50%) leaves Z ≈ 3.2, net leverage 0.6x, and positive FCF. Cash runway is not a meaningful concept here — the company is self-funding at all modeled revenue levels.

**The real downside scenario is not insolvency — it is earnings and multiple compression.** At −20% revenue and an 11.9% operating margin, FY EPS falls to roughly $6.50–7.00 vs. $13.27 in FY25. That is the risk equity holders are bearing, and it is already substantially reflected at 7.2x trailing / ~10x forward.

**The scenario that *does* damage credit quality** is a leveraged recapitalization or a continued buyback program funded with debt while earnings fall — see red flag #4.

---

## 5. Overall Financial Risk Rating: **MODERATE**

Split rating, because a single label hides the asymmetry:

- **Balance-sheet / solvency risk: LOW.** Net debt ~0.3x EBITDA, no funded debt, $1.4B cash + $594M undrawn revolver, current ratio 2.26, Z-score 4.12.
- **Earnings / cash-flow sustainability risk: HIGH.** Revenue inflecting negative, gross margin structurally impaired by tariffs and markdowns, operating margin down 380bps in FY25 and to 11.2% in Q1 FY26, FCF down 42% in FY25.
- **Equity / market risk: HIGH (arguably Critical).** 78% max drawdown, −0.71 Sharpe, 48% vol, repeated −20% earnings gaps.

Blended: **Moderate**, tilted toward High for an equity holder and toward Low for a lender.

---

## 6. Key Red Flags

1. **Revenue has inflected negative.** Q2 FY26 revenue −4.3% YoY ($2,416M vs $2,525M) — the first decline in the dataset. FY2026 guidance cut to **−5% to −7%** revenue ($10.35–10.50B). This is a broken growth narrative, not a cyclical wobble.
2. **Gross margin is structurally impaired, not temporarily depressed.** Q4 FY25 gross margin fell **550bps, with 520bps from US import tariffs**. Q2 FY26's 60.5% margin was flattered by a **560bps one-off IEEPA tariff-refund benefit** — underlying margin is ~54.9%, down ~360bps YoY, with markdowns rising and guided to persist. Reported margins are masking deterioration; strip out the one-off and the trend is clearly negative.
3. **Operating-margin volatility is extreme.** 19.9% (FY25) → **11.2% (Q1 FY26)** → 18.8% (Q2 FY26). A 870bps intra-year swing indicates weak cost absorption and limited visibility.
4. **Buybacks exceed FCF while the business deteriorates.** FY25 repurchases **$1,178M vs FCF $922M (128% payout)**; FY26 continued ($272M + $191M + $281M + $434M + $374M + $333M across quarters). Cash fell $1,807M → $1,390M and net debt swung to +$751M. Book equity is shrinking through repurchases ($4,962M → $4,791M; retained earnings $4,522M → $4,364M), mechanically inflating D/E. **If this continues into a deepening downturn — or is debt-funded — the current Low credit risk migrates to Moderate.**
5. **Inventory is building into a demand decline.** Inventory **$1,711.5M, +18.7% YoY**, against revenue **−4.3%**. Inventory days rose from 121.9 (FY24) to 128.8 (FY25) to an estimated ~145 currently. This is a leading indicator of further markdown-driven gross-margin erosion.
6. **Piotroski deterioration flags all firing** (ROA, gross margin, asset turnover) — 3 of 9 points lost, and the leverage point is at risk of flipping in FY26.
7. **Three ~20% single-day earnings gaps in 16 months.** Position-sizing risk is material regardless of valuation.
8. **Management and board transition mid-downturn.** New CEO Heidi O'Neill; ex-Levi's CEO added to the board (per Reuters). Strategy reset risk is elevated, with limited execution track record at this franchise.
9. **Concentration/tariff exposure.** US import tariffs are now a quantified 520bps gross-margin drag; China is a material growth and sourcing geography. Policy risk is outside management control.

---

## Data Gaps (explicit)

- **Interest coverage is not computable** — interest expense is $0 (no funded debt). Reported as `null`; treat as "no funded-debt service burden," not as missing data.
- **Reported "total debt" ($1.80B FY25 / $2.14B Q2 FY26) appears to be predominantly operating lease liabilities** (`long_term_debt` = $0 in every period). Leverage ratios may therefore be *overstated* relative to peers reporting funded debt. No lease-adjusted or funded-debt-only split was retrievable.
- **No credit rating or CDS spread data available** from the toolset. My Investment Grade call is derived entirely from fundamentals, not agency ratings.
- **Yield curve feed returned nulls** (as_of 2026-12-01: 2Y/5Y/10Y/30Y all null) — no macro rate/refinancing context. Not material given zero funded debt.
- **Quarterly operating cash flow appears derived and is highly volatile** (Q1 FY25 −$119M; Q4 FY25 +$1,143M), so TTM FCF (~$1,354M, ~12.5% yield) is seasonally distorted. FY2025 audited FCF of **$922M / 7.66% yield** is the more reliable anchor.
- **No peer leverage benchmarking performed.** Sector peers returned (AMZN, TSLA, HD, TJX, LOW) are mega-caps, not apparel-retail comparables; per-symbol financial pulls were out of budget.
- **Beta conflict:** 1.046 (756-day computed vs SPY) vs 0.841 (vendor 5Y monthly). Both reported; neither captures the idiosyncratic gap risk shown in §3.

---

### Bottom line
LULU is a **financially sound but commercially deteriorating** business. For a credit analyst: fortress-lite balance sheet, no funded debt, infinite coverage, $2.0B liquidity, Z-score 4.12, survives a −20% revenue shock with positive FCF. For an equity analyst: revenue is shrinking, gross margin is propped up by one-off tariff refunds, inventory is building, operating margins are volatile, and buybacks are consuming more cash than the business generates while the stock falls. **The risk is in the P&L and the price, not the balance sheet** — until the buyback is debt-funded, at which point that changes.
