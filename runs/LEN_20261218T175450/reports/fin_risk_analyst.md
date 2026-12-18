# Fin Risk Analyst

- Symbol: LEN
- Elapsed: 70.1s

---
## LEN — Lennar Corporation | Financial Risk Assessment
*Data as of FY2026 (fiscal year ended 11/30/2026), filing 12/16/2026; market data through 12/18/2026. Price $63.96, market cap ≈$15.2B.*

**Headline: the balance sheet is fine; the earnings engine is not.** Lennar is a low-leverage, investment-grade homebuilder whose income statement and cash generation have deteriorated abruptly. FY2026 revenue fell 11.5% and net income fell 60% — and the exit rate is far worse than the average: Q4 FY2026 net income was **$14M** (EPS $0.06 vs $1.93 a year earlier). The stock has repriced accordingly (−64% from peak, −30% in the seven weeks into the print).

---

### 1. Credit Risk Assessment — **Investment Grade (negative momentum)**

| Evidence | Reading |
|---|---|
| Debt/equity | **0.20** (debt/assets 0.13, equity/assets 0.65) |
| Net debt | $2.98B vs $21.58B book equity |
| Net debt/EBITDA (FY26 as reported) | **2.68x** |
| Net debt/EBITDA (Q4 run-rate) | **~8.7x** (net debt $2.98B ÷ $341M annualised Q4 EBITDA) |
| Interest coverage (FY26) | **5.0x** (EBIT $1,115.5M / interest $221.8M) |
| Interest coverage (Q4 run-rate) | **2.7x** ($176.5M EBIT / $65.4M interest) |
| Short-term debt | **$0** — no refinancing cliff visible on the balance sheet |
| Altman Z | **3.46 "Safe"** (book equity basis) |
| Altman Z, market-cap x4 | **~3.13** — still safe, but only just |

Solvency is not the issue. Absolute leverage is low, all $4.27B of debt sits in long-term unsecured notes (including $700M of 5.200% senior notes due 2030 per SEC filings), and the credit agreement defines investment grade as BBB-/Baa3, a threshold Lennar has historically cleared comfortably. **Caveat: the data feed did not return current S&P/Moody's ratings or CDS levels — I could not verify the live rating, and a two-notch downgrade from here would be plausible if Q4-type earnings persist.** The true risk is *trajectory*: coverage has halved and run-rate leverage is ~3x the reported figure.

### 2. Key Financial Risk Metrics

| Metric | FY2024 | FY2025 | FY2026 | Risk read |
|---|---|---|---|---|
| Revenue ($B) | 35.44 | 34.19 | **30.25** | −11.5% YoY |
| Operating income ($B) | 4.85 | 2.75 | **1.22** | −56%; margin 4.0% (Q4: **2.3%**) |
| Net income ($B) | 3.93 | 2.08 | **0.83** | −60% |
| EPS ($) | 14.31 | 7.98 | **3.47** | Q4 FY26: **$0.06** |
| Cash ($B) | 4.98 | 3.80 | **1.29** | −66% YoY |
| Total debt ($B) | 4.45 | 6.32 | **4.27** | Deleveraging |
| Net debt ($B) | (0.53) | 2.51 | **2.98** | Net cash → net debt |
| Operating cash flow ($B) | 2.40 | **0.22** | n/a¹ | 9M FY26: **−0.72** |
| FCF ($B) | 2.23 | **0.03** | n/a¹ | FCF yield **0.18%**¹ |
| Current ratio | — | — | **4.76** | Inventory-heavy |
| Quick ratio | — | — | **0.73** | Cash ratio 0.45 |
| Piotroski F-score | — | — | **5/9** | Moderate; fails accruals, ROA trend, equity change, turnover |
| Inventory | 20.31 | 11.84 | **11.49** | 34% of assets |

¹ *The FCF-yield tool returned 0.18% using FY2025 FCF ($28.2M) — the FY2026 cash flow statement is missing from the feed. 9M FY2026 operating cash flow was −$717M, so FY2026 FCF was almost certainly negative.*

**Capital-return red flag:** through 9M FY2026 Lennar paid $366M of dividends and repurchased **$993M** of stock ($1.36B total) while generating negative operating cash flow and drawing cash down $2.5B. Buybacks are being funded from the balance sheet in the middle of a housing downturn.

### 3. Market Risk Profile

| Metric | Value |
|---|---|
| Annualised volatility (3y) | **35.9%** (~2.4x SPY) |
| Beta vs SPY (3y realised) | **0.67** (profile/5y beta **1.38**) |
| Max drawdown (3y) | **−64.2%** (implied peak ≈$179) |
| Sharpe ratio | **−0.376** (negative risk-adjusted return) |
| Recent action | $91.02 (11/2) → **$63.96** (12/18) = **−29.7%**; 12/17 volume 17.0M ≈ 4.8x ADV |

