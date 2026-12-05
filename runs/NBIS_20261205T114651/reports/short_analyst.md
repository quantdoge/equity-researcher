# Short Analyst

- Symbol: NBIS
- Elapsed: 109.9s

---
# NBIS (Nebius Group N.V.) — Forensic Short-Seller Analysis

**Price $101.65 | Market cap ~$24.4B (≈$29.8B fully) | Net debt $8.65B | EV ≈ $33B**
**52-wk range $73.52 – $299.86 | −66% from June 2026 high | −11.5% on 4-Dec-26**

---

## 1. Earnings Quality Assessment

### Rating: **LOW quality of reported *earnings* — but NOT fraudulent. High quality of *cash receipts*.**

This is the most important distinction in the entire analysis, and I want to state it up front because it destroys the laziest version of the bear case.

The two forensic tools that detect actual manipulation come back clean or benign:

| Test | Result | Read |
|---|---|---|
| **Accruals ratio (FY25)** | **−0.0243** ("ok") | Cash earnings EXCEED accounting earnings. Negative accruals are the *opposite* of manipulation. |
| **Accruals to revenue** | **−0.571** | Strongly negative. No accrual build. |
| **Piotroski F-Score** | **8/9 (Strong)** | Only miss is leverage (F5). |
| **Beneish M-Score** | **+2.48 ("likely manipulator")** | See below — I believe this **over-fires**. |

**Why I discount the Beneish 2.48.** Of its eight indices, three are benign-to-positive and one is mechanically distorted:

- **GMI 0.761** → gross margin *improving* (index <1). Not a flag.
- **SGAI 0.257** → SG&A collapsing as % of sales. Not a flag.
- **TATA −0.0243** → negative total accruals. Not a flag.
- **SGI 5.79** → sales growth index of 5.8x. Beneish penalises hypergrowth because growth *masks* manipulation in his 1980s-90s sample. It fires on every hypergrowth company mechanically.
- **LVGI 7.574** → leverage index. Real, see §3.
- **AQI 2.883** → massive asset-quality shift into PPE. For a company that spent $4.1B on capex against $530M of revenue, this is arithmetic, not artifice.
- **DEPI 1.451** → **depreciation rate is *slowing*.** This one is genuinely diagnostic. See §4.
- **DSRI 3.321** → **the only Beneish component that is a real, specific red flag.** See §2.

So Beneish flags a growth-and-capex structure, not a fraud. **The honest verdict: LOW-quality *GAAP earnings* (distorted by disposal gains and a depreciation lag), but the cash side of the ledger is genuinely strong.** The problem short-sellers should focus on is not "are they lying about revenue" — it's "what does revenue cost to produce."

---

## 2. Key Red Flags Found

**🚩 FLAG 1 — Cash-flow burn ratio of 5.7:1.** Nine months to 30-Sep-26: revenue **$1,962M**, free cash flow **−$11,200M**. That is **$5.71 of cash burn per $1 of revenue booked**. FY2025 was worse: FCF −$3,681M on $530M revenue (**−6.95x**). Cumulative FCF burn across FY24 + FY25 + 9M26 = **−$15.4B**. No company in history has scaled this capital-intensively at this revenue base.

**🚩 FLAG 2 — Receivables days swinging 45 → 375.** This is the forensic smoking gun and it is *not* an ordinary AR balance:

| Quarter | Revenue | Net receivables | **DSO** |
|---|---|---|---|
| Q3'25 | $146.1M | $237.1M | 148 |
| Q4'25 | $227.7M | $853.7M | 341 |
| Q1'26 | $399.0M | $1,526.1M | 348 |
| Q2'26 | $582.3M | $288.6M | **45** |
| Q3'26 | $980.8M | **$4,039.9M** | **375** |

A GPU cloud bills monthly; true trade DSO is 30–60 days. **DSO has no stable relationship to revenue** — it swings by 8x quarter to quarter. Q3'26 AR of $4.04B is **103% of annualised revenue** and rose **$3.75B in one quarter** on $981M of revenue. Worse, the reported operating cash-flow reconciliation shows accounts receivable as only a **$37.3M** use of cash in the same quarter — the balance-sheet AR move and the cash-flow AR move **do not reconcile**. Either the line contains large unbilled/contract receivables tied to the Microsoft ($17.4B, up to $19.4B) and Meta ($27B) prepayment structures, or it contains non-trade items. Neither is disclosed clearly. **For a company asking investors to underwrite 5x growth, revenue that cannot be tied to a stable billing cycle is unverifiable revenue.** This is my single highest-conviction finding.

**🚩 FLAG 3 — "Profitability" that isn't operational.** FY2025: net income **+$82.5M** on operating income of **−$611.7M** — a **$694M** non-operating gap from disposal gains (Yandex/asset sales). Q1'26: net income **+$621.2M** on operating income of **−$128.0M** — a **$749M** gap. Headlines about NBIS being "profitable" are accounting artifacts of the 2024 restructuring. FCF conversion of net income is **−44.6x**.

