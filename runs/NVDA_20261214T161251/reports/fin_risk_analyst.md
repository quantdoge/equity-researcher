# Fin Risk Analyst

- Symbol: NVDA
- Elapsed: 51.2s

---
I have sufficient data. Writing the assessment now.

---

# NVIDIA Corporation (NVDA) — Complete Financial Risk Assessment
**As of Dec 14, 2026 | Price $127.92 | Market cap ~$3.08T | Sector: Technology / Semiconductors**

## Executive Summary

The critical distinction for NVDA is that **credit risk and equity risk have fully decoupled.** The balance sheet is fortress-grade — net cash of ~$59.6B, interest coverage above 190x, Altman Z of 6.75 (Safe). No plausible revenue scenario impairs solvency.

But the equity is in the middle of its **worst drawdown in three years: −47.5% from the Oct 6, 2026 record close of $238.86 to the Nov 20 trough of $125.33**, and it has not recovered (currently 2.1% off that low). The 1-year Sharpe ratio is **−0.52**. This is a valuation and tail-risk event, not a solvency event — and the fundamental red flags (receivables, debt-funded buybacks) suggest the market is pricing something real.

---

## 1. Credit Risk Assessment — **INVESTMENT GRADE (strong)**

| Metric | Value | Assessment |
|---|---|---|
| Total debt | $38.15B (Q3 FY27, Oct 25 2026) | Up 3.0x from $12.8B in Apr 2026 |
| Cash & ST investments | $97.73B | — |
| **Net debt** | **−$59.6B (net cash)** | Fortress |
| Net debt / EBITDA | **−0.18x** | Negative leverage |
| Debt / equity | 0.14x (Q3 FY27) | Trivial |
| Debt / assets | 0.10x | Trivial |
| Interest coverage (EBIT/int.) | **~199x** (Q3 FY27: $79.4B / $399M) | Tool reports 503x on FY26 |
| Liabilities / assets | 28.4% | Conservative |
| Altman Z-Score | **6.749 — "Safe"** zone | 2.3x the 2.99 threshold |
| Equity / assets | 0.76 | — |

**No refinancing cliff.** Short-term debt is **$0** as of Oct 25, 2026; all $32.4B is long-term. Blended cost of debt is ~4.2%, against a curve of 2Y 4.68% / 10Y 4.97% / 30Y 5.34% (2s10s +29bp, **not inverted**). Refinancing is a non-issue.

**But the direction of travel is a flag.** Debt went $12.8B → $38.9B → $38.1B across Q1–Q3 FY27, while the company repurchased **$63.3B of stock** and paid **$14.5B of dividends** in those same three quarters (~68% of the $114.0B FCF generated). NVDA has changed from a zero-payout, zero-leverage company into one issuing debt to fund buybacks — at share prices roughly double today's level. **This is the single most questionable capital-allocation decision in the dataset.**

**Rating rationale:** Investment grade on any quantitative measure; I would place it in the high single-A / low double-A band. *Data gap: no CDS spreads or agency ratings were available from the tools — this is a metrics-based inference only.*

---

## 2. Key Financial Risk Metrics

### Profitability & Cash Generation (TTM = Q4 FY26 + Q1–Q3 FY27)
| Metric | TTM | FY2026 | FY2025 | Trend |
|---|---|---|---|---|
| Revenue | $361.8B | $215.9B | $130.5B | +103% YoY (latest qtr) |
| Gross margin | 74.8% (Q3) | 71.1% | 75.0% | Stable at 75% for 4 straight qtrs |
| Operating margin | 66.9% (Q3) | 60.4% | 62.4% | Expanding |
| Net income | $226.3B | $120.1B | $72.9B | — |
| EBITDA | $275.8B | $144.6B | $86.1B | — |
| **Free cash flow** | **$148.7B** | $96.7B | $60.9B | — |
| FCF margin | 41.1% | 44.8% | 46.6% | **Declining** |
| **FCF yield (TTM)** | **4.83%** | 3.08% (tool, FY26 basis) | — | — |
| TTM P/E | 13.6x | — | — | — |

