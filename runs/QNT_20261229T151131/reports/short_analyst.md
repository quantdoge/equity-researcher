# Short Analyst

- Symbol: QNT
- Elapsed: 79.9s

---
I have what I need. One flag resolved itself: the "share repurchase" line was actually tax withholding on vested equity — not a discretionary buyback. Correcting that rather than using it as a smear.

---

# QNT — Quantinuum Inc. | Forensic Short-Seller Analysis
**Price $27.74 (Nov 20, 2026) | Mkt cap ~$7.4B | Net cash ~$1.94B | EV ~$5.4B | Beta 2.08**

## 1. Earnings Quality Assessment — **LOW** (but *not* fraud)

Let me be precise about what this is and isn't. QNT is **not** an accounting-fraud short. Consolidated accruals are *negative*, cash burn is honestly reported, receivables are not outrunning revenue, and there is no auditor churn or related-party larceny visible. The low rating reflects **the absence of an earnings base at all**, plus a P&L rendered unreadable by non-operating marks and noncontrolling-interest allocations.

The reported P&L carries almost no signal:

| Quarter | Revenue | Operating income | Net income | Comment |
|---|---|---|---|---|
| Q4 2025 | $7.02M | **-$396.2M** | **+$67.9M** | Positive NI on a -$396M operating loss — pure non-operating marks |
| Q1 2026 | $5.24M | -$137.7M | -$16.7M | |
| Q2 2026 | $8.00M | **-$555.0M** | -$596.5M | One-time IPO stock comp ($563M opex) |
| Q3 2026 | $9.05M | -$132.8M | -$117.9M | Adjusted EBITDA **-$80.5M** |

FY2025 net income attributable was **-$71.5M**, but the cash flow statement shows consolidated net loss of **-$192.6M**. The $121M gap is losses allocated to noncontrolling interests (the Honeywell / Cambridge Quantum JV structure). Anyone modelling QNT off the "net income" line is modelling a fiction.

**The tool scores are misleading here, and I'll say so explicitly:**
- *Cash conversion 2.241, FCF conversion 3.29, quality score 65/100* — **artifacts**. Both numerators and denominators are negative; the ratios are mathematically meaningless. On a consolidated basis OCF/NI = -160.3/-192.6 = **0.83**, i.e. cash flow roughly tracks the loss. Nothing to see.
- *Altman Z 5.328 "Safe"* — **false comfort**. The score is carried entirely by x4 (book equity/liabilities = 10.68), which is inflated by $1.94B of IPO cash sitting alongside $900M of goodwill. It has no term for cash consumption. A company burning ~$320-425M/yr with a 5-year runway is not "safe" in any operational sense.
- *Beneish M -2.778 "Low risk"* — see §3.

## 2. Key Red Flags

**Flag 1 — The growth narrative is a base-effect illusion.** Q3 2026 revenue +233% YoY is real *as a quarterly comparison*, but it is measured against a Q3 2025 base of $2.72M. The annual picture is the opposite: **FY2025 revenue $30.93M → FY2026 guidance $31-34M = +0.2% to +10%.** Full-year growth is roughly **flat**, for a stock that IPO'd at ~$16B. The `detect_revenue_deceleration` tool returned "accelerating" — **I reject that output.** Q1 2025 was $19.1M, or 62% of the entire prior year in one quarter. That single lump makes every YoY print since unusable. Sequential growth — the honest measure — is +13.2% QoQ. Decent, not 233%.

**Flag 2 — Extreme revenue lumpiness and one-quarter dependence.** Four quarters of FY2025 were $19.1M / $2.1M / $2.7M / $7.0M. That is not a revenue base; it's a handful of system sales. Customer concentration is severe and undisclosed.

**Flag 3 — GAAP gross margin instability.** Q4 2025 GM -13.6%; Q2 2026 GM -28.9%; Q3 2026 GM +64.7%. I initially read this as "revenue being bought," but the company discloses **Adjusted Gross Margin of 74.6%** excluding stock comp and transition costs. Fair disclosure: the negative GAAP quarters are largely comp and one-off distorting items, so **I am not claiming structural gross-margin erosion**. The valid takeaway is that GAAP margins are too volatile to be predictive, which raises estimation risk rather than proving unit-economic failure.

