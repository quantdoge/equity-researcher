# Fin Risk Analyst

- Symbol: S
- Elapsed: 85.4s

---
I now have the full picture, including a material post-balance-sheet-sheet event. Writing the assessment.

---

# FINANCIAL RISK ASSESSMENT — SentinelOne, Inc. (NYSE: S)

**Sector:** Technology / Software–Infrastructure (cybersecurity) | **Price:** $31.89 | **Market cap:** ~$10.9B | **Fiscal year ends Jan 31**
**Latest reported period:** Q3 FY2027, ended 31-Oct-2026 (filed 4-Dec-2026) | **Data as of:** 4-Dec-2026

> **Critical framing note:** The annual-based ratio tools run off FY2026 (31-Jan-2026) and are **materially stale**. In the quarter ended 31-Oct-2026 the company issued **$1.41B of 0.00% convertible senior notes due 2031** — gross debt went from ~$0 to $1.41B and cash from $655M to $1.64B in a single quarter. Every leverage figure below is shown on both bases.

---

## 1. Credit Risk Assessment

**Rating: Sub-Investment Grade (crossover BB-equivalent) — but with effectively negligible near-term default risk.**

The apparent contradiction is the whole story: SentinelOne fails the profitability tests of an investment-grade credit (six consecutive GAAP-loss years, TTM operating loss of $243M, retained earnings of –$2.29B), yet it has **no meaningful solvency risk** because its only debt is $1.41B of zero-coupon converts maturing **1-Oct-2031** (~4.9 years out), sitting behind $1.64B of cash and short-term investments, against positive free cash flow.

Specifics of the debt (verified via company press release):
- **$1.25B 0.00% Convertible Senior Notes due 2031**, settled 16-Oct-2026, plus a $187.5M initial-purchaser option. Balance sheet carries **$1,408.2M**, implying $158M of the option was exercised.
- **Initial conversion price $31.21** (30% premium to the 13-Oct-2026 close of $24.01). At the current $31.89 the notes are **already 2% in-the-money** — a genuine credit positive, because conversion deleverages the balance sheet without cash.
- **Zero coupon ⇒ no cash interest burden.** Interest expense was $265K in Q3 FY2027 (issuance-cost amortisation only). **Interest coverage is effectively infinite on a cash basis** (tool returned null because FY2026 interest expense was $0).
- Convert indentures carry **no financial maintenance covenants** — only standard fundamental-change puts. **Covenant-breach risk is nil.**
- **Refinancing cliff: none.** Nothing matures before 2031.

**The main credit tail risk is not default — it is conversion/dilution.** If the stock sits well below $31.21 into 2031, the company must settle $1.41B in cash. That is absorbable (cash $1.64B plus ~$55–75M/yr FCF) but would consume nearly all liquidity. Conversely, full conversion adds ~45.1M shares (~13% dilution on the 345.8M share count).

---

## 2. Key Financial Risk Metrics

| Metric | Value | Basis | Read |
|---|---|---|---|
| **Debt / equity** | 0.01x → **1.19x** | FY26 → Q3 FY27 | Big step-up, but from a zero base |
| **Debt / assets** | 0.01x → **40.2%** | FY26 → Q3 FY27 | Converts are 100% liability-classified (ASU 2020-06) |
| **Net debt** | –$613.7M → **–$229.0M (net cash)** | FY26 → Q3 FY27 | Cash+ST inv. $1,637.2M vs debt $1,408.2M. *Tool reports +$142.2M because it nets only cash & equivalents (~$1.27B), excluding ST investments — both views shown* |
| **Net debt / Adj. EBITDA** | **~1.0x** | TTM, ex-SBC | TTM Adj. EBITDA ≈ +$143M. GAAP EBITDA is **–$174.7M**, so the standard ratio is undefined/meaningless |
| **Interest coverage** | **n/a (effectively ∞)** | TTM | 0.00% coupon; cash interest ≈ $0 |
| **Current ratio** | 1.39x → **2.92x** | FY26 → Q3 FY27 | Strong and improving |
| **Quick ratio** | 1.39x → **2.92x** | FY26 → Q3 FY27 | No inventory; receivables only $221M (~21 DSO) |
| **Cash ratio** | 0.83x → **2.42x** | FY26 → Q3 FY27 | Excellent |
| **Working capital** | $294M → **$1,301M** | FY26 → Q3 FY27 | |
| **Altman Z-Score** | **–0.155** (FY26); **≈ –0.05** (my recompute on Q3 FY27) | — | Distress zone on both. **Structurally misleading** — see caveat below |
| **Piotroski F-Score** | **3 / 9 (Weak)** | FY26 | Only positive-OCF, accruals quality, asset turnover |
| **FCF (TTM)** | **+$55.4M** | 4 quarters to Oct-26 | Positive but lumpy |
| **FCF yield** | **0.72%** (FY26 $75.9M) / **0.51%** (TTM) | vs $10.9B cap | Very thin — no valuation cushion |
| **SBC / revenue** | 39.0% → 34.9% → 32.6% → **29.7%** (FY23→FY26); **22.7%** in Q3 FY27 | — | Persistent improvement, still extreme |
| **Goodwill + intangibles** | $1,009.9M = **28.8% of assets** | Q3 FY27 | Tangible book equity only ~$175M |
| **Cash runway** | **>5 years even in stress** | $1,637M cash | Burn scenario modelled below |