### Liquidity
| Metric | Value |
|---|---|
| Current ratio | 3.91x (FY26) / 4.08x (Q3 FY27) |
| Quick ratio | 3.24x |
| Cash ratio | 1.94x |
| Working capital | $167.6B |
| Cash / current liabilities | 1.80x |

**Cash runway is not a meaningful metric here** — FCF is positive $148.7B/yr with no burn. Liquidity risk is effectively nil.

### Piotroski F-Score: **5 / 9 (Moderate)** — and the misses matter
Points lost: **F3 (ROA improvement), F4 (accruals quality), F8 (gross margin), F9 (asset turnover).**
- ROA *fell* from 65.3% to 58.1% despite record profit, because total assets grew **85%** in FY2026.
- Asset turnover fell from 1.17 to 1.04 — asset base ballooning faster than sales.
- F4 = 0 because FY26 operating cash flow ($102.7B) came in **below** net income ($120.1B).
- *Caveat: the F-Score is computed on FY2026 (Jan 2026) data and predates the tripling of debt — it **overstates** current strength on leverage and **understates** it on scale.*

---

## 3. Market Risk Profile — **the dominant risk**

| Metric | 1-Year | 3-Year |
|---|---|---|
| Annualised volatility | **57.6%** | 50.6% |
| Beta vs SPY | **2.47** | 2.06 (profile beta: 2.32) |
| **Maximum drawdown** | **−47.5%** | −47.5% |
| Sharpe ratio | **−0.52** | +0.14 |
| Sortino ratio | *not available* | *not available* |

**The maximum drawdown is the current drawdown.** Peak close $238.86 (Oct 6, 2026, record intraday $242.98) → trough close $125.33 (Nov 20). The two windows (252d and 756d) return an identical −47.53%, confirming this episode is the worst of the past three years and is **unrecovered**.

**Implied tail metrics (derived, 57.6% vol):**
- Daily σ ≈ 3.63%
- 1-day 95% VaR ≈ **5.96%**; 1-day 99% VaR ≈ **8.43%**
- 20-day 99% VaR ≈ **37.6%** — mathematically consistent with the observed 47% drawdown
- At beta 2.47, a 20% S&P 500 decline implies roughly **−49%** for NVDA

**Observed tail events in Nov 2026 alone** (not model output — realised): Nov 12 opened at $150.76 vs prior close $173.45 (**−13% gap**) on 748M shares; Nov 20 traded down to $124.30 (−14.7% intraday) on 633M shares; Nov 23 gapped **+33%** to $166.78. This is crisis-level dislocation and evidence of forced deleveraging / momentum reversal, not orderly repricing.

**Context:** the drawdown coincided with a reported leadership shock at Nvidia (mid-November), a broader ~$8T AI-sector selloff, and mounting concern over ~$500B of AI-related debt. NVDA fell 47% while *reporting revenue up 103%* — a textbook de-rating of the multiple, not of the earnings.

---

## 4. Downside Scenario Analysis — Revenue Scenarios

Base = Q3 FY27 annualised run-rate ($463.4B rev, 74.8% GM, ~$36.6B/yr fixed opex, NI/EBIT conversion 0.822).

| Scenario | Revenue | Gross Profit | EBIT | Net Income | P/E at $3.08T | Int. coverage | Net debt/EBITDA |
|---|---|---|---|---|---|---|---|
| **Base (annualised)** | $463.4B | $346.7B | $311.0B | ~$256B | 12.0x | 194x | −0.19x |
| **−20%** | $370.7B | $278.0B | $241.4B | ~$198B | **15.5x** | 151x | −0.25x |
| **−35%** | $301.2B | $225.9B | $189.3B | ~$156B | **19.8x** | 118x | −0.32x |
| **−50%** | $231.7B | $173.8B | $137.2B | ~$113B | **27.3x** | 86x | −0.43x |

**What a −20% revenue shock does:** Net income falls to ~$198B, FCF to roughly $130–150B (working capital reverses and becomes a *source* of cash as receivables and inventory unwind). Interest coverage remains **~150x**. Net cash stays ~$60B. **Nothing breaks. No covenant risk, no liquidity strain, no need for external capital.**

**What a −50% shock does:** Still ~$113B of net income, ~$101B of FCF, 86x coverage, and net cash. **The business survives a halving of revenue without financial distress.**

