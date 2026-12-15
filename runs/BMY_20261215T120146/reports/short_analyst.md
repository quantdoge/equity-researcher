# Short Analyst

- Symbol: BMY
- Elapsed: 87.2s

---
## BMY — Forensic Short-Seller Analysis
*Bristol-Myers Squibb | Price $54.87 | Mkt Cap ~$112B | Net Debt $35.2B | Data through Q3 2026 (10-Q filed 2026-10-29)*

---

### 1. Earnings Quality Assessment — **HIGH** (not fraudulent)

I went in looking for a Hindenburg-style short and could not build one. The cash-flow forensics are genuinely clean:

| Metric | FY2025 | FY2024 | FY2023 | FY2022 |
|---|---|---|---|---|
| Accruals ratio | **-7.9%** | -26.1% | -6.1% | -7.0% |
| Cash conversion (OCF/NI) | **2.01x** | nm (loss) | 1.73x | 2.06x |
| FCF conversion (FCF/NI) | **1.82x** | nm | 1.58x | 1.89x |
| Beneish M-Score | **-2.73** | — | — | — |
| Piotroski F-Score | **8 / 9** | — | — | — |

Negative accruals in every year of the sample, operating cash flow persistently *exceeding* net income, and an M-Score 0.95 below the soft warning threshold. There is no revenue-recognition fraud signal, no restatement, EY remains auditor, and the Q3-26 §302 certification discloses no material weakness. **This is not an accounting-fraud short.**

The one conflicting output: the composite earnings-quality tool scored **50/100** despite those ratios. I flag that as a tool artefact (likely peer-relative scoring), not a finding — the raw ratios are unambiguous.

### 2. Key Red Flags Found

**(a) Serial "one-time" charges — a $30B+ GAAP-to-adjusted gap.**
- FY2025 GAAP EPS $3.45 vs. consensus-adjusted $6.11 → **$2.66/sh (~$5.4B) of "one-off" items in a single year.**
- Cumulative GAAP net income 2020–2025 = **$10.4B on $276.6B of revenue (3.8% net margin)**. A company that earns ~20% adjusted margins earns 3.8% GAAP over six years.
- Critically, the excluded intangible amortization is a *real* cost: those intangibles generate much of the revenue that remains in "adjusted" EPS. Adjusted EPS systematically prices revenue without its cost basis.

**(b) $24.6B of intangible/goodwill evaporation — an admission of overpayment.**
Goodwill + intangibles: $63.3B (2021) → $48.7B (2023) → $45.4B (2024) → **$38.7B (Q3-26)**. Roughly $19B was outright impairment (2024 alone: D&A $9.6B, net loss -$8.9B). This is the Celgene/Karuna/RayzeBio price tag being marked to reality.

**(c) Negative tangible book value.** Equity $23.4B less goodwill/intangibles $38.7B = **-$15.3B**. Total debt $44.8B vs. equity $23.4B = **1.9x debt/equity**; net debt/EBITDA 2.3x. Altman Z = **1.44 ("Distress")**; even re-running it with market cap for X4 (1.57) only moves it to 1.79 — still grey-zone. Leverage is structural, not a data artefact.

**(d) A receivables anomaly I cannot fully explain.** DSO ran 110–124 days (YE2022–YE2025), then stepped down to **~75 days by Q3-26** — a ~$3.9B AR release into cash in nine months, while *total* current assets were flat (the balance migrated into other current assets and cash). This inflates reported 2026 cash flow. LTM OCF $10.65B / FCF $9.29B should be read as **partly working-capital-driven, not run-rate**. Normalized FCF is closer to $7–8B, which pushes EV/FCF from ~16x to **~19–20x**.

**(e) Gross margin erosion.** 78.6% (2021) → 78.0% (2022) → 76.2% (2023) → 71.1% (2024/25) → 70.1% LTM. A 700bp decline in pricing power/mix in four years.

**(f) Inventory:** healthy. Inventory days 84 → 91 → 67 → 70 — stable-to-falling, no demand-weakness signal. Credit where due.

### 3. Beneish M-Score and Accruals Detail

```
M-Score: -2.733  (threshold >-1.78 = manipulation risk; >-2.22 = warning)  → LOW RISK
  DSRI 1.009 (no AR inflation) | GMI 1.000 (flat GM) | AQI 0.973
  SGI  0.998 (revenue flat)    | DEPI 1.751 (slower depreciation) | LVGI 0.965
  TATA -0.0789 (negative accruals — conservative)
```
The DSRI of 1.009 is the key exoneration: receivables are *not* growing faster than revenue at the annual level. The 2023 flag (AR +9.5% vs revenue -2.5%) did not persist. **Verdict: no manipulation evidence.**

### 4. Competitive Threat Assessment — this is where the bear case actually lives

