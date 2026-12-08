# Short Analyst

- Symbol: SAIL
- Elapsed: 210.3s

---
# SAIL (SailPoint, Inc.) — Forensic Short-Seller Analysis

**Price $23.57 | Mkt cap $13.46B | EV ≈ $13.16B (net cash $304M) | Beta 2.08 | IPO Feb-2025 @ $23**

---

## 1. Earnings Quality Assessment: **LOW** — but *not* fraudulent

This is the most important distinction in the report. SAIL's **reported** earnings quality is poor, but the cause is aggressive *presentation*, not aggressive *accounting*. Accruals are conservative and revenue recognition is ratable and defensible. There is no fraud signature here. Anyone shorting SAIL on a "cooked books" thesis is wrong.

What *is* true: the company is unprofitable on GAAP and the "profitability" shown to investors is a non-GAAP construct of extraordinary size.

| TTM (Q3 FY26–Q2 FY27) | $M |
|---|---|
| Revenue | 1,165.5 |
| GAAP operating income (Q2 FY27) | **(59.0)** |
| GAAP net income (TTM) | **(197.2)** |
| Operating cash flow | 200.6 |
| Free cash flow | 186.8 |
| D&A (mostly acquired-intangible amortization) | 213.0 |
| Stock-based comp (Q3 FY26–Q1 FY27 run-rate) | ~220–240 |

Q2 FY27 in isolation: **Adjusted operating margin +20.3% vs GAAP operating margin −19.1%.** That is a ~39-point gap, roughly **$121M of add-backs per quarter.** Management markets a 20%-margin business that is, on a GAAP basis, a −19%-margin business.

---

## 2. Key Red Flags Found

**① Stock comp exceeds free cash flow.** This is the core finding. TTM FCF $186.8M against TTM SBC of roughly $220–240M → **SBC-adjusted FCF is negative (~−$30M to −$50M).** FY2026 was starker still: SBC $254.8M vs FCF $56.5M. Share count rose 557.5M → 568.1M in three quarters (+1.9%, ~2.5–3%/yr). At a $13.4B cap, that dilution is ~$335M/yr of value transfer — *more than double* reported FCF. The company is not self-funding; it pays employees in paper sold into a 75M-share float. *(Piotroski confirms: F7 no-dilution = 0.)*

**② Revenue deceleration is real and structural.** YoY: 33.1% → 22.8% → 19.8% → 22.7% → 21.6% → **16.8%**. Q2 FY27 is the weakest print in the series. Management explicitly did **not raise FY27 revenue guidance despite beating ARR guidance by $11M**, citing the SaaS mix shift: *"each $5M shift between SaaS and term impacts in-period revenue by approximately $10M."* **The better they sell, the slower revenue grows.** This is a permanent 2x headwind to reported revenue, not a one-quarter timing issue.

**③ Receivables are outrunning revenue.** FY2026 AR +29.6% vs revenue +24.4% (red flag triggered). DSO expanded **91.4 → 104.2 days YoY (+12.8 days)**. Beneish DSRI 1.042. Mild, but consistent with a maturing on-prem maintenance base where collections are slipping.

**④ Goodwill is 96% of equity.** Goodwill + intangibles $6,583.8M against total equity $6,861.6M and total assets $7,583.8M. **Tangible equity: $278M.** Cumulative retained earnings −$375.8M; cumulative losses since FY2023 exceed $1.3B. If ARR growth breaks to high-teens and the multiple compresses, impairment risk is material — and the Entro Security acquisition adds more.

**⑤ Gross margin is *not* eroding — I'll give credit where due.** 66.5% (Q2 FY27) vs 67.3% (Q2 FY26); Beneish GMI 1.001. There is no visible pricing-power collapse in the reported numbers. This weakens the classic "moat erosion via margin" bear case.

**⑥ Altman Z-Score of 5.46 is a false comfort.** It reads "Safe" only because x4 uses $6.86B of book equity that is 96% intangibles. Strip goodwill and the score collapses. x1 (working capital/assets) is 0.027 and x3 (EBIT/assets) is −0.040. **Discard this metric for SAIL.**

---

## 3. Beneish M-Score and Accruals Analysis

**M-Score: −2.157 → "MODERATE RISK — possible manipulator"** (above the −2.22 soft threshold, below the −1.78 hard threshold).

I will be blunt: **this signal is largely a mechanical artifact, and I do not endorse it as evidence of manipulation.**

