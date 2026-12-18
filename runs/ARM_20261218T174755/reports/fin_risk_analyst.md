# Fin Risk Analyst

- Symbol: ARM
- Elapsed: 54.4s

---
# ARM Holdings plc (ARM) — Financial Risk Assessment
*Fiscal year ends 31 March. Latest reported period: Q2 FY2027 (quarter ended 30-Sep-2026). Market cap ~$207bn at $193.60.*

---

## 1. Credit Risk Assessment — **INVESTMENT GRADE equivalent (effectively debt-free; unrated)**

ARM carries essentially no financial leverage. Total debt of **$457M** (D/E **0.06x**, debt/assets **0.04x**), cash and short-term investments of **$3,601M**, i.e. **net cash**. Interest expense is reported as **$0** in FY2024, FY2025, FY2026 and every quarter in the dataset — interest coverage is **not calculable (N/A) rather than weak**; there is no debt-service burden to cover. Debt appears to be lease/other obligations with **zero short-term debt** at FY2026 year-end, so there is **no refinancing cliff**.

Caveats: ARM has **no public credit rating or CDS spread** (no material public bond debt) — credit risk cannot be priced externally; rating agencies are not a usable signal here. Note also a data inconsistency: the balance-sheet feed reports `net_debt` of **-$2,294M** while cash minus total debt implies **-$3,144M** (the leverage tool uses -$3,144M). Both are net cash; the discrepancy is immaterial to the conclusion but should be reconciled.

Altman Z-Score **4.04 ("Safe")** — x1 0.49, x2 0.42, x3 0.11, x4 3.43, x5 0.46. Piotroski F-Score **6/9 ("Moderate")**, with losses on ROA improvement (F3), **dilution (F7)**, gross-margin improvement (F8) and gains on leverage, accruals and asset turnover. Neither model captures this company's actual risk, which is equity-valuation and cash-conversion risk, not solvency.

---

## 2. Key Financial Risk Metrics

| Metric | FY2024 | FY2025 | FY2026 | TTM (Oct-25→Sep-26) |
|---|---|---|---|---|
| Revenue ($M) | 3,233 | 4,007 | 4,920 | 5,464 |
| Gross margin | 92.8% | 94.9% | 92.5% | ~92.6% |
| Operating income ($M) | 99 | 827 | 908 | 930 |
| Operating margin | 3.1% | 20.6% | 18.5% | **17.0%** |
| Net income ($M) | 306 | 792 | 904 | 936 |
| EBITDA ($M) | 374 | 903 | 1,406 | 1,298 |
| **Debt/equity** | 0.04x | 0.05x | **0.06x** | — |
| **Net debt / EBITDA** | net cash | net cash | **-2.24x** | — |
| **Interest coverage** | N/A (no interest) | N/A | N/A | N/A |
| **Current / quick ratio** | — | — | **6.00x / 6.00x** | — |
| **Cash ratio** | — | — | **3.46x** | — |
| **Altman Z** | — | — | **4.04 Safe** | — |
| **Piotroski F** | — | — | **6/9** | — |
| Operating cash flow ($M) | 1,090 | 397 | 1,524 | ~1,654 |
| Capex ($M) | 92 | 219 | 545 | ~586 |
| **FCF ($M)** | 998 | 178 | 979 | ~1,212 |
| **FCF margin** | 30.9% | 4.4% | 19.9% | 22.2% |
| **SBC ($M)** | 1,037 | 820 | 1,052 | **1,265** |
| **FCF less SBC ($M)** | **-39** | **-642** | **-73** | **-53** |
| FCF yield (FCF/mkt cap) | — | — | **0.47%** | ~0.59% |

**Liquidity:** current ratio 6.0x, quick ratio 6.0x (no inventory), cash ratio 3.46x, working capital $5,196M, assets/liabilities 4.43x. Cash of $3.6bn against a fixed cost base (FY2026 R&D ~$2.78bn + SG&A $0.87bn ≈ $3.6bn) equals roughly **one year of full operating expense**, but that ignores the 92%+ gross margin cushion. Liquidity risk is **Low**.

**FCF sustainability:** this is the weak point. FCF is highly volatile (30.9% → 4.4% → 19.9% margin) because of large working-capital swings (-$1,465M in FY2025, -$602M in FY2026, -$461M in the Sep-2026 quarter alone) and a tripling capex programme ($92M → $219M → $545M, now 11% of revenue). Most importantly, **stock-based compensation now exceeds free cash flow** (TTM SBC $1,265M vs FCF $1,212M), so FCF net of SBC is **negative in every year since IPO**. On an SBC-adjusted basis ARM is not self-funding.

---

## 3. Market Risk Profile — **extreme**

| Metric | 504-day window | 252-day window |
|---|---|---|
| Annualised volatility | **78.4%** | **97.6%** |
| Beta vs SPY | **3.35** | **3.73** |
| Max drawdown | **-65.4%** | -65.4% |
| Sharpe (0% rf assumption) | 0.58 | 1.11 |

Company profile beta is **3.98**. ARM is a top-decile volatility large-cap: a 20% SPY drawdown on beta alone implies a **-67% to -80%** move, and the stock has already delivered a **65% peak-to-trough decline**. The Sharpe ratios look respectable only because the tool assumes a 0% risk-free rate; with the 2Y UST at **4.68%** and 10Y at **4.97%** (2s10s +29bp, not inverted), the excess-return Sharpe is roughly 0.4–0.5 lower. **Sortino ratio is not available from the toolset — gap, not assessed.**

