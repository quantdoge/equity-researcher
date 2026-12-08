# Fin Risk Analyst

- Symbol: IONQ
- Elapsed: 65.6s

---
## IONQ — Complete Financial Risk Assessment
**As of:** Dec 7, 2026 (price $31.21; market cap $13.50B) | Latest financials: Q3 FY2026 (10-Q, filed 2026-11-05)

---

### 1. Credit Risk Assessment — **Sub-Investment Grade (unrated), but near-zero default risk**

This is an unusual profile: **the company has essentially no debt and no default risk, yet it has no capacity to service debt and no self-funding ability.** I separate these explicitly because conflating them is the central analytical trap here.

- **Leverage is negligible.** Total debt $154.3M vs. equity $5.02B → D/E 0.031 (0.01 on FY2025 basis). Debt/assets 0.02. This is **net cash**, not net debt.
- **But "net debt/EBITDA of 4.98" reported by the tool is a meaningless artifact** — EBITDA is **negative** (-$474.7M FY2025, -$1.28B TTM operating income). I discard this metric. The correct reading: net cash position of **~$844M** (cash+ST investments $997.9M less debt $154.3M), or **~$1.55B** on the company's own definition of total liquidity ($1.7B, which includes non-current marketable securities not captured in `cash_and_short_term_investments`).
- **Interest coverage: not meaningful / deeply negative.** EBIT is negative, so the ratio is undefined (tool returned `null`). Note that interest expense has now appeared for the first time: **$2.315M in Q3 FY2026 (~$9.3M annualized)** — small in absolute terms but a genuine change from zero.
- **Altman Z-Score = 0.758 ("Distress") — I flag this as a model false-positive.** The tool is transparent that x4 uses book equity. Decomposing: x1 (WC/TA) = 0.368 and x4 (equity/liabilities) = 1.38 are *solvency-positive*; the distress signal comes entirely from **x2 (-0.182, accumulated deficit) and x3 (-0.085, negative EBIT/assets)**, which mechanically trigger for any pre-profit scale-up. Re-running with **market capitalization** in x4 (13.50/2.83 = 4.77) gives **Z ≈ 2.70 — grey zone, not distress.** Conclusion: the Z-score is not measuring imminent bankruptcy here; it is measuring the absence of earnings.
- **Piotroski F-Score = 3/9 (Weak)** — and **this one I take seriously**, because its negative components are cash-flow and dilution facts rather than scale artifacts: F1 (negative ROA, 0), F2 (negative operating cash flow, 0), **F7 (dilution, 0)**, F5 (rising leverage, 0), F8 (gross margin deterioration, 0), F9 (asset turnover deterioration, 0). Only F3, F4, F6 score. The failing F2/F7 pair is the crux of the thesis.

**Structural credit conclusion:** no maturities, no covenants disclosed, no refinancing cliff. The company cannot default in the next 24 months. The relevant risk is **equity-funding dependency**, not credit.

---

### 2. Key Financial Risk Metrics Table

| Metric | Value | Period | Read |
|---|---|---|---|
| Debt / Equity | 0.031 | Q3 FY26 | Negligible |
| Total debt | $154.3M | Q3 FY26 | Trivial (ST $8.8M, LT $56.8M; **$88.6M unexplained gap** — likely finance leases) |
| Net cash | ~$844M ($1.55B co.-defined) | Q3 FY26 | Strong |
| Net debt / EBITDA | **n.m.** (negative EBITDA) | FY25 | Tool output of 4.98 is invalid |
| Interest coverage (EBIT/int.) | Negative / n.m. | Q3 FY26 | Structural |
| Operating margin | **-487%** (FY25); **-338%** TTM | — | No operating leverage yet |
| Current ratio | **4.24** (tool shows 15.5 on FY25) | Q3 FY26 | Robust |
| Quick ratio | ~4.15 | Q3 FY26 | Robust |
| Cash ratio | 2.75 | Q3 FY26 | Adequate |
| Working capital | $1.175B | Q3 FY26 | Ample |
| Altman Z | 0.76 (book) / **2.70 (mkt-cap)** | FY25/Q3 FY26 | Grey–distress, not bankruptcy |
| Piotroski F | **3 / 9** | FY25 | Weak |
| FCF (TTM) | **-$688.6M** | Q4'25–Q3'26 | Deteriorating |
| FCF yield | **-5.1%** on $13.50B mkt cap | TTM | Tool's -3.42% uses stale $8.75B cap |
| Goodwill + intangibles | **$4.367B = 55.6% of assets, 86.9% of equity** | Q3 FY26 | Major quality flag |
| Tangible book value | ~$657M | Q3 FY26 | Thin vs. $13.5B cap |
| SBC (TTM) | **$523.9M** | TTM | ~82% of operating cash burn |
| Diluted shares | 280.3M → 388.6M → ~450M+ | FY25 → Q3'26 → post-Oct | **+60% in ~12 months** |
| Credit rating / CDS | **None / unavailable** | — | Data gap |

