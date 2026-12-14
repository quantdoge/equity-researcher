# Short Analyst

- Symbol: UAL
- Elapsed: 127.2s

---
I have sufficient data. Let me flag one thing before the report: the dataset contains clear expense-line reclassifications and quarter-dating inconsistencies, so I've rebuilt key metrics from the audited annual figures and hand-summed quarters rather than trusting the derived fields.

---

# Forensic Short-Seller Analysis — United Airlines Holdings (UAL)

**Price $113.03 | Market cap ~$36.7B | Net debt $25.1B (incl. leases) | EV ~$62B | Beta 1.35**

---

## 1. Earnings Quality Assessment: **MEDIUM (High on integrity, Low on durability)**

Let me be direct, because this is where reflexive bears get embarrassed: **the accounting is clean. I cannot build a fraud case here.** Beneish M-Score of **-2.95** sits far below the -2.22 softer threshold. Total accruals are **-6.64% of assets** (negative = conservative, not aggressive). Piotroski **9/9**. No revenue-recognition games visible.

The problem is *not* that the numbers are fake. The problem is that the *quality of the earnings stream is deteriorating at exactly the moment the market is paying a peak multiple for it*. That's a durability problem, not an integrity problem.

Two adjustments to the headline quality score (60/100):

- **"251% cash conversion" is economically misleading.** That number is a D&A add-back artifact. On a free-cash-flow basis, conversion is **76%** — i.e. for every $1 of net income, UAL has recently been generating ~$0.76 of owner earnings. For a business that must replace a $51.7B aircraft fleet, capex *is* the real cost of doing business.
- **Cash conversion has been flattered by customer float.** Working-capital changes contributed +$1.19B (2025), +$1.90B (2024), +$2.26B (2022) to operating cash flow — 14%, 20% and 37% of OCF respectively. That's the air traffic liability (prepaid tickets) expanding with the business. **That tailwind has now reversed** (see §2).

**Verdict: earnings quality is high-integrity but low-durability. Integrity — no case. Durability — materially impaired.**

---

## 2. Key Red Flags Found

**Flag #1 — Revenue up 15%, operating cash flow DOWN 4%. This is the core forensic finding.**
Hand-summed 2026 nine-month vs 2025 nine-month (the derived tool output is contaminated, so I rebuilt these):

| 9M | Revenue | Net income | Operating CF | Capex | FCF |
|---|---|---|---|---|---|
| 2026 | $50.16B | $2.53B | **$6.87B** | $5.15B | **$1.72B** |
| 2025 | $43.67B | $2.31B | **$7.15B** | $3.98B | **$3.16B** |
| Δ | **+14.8%** | +9.7% | **-3.8%** | +29.4% | **-45.6%** |