The beta here is reflexive with valuation: at **~37x EV/sales, ~157x EV/EBITDA and ~221x TTM P/E** (market cap $207bn, EV ≈ $204bn), there is essentially no valuation cushion. Multiple compression, not credit deterioration, is the dominant loss driver.

---

## 4. Downside Scenario Analysis — revenue -20%

Cost structure is ~92% gross margin with a largely **fixed** R&D/SG&A base (~$3.8bn TTM, R&D up sharply toward ~$850M/quarter). Breakeven revenue is roughly **$4.0–4.1bn**, i.e. only ~20% below FY2026 revenue.

**Case: TTM revenue $5,464M → $4,371M (-20%), gross margin holds ~92.5%**
- Gross profit: ~$4,043M; fixed opex ~$3,800M → **operating income ~$240M (4–5% margin)**, down from $930M
- EBITDA: ~$500M (vs $1,298M TTM)
- Net income: ~$150–180M → **P/E at today's price ~1,150–1,350x**; fair-value repricing at even 60x earnings implies **~90%+ downside**
- SBC (~$1.3bn) swamps earnings entirely; **SBC-adjusted FCF would be deeply negative (~-$800M to -$1.0bn)**
- **No covenant test, no refinancing need.** Net cash of $3.1bn plus $3.6bn gross cash absorbs this burn for **3–4 years** without external funding.

**Case: revenue -30% ($3,825M)** → operating loss ~-$260M, EBITDA ~$0; FCF ~-$500 to -$700M; still 4–5 years of runway, still no debt service. Solvency is not the constraint; the equity price is.

---

## 5. Overall Financial Risk Rating: **HIGH**

| Sub-dimension | Rating |
|---|---|
| Credit / solvency risk | **Low** (net cash, no rated debt, Z-score 4.04) |
| Liquidity risk | **Low** (current 6.0x, cash ratio 3.46x, no maturities) |
| FCF quality / sustainability | **Moderate-to-High risk** (SBC > FCF; volatile WC) |
| Market / valuation risk | **Critical** (97.6% vol, beta 3.7, 65% DD, 0.5% FCF yield) |

ARM is a **very safe balance sheet wrapped around a very risky equity**. It would survive a prolonged downturn comfortably; shareholders would not.

---

## 6. Key Red Flags

1. **SBC exceeds free cash flow.** TTM SBC $1,265M vs FCF $1,212M; FY2026 $1,052M vs $979M. FCF net of SBC is negative in FY2024, FY2025, FY2026 and TTM. GAAP operating margin (17% TTM) versus management's non-GAAP (~41% in Q1 FY27) shows roughly 25–35 points of margin gap is compensation, not cash.
2. **Earnings declining while revenue grows.** Sep-2026 quarter: revenue +27% YoY ($1,443M vs $1,135M) but net income **-45% YoY ($130M vs $238M)** and operating margin 13.9% vs 26.6% a year earlier. Decelerating conversion is the single most important deterioration signal.
3. **Dilution is continuous.** F-score F7 = 0; diluted shares 1,044M → 1,068M → 1,079M. Slightly offset by a $202M buyback in the Sep-2025 quarter.
4. **FCF yield 0.47–0.59% at ~157x EV/EBITDA and ~221x P/E.** Any earnings disappointment transmits directly into a 60–90% price move given a beta near 4.
5. **Working-capital deterioration / receivables build.** Receivables $1,129M (FY24) → $1,898M (FY25) → $2,466M (FY26); DSO roughly 127 → 165 days, well ahead of revenue growth. Persistent WC drags of -$1,465M, -$602M and -$461M are the reason FCF is erratic.
6. **Rising capex and R&D intensity.** Capex 3% → 11% of revenue and R&D up >40% YoY compress future margins even in the base case; the licensing model is becoming more capital-intensive.
7. **Concentration.** Top five customers ≈ 56%/54%/57% of revenue (FY2023–FY2025 filings), including Arm China and SoftBank; China ~18–20% of revenue. A single large licensee loss is a bigger shock than the -20% scenario modelled.
8. **Extreme market risk:** 97.6% 1-yr volatility, beta 3.35–3.98, 65% max drawdown — position sizing and drawdown tolerance must dominate any thesis.

---

## 7. Data Gaps (flagged)

- **No credit rating or CDS spread** — ARM is effectively unrated; credit risk inferred from balance sheet only.
- **Sortino ratio not computable** with the available tools; downside-deviation risk proxied by max drawdown (-65.4%).
- **Debt maturity ladder not available** — only short/long split (ST debt $0; $457M long-term). No refinancing risk apparent, but the schedule is unverified.
- **Peer multiples not obtainable** (peer list returned tickers only, no financials) — valuation assertions are absolute, not relative to AVGO/NVDA/AMD.
- **Interest coverage is N/A by construction** (zero interest expense), not missing.
- **Net debt figure conflicts** between the balance-sheet feed (-$2.29bn) and leverage tool (-$3.14bn); cash-minus-debt arithmetic supports -$3.14bn.
