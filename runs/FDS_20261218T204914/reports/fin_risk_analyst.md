# Fin Risk Analyst

- Symbol: FDS
- Elapsed: 52.9s

---
# FDS — FactSet Research Systems Inc.
## Financial Risk Assessment

**Data as of:** FY2026 (fiscal year ended 31-Aug-2026, filed 20-Oct-2026); market data through 18-Dec-2026.
**Price:** $306.79 | **Market cap:** ~$10.8bn | **Sector:** Financial Services — Financial Data & Stock Exchanges

---

## 1. Credit Risk Assessment

**Rating: INVESTMENT GRADE (lower tier — BBB-/Baa3 equivalent, *unverified*)**

Leverage and coverage are comfortably investment grade, and the FY26 debt amendment materially improved the liquidity backstop. However, the trajectory is negative: EBITDA fell 5.5% YoY while net debt rose 7.2%, so net leverage deteriorated from 1.26x to 1.43x in a single year — driven by earnings weakness rather than a debt-funded event.

| Item | Value | Read |
|---|---|---|
| Total debt | $1,542.4M | Senior notes + revolver |
| Cash & ST inv. | $265.3M | Down from $355.1M |
| Net debt | $1,309.1M | Up 7.2% YoY |
| Net debt / EBITDA | **1.4x** | Low; sustainable |
| EBIT / interest | **12.8x** | Strong |
| EBITDA / interest | 16.7x | Strong |
| Debt / equity | 0.77x | Moderate |
| Debt / assets | 0.37x | Moderate |

**Revolver:** Per the Q4 FY26 call (1-Oct-2026), FactSet amended its credit facilities to **raise total revolver capacity from $1.0bn to $1.5bn and extend maturity**. This is the single most important credit-positive datapoint in the file — it converts a potential refinancing cliff into a manageable event.

**Refinancing note (key):** $499.4M of debt is now classified as **current** (vs $0 short-term debt in FY25), against $265.3M of cash. Coverage is $265M cash + $707M annual FCF = $972M, or ~1.9x the current portion. Refinancing risk is *low*, but **cost* risk is real**: implied average coupon is ~3.5% ($54.7M / ~$1.55bn avg debt) versus a 2Y UST at 4.68% and 10Y at 4.97%. Rolling $500M at ~4.7–5.0% adds roughly $6–8M of annual interest — ~11–14% higher interest expense, trimming coverage from 12.8x to ~11x. Manageable, not trivial given EBIT is already declining.

**Yield curve:** 2Y 4.68% / 10Y 4.97% / 30Y 5.34%, 2s10s **+29bp (not inverted)**. No recession-signal inversion; the curve offers no near-term relief on refinancing costs.

---

## 2. Key Financial Risk Metrics

| Metric | FY2026 | FY2025 | FY2024 | FY2023 | Assessment |
|---|---|---|---|---|---|
| Revenue ($M) | 2,476.3 | 2,321.7 | 2,203.1 | 2,085.5 | +6.7% YoY |
| EBITDA ($M) | 913.1 | 966.0 | 872.9 | 788.0 | **−5.5% YoY** ⚠️ |
| EBIT ($M) | 700.0 | 748.3 | 701.3 | 630.2 | **−6.5% YoY** ⚠️ |
| Net income ($M) | 533.5 | 597.0 | 537.1 | 468.2 | **−10.6% YoY** ⚠️ |
| Diluted EPS | $14.57 | $15.55 | $13.91 | $12.04 | −6.3% (buyback-masked) |
| Gross margin | **50.6%** | 52.7% | 54.1% | 53.3% | **−350bp in 2yrs** ⚠️ |
| Operating margin | **28.3%** | 32.2% | 31.8% | 30.2% | **−390bp YoY** ⚠️ |
| Net debt/EBITDA | 1.43x | 1.26x | 1.32x | 1.79x | Deteriorating ⚠️ |
| Interest coverage | 12.8x | 13.8x | 10.7x | 9.5x | Solid ✓ |
| Current ratio | **0.60x** | 1.40x | 1.25x | 1.59x | See note ✓/⚠️ |
| Quick ratio | 0.60x | 1.40x | 1.25x | 1.59x | No inventory — all receivables/cash |
| Cash ratio | 0.24x | 0.68x | 0.74x | 0.95x | Weakening ⚠️ |
| Working capital | **−$437.6M** | +$208.5M | +$168.8M | +$285.9M | Deficit ⚠️ |
| **Altman Z-Score** | **1.59 (Distress)** | — | — | — | **Distorted — see below** |
| **Piotroski F-Score** | **5 / 9 (Moderate)** | — | — | — | Mixed |
| FCF ($M) | 707.5 | 617.5 | 614.7 | 584.8 | +14.6% ✓ |
| FCF margin | 28.6% | 26.6% | 27.9% | 28.0% | Stable ✓ |
| **FCF yield** | **6.3%** | — | — | — | Attractive ✓ |