**Flag 4 — Bookings quality.** FY2026 bookings "expected to surpass $120M" against $31-34M of revenue (a ~3.7x book-to-bill). If real, this is the single strongest fact in the bull case. But "bookings" is an **unaudited, management-defined, non-GAAP metric** with no disclosed definition, duration, cancellation rights, or concentration. It is the softest number management hands you, and it is the number the entire 2027 >100% growth target rests on. **This is the crux of the short: the valuation is being underwritten by an unverifiable metric.**

**Flag 5 — AR at 157 days of revenue.** Receivables $13.3M against $30.9M FY2025 revenue. The growth test shows **no** red flag (AR +2.0% vs revenue +34.6%), so this is *not* channel stuffing. But 157 DSO implies slow-paying, likely government/agency counterparties. Cash collection lags reported revenue structurally.

**Flag 6 — Goodwill is 49% of assets.** $900.4M of goodwill/intangibles on $1.845B assets, against $31M of revenue and a market cap that has halved. Impairment risk is high and the market has already voted on the carrying value.

**Flag 7 — Sell-side estimates do not reconcile with GAAP.** Consensus FY2026 EBITDA is **-$18.8M**. Actual adjusted EBITDA loss was **-$80.5M in Q3 alone** (~-$322M annualized). That is a ~17x gap. Either consensus is stale garbage or it excludes essentially all real costs. Either way, **the estimates are unusable and the probability of negative surprise is elevated.**

**Flag 8 — Structural supply overhang.** Honeywell holds ~48% and is spinning off Aerospace; the stock fell 12.6% on Nov 19 explicitly on **post-IPO lock-up anxiety** (volume 4.4M, 3x normal). 266M shares outstanding with a float that is now effectively the whole company means the lock-up is a live, dated catalyst.

## 3. Beneish M-Score & Accruals Analysis

**M-Score -2.778 → mechanically "low risk" (< -2.22).** But the model has **no statistical power for a pre-revenue, negative-earnings, post-IPO company** — four of its eight indices require either positive earnings, receivables turnover stability, or a prior-year baseline that isn't a JV reorganisation. Discard the headline. The *components* still carry information:

| Index | Value | Read |
|---|---|---|
| SGAI | **3.146** | SG&A ratio roughly tripled — IPO/comp explosion. Not manipulation, but a genuine cost-structure break. |
| DEPI | 1.549 | D&A rate falling — asset base growing faster than depreciation (heavy capex, $25.5M/qtr). |
| SGI | 1.346 | Sales growth present, but as shown, lumpy. |
| LVGI | 1.278 | Leverage ratio up (still trivial: $10.5M debt). |
| DSRI | 0.758 | **Good** — receivables *fell* relative to sales. Directly contradicts channel stuffing. |
| TATA | 0.0481 | Total accruals to assets — see below. |

**Accruals — the honest calculation.** The tool's 0.0481 for FY2025 uses *attributable* net income (-$71.5M). On the **consolidated** basis that matches the cash flow statement: (-192.6 - (-160.3)) / $1,458M avg assets = **-0.022**, i.e. **negative accruals**. Reported losses are, if anything, *conservative* relative to cash. **Conclusion: no accrual manipulation. Earnings quality is compromised by absence and opacity, not by aggression.**

## 4. Competitive Threat Assessment

Quantum computing is the rare case where the moat question is genuinely unresolved, and I won't pretend otherwise.

Real advantages: trapped-ion architecture with demonstrated **back-to-back logical-qubit fidelity records**; a full-stack platform (Helios hardware, H2, Nexus, TKET, InQuanto, Quantum Origin QRNG); **DARPA QBI Stage B/C**; four DOE Genesis Mission Phase 1 winners; a **$100M U.S. Department of Commerce Other Transaction award** (Sept 4, 2026) for advanced microelectronics R&D; and wins with a top-5 pharma, GE Vernova, a major hyperscaler, and OCI.