**The real downside is valuation, not solvency.** At the current $3.08T cap, the market is implicitly pricing a −35% to −50% earnings reset (19.8x–27.3x on stressed earnings). If growth merely *decelerates* to flat rather than reversing, the stock is inexpensive at 12–13.6x. If AI capex genuinely rolls over, the recent 47% drawdown is not the end of the repricing.

---

## 5. Overall Financial Risk Rating: **MODERATE** — sharply asymmetric

| Risk category | Rating |
|---|---|
| Credit / solvency risk | **LOW** |
| Liquidity risk | **LOW** |
| Refinancing risk | **LOW** |
| FCF sustainability | **LOW–MODERATE** (conversion deteriorating) |
| **Market / equity tail risk** | **HIGH** |
| Working-capital / receivables quality | **MODERATE–HIGH** (deteriorating) |

The enterprise is one of the financially safest large caps in the market. The *equity* is one of the riskiest — 57.6% vol, 2.47 beta, −52% Sharpe, and currently pinned at a three-year low. A credit investor and an equity investor should reach opposite conclusions from the same dataset.

---

## 6. Key Red Flags

1. **Receivables build is outpacing revenue — the most important fundamental warning.** Receivables rose $40.7B → $63.1B → $81.0B over Q1–Q3 FY27 (+99% in six months). DSO expanded **45.4 → 59.6 → 63.7 days**. Revenue is increasingly being booked on credit, into a customer base (neo-clouds, AI labs) that is itself heavily debt-financed. This is the mechanism by which "circular" AI revenue would manifest, and it is visible in the data.
2. **Inventory up 54% since April** ($25.8B → $39.7B), now equal to 124 days of COGS. Pre-building ahead of launches is normal for NVDA, but the combination with stretched receivables raises obsolescence risk if demand air-pockets.
3. **FCF conversion is deteriorating sharply.** TTM FCF/NI = 66%, down from 85% in FY2026. Two-quarter working-capital drag was **−$50.3B** (Q2 −$30.7B, Q3 −$19.6B). Earnings quality is weakening even as reported profit accelerates — this is what drove Piotroski F4 and F3 to zero.
4. **Debt-funded buybacks at elevated prices.** $25B of new debt raised while repurchasing $63.3B of stock in three quarters; the stock has since fallen 47%. Value destruction from capital allocation, not balance-sheet strain.
5. **Leverage direction reversed.** Debt 3.0x'd in two quarters. Still net cash, but the trend removes a historical pillar of the credit story.
6. **Extreme single-day tail behaviour** (−13%, −14.7%, +33% gaps within three weeks) indicates the shareholder base is unstable and prone to forced selling.
7. **Efficiency metrics are declining:** asset turnover 1.17 → 1.04, gross margin 75.0% → 71.1% (FY), ROA 65.3% → 58.1%. Growth is consuming capital faster than it generates returns on that capital.

---

## Data Gaps & Caveats (flagged explicitly)

- **No CDS spreads or agency credit ratings** available — investment-grade call is metrics-inferred.
- **Sortino ratio unavailable** from tooling; I substituted VaR/expected-shortfall proxies.
- **No formal debt maturity ladder** beyond current ($0) / non-current ($32.4B) split; the absence of near-term maturities is confirmed, but the year-by-year schedule is not.
- **No covenant details or revolver capacity** disclosed in the data.
- **Altman Z and Piotroski F computed on FY2026 (Jan 2026)** balance sheet — both are stale relative to the Oct 2026 quarter, where debt tripled and working capital ballooned. Z is conservative (understated, since book equity has since risen to $266.7B); the F-Score's leverage point is overstated.
- **Net debt discrepancy:** the leverage tool reports −$51.1B (FY26 basis), while the FY26 balance-sheet field reports $807M. I used gross debt minus cash & ST investments directly ($38.1B − $97.7B = −$59.6B, Q3 FY27) as the most defensible figure.
- **Peer benchmarking not performed** — no sector comparables were pulled, so relative leverage/vol rankings are absent.
- **No forward guidance or management commentary** was retrieved; the downside scenarios are analyst-constructed from margin structure, not company-disclosed.