The beta divergence is itself a risk signal: realised 3-year beta of 0.67 understates sensitivity because the stock's decline has been **housing-idiosyncratic, not market-driven**. That is the worse kind of downside — diversification did not help. Negative Sharpe means holders have been paid nothing for 36% volatility. Post-earnings realised volatility is running well above the 3-year average.

### 4. Downside Scenario: revenue −20% (to ~$24.2B)

Holding FY2026 gross margin (15.0%) and interest ($222M) constant:

| Line | Base FY26 | −20% revenue |
|---|---|---|
| Gross profit | $4,542M | $3,634M (−$908M) |
| EBIT | $1,218M | **~$310M** (1.3% margin) |
| Interest coverage | 5.0x | **1.4x** |
| Pre-tax / net income | $996M / $832M | **~$88M / ~$66M** (EPS ≈$0.28) |
| Net debt/EBITDA | 2.7x | **~9.6x** |
| Altman Z (mkt-cap basis) | ~3.13 | **~2.6 → grey zone** |

**Severe variant:** if price incentives compress gross margin to 12% on that revenue base, gross profit falls to $2.90B and **EBIT goes to −$424M** — a net loss of roughly $320M and *negative* coverage. **Impairment overlay:** inventory of $11.49B is the swing factor. A 5% write-down ($575M) erases 58% of FY2026 pre-tax income; a 10% write-down ($1.15B) exceeds it entirely. Liquidity holds: $1.29B cash with no short-term maturities, and the ~$480M annual dividend could be cut; but at the 9M FY26 burn rate (~$239M/quarter) cash covers ~5 quarters *only if buybacks stay suspended*.

### 5. Overall Financial Risk Rating: **HIGH**

Credit risk proper is **low-to-moderate** (leverage 0.20x D/E, no near maturities, IG-style unsecured ladder, land-rich book). But earnings risk, cash-flow risk and earnings-quality risk are **high**: near-zero Q4 profitability, negative operating cash flow, a sub-book valuation (P/B **0.70** — the market is implicitly pricing ~$6.4B of future write-downs), and a dividend whose ~$2.00/share annual rate is ~8x the current run-rate EPS. Not distress — but a company one more leg down in housing from needing to defend its rating.

### 6. Key Red Flags

1. **Q4 FY2026 EPS $0.06** — earnings effectively vanished; operating margin 8.0% → 4.0% → 2.3% in four quarters.
2. **Run-rate interest coverage 2.7x** vs 5.0x reported — the reported figure is flattered by earlier, better quarters.
3. **Negative operating cash flow** (−$717M 9M FY26) after FY2025 FCF of just $28M. FCF yield 0.18%.
4. **$1.36B returned to shareholders through 9M FY26 while burning cash** — buybacks ($993M) funded by drawing cash from $3.80B to $1.29B.
5. **Inventory impairment exposure**: $11.49B (34% of assets); a 10% write-down exceeds annual pre-tax income.
6. **Dividend not covered on run-rate earnings** (~8x annualised Q4 EPS).
7. **Valuation below book (0.70x)** — the market has already marked the equity for write-downs the accounting has not yet taken.
8. **Goodwill/intangibles $3.44B** (16% of equity) from non-homebuilding segments — impairment candidate.
9. **Rate backdrop unhelpful**: 10Y 4.97%, 30Y 5.34% (2s10s +29bp, not inverted) — mortgage affordability remains the binding constraint on volume.
10. **Volatility/technical damage**: −64% max drawdown, −30% in seven weeks, 4.8x volume distribution day.

### Data Gaps (flagged)
- **FY2026 annual cash flow statement absent** — FY26 FCF, buyback and dividend totals are unconfirmed (9M figures used; the 0.18% FCF yield is a FY2025 figure mislabeled with a 2026 period end).
- **Debt maturity schedule and revolver capacity not available** — the single most important missing item for a refinancing-cliff call. Short-term debt of $0 is inferred from the balance sheet only.
- **Current credit ratings and CDS spreads not returned** by the feed; rating commentary is based on indenture definitions and historical positioning.
- **Peer benchmarking unavailable**: the sector-peer tool returned mega-cap consumer cyclicals (AMZN, TSLA, HD), not homebuilders (DHI/PHM/NVR/TOL). No relative leverage/coverage comparison possible.
- **Line-item reliability**: FY2025 gross margin (9.9%) is inconsistent with operating income; SG&A is negative in Q4 FY2026; Q1 FY2026 interest expense is reported as zero; FY2026 D&A is negative. Margins were therefore stress-tested off operating income and FY2026 gross profit rather than the SG&A series.
- **Reported interest expense understates true interest cost** — homebuilders capitalise interest into inventory/COGS, so coverage ratios are structurally flattered.