| Index | Value | Read |
|---|---|---|
| SGI | **1.244** | Main driver — 24% revenue growth mechanically inflates the score |
| DSRI | 1.042 | Mild receivables build (real, minor) |
| GMI | 1.001 | Gross margin flat — *no* deterioration |
| AQI | 0.954 | Asset quality improving |
| SGAI | 1.085 | Slight opex inefficiency |
| LVGI | **0.056** | Leverage collapsed — the model perversely scores de-leveraging as risk |
| TATA | **−0.0448** | **Negative total accruals = HIGH quality earnings** |

**Accruals ratio (balance-sheet): −0.0448** — negative, i.e. cash earnings exceed accounting earnings. Signal: "ok." Every year back to FY2023 shows negative accruals (−0.028, −0.019, −0.002). Cash conversion is not the problem. Revenue is recognized ratably on SaaS, deferred revenue is growing with current liabilities ($504M → $633M), and there is no capitalisation abuse.

**Conclusion: the manipulation hypothesis fails.** The two indices that actually detect manipulation (TATA, GMI) are clean. The composite earnings-quality score of **5/100** from the tool is driven by negative net income mechanically breaking the cash-conversion ratio — it is not measuring fraud.

---

## 4. Competitive Threat Assessment: **GENUINE AND SEVERE**

The single most under-appreciated number in the Q2 FY27 release is **dollar-based net revenue retention of 113%.**

- SaaS customer count: **+16%**
- Average ARR per SaaS customer: **+17%** → implies ~36% SaaS ARR growth (matches reported SaaS ARR +36%)
- **Total ARR: only +25%**

The ~11-point gap is the **legacy IdentityIQ on-prem base shrinking.** SailPoint's growth is a treadmill: new SaaS logos must outrun the decay of the franchise that built the company.

Why 113% DBNRR matters: best-in-class identity/security SaaS runs 118–125%. 113% means gross churn plus downgrade is consuming a meaningful share of the base each year — and the predator is well-identified:

- **Microsoft Entra ID Governance at ~$7/user/month, bundled into E5.** This is the Chanos-style structural threat: a hyperscaler selling "good enough" IGA at a marginal price near zero to an installed base that already pays for M365. Every CIO renewal conversation now starts with "why not Entra?"
- **Saviynt** — cloud-native, head-to-head in regulated industries, reportedly a billion-dollar war chest.
- **Okta Identity Governance, CyberArk** — adjacent bundling pressure.
- Management itself concedes *"intense competition in the AI identity governance space... creating market noise."*

The counter-argument, fairly stated: RPO +30%, CRPO +27%, AI-driven ARR >$70M (30%+ of net new ARR), 97% of net new ARR is SaaS, and Entro extends into non-human identity (1,200+ identity types). Displacement is running *both* ways. But the 113% DBNRR says SailPoint is no longer the default.

---

## 5. Management & Governance Red Flags

**① Thoma Bravo owns ~87% of the company.** Public float is **75.34M shares — just 13% of the 568M share count.** This is the dominant structural fact about SAIL. Every sponsor secondary is a supply shock into a tiny float, and monetizing is the entire PE playbook. This is not a governance scandal; it is a permanent overhang that caps the multiple.

**② Systematic insider selling, zero insider buying.** 40 Form 4s between March and December 2026, in tight quarterly clusters (Mar 6: 6 filings; Apr 9: 7; Jul 9: 8; Oct 8: 8; Dec 4: 3). Confirmed discretionary-scale sales into the recent rally:
- **President Matthew Mills** — Form 144 for **240,000 shares (~$5.6M)**, Dec 3 2026
- **CFO Brian Carolan** — Form 144 for **60,000 shares (~$1.4M)**, Dec 3 2026
- **Director James Hagan** — sold 4,205 shares @ **$22.50**, Nov 18 2026

To be fair: much of this is 10b5-1 scheduled and RSU tax withholding — routine. But the **asymmetry is total**. Not one open-market insider purchase. Officers are selling at $22–23 into the exact window when the stock is 19% off its October low.

**③ Promotional framing.** "Adjusted operating margin 20.3%" against a −19.1% GAAP margin; an "AI-driven ARR $800M by FY29" target that is 6.5x the current $70M base, against management's own admission that *"converting this pipeline into closed deals takes time."* Guidance was raised on ARR but **not** on revenue, and Q3 adjusted operating margin is guided **down to 17.7% from 20.3%.** The narrative is running ahead of the P&L.

**④ No auditor change, no related-party disclosure found, no restatement.** Credit where due — I found no accounting integrity failure.

---

## 6. Short Thesis Summary — and the honest other side