**🚩 FLAG 4 — Interest coverage is 0.44x.** Q3'26 EBIT $49.8M vs interest expense $112.5M. **Operating profit does not cover interest.** EBITDA/interest is 3.6x — but EBITDA is inflated precisely by the depreciation lag (Flag 5). Interest expense went from $14.7M (Q3'25) to $112.5M (Q3'26), **+665% YoY**, and Q3 only captured part of the Aug-26 $5.75B convertible and $4.3B debt raises.

**🚩 FLAG 5 — Depreciation is lagging capex, and the 77.6% gross margin is a mirage.** Q3'26 D&A of $354.7M annualises to ~$1.42B against PPE of **$21.5B** — an implied rate of **6.6%**, i.e. ~15-year average life on a fleet dominated by GPUs. Reported solutions put useful lives at 3–10 years. As the **$27B of 2026 capex** (raised from $16–20B) enters service, D&A plus interest will consume gross profit. Today: (D&A $354.7M + interest $112.5M) = **61% of gross profit**; add SG&A and it is **92.6%** of gross profit. Q3's $50.4M operating profit is a knife-edge with ~7% of gross-profit cushion.

**🚩 FLAG 6 — Guidance cut three months after a capital raise, with capex simultaneously increased.** On 12-Nov-26 Nebius cut 2026 revenue to the *low end* of $3.0–3.4B (citing third-party data-centre delays) **while raising 2026 capex to $27B**. Spend more, get less, sooner. That is the classic pattern of a business whose delivery is controlled by third parties (power, shells, colocation) — outside management's hands.

**🚩 FLAG 7 — Dilution is real and serial.** Shares 236.0M (Q4'24) → 298.0M (Q3'26), **+26.3% in seven quarters**, plus $2B of warrants sold to Nvidia, plus $5.75B of convertibles. Q1'26 diluted count 309.0M vs basic 258.3M (+19.6% dilution overhang in one quarter).

**⚠️ FLAG 8 — Insider selling: elevated, but I will not overstate it.** 25 Form 4s between Sept and Dec 2026. CEO Arkady Volozh sold 37,778 Class A shares on 1-Oct-26 at $234.16 ($8.85M), and 821,662 shares on 1-Jul-26. Total insider sales >$19M. **In fairness:** the 1-Oct sale is explicitly "upon vesting of restricted share units" — that is tax-withholding mechanics, not a conviction exit. This is a *modest* yellow flag, not a thesis pillar. I note only that the cadence is heavy and the sales clustered at 2–3x today's price.

---

## 3. Beneish & Accruals Analysis (Detail)

**Accruals:** Clean. FY25 −0.0243, FY24 −0.25, FY23 −0.067, FY22 +0.006. Four consecutive years of negative-or-neutral accruals is a genuinely good record and is hard to fake. **I cannot build a manipulation case on accruals, and I won't try.**

**Leverage (LVGI 7.574) — the real balance-sheet story:**

| | Q2'25 | Q3'26 | Change |
|---|---|---|---|
| Total debt | $1.224B | **$16.072B** | **13.1x** |
| Net debt | **−$455M** (net cash) | **+$8.647B** | **$9.1B swing** |
| Total liabilities | $1.321B | $26.445B | 20x |
| Liabilities / equity | 0.35x | **2.15x** | — |

**Altman Z-Score: 1.096 (Distress).** The tool's book-equity caveat matters here — substituting ~$24.4B market cap for book equity lifts x4 from 0.59 to 0.92 and Z to **≈1.30** (using the $29.8B fully-diluted figure, ≈1.42). Still grey/distress zone. **The counter-argument:** the Aug-26 $5.75B convertible carried a **0.50% coupon** on one tranche. A 0.50% coupon is not the pricing of a distressed credit; it is the pricing of a hot equity story with a fat conversion premium. That is real market validation of solvency — a point I concede to the bulls.

---

## 4. Competitive Threat Assessment

**The moat is rented, not owned.** Nebius rents Nvidia GPUs (it does not design silicon), rents a meaningful portion of its data-centre shells from third parties (the source of the November guidance cut), and resells compute hours. There is no CUDA-equivalent lock-in, no proprietary instruction set, no switching cost for an AI lab that can port a training run to CoreWeave, Lambda, Crusoe, Together, IREN, Oracle, Azure, AWS or GCP.

**Customer concentration is the dominant structural risk.** Two counterparties — Microsoft ($17.4B, up to $19.4B) and Meta ($27B) — represent the overwhelming majority of contracted backlog. These are the two most sophisticated compute buyers on earth. They (a) have vastly superior bargaining power, (b) are actively building competing capacity, and (c) are renting capacity precisely *because* they don't want to own it at the margin. Nebius is a flex-capacity supplier to its two largest customers, not a strategic partner. In every prior infrastructure cycle (hosting, colocation, CDN, transcode), flex suppliers earned commodity returns once supply caught up — and the 2027–28 GPU capacity wave is enormous.

**Gross margin will compress, mechanically.** 77.6% gross margin in Q3'26 is not a pricing-power signal; it is a *depreciation-timing* artifact. Nebius is expensing ~6.6% of PP&E annually while adding $27B/yr of assets. Consensus already models the reckoning: FY2027 net income **−$686M**, first profit only in **FY2028** (+$473M on $25.5B revenue = a **1.9% net margin**). Note what that means — even the *bulls'* model has NBIS earning a 1.9% net margin at $25B of revenue in 2028. That is the commodity-infrastructure outcome, priced in by the sell side already.

**Scepticism about consensus itself.** FY2027E revenue of **$12.26B** implies ~290% growth off FY2026E of $3.15B, from a company that just *cut* 2026 guidance for want of data-centre shells. The estimates staircase ($12.3B → $25.5B → $38.6B → $57.3B by 2030) has no historical precedent in infrastructure and is built on 2–4 analysts per year out. The credibility gap between guidance execution and that curve is the trade.

---

## 5. Management & Governance Red Flags

1. **Identity and history.** NBIS is the renamed **Yandex N.V.** — a Russian-origin, Amsterdam