**Altman Z caveat (important):** this is a *false* distress signal for this business model. The Z-score's largest negative input is retained earnings (–$2.29B of cumulative losses), and the model gives **zero credit for $1.64B of cash and marketable securities** — the very thing that makes the company solvent. I would not treat a Z of –0.05 as a bankruptcy probability here; I would treat it as "this model does not apply."

**Piotroski F = 3 is, by contrast, a fair signal** and should be weighted: no positive ROA (F1=0), no ROA improvement (F3=0), leverage rose (F5=0), equity fell (F6=0), shares still growing 4.8%/yr (F7=0), gross margin did not improve (F8=0). Only positive operating cash flow (F2), accruals quality (F4) and asset turnover (F9) score.

---

## 3. Market Risk Profile

| Metric | Value | Comment |
|---|---|---|
| **Annualised volatility** | **53.4%** | ~3x the S&P 500. Extreme. |
| **Beta vs SPY (756d)** | **1.35** | High market sensitivity |
| *Reported beta (profile)* | *0.707* | **Conflict** — likely a 5-yr monthly regression. I use the computed 1.35; the discrepancy itself signals unstable correlation |
| **Max drawdown (3yr)** | **–58.4%** | Confirmed by price path: ~$27 (early 2024) → $11.94 (10-Apr-2026) |
| **Sharpe ratio** | **0.449** | Modest compensation for the volatility |
| **Sortino ratio** | **Not available (data gap)** | Not computed by tool |
| **1-day 95% VaR** | **–5.5%** | Parametric, from 53.4% vol |
| **1-day 99% VaR** | **–7.8%** | |
| **21-day 95% VaR** | **–25.4%** | A routine month can take a quarter of the market value |

**Event-gap risk is the dominant feature, not continuous volatility.** The stock is a earnings-binary instrument:
- 4-Dec-2026: **+20.0% in one session** ($26.58 → $31.89) on 42.0M shares (vs ~7M typical) after Q3 FY2027 results.
- 27–28-Aug-2026: –5.2% then –6.7% across the Q2 print.
- 13–16-Oct-2026: –6.4%, –5.0%, –7.7% decline over four sessions (convert announcement/pricing window; priced at $31.21 conversion off a $24.01 close).
- 5-Dec-2025: **–14.4%** single day on 36.3M volume.

Beta of 1.35 understates tail co-movement: in a market drawdown the stock's own 53% vol dominates. A 20% SPY decline would plausibly map to a **30–45%** decline in S, and the 58.4% three-year max drawdown is the right anchor for that risk, not the beta.

---

## 4. Downside Scenario Analysis: Revenue –20%

**Base (TTM to Oct-2026):** Revenue $1,154.5M | Gross margin 73.0% ($842.8M) | Opex $1,085.8M | GAAP operating loss –$243.0M | Adj. EBITDA (ex-SBC) **+$143.4M** | FCF **+$55.4M**

At –20% revenue: revenue **$923.6M**, gross profit **$674.2M** (holding 73% GM; a real downturn would pressure this via renewal/consumption mix, so treat as optimistic).

| Case | Cash opex assumption | Adj. EBITDA | Est. FCF | Cash runway @ $1,637M |
|---|---|---|---|---|
| **A — No cost action** | $767.7M (flat) | **–$93.5M** | **–$150M to –$190M** | ~9–11 years |
| **B — 15% opex cut** (hiring freeze, SBC discipline) | $652.5M | **+$21.7M** | ~breakeven to –$25M | indefinite |
| **C — 30% restructuring** | $537.4M | **+$136.8M** | **+$120M** | indefinite |