Genuine threats: **price/performance competition from superconducting players (IBM, Google) and other trapped-ion entrants**; hyperscalers commoditising access layers so hardware becomes a rented utility; and the possibility that fault-tolerant scale arrives later than the 2027-2030 window that consensus assumes. A $35M-revenue company with ~700 employees cannot out-spend IBM or Google on a physics race indefinitely.

## 5. Management Red Flags

**Not much — and I'll credit that.** Dr. Rajeeb Hazra is a credible technologist; the guidance cadence has been *upward* (raised FY26 to $31-34M from $28-32M); there is no auditor churn, no restatement, no going-concern language.

Two things I checked and **withdrew**: the cash flow statement showed "$130.8M share repurchase" in Q3 2026 and "$92.0M" in Q2 — buying back stock while burning cash would be a serious capital-allocation red flag. The company discloses the cash decline reflects "**tax withholdings on vested equity**." It is net share settlement, not a discretionary buyback. **Flag resolved, not pursued.**

Outstanding: Form 4 detail returned filing metadata only, with **no transaction direction** — insider buy/sell is a genuine data gap. Separately, **weighted average shares of 36.8M versus ~265M outstanding** means reported EPS (-$0.46) and the -$1.44 consensus are computed on ~14% of the economic share count. Those EPS figures are not comparable to anything.

## 6. Short Thesis Summary

**The bear case is valuation and evidence quality — not fraud, not solvency.**

EV ≈ **$5.4B** ($7.4B cap less $1.94B net cash). Against:
- FY2026E revenue $32.5M → **~167x EV/Sales**
- FY2027E consensus $69M → **~79x EV/Sales**
- A business whose **full-year revenue is roughly flat YoY**, with 62% of the prior year concentrated in one quarter

To justify today's price at a generous mature multiple of 8x sales, QNT needs ~$680M of revenue — **21x current revenue and ~4.5 years of uninterrupted 100% growth**, still without profitability. Even a punchy 40x FY2027E revenue yields $2.76B EV + $1.94B cash = **$17.70/share**; 30x yields **~$14.70**. **Bear target $15-18, ~35-45% downside.** Cash is ~$7.30/share, or 26% of the market cap — you're paying $20.50/share for the enterprise.

**What kills the short:** $1.94B of net cash with no debt and a ~$320-425M/yr burn gives **4-5 years of runway**. There is no financing cliff. Add genuine technical leadership, a $100M federal award, and a 3.7x book-to-bill, and a single fault-tolerance milestone or DARPA Stage C award re-rates this violently. Short interest is only **1.66% of float** — the bear case is *not* crowded, which cuts both ways: little squeeze fuel, but also confirmation that this stock fell on valuation and lock-up supply rather than on a short campaign. And note we are already 67% below the $83.17 July peak and 54% below the $60.38 IPO print — **a large part of my downside is already realised**, so fresh short entries at $27.74 have materially worse risk/reward than the same thesis did at $75.

**Data gaps:** no 2026 balance sheet available (cash from Q3 release, not filings); insider transaction direction unknown; no direct quantum-pure-play peer multiples retrievable (the sector peer list returned AAPL/MSFT/NVDA — useless for this purpose).

## 7. Contrarian Rating: **SHORT** (not Strong Short)

**Short into strength, sized modestly, with a hard stop.** The valuation is indefensible — ~167x forward sales for flat revenue, underwritten by an unaudited bookings metric and sell-side estimates that miss reality by 17x on EBITDA. But this is a **low-quality short**, not a Hindenburg-style fraud short: no accrual manipulation, negative accruals, honest cash reporting, no solvency risk, real technology, and a heavily de-risked price. I would express it as a pair against a profitable quantum-adjacent name rather than naked, and I would not add on a DARPA Stage C or a credible fault-tolerance demonstration — those are the events that break the thesis.

**The bull case is not stupid:** best-in-class trapped-ion fidelity, sovereign backing, $120M+ bookings, >100% growth guided for 2027, and a fortress net-cash balance sheet. If bookings convert and 2027 revenue lands near $69M, the stock can hold a much higher multiple than my model allows. **My edge here is valuation discipline, not a claim that the technology fails.**
