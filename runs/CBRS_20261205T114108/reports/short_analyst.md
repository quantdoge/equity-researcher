# Short Analyst

- Symbol: CBRS
- Elapsed: 82.6s

---
# Forensic Short-Seller Analysis — Cerebras Systems (CBRS)

**Price $99.56 (11/30/26) · Mkt cap ~$23B · IPO 5/14/26 at $350 open (closed $311) · Down 68% from IPO close**

---

## 1. Earnings Quality Assessment: **LOW** (Fraudulent-Risk flags on revenue recognition)

| Metric | Reading | Verdict |
|---|---|---|
| Composite earnings quality | **19/100** | Poor |
| Cash conversion (FY25) | **–4.2%** (OCF –$10.1M / NI +$237.8M) | Fails outright |
| FCF conversion (FY25) | **–165%** | Fails outright |
| Accruals ratio (FY25) | **+0.1066** | Warning (>0.05) |
| Piotroski F-Score | **5/9** (F2=0, F4=0, F8=0, F9=0) | Average, deteriorating |
| Beneish M-Score | **5.374** (threshold –1.78) | Extreme flag — see §3 caveat |

The headline story — "Cerebras turned profitable in 2025" — is **unsupportable**. FY2025 net income of +$237.8M came against an **operating loss of –$145.3M**. Roughly **$383M of the profit came from below the operating line**, and a single quarter (Q2'25) delivered +$309.5M of net income on $103M of revenue — implying ~$367M of non-operating gain. That is almost certainly fair-value remeasurement of **customer warrant liabilities** (the company grants warrants to customers; its own rising valuation creates "income"). Over FY2024–25 these swings (–$380M then +$383M) offset almost perfectly: combined net income –$243.8M vs combined operating income –$246.9M. **Ten consecutive quarters of non-operating noise, zero quarters of GAAP operating profit until Q3'26's "core" construct.**

The tell is that the same warrants, once they vest as customers buy, become a **real COGS expense** — $44.3M in Q2'26, or **24.6% of revenue**. So the company books a fair-value *gain* below the line when warrants are issued, then books the actual economic cost of the inducement in COGS, then **excludes that cost from "core."** This is a double-flattering loop.

## 2. Key Red Flags Found

**Red flag #1 — GAAP gross margin has collapsed to 14–20%.**
42.3% (FY24) → 39.0% (FY25) → 44.6% (Q1'26) → **14.2% (Q2'26)** → **20.0% (Q3'26)**. Management reports "core" gross margin of 41% by excluding $44.3M/qtr of customer-warrant amortisation **plus data-center pass-through revenues and costs**. A ~2,700bp non-GAAP spread on the gross line is not an adjustment, it's a different company. Even the adjusted figure is contracting (47% → 40.6% core, –590bps sequential) while management simultaneously guides to "**>60% core gross margin**."

**Red flag #2 — Customer concentration at 72% from two counterparties.**
Q3'26: **MBZUAI 38%, OpenAI 34%, G42 7%**. G42 — a Cerebras *investor* — was **87% of H1'24 revenue**, falling to 24% in 2025. An investor-as-customer at 87% of revenue is a textbook related-party revenue-quality problem. Today's bookends are a UAE state university and **OpenAI, a cash-burning private entity whose ability to fund multi-billion-dollar compute purchases depends on perpetual fundraising**. Should OpenAI's funding tighten, ~34% of revenue is impaired.

**Red flag #3 — Revenue recognised on hardware delivered to a "storage facility."**
The Q3'26 10-Q exhibit (Amendment No. 1 to the MBZUAI PO, signed 9/18/26) is the most alarming disclosure in the file:
> "the Delivery Location shall be the **storage facility** located at [***]. Upon delivery to the Delivery Location, **ownership, title, risk of loss and control** of the Training+Inference Cluster shall transfer to MBZUAI, **notwithstanding any installation/acceptance requirement**."

The same document states the cluster is "**not intended to be deployed, operated or otherwise used by MBZUAI in the United States**" and "**not intended to be supplied... or made available for use... in the United Arab Emirates**." Hardware sold to a UAE entity, parked in an undisclosed third-country storage facility, with title transferring prior to installation or acceptance, and dual jurisdiction carve-outs. **This structure exists to accelerate revenue recognition and/or route around export controls.** The amendment also *reduces the number of systems* for unchanged contract value ("the number of Inference Systems shall decrease to account for the higher cost").

**Red flag #4 — Depreciation is understated; the model's economics are worse than reported.**
FY25 PPE net jumped $79.7M → $686.3M (+$607M) against D&A of just **$34.5M**. That is ~**9% of average PPE, implying an ~11-year life** on AI compute. Beneish's **DEPI of 2.644** independently confirms the depreciation rate *more than halved* — the single most informative component of the score. Re-running at a 5-year life adds ~$43–103M of annual D&A, cutting FY25 gross margin from 39% to an estimated **19–31%**. Importantly, **Q2'26's 14.2% GAAP margin is what this looks like when the build actually starts depreciating through COGS** — the 39% was the high-water mark, not the run-rate.

**Red flag #5 — Growth is decelerating sharply, and Q2'26 revenue fell sequentially.**
YoY: Q4'25 **110.3%** → Q1'26 **94.4%** → Q2'26 **74.3%** → Q3'26 **55.3%**. Absolute revenue declined $193.4M → $180.1M in Q2'26. *(Note: the vendor tool labels this "stable" — I disagree; measured from the Q4'25 peak it is three consecutive quarters of deceleration, roughly halving.)*

**Red flag #6 — The only year of positive operating cash flow was funded by customer prepayments.**
FY24 OCF of **+$452.0M** arrived alongside a **–$481.6M net loss**, driven entirely by **+$443.5M of working-capital inflow** — i.e., G42/customer prepayments. FY25 reversed it: OCF **–$10.1M**, FCF **–$392.8M** (capex $382.7M). LTM operating income is **–$750.2M on $755.8M of revenue (–99% margin)**.

**Red flag #7 — Negative book equity and distress-zone solvency.**
FY25 equity **–$578.7M**; liabilities $2,904.7M vs assets $2,326.3M; Altman Z **0.327 (Distress)**. Most of the liability stack is non-debt (~$2.64B, the customer-warrant/G42 convertible structure) and the IPO repaired the balance sheet, so **I weight this lower than the raw score implies** — but a company that needed IPO proceeds to reach positive equity is not a fortress.

**Red flag #8 — Insider filings cluster immediately after lock-up expiry.**
**25 Form 4s in ~100 days** (8/26/26–12/3/26), including **five on 11/20/26** — days after the ~180-day lock-up from the 5/14/26 IPO lapsed (~11/10/26) — plus clusters on 9/8 (3), 9/30 (4), and 12/1–12/3. **Caveat: the feed returns filing metadata only, not buy/sell direction**, so I cannot assert net selling. But the timing pattern is unambiguously consistent with coordinated distribution.

## 3. Beneish M-Score and Accruals Analysis

**M-Score 5.374** vs. –1.78 threshold. I do **not** present this as proof of manipulation — it is mechanically inflated: SGI 1.757 (76% sales growth), AQI 18.276 and DEPI 2.644 all blow out for any capex-heavy hypergrowth company, and Beneish was calibrated on mature firms. The informative components are:

- **TATA 0.1066** — total accruals to assets. Genuine flag: ~$230M of accruals, though distorted by non-cash warrant/FV gains.
- **DEPI 2.644** — depreciation rate more than halved. **A legitimate, confirmed red flag** independent of growth.
- **GMI 1.083** — gross margin index deteriorating.
- **DSRI 0.28** — *offsetting*. Receivables fell 50.9% while revenue grew 75.7%; DSO went from an alarming **189 days (FY24)** back to **53 days (FY25)**. The FY24 AR spike (AR +2,126% vs revenue +269%) **was collected**. I give credit here — this is the one major red flag that resolved favourably.
- **Inventory days 380 → 75** — violent compression, consistent with either genuine demand pull or a write-down/mix shift toward cloud (compute sitting in depreciating PPE rather than as COGS).

**Verdict:** accruals are high and cash conversion is catastrophic, but the cause is identifiable and largely non-cash (warrant revaluation + a capex super-cycle), not classic revenue fabrication. The exception is the MBZUAI storage-facility structure, which *is* a potential revenue-timing issue.

## 4. Competitive Threat Assessment

The moat is **narrower than the narrative**:
- Nvidia's CUDA moat is weak in *inference-as-a-service* (customers buy tokens, not a programming model) — this is Cerebras's real opening.
- But inference is precisely where commoditisation is fastest. AMD, Google TPU, AWS Trainium/Inferentia, and every hyperscaler's custom silicon are converging on it with vastly larger capex. Cerebras's $383M of FY25 capex is **rounding error** against hyperscaler spend.
- Wafer-scale means single-source manufacturing, no HBM supply chain, and a hard capacity ceiling. It is a real engineering advantage with **structural scaling limits**.
- The gross-margin collapse (42% → 14%) is the most direct evidence of **pricing power loss** — and the customer-warrant mechanism (paying customers in equity to buy) is what a company does when it lacks pricing power.

## 5. Management Red Flags

1. **Overly promotional language vs. delivery**: ">60% core gross margin" target while core margin contracts 590bps sequentially and GAAP margin sits at 14–20%. Dual revenue figures (GAAP $180.1M vs "core" $209.9M in the same quarter — **adjusted revenue exceeds GAAP revenue**, meaning the adjustment reverses what is economically a price discount).
2. **Heavy reliance on non-GAAP**: three separate exclusions (warrant amortisation, SBC, data-center pass-through) at 25%+ of revenue.
3. **The "backlog" is not underwritable**: $26.1B of RPO vs $756M LTM revenue (34x), of which only **33% is scheduled to convert within two years**.
4. Post-lock-up Form 4 clustering (§2.8).
5. No auditor change or goodwill/intangibles found (goodwill = $0) — **no evidence of a fraud-style accounting cover-up**.

## 6. Short Thesis Summary

**There is a credible bear case, but not a Hindenburg-style fraud case.**

The thesis: *Cerebras is a genuinely innovative inference franchise wrapped in an earnings presentation that materially misrepresents its unit economics, dependent on two related-party-adjacent counterparties, with revenue-recognition practices that warrant explicit scrutiny, trading at ~30x LTM GAAP revenue and ~24x FY26 "core" guidance for a business running a –99% GAAP operating margin.*

**The other side — and it is strong:**
- **Core revenue growth of +103% YoY** (Q2'26 $209.9M; Q3'26 core $231M) with **FY26 core guidance raised twice, to $940–960M**.
- **First core profit reported in Q3'26**, and Q2'26 core revenue beat its own 8-K guide.
- $26.1B RPO is a real, contracted pipeline even if long-dated.
- Management guides **~3x 2027 revenue** (consensus $3.06B) against a genuine, defensible latency advantage in the fastest-growing segment of AI compute.
- **The stock is already down 68% from its IPO close.** At ~8x 2027 consensus revenue, the market is no longer pricing perfection — it is pricing ~$3B of 2027 revenue, which is exactly the debated variable.

**Downside math:** if 2027 revenue lands at $2.0B rather than $3.06B, at 8x that's ~$16B — roughly **–30%**. Upside squeeze risk is **+50%+** (the stock traded at $311 six months ago; +11% on 11/13 and +19% in two sessions on 11/22–11/23). Beta 1.85, high borrow cost, recent IPO, and no short-interest data available. **The clean expression is a short into strength — above ~$130 — not at $99 after a 68% drawdown.**

## 7. Contrarian Rating: **SHORT** (not Strong Short)

**Earnings quality: Low.** Headline profitability is a non-cash warrant-revaluation artefact; cash conversion is negative; GAAP gross margin has collapsed from 42% to 14–20%; depreciation appears materially understated (DEPI 2.644); revenue depends 72% on two counterparties, one of them a loss-making private company and the other party to a storage-facility revenue-recognition structure with dual jurisdiction carve-outs.

**Rating rationale:** the forensic case against the *numbers* is strong and specific — this is a quality-of-earnings and multiple-compression short with a 30–50% downside path, **not** a solvency or fraud short. I downgrade from "Strong Short" on three honest grounds: (1) 68% of the de-rating has already occurred, (2) the "core" disclosures are public and therefore substantially priced, and (3) the underlying inference technology advantage is real and revenue is genuinely compounding at ~100% on a core basis.

**Invalidation triggers:** sustained GAAP gross margin recovery above ~30%; concentration falling below 40% for the top two customers; evidence that the MBZUAI cluster was deployed and operating; or D&A normalising to a defensible asset life *without* margin collapse.

**Data gaps disclosed:** Form 4 transaction direction unavailable; short interest and borrow cost unavailable; auditor identity not retrieved; Q3'26 D&A reported as zero (EBITDA = EBIT) and the debt lines are internally inconsistent with reported total debt; FY22–25 weighted shares are identical at 215,228,541, making the reported historical EPS series unreliable.