### Important adjustments and data-integrity flags

**(a) Altman Z-Score is materially understated.** Reported Z = 1.59 ("Distress"), but the `retained_earnings` field for FY2026 is reported as **$0** (vs $2,323.4M in FY2025). This zeroes out component X2 (1.4 × X2), which alone contributes ~0.69–1.72 points of Z. Reconstructing retained earnings (FY25 $2,323.4M + NI $533.5M − divs $164.2M − buybacks $644.0M ≈ **$2,048M**) gives X2 ≈ 0.494 and an **adjusted Z ≈ 2.28 → GREY ZONE**, not distress. I would not treat the 1.59 print as a genuine bankruptcy signal. I also flag that X1 is negative purely from the debt reclassification.

**(b) Current ratio 0.60x is optically misleading.** Current liabilities jumped from $521.3M to $1,092.3M entirely because $499.4M of long-term debt became current. **Ex-current-debt, the current ratio is 654.7 / 592.9 = 1.10x** — still thin, but not the collapse the headline implies.

**(c) SG&A line is inconsistent across years.** FY26: GP $1,253.1M − SG&A $553.2M = EBIT $700.0M ✓. FY24: GP $1,191.1M − SG&A $213.4M = $977.7M ≠ reported EBIT $701.3M ✗. FY23 shows the same break. Treat the SG&A *series* (not the total) as unreliable; my margin analysis uses gross and operating margins, which reconcile.

---

## 3. Market Risk Profile

| Metric | Value | Comment |
|---|---|---|
| Annualised volatility (756d) | **38.5%** | Very high for a subscription data business |
| Beta vs SPY (756d) | **0.377** | Discrepancy vs profile beta 0.694 ⚠️ |
| Beta (company profile) | 0.694 | ~2x the computed figure |
| Max drawdown (3y) | **−61.1%** | Peak $484.58 (14-Nov-24) → $186.79 (17-Feb-26) |
| Sharpe ratio | **−0.27** | Negative — poor risk-adjusted return |
| Price vs 3y ago | $373.99 → $306.79 | **−18% over ~3.5 years** |
| 52-week range | $181.82 – $346.75 | Current $306.79 = 69% of range |

**Beta discrepancy — flagged as a data gap.** The computed 0.377 conflicts with the 0.694 profile beta. The 0.377 is almost certainly distorted by idiosyncratic, company-specific selloffs (Sept-2025, Feb-2026) that decorrelated FDS from SPY. **I would underwrite to the higher 0.694 figure**: FDS has demonstrated it can fall ~35% in a single quarter while the market is flat, meaning downside sensitivity to *its own* news is far greater than its market beta suggests. Beta is the wrong lens for this risk; idiosyncratic/reputation risk is the real exposure.

**Drawdown anatomy:** The −61% peak-to-trough decline was not a market event — it was two company-specific gaps (Sept-2025: ~$354→$277; Feb-2026: ~$250→$188), consistent with the AI-disruption narrative around financial-data terminals and repeated guidance/margin resets. The stock has since recovered +64% off the February trough (helped by FY27 guidance of ~8.8% organic growth and the Octus acquisition), but at $306.79 remains 37% below the 2024 high.

---

## 4. Downside Scenario Analysis — Revenue −20%

Model: FY26 revenue $2,476.3M × 0.80 = **$1,981.0M**. Total operating costs $1,776.3M (COGS $1,223.1M + SG&A $553.2M) treated as ~55% fixed / ~45% variable ($977M fixed, $799M variable). Variable costs scale down; fixed base does not. Interest held at $54.7M; 21% tax rate.

| Line | Base (FY26) | Downside (−20% rev) | Severe (−20% rev, 15% op margin) |
|---|---|---|---|
| Revenue | $2,476.3M | $1,981.0M | $1,981.0M |
| EBIT | $700.0M | **$364.6M** | $297.2M |
| EBIT margin | 28.3% | **18.4%** | 15.0% |
| EBITDA | $913.1M | **$577.7M** | $510.3M |
| Interest expense | $54.7M | $54.7M (→$62M if refi) | $62.0M |
| **Interest coverage** | 12.8x | **6.7x** (→5.9x) | **4.8x** |
| Net income | $533.5M | **$244.8M** | $185.9M |
| Net debt | $1,309.1M | $1,309.1M | $1,309.1M + draw |
| **Net debt / EBITDA** | 1.43x | **2.27x** (→2.4x) | **2.57x** |
| FCF (est.) | $707.5M | **~$440M** | ~$380M |
| Dividend ($164M, growing) | covered 4.3x | **covered 2.7x** ✓ | covered 2.3x ✓ |
| Total distributions ($808M) | covered 0.88x ✗ | **covered 0.54x** ✗✗ | covered 0.47x ✗✗ |