Revenue accelerating double digits, net income up modestly, cash flow *falling*. FCF halved. When "follow the cash" produces this divergence, it usually means either the revenue is low-quality (it isn't here) or **the cost of earning it is escalating faster than the P&L admits**. In this case it's the latter: fuel and capex.

**Flag #2 — Net margin compressed despite record revenue.** 9M 2026 net margin **5.05%** vs **5.29%** in 9M 2025. Record top line, deteriorating bottom line. Reported fuel cost in Q3 2026 was ~$4.84B, up sharply YoY, against a company that **does not hedge jet fuel**. That single input consumes ~27% of revenue and is fully exposed. One quarter of fuel at elevated prices cost roughly 7 margin points of pre-tax margin that would otherwise have been earned.

**Flag #3 — Consensus is already breaking down.** FY2026 EPS estimates have been cut from ~$9.52 to ~$8.54 (-10%), essentially all on fuel. Management itself has missed its own cost guidance (reported ~$500M above fuel guidance). That is a guidance-credibility crack, not a modelling error. Note also a **data conflict I could not resolve**: the quarterly revenue/P&L series implies a FY2026 EPS run-rate nearer $10, while all 12–17 covering analysts model ~$7–8.5. I treat the consensus number as the more reliable signal, but I flag the discrepancy rather than paper over it.

**Flag #4 — Receivables +10.5% vs revenue +3.5% (FY2025).** Technically a channel-stuffing signal and it fired in both 2025 and 2024. **I discount it heavily**: receivables are only $2.39B, or 4% of revenue — this is credit-card settlement timing at an airline, not a working-capital fraud vector. Flagged for completeness, not weighted.

**Flag #5 — Depreciation lives (DEPI 1.097).** D&A/PPE fell from 6.27% to 5.68% in FY2025 even as capex ran $5.9B. D&A is only **4.6% of revenue** while the fleet asset base compounds. This is a mild, industry-standard earnings lever (~$100–200M of possible overstatement), not a thesis pillar — but it is the one accounting item I'd watch.

**Flag #6 — Balance-sheet distress signals.**
- **Altman Z = 1.16 (distress zone).** The tool's standard critique is that book equity understates x4. I re-ran it on market equity ($36.7B): **Z = 1.24 — still deep in distress territory.** This survives the obvious rebuttal.
- Current ratio **0.65**; negative working capital **-$9.3B**; total liabilities **$61.2B = 80% of assets**.
- Book equity is thin: **$15.3B against $76.4B of assets (~5x asset leverage)**. A 5% asset writedown wipes out 25% of book equity.
- **Goodwill of $7.18B = 47% of book equity.** Any sustained underperformance in the international franchise puts an impairment test in play against a very thin equity base.

**Flag #7 — Data artifacts I deliberately excluded (so you know the bear case isn't built on them).** The dataset shows cost-of-revenue collapsing from $37.6B (FY24) to $21.2B (FY25), and Q1-2026 SG&A of $7.88B vs $0.63B in Q3-2026. These are expense-line reclassifications, not real. Consequences: the "gross margin" jump to 64%, the F-score's gross-margin component (F8), the "inventory days rising 15.2→26.8" signal (inventory is flat at $1.56B — pure COGS-denominator artifact), and the Beneish GMI of 0.531 are **all invalid**. I re-ran Beneish neutralizing GMI to 1.0: **M-score ≈ -2.70, still low risk.** The clean-accounting conclusion holds.

---

## 3. Beneish M-Score and Accruals Analysis

**M-Score -2.947** (threshold -1.78) → **Low manipulation risk**, robust to artifact adjustment (≈-2.70).

| Index | Value | Read |
|---|---|---|
| DSRI | 1.068 | Mild — receivables outgrew revenue, immaterial at 4% of sales |
| GMI | 0.531 | **Artifact — discard** |
| AQI | 0.901 | Asset quality stable |
| SGI | 1.035 | Modest growth, no pressure signal |
| DEPI | 1.097 | Mild useful-life lengthening — watch item |
| SGAI | 0.913 | Artifact (SG&A shifted to COGS) |
| LVGI | 0.965 | Leverage modestly improved (true: debt $33.6B→$31.0B) |
| TATA | -0.066 | **Negative total accruals — conservative accounting** |

**Accruals: -6.64% of assets** (2025), -8.50% (2024), -6.04% (2023), -7.91% (2022). Consistently negative across four years. This is the profile of a company that *understates* rather than overstates earnings. There is no accrual-quality short here — full stop.

---

## 4. Competitive Threat Assessment

Airlines have no durable moat in the classical sense: commodity product, zero switching costs, unionised ~30% labour cost base, brutal operating leverage. That's true of UAL and of every peer. What matters is *relative* positioning:

**Genuine strengths (I have to concede these):**
- **MileagePlus is a real, capital-light, high-margin asset** — arguably the most underappreciated thing in the equity story, and it was strong enough to be pledged as loan collateral in 2020. If the Chase co-brand is repriced upward, real value crystallises.
- **Domestic oligopoly discipline.** Four carriers hold ~80% of US capacity, and the ULCC retrenchment (Spirit) has *removed* price competition rather than added it. This is a structural tailwind the bears keep missing.
- Premium/international mix and Polaris have driven unit revenue up double digits — that is genuine commercial execution, not a cyclical gift.

**Erosion vectors:**
- **Pacific capacity.** Restored Chinese-carrier rights are a real overcapacity risk on UAL's most distinctive international franchise — and this is precisely the segment supporting the goodwill balance.
- **Gulf carriers** (EK, QR) compete in premium international with structurally lower cost bases and better hard product.
- **Commoditised basic economy** has hollowed out the back of the cabin; differentiation is confined to the front.
- **No fuel hedge** means UAL's cost base is more volatile than Delta's or American's, and it cannot pass through fast enough — pricing power in domestic economy is ~zero.

**Net: the moat is narrower than the premium-brand narrative implies, but it is not eroding — it is largely stable. Not a short catalyst.**

---

## 5. Management Red Flags

- **No fraud, governance, auditor, or related-party issues identified.** Scott Kirby has delivered operationally; the strategy is coherent and executed.
- **Guidance credibility (moderate):** repeated fuel-cost overruns vs own guidance (~$500M in a quarter). Externally caused, but it is a pattern.
- **Insider activity (unverified — flagged, not weighted):** **30 Form 4 filings in ~9 months**, heavily clustered at $100–116 in Jul–Nov 2026 (five separate filings on a single day, 10 Nov 2026). The clustering at highs *looks* like distribution, but Form 4 metadata does not disclose transaction direction, and this pattern is equally consistent with routine RSU vesting and option exercises. **Treat as an unverified signal — I will not build weight on it.** No open-market buying of note either.
- **Capital allocation (mild criticism):** $637M of buybacks in FY2025 at ~$80–100/share, executed while carrying junk-rated debt and a multi-decade aircraft orderbook. Buybacks have correctly been scaled back to near-zero in 2026. Not egregious, but buying equity at cycle-peak prices with borrowed money is the airline industry's signature value-destruction habit — and UAL issued that same equity at ~$30–40 in 2020.

---

## 6. Short Thesis Summary

**Is there a credible bear case? Yes — but it is a cyclical/valuation/leverage bear case, NOT a forensic one.** The bear thesis:

1. **Peak-cycle earnings at a peak multiple.** EV/EBITDA of **7.4–8.2x** vs a legacy-carrier historical band of 4–6x. At $113 you pay **11.1x trailing EPS** and **~13x revised forward