**Findings:**
1. **Solvency survives a –20% revenue shock in every case.** Even the no-action case has a decade of runway, and the 2031 converts are 4.9 years away with no coupon. Liquidity risk is genuinely **Low**.
2. **The variable that matters is not revenue, it is opex discipline.** SBC of ~$318M TTM is a third of revenue; the gap between Case A and Case C is entirely cost action.
3. **The under-modelled risk is working capital, not P&L.** Deferred revenue is a *source* of cash in growth; a revenue stall reverses it. Q3 FY2027 already showed a **–$33.0M working-capital drag** despite 22% growth. In a –20% revenue scenario I would expect a cash hit of $40–80M on top of the P&L effect — this is the mechanism by which a "profitable-looking" SaaS company actually burns cash.
4. **Gross margin has stopped improving**, which caps the operating-leverage recovery story: 65.8% (FY23) → 71.3% → 74.3% → 73.2% (FY26) → 73.0% (TTM). Consistent with the F-score's failed gross-margin-improvement test.

---

## 5. Overall Financial Risk Rating

# **MODERATE**

**Why not Low:** Six straight years of GAAP losses; TTM operating loss of –$243M; SBC at 29.7% of revenue means **GAAP profitability is nowhere in sight**, and "profitability" is manufactured by adding back $318M of stock compensation. FCF yield is only 0.5–0.7% — no valuation cushion for error. Volatility of 53% with a 58% three-year drawdown and a beta above 1. Piotroski F of 3.

**Why not High:** Net cash position, **$1.64B of liquidity**, zero-coupon debt not due until 2031, no covenants, no refininancing cliff, positive FCF, 21% ARR growth to $1.28B, operating loss narrowing materially (quarterly op loss: –$79.9M → –$77.8M → –$65.5M → **–$41.3M**; latest op margin –13.1% vs –29.5% a year prior), and SBC/revenue down 1,630bps over four years.

**In one line:** *This is an equity-volatility risk, not a credit risk.* The balance sheet will not kill this company; the stock price can still halve.

---

## 6. Key Red Flags

1. **🔴 $1.41B of new debt appeared post-year-end** — the FY2026-based leverage tools (D/E 0.01x) understate reality by ~100x. Anyone reading the annual ratios unadjusted is badly misinformed. D/E is actually **1.19x**.
2. **🔴 SBC of ~$318M TTM = 27.5% of revenue.** Non-GAAP net margin of 9% (per management) is *entirely* an SBC add-back. Ex-SBC, TTM FCF is roughly **–$260M**. Genuine cash profitability is not yet demonstrated.
3. **🟠 Share count still growing 4.8%/yr** (314.8M → 330.1M → 345.8M) on top of ~45M potential conversion shares — ~13% incremental dilution. Yet the company spent **$200M on buybacks in FY2026 and $150M in Q3 FY2027** while GAAP-loss-making and while simultaneously issuing converts. That circular capital allocation (borrow at 0% to buy back stock) is a governance and prioritisation question, not a solvency one, but it deserves scrutiny.
4. **🟠 FY2026 net loss ($450.7M) far exceeded operating loss ($309.0M)** — a ~$140M below-the-line gap with no debt that could generate it. Most likely a non-cash deferred-tax valuation allowance or impairment, but **I could not verify the line item from available data** (see gaps). GAAP net margin deteriorated to –41% from –31% for this reason alone.
5. **🟠 FCF is lumpy and decelerating**: FY26 +$75.9M → TTM +$55.4M, with Q2 FY2027 at **–$13.2M**. Quarterly FCF: +$15.9M, –$2.4M, +$38.1M, –$13.2M, +$33.0M. A quarter can easily print negative.
6. **🟠 Goodwill/intangibles $1,010M** vs tangible book equity of only ~$175M. The company has taken asset-impairment charges in prior periods; another impairment would hit an already-depleted equity base.
7. **🟡 Altman Z of –0.05 is presented as "distress" and will be misread.** It gives no credit for $1.64B of cash. Do not use it mechanically here.

---

## Data Gaps (explicitly flagged)

- **FY2026 below-the-line charge (~$140M) unexplained** — searches did not resolve whether it is a tax valuation allowance, goodwill/asset impairment, or acquisition-related. It is non-cash and non-recurring in character, but I could not confirm.
- **Sortino ratio not available** from the toolset;
