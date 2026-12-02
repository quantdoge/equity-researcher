# Short Analyst

- Symbol: CBRS
- Elapsed: 110.2s

---
## CBRS (Cerebras Systems) — Forensic Short-Seller Analysis
*Price $118.77 · Market cap $26.9B · IPO 14-May-2026 @ $185 · Down 36% from IPO, 62% from $311 first-day close*

---

### 1. Earnings Quality Assessment: **LOW**

| Metric | FY2024 | FY2025 | Q1'26 | Q2'26 | Q3'26 |
|---|---|---|---|---|---|
| Revenue ($M) | 290.3 | 510.0 | 193.4 | 180.1 | 210.8 |
| GAAP gross margin | 42.3% | 39.0% | 44.6% | **14.2%** | **20.0%** |
| "Core" gross margin | — | — | 47% | 41% | 41% |
| Operating income ($M) | –101.6 | –145.3 | –15.0 | –477.2 | –224.1 |
| Net income ($M) | –481.6 | **+237.8** | –14.0 | –450.5 | –161.2 |
| Operating CF ($M) | +452.0 | –10.1 | +12.3 | –59.8 | –341.4 |

Composite earnings-quality score **19/100**; cash conversion **–4.2%**; FCF conversion **–165%**; Piotroski F **5/9** (fails on operating cash flow, accruals, gross-margin trend, asset turnover).

The defining fact: **FY2025's $237.8M "profit" is entirely non-operating.** Operating loss was –$145.3M; the swing came from a ~$383M fair-value gain in Q2'25 (G42 warrant), which itself reversed a ~$380M fair-value *loss* in FY2024. Net income has now swung ±$380M twice on a related-party instrument. The equity story on GAAP earnings is an accounting artifact, not a business result.

---

### 2. Key Red Flags Found