**Data gaps flagged:** (i) no credit rating or CDS spread exists — IONQ has no public bonds; (ii) `get_sector_peers` returned AAPL/MSFT/NVDA — megacaps, not quantum comparables (RGTI/QBTS not retrievable), so **no peer-multiple benchmarking is possible**; (iii) the `calculate_fcf_yield` market cap ($8.75B) is inconsistent with the profile ($13.50B) and materially overstates the yield magnitude; (iv) total liquidity ($1.7B) exceeds balance-sheet cash+ST investments ($998M) by ~$700M, which I attribute to non-current marketable securities.

---

### 3. Market Risk Profile — **Severe (top-decile risk)**

| Metric | Value |
|---|---|
| Annualised volatility (3y, 756d) | **112.3%** |
| Beta vs SPY (computed) | **2.98** (profile: 3.42) |
| Max drawdown (3y window) | **-74.8%** |
| Sharpe ratio (0% rf) | 0.989 |
| Realised 2026 peak-to-trough | **$72.07 (5/29/26) → $20.72 (11/20/26) = -71.2%** |
| YTD 2026 | -30.4% (from $44.87) |
| Single-day moves | **+33% on 12/3/26**; -12% on 10/14/26 |

- **Beta ~3.0–3.4** means a 20% index drawdown plausibly produces a **50–65% decline** in IONQ. Combined with 112% annualised vol, 1-day 95% VaR is roughly **-10% to -12%**, and a 1-month 99% VaR approaches **-45%**.
- **Sortino is not provided by the tool — explicit gap.** I flag that Sharpe (0.989) is a poor descriptor here: the return distribution is extremely right-skewed (lottery-like), so Sharpe materially *understates* risk-adjusted return on a Sortino basis while materially *understating* tail risk. I would not present the 0.99 Sharpe as evidence of quality.
- **The market-risk/corporate-finance linkage is the key insight:** because funding is equity-dependent, a depressed share price is not merely a mark-to-market issue — it is a *solvency-adjacent* issue. The $2.0B offering priced Oct 16, 2026 at ~$32 (vs. a May peak of $72) required roughly **twice the dilution** it would have cost five months earlier (~62M shares vs. ~28M). Volatility directly converts into permanent shareholder value loss.
- **Macro backdrop (as of 2026-12-08):** 2Y 4.68%, 5Y 4.77%, 10Y 4.97%, 30Y 5.34%, 2s10s **+29bp (not inverted)**. Long-end at 5.34% is a material headwind for a 24x EV/Sales, long-duration cash-flow story and raises the hurdle for equity issuance.

---

### 4. Downside Scenario Analysis — Revenue -20%

**Base case (FY2026 guidance midpoint):** revenue $510M, gross margin ~23% (9M FY26 actual: $73.4M GP / $318.5M rev), run-rate opex ~$1.49B annualized (9M FY26 operating loss $1.04B), operating loss ~-$1.3B.

**Scenario: revenue falls 20% to ~$408M** (equivalently, backlog conversion slips — backlog is $1.2B, so a 20% haircut implies ~$240M of slippage).

| Line item | Base | -20% Revenue | Δ |
|---|---|---|---|
| Revenue | $510M | $408M | -$102M |
| Gross profit (@23%) | $117M | $94M | **-$23M** |
| Operating loss (opex held) | -$1.31B | **-$1.33B** | -$23M |
| FCF (ex-SBC, ex-WC) | ~-$700M | **~-$725M** | -$25M |
| Liquidity (pro forma) | ~$3.7B | ~$3.7B | — |
| Runway (no new raise) | ~5.0 yrs | ~4.9 yrs | — |

**The critical finding: a 20% revenue decline is almost irrelevant to IONQ's financial viability.** Gross profit is only ~23% of revenue and is dwarfed ~11:1 by the opex base. The P&L impact is **-$23M** against a $3.7B liquidity pool. There is no debt covenant to breach and no maturity to refinance. **On a pure cash-runway test, IONQ survives a 20% revenue shock with room to spare.**