- **Eliquis (est. ~$16–17B WW, ~33% of revenue).** Currently *growing 20–25%* despite the IRA maximum fair price of **$231 vs. $521 list** (effective Jan 1 2026) — because prior Part D rebates were already deep and volume is rising. The real cliff is **April 1, 2028**, the settlement-gated earliest US generic entry. That is a ~$12B US revenue hole with multiple ANDA filers and near-total substitutability.
- **Consensus already models it:** revenue $50.2B (2026E) → $48.8B (2027E, -2.9%) → **$40.3B (2028E, -17.3%)** → $37.3B (2029E) → $37.2B (2030E). Adjusted EPS $6.45 → $5.25 → $4.83 → $4.94.
- **The 2028 EPS estimate carries a $4.12–$6.78 range across just 9 analysts.** Maximum dispersion at the moment of maximum uncertainty — and sell-side dispersion at a cliff edge historically resolves *down*.
- **Cobenfy is the crack in the bridge.** The $14B Karuna acquisition's lead asset did **~$155M in year one vs. ~$300M analyst expectations**, and has hit "another delay" for a key indication. The designated Eliquis replacement is running at half-speed.
- **Offsetting positives (stated fairly):** Opdivo Qvantig driving a +12% "Growth Portfolio" to $7.7B; Q3-26 revenue **+7%**, guidance *raised* to $49.75–50.25B; revenue growth is **accelerating** (+1.3% → +2.6% → +5.7% → +6.9% YoY across the last four quarters). This is not a deteriorating business *today*.

### 5. Management Red Flags

| Flag | Evidence |
|---|---|
| Capital misallocation | $13.2B of buybacks in 2022–23 at ~$70–75; **zero repurchases since**, stock $54.87. Debt rose $40.7B→$51.2B to fund M&A while equity shrank. |
| Dilution resumed | Diluted shares 2,037M (2024) → **2,053M (Q3-26)**; SBC $553M/yr. |
| Insider behaviour | **Zero open-market insider purchases** in 12 months; ~$2.5M sold. CMO Massacesi sold 6,249 sh at **$64.57 on 9-Sep-26 with no 10b5-1 plan** — discretionary, near the highs. |
| Offset (in management's favour) | CEO Boerner: **no open-market sales as CEO in 12 months.** No auditor change, no restatement, no related-party abuse. |

### 6. Short Thesis Summary — credible, but pre-priced and badly dated

**The bear case:** BMY is a melting ice cube trading at a *not-actually-cheap* ~9.7x EV/EBITDA and ~16x LTM EV/FCF (~19–20x on normalized FCF) for a business where consensus itself forecasts **-26% revenue between 2026 and 2030**. The 2028 Eliquis cliff is fixed by court settlement — an unusually knowable catalyst. If gross margin compresses 300bp on the smaller 2028 base and SG&A/R&D fail to flex (they never do in pharma), 2028 EPS lands at **~$3.65 vs. the $5.25 consensus**, implying ~$37–40/share, **-25% to -33%**. A 4.6% dividend absorbs >50% of LTM FCF, so there is no buyback cushion and no balance-sheet capacity to acquire their way out at scale.

**Why I won't underwrite it:** the multiple already embeds much of this; the catalyst is 16 months out with a 4.6% dividend plus borrow as negative carry (~11% hurdle just to break even); near-term fundamentals are *improving* (guidance raise, +7% Q3, accelerating growth); and the stock has already de-rated from ~$66 in September 2026 to $54.87. The bear case requires you to be right on both the cliff *and* the margin path *and* to pay carry for a year and a half. Also note BMY is already the smallest of the big-pharma peer set ($112B vs. MRK $343B, ABBV $507B, JNJ $625B, LLY $1.28T) — the sector-relative discount is applied. *(Peer P/E multiples were not available from my toolset — an acknowledged gap.)*

**The bull case is stronger than most bears admit:** negative accruals four years running, 2x cash conversion, F-Score 8, Beneish clean, Eliquis growing 20–25% *into* the IRA price cut, and the 2024 big-bath write-down has already cleansed GAAP earnings (FY2025 D&A fell $9.6B→$4.0B, so GAAP EPS is converging on adjusted, not diverging).

### 7. Contrarian Rating: **NO EDGE**
*(lean toward "Reject Short Thesis" on a 12-month view)*

- **Not a fraud short.** Earnings quality is High; cash is real; no manipulation.
- **A credible value-trap/bear case, but not an actionable one** at $54.87 after a 17% drawdown from the September high.

**What would upgrade this to SHORT:** (1) FY2027 revenue guidance below $47B or 2028 EPS guidance materially below $5.00; (2) gross margin breaking below 66%; (3) any further goodwill impairment or a Cobenfy indication rejection/another delay; (4) LTM FCF ex-working-capital below $7B; (5) the first open-market insider *purchase* failing to appear while discretionary sales continue into strength.
**What would kill the short outright:** a credible large-scale accretive acquisition, milvexian Phase 3 success, or Eliquis erosion proving slower than the 2028 settlement implies (authorized-generic dynamics).