1. **The "core gross margin" is the single largest issue.** Q3'26 GAAP GM 20.0% vs. "core" 41.0% — a ~21-point, ~$53M gap. The add-backs are depreciation on Cerebras hardware deployed in its *own* cloud, plus SBC. Q3'26 D&A was $40.2M (19% of revenue) and rising steeply ($18.2M → $24.4M → $40.2M across Q1–Q3'26). The bull case is that cloud/inference is the growth engine (GAAP cloud revenue +265% YoY) — yet the margin on that business is measured excluding its largest cost. A bull case that depends on a metric excluding the cost of the growth segment is a fragile bull case.
2. **Growth is decelerating hard while guidance accelerates.** YoY revenue growth: **110% → 94% → 74% → 55%** (Q4'25 through Q3'26). Q2'26 revenue fell *sequentially*. Against this, the CEO says he expects to **triple revenue in 2027**, and consensus (9 analysts) models $3.06B in 2027 (+221%) and **$7.47B in 2028** — 10x in three years off a $756M TTM base.
3. **DSO more than doubled in six months.** Receivables: $96.8M → $164.1M → $252.8M. DSO ~46 → 83 → **109 days** while quarterly revenue grew only 9%. Inventory up 4.5x QoQ ($32.7M → $146.1M; inventory days 19 → 79). Working capital is absorbing cash far faster than sales — change in WC was **–$432M** in Q3'26 alone.
4. **The 2024 AR blow-out was worse and largely unremarked:** AR +2,126% vs. revenue +269% (DSO ~189 days), driven by UAE concentration, then reversed (–51%) in 2025.
5. **Revenue recognized on delivery to a storage facility.** The Q3'26 10-Q exhibit (MBZUAI PO Amendment No. 1) states title, risk of loss and control transfer "upon delivery to the Delivery Location," a **[redacted] storage facility**, "notwithstanding any installation/acceptance requirement," and that the cluster is "not intended to be deployed, operated or otherwise used… in the United States" nor supplied into the UAE. Systems recognised into revenue while sitting in storage, with an undisclosed end-destination, is a genuine timing and export-control flag.
6. **Capex is now ~$2B annualised** ($132M → $417M → $497M across Q1–Q3'26) against a $1.03B TTM capex and Q3 FCF of **–$839M**. The model converts capital into COGS; margins compress as the fleet ages.
7. **Stock-based compensation of $557.7M TTM = 74% of revenue** (Q2'26 alone: $377M). Reported "core" results exclude it. Share count went 215.2M → 238.9M.

---

### 3. Beneish M-Score and Accruals Analysis

- **M-Score: 5.374** ("HIGH RISK — likely manipulator") — but I do **not** accept that reading at face value. The score is driven almost entirely by **AQI = 18.276**, a mathematical artifact: FY2024 had essentially no non-PPE non-current assets (0.2% of total assets), so the ratio explodes when the FY2025 balance sheet added $1.2B of assets. Excluding AQI, M ≈ **–2.0**, i.e. the *softer* warning band, not the manipulation band. The residual drivers are **SGI 1.757** (Beneish mechanically penalises fast growth) and **TATA 0.1066**.
- **Accruals ratio 0.1066** (threshold 0.05) — a legitimate warning, but the accrual is the non-operating warrant gain, not aggressive revenue recognition. Accruals-to-revenue 0.486.
- **GMI 1.083** confirms gross margin deterioration.

**Net read:** the models flag real earnings-quality problems, but the *fraud* hypothesis is weaker than the *poor-quality / aggressive-non-GAAP* hypothesis. My concern is disclosure architecture, not fictitious revenue.

---

### 4. Competitive Threat Assessment: **Severe**

- NVIDIA's annual cadence and CUDA lock-in remain the default; Cerebras must win on inference economics, where its own GAAP gross margin (14–20%) is currently *worse* than merchant-GPU alternatives.
- Customer concentration is extreme and structural: G42 = 87% of 2024 revenue; two UAE entities = 86% of 2025; **two customers = 72% of Q3'26 revenue**. G42 is simultaneously customer *and* warrantholder (2026 G42 Warrant exercised in full April 2026) — related-party revenue from an Abu Dhabi sovereign-linked entity.
- **RPO of $26.1B looks like an asset but is mostly optionality**: only 33% (~$8.6B) is expected within 24 months, up from 22% — the average contract life is long-dated and back-loaded, and RPO on multi-year capacity commitments is among the first things to be renegotiated or cancelled in an AI capex digestion.
- **Disclosed OpenAI capacity-delivery delays** carry service-credit and partial-termination risk. Execution is already slipping on the flagship contract.

---

### 5. Management Red Flags

- **25 Form 4 filings in seven months**, heavily clustered post-lockup (five same-day on 20-Nov-2026; three on 30-Sep; three on 26-Aug). The 18-Nov Feldman filing is described as tax-withholding on RSU vesting — but the **8-Sep-2026 sale of 37,441 shares for ~$7.88M at ~$210** looks like open-market disposition into strength, at 1.8x today's price. *(Feed does not resolve direction on all 25 filings; treat the aggregate as suggestive, not proven.)*
- **Aggressive metric reframing:** introducing "core revenue" (excludes pass-through) *and* "core gross margin" *and* "core operating" in the first public year, immediately after GAAP gross margin halved. Pass-through revenue was reportedly stripped out, yet it carries real cash and scale.
- The MBZUAI contract's redacted destination and storage-facility title transfer is a governance question management should be asked directly.
- No auditor-change or restatement flags found; no evidence of outright fraud.

---

### 6. Short Thesis Summary — and the Other Side

**Credible bear case (structural, not fraud):** A capital-intensive inference build-out (≈$2B/yr capex) that converts into COGS and structurally caps GAAP gross margin in the high-teens/low-20s; a 72%-concentrated customer base with a related-party anchor; decelerating growth (110%→55%) against a "triple in 2027" promise; DSO and inventory expanding far faster than revenue; and a valuation still at **35.6x TTM revenue** for a company with no GAAP profit and negative FCF.

**The bull case is not weak, and I must say so:**
- The balance sheet is now a fortress: **$7.36B cash & short-term investments** vs. **$1.45B total debt**, $9.16B equity (the FY2025 Altman Z of 0.33 is stale and meaningless post-IPO).
- Q4'26 core revenue guided to **$310–330M** (+39% QoQ) with **core GM 47–49%** — if delivered, the margin compression thesis takes real damage.
- Two new hyperscaler customers were won in Q3'26 and 700 MW of data-centre capacity is under contract — concentration may be genuinely diversifying.
- At consensus 2028 EPS of $5.75, the stock trades at ~21x — not obviously expensive *if* the hockey stick is real.
- Most importantly: **the trade has already paid.** A 62% drawdown from the first-day close (186x sales → 36x) has removed the froth that made this a great short in May. The stock has bounced 45% off its $81.71 November low, on high volume — squeeze conditions.

**Net:** high-conviction *avoid/quality* case, but a poor *entry* for a new short.

---

### 7. Contrarian Rating: **NO EDGE** (downgrade from Short)

The forensic findings are real and I would not own this at any price — earnings quality **Low**, DSO trend and the GAAP/"core" margin gap being the two items most likely to be vindicated. But the short is no longer differentiated: the mispricing has largely corrected, the float is short-heavy, the balance sheet is fortress-grade, and Q3'26 rallied 18% after hours on an in-line print. Asymmetry now favours the other side of a fresh short.

**Would re-rate to SHORT on either trigger:** (a) a re-rating above ~$200 without GAAP gross margin recovering above 30%; (b) Q4'26 evidence that the "core"/GAAP gap widens beyond ~20 points or DSO passes 130 days; (c) any G42/MBZUAI contract renegotiation or export-control action.

**Data gaps to flag:** Form 4 transaction *direction* is not resolvable from the feed (25 filings, direction inferred); SEC.gov and Benzinga pages returned 403; the precise composition of the ~$2.6B non-debt liabilities on the FY2025 balance sheet (likely G42 contract liability/warrant) was not verified in the primary filing.