**The real downside is non-linear and sits off the income statement:**

1. **Goodwill impairment — the dominant risk.** Goodwill + intangibles of $4.367B are 87% of equity; tangible book is only $657M. A 20% revenue shortfall on acquisition-derived assets (ID Quantique, Oxford Ionics, Lightsynq) is a classic trigger for impairment testing. A **25% write-down ($1.09B)** would cut equity from $5.02B to $3.93B, push equity/liabilities from 1.78x to 1.39x, and drive book-equity Altman x4 down by ~22%. This is the mechanism by which a moderate operating miss becomes a severe balance-sheet event.
2. **Equity-window closure.** Management consumed ~$2.2B in 2026 on M&A (goodwill $2.73B→$4.37B; PP&E $143M→$936M). A revenue miss in this beta-3 stock likely produces another 40–60% drawdown, shutting the ATM/shelf precisely when cash is needed. Note the company has **already had to open the equity window three times** (assets went $0.51B → $6.57B → $7.85B in 12 months).
3. **Dilution spiral.** Shares +60% in ~12 months (280M → ~450M). F-score F7 = 0. Per-share value destruction continues even if enterprise value holds.
4. **SBC as a hidden liability.** $523.9M TTM SBC is ~82% of the $644.8M operating cash burn. If the stock falls far enough that SBC loses retention value, cash compensation must rise — **converting an $524M non-cash cost into real cash burn and roughly doubling the burn rate to ~$1.2B/yr.** This is the single most under-appreciated downside mechanism.

---

### 5. Overall Financial Risk Rating: **HIGH**

Not **Critical**, because leverage is ~zero, liquidity is ~$3.7B pro forma, and the company cannot default within 24 months. But **High**, because: no operating profitability, no FCF breakeven in sight, a $689M-and-growing annual cash burn, funding entirely dependent on equity markets at a moment of 112% volatility and a 71% drawdown, and an equity base that is 87% goodwill.

Note the tension in the data: **revenue is genuinely inflecting** — FY2022 $11.1M → FY2025 $130.0M (127% CAGR) → 9M FY2026 $318.5M (**+368% YoY**) → FY2026 guide $505–515M with $1.2B backlog. **The operating risk is demand, and demand is currently the strongest part of the story. The financial risk is the cost structure, and the cost structure is deteriorating faster than revenue is growing** (opex $1.49B run-rate vs. $510M revenue).

---

### 6. Key Red Flags

1. **🔴 Cash burn inflecting faster than revenue.** FCF: -$54M (FY22) → -$92M (FY23) → -$124M (FY24) → -$300M (FY25) → **-$689M TTM**. Operating loss per quarter accelerating: -$243M → -$272M → -$337M → **-$433M**.
2. **🔴 Goodwill/intangibles at 87% of equity.** $4.37B against $657M tangible book. Equity quality is poor and impairment risk is concentrated in a 20%-revenue-miss scenario.
3. **🔴 Chronic dilution — the funding model.** Shares +60% in ~12 months; F-score F7 = 0. *This is the real "cost of debt" for IONQ.*
4. **🔴 The October 2026 capital raise was not optional.** Ex-post, the $2.0B offering (closed 10/16/26) implies pre-offering liquidity of ~$1.7B covered ~2.4 years of burn. The company is structurally dependent on the equity window staying open.
5. **🟠 Net income is unreadable.** Quarterly net income swung -$1.87B (Q2'26) / +$805M (Q1'26) / +$564M (Q3'26) on non-operating mark-to-market items (warrant/contingent consideration). **Any analysis keyed to net income or EPS is invalid** — I used operating income and operating cash flow throughout. Note the FY2025 annual net loss (-$510M) differs from the sum of quarters, another inconsistency.
6. **🟠 $88.6M unexplained debt gap** — total debt $154.3M vs. ST+LT reported debt $65.6M. Likely finance leases; needs 10-Q confirmation.
7. **🟠 SBC at 82% of cash burn** is a latent cash-conversion risk if the share price collapses.
8. **🟡 Beta 3.0–3.4 / vol 112% / max DD 75%** — position sizing, not fundamentals, will drive most investors' realised outcome.

**Bottom line:** IONQ is **not a credit risk — it is a duration and dilution risk.** Solvency is secure; equity value per share is not. The balance sheet can absorb a 20% revenue shock comfortably, but it cannot absorb a *closed equity market* plus a goodwill impairment simultaneously. The Covenant Watch equivalent here is not a debt covenant — it is the **equity issuance window**, and that window has already narrowed twice in 2026.