### The bear case (credible, but a *valuation* case)
1. **10.7x EV/ARR and 68x EV/TTM FCF for a 16.8%-and-decelerating revenue grower.** Forward 9.5x FY27E ARR.
2. **Rule of 40 = 37.3** (17% growth + 20.3% adj. margin) — *below* 40, yet priced at a multiple usually reserved for 25%+ growers above 40.
3. **SBC > FCF.** The cash flow story is an illusion; the equity is being consumed.
4. **96% of equity is goodwill**, tangible equity $278M.
5. **113% DBNRR** and Microsoft at $7/user/month.
6. **87% sponsor overhang** into a 13% float.
7. Fair value on 7.5x FY27E ARR ≈ **$18.50–19.00** → **~20–22% downside.**

### The bull case — and it is stronger than most shorts admit
- **ARR +25%, SaaS ARR +36%, net new SaaS ARR +34%, RPO +30%, CRPO +27%.** The *leading* indicators are **accelerating**, not decelerating. Revenue deceleration to 16.8% is a ratable-recognition artifact, explicitly quantified by the CFO.
- **Leverage risk has vanished.** Total debt $5.9M, net cash $304M. Interest expense collapsed from $155M (Q4 FY25) to $0.26M/quarter. The classic LBO short thesis — refinancing wall, covenant breach — **is dead.**
- **Negative accruals (−0.045), flat gross margin, no restatement, no auditor issue.** Accounting is conservative.
- **Short interest is 22.29M shares = ~30% of float**, days-to-cover 5.0. This is one of the most crowded shorts in software. And it is already unwinding: shorts fell 25.2M → 22.3M between Oct 15 and Nov 13 while the stock ran $19.75 → ~$23.50.

---

## 7. Contrarian Rating: **NO EDGE**

**There is no forensic short here.** I looked hard for manipulation and found the opposite: negative accruals, conservative ratable revenue recognition, flat gross margins, no auditor churn, no restatements, no related-party self-dealing. The Beneish "moderate risk" flag is a mechanical artifact of SGI and LVGI, and I decline to dress it up as a fraud finding. Intellectually honest forensic work requires saying so.

The bear case that *does* survive is a **valuation-and-dilution** case: 10.7x ARR for sub-40 growth, with SBC exceeding FCF and 96% of book equity in goodwill. That supports ~20% downside to ~$18.50–19.00 — **not enough to justify the risk on the other side of the trade.**

**Why I will not short it here:**
1. **30% of a 75M-share float is already short.** The trade is crowded and consensus. A contrarian's edge comes from being early and alone; this is late and crowded.
2. **Leading indicators are inflecting up, not down.** ARR +25%, SaaS ARR +36%, RPO +30%, guidance raised. Shorting accelerating ARR because GAAP revenue lags is a well-known way to lose money in software.
3. **Squeeze mechanics are live right now.** The stock is +19% off its October low as shorts cover. With a 13% float and a 2.08 beta, a Thoma Bravo secondary announcement or an ARR beat can move this 20% against you in a session. Three separate >10% single-day earnings gaps in 20 months cuts both ways.
4. **The de-leveraging removed the highest-conviction bear pillar.**

**Where I would turn bearish (revisit triggers):**
- **DBNRR breaking below 110%** — the clearest evidence Microsoft/Saviynt are taking the installed base.
- **Total ARR growth below 20%** (vs +25% now) — would confirm the on-prem decay is outrunning SaaS.
- **A Thoma Bravo secondary of >20M shares** into the 75M float — a structural repricing event I would want to be short *into*.
- **SBC-adjusted FCF still negative 12 months from now** while growth decelerates — that combination is the real short.
- Gross margin breaking below 64% (currently 66.5%).

**Net: SAIL is a genuinely good business with genuinely poor earnings presentation, priced at a rich-but-not-absurd multiple, with a structurally broken float and a maximally crowded short. Pass.**

---

### Data caveats (stated honestly)
- **SBC reported as $0 in Q2 FY27** in the feed — almost certainly a data gap, not reality (it was $69.1M in Q1 FY27). My SBC figures use the Q1 FY27 run-rate; if anything this *understates* the bear case.
- **The `total_debt` field ($5.9M) conflicts with LBO history** and with $155M of quarterly interest expense as recently as Q4 FY25. The balance sheet is internally consistent with near-zero debt (total liabilities $722M, mostly deferred revenue), implying the sponsor converted/repaid debt at IPO — but I could not verify this directly. **Treat leverage metrics as unconfirmed.**
- **No clean IGA peer set available** from the sector tool (it returned mega-cap tech, not identity-security comps). My multiple comparison uses Rule-of-40 and ARR-multiple conventions rather than a hard peer table.
- The SEC press-release fetch returned a 403; Q2 FY27 metrics are sourced from the earnings-call summary and are consistent with the filed income statement.