**What breaks first — and what doesn't.** This is the central finding. Even at −20% revenue *and* a 15% operating margin, FDS remains investment grade: coverage stays above 4.8x, net leverage below 2.6x, and the **dividend remains covered more than 2x**. There is no plausible revenue-only scenario in which FDS breaches covenants or faces a liquidity event, particularly with a $1.5bn revolver behind it.

**What breaks is the buyback.** FY26 shareholder distributions of $808.2M ($164.2M dividends + $644.0M repurchases) already **exceed** FCF of $707.5M — a 114% payout funded by drawing cash from $355.1M to $265.3M. Under the downside case, total distributions would be covered only ~0.54x, forcing an immediate repurchase halt and a ~$250M shortfall. Management has already been leaning on buybacks to mask EPS erosion (net income −10.6% but EPS only −6.3%), so halting them exposes the full earnings decline. **The equity is levered to a capital-return decision, not to solvency.**

**Second-order risk:** goodwill and intangibles are $3,132.5M — **156% of total book equity ($2,001.9M)** and 76% of total assets. Tangible book equity is deeply negative (~−$1.13bn). A −20% revenue scenario driven by AI-driven structural share loss would very plausibly trigger an impairment charge against this goodwill, which would mechanically collapse book equity and — because Altman's X4 uses book equity — push the reported Z-score into genuine distress territory even though cash flow is unaffected. This is the most underappreciated risk in the structure.

---

## 5. Overall Financial Risk Rating: **MODERATE**

**Rationale.** The balance sheet itself is sound investment grade: 1.4x net leverage, 12.8x interest coverage, a doubled-and-extended $1.5bn revolver, and a 28.6% FCF margin that has been stable for four straight years. Solvency risk over a prolonged downturn is genuinely low.

The rating is held at **Moderate rather than Low** by four things: (1) **earnings are inflecting downward** — EBIT −6.5% and net income −10.6% on +6.7% revenue, with gross margin down 350bp in two years, indicating negative operating leverage in a business that should scale; (2) **capital returns exceed cash generation** at 114% of FCF; (3) **liquidity optics are poor** (0.60x current ratio, −$437.6M working capital, $499M now-current debt); and (4) **market/tail risk is elevated** — 38.5% vol, a −61% drawdown, negative Sharpe, and a demonstrated capacity for −35% single-quarter gaps on company-specific news.

It is **not High** because every one of these is survivable: the coverage and leverage cushions are wide, the revolver is committed and enlarged, and the dividend survives the full −20% stress case with room to spare.

---

## 6. Key Red Flags

1. 🚩 **Negative operating leverage.** Revenue +6.7% but EBIT −6.5% and net income −10.6% in FY26. Operating margin −390bp to 28.3%; gross margin −350bp over two years to 50.6%. A subscription model should not deleverage on growth.
2. 🚩 **Distributions exceed FCF.** $808.2M returned vs $707.5M generated (114% payout); cash fell $89.8M. Buybacks tripled to $644.0M, masking EPS erosion. This is the most likely casualty of a downturn.
3. 🚩 **$499.4M of debt became current** (from $0), creating a 12-month refinancing requirement, at a ~4.7–5.0% market rate versus a ~3.5% implied existing coupon. Coverage falls to ~11x post-refi.
4. 🚩 **Goodwill $3,132.5M = 156% of book equity; tangible equity ≈ −$1.13bn.** A structural (AI-driven) revenue impairment would wipe out book equity and trigger a genuine Altman distress reading.
5. 🚩 **Market/tail risk.** 38.5% annualised vol, −61.1% max drawdown, Sharpe −0.27, and −18% price performance over 3.5 years despite growing revenue. Beta (0.377 computed vs 0.694 profile) understates true idiosyncratic downside.
6. 🚩 **Thin liquid cushion.** Cash ratio 0.24x; cash $265.3M covers 3.4 months of FY26 distributions. Liquidity depends on the revolver, not on cash.
7. ⚠️ **Altman Z of 1.59 is not a real distress signal** — caused by a `retained_earnings` field reporting $0. Adjusted Z ≈ 2.28 (grey zone). Excluded from my rating; readers should not act on the 1.59 print.
8. ⚠️ **Data gaps:** SG&A series does not reconcile to EBIT in FY23/FY24; beta conflict (0.377 vs 0.694); credit rating (BBB-/Baa3) sourced from a third-party model site and **not verified against Moody's/S&P directly**; no CDS spread data available; no granular debt maturity ladder (only current vs long-term split).

---

### Bottom line
FDS is a **cash-generative, low-leverage, investment-grade business facing an earnings-quality problem, not a solvency problem**. The balance sheet survives a 20% revenue decline with the dividend intact. What does not survive is the buyback — and because buybacks have been papering over a 10.6% net income decline, the equity's downside is concentrated in the capital-return line and in a goodwill impairment, not in the debt stack. Monitor: organic revenue growth and margin trajectory, the $499M refinancing terms, and any distribution cut.
