# Short Analyst

- Symbol: NBIS
- Elapsed: 63.1s

---
# NBIS (Nebius Group N.V.) — Forensic Short-Seller Analysis

**Price $93.71 (7-Dec-2026) · Mkt cap $22.5B (profile) / ~$27.9B on 298M diluted sh. · Net debt $8.65B · EV ≈ $31–37B · TTM revenue $2.19B · Off −67% from June-2026 close high of $286.69**

---

## 1. Earnings Quality Assessment: **LOW**

The reported P&L and the operating reality are two different companies. Over the last eight quarters:

| Metric | Cumulative 8 quarters |
|---|---|
| GAAP net income | **+$342.5M** |
| Operating income (EBIT) | **−$1,023.7M** |
| Non-operating gap | **~$1.37B** |

Every dollar of cumulative "profit" — and $1.37B more — came from non-operating items, not the business. The drivers are the Yandex settlement, the ClickHouse stake revaluation/sale, and Toloka/Avride mark-ups:

- **FY2025:** net income +$82.5M vs operating loss **−$611.7M**
- **Q1 2026:** net income **+$621.2M** vs operating loss −$128.0M
- **Q2 2025:** net income **+$584.4M** vs operating loss −$111.2M

Strip out revaluation gains and Nebius has lost money operationally in seven of the last eight quarters. Note also that the *only* quarter with positive EBIT (Q3'26, +$50.4M) is the one where management disclosed **~$325M of the $980.8M revenue was "one-time"** — roughly 33% of the quarter. Ex-that item, Q3 was another operating loss.

**Cash conversion is a mirage.** The tool reports OCF/NI of **4.66x** — superficially excellent. But FCF conversion is **−44.6x**. FY2025: operating cash flow +$384.8M against **capex −$4.07B** → FCF −$3.68B. 9M 2026 capex ≈ **$15.4B**. The business consumes cash at a rate ~10x its revenue base.

**Accruals caveat:** accruals ratio of −0.0243 looks clean, but the denominator (total assets, $38.7B) grew **7.6x in five quarters** from $5.1B. A ballooning capex denominator mechanically suppresses the accruals ratio. Do not read this as a quality signal.

---

## 2. Key Red Flags

**① Receivables explosion (the #1 flag)**
Q3 2026 net receivables **$4.04B** — up from $288.6M in Q2 2026, a **14x jump in one quarter** against 1.7x revenue growth. Implied DSO by quarter: 342 → 349 → **45** → **375 days**. Receivables now equal **~4.1 quarter-revenue** and 1.8x TTM revenue. The tool's annual test confirms it: **revenue +479% vs receivables +1,823% (red flag = true)**. The volatility pattern (342/349/45/375) suggests classification churn between AR, contract assets and unbilled revenue — *this is precisely where I would want the 10-Q footnote and could not fully verify it* (data limitation: the CF/BS line items are inconsistent across periods, with several quarters showing D&A = 0 and SG&A = 0).

**② Depreciation is running far slower than the asset base**
Net PPE went from $2.07B (Q2'25) to **$21.48B** (Q3'26) — 10.4x. Quarterly D&A went from $75M to $355M — 4.7x. Beneish **DEPI = 1.451**, i.e. the depreciation rate on gross assets is *falling* while the fleet scales. D&A is only **4.8% of net PP&E per year** at the current quarterly run-rate. Even on management's stated ~4-year GPU life, a seasoned $21.5B fleet implies **~$5.4B of annual D&A** versus **$1.4B today** — a 4x step-up still to come.

**③ "EBITDA" is a build-out artifact**
Q3 EBITDA of $404.5M (41% margin) is flattered because the fleet is young. As D&A normalises, the entire EBITDA line is at risk. Fully-loaded, including D&A: Q3 gross profit $761.1M − D&A $354.7M − SG&A $237.4M = **$169M**, i.e. ~17% of revenue, before the $112.5M of interest expense. On *recurring* revenue ($981M − $325M one-time = $656M), fully-loaded operating margin is **negative**.

**④ Capex out of control, guidance deteriorating**
FY2026 capex raised to **~$27B** (from $20–25B; consensus $23.85B) — **9x FY2026 revenue of ~$3.0B**. FY2027 capex guided **$40–45B** vs consensus **$28.8B**. Yet FY2026 revenue guidance was cut to the *low end* of $3.0–3.4B. Capex up, revenue down. That is the classic over-investment signature.

**⑤ Asset turns are collapsing**
Revenue / net PP&E = $3.0B / $21.5B ≈ **0.14x**. Even crediting the 2027 guide: $12.5B / ~$42B ≈ **0.31x**. Altman X5 (sales/TA) = **0.043**. For an infrastructure business, that is a very thin return per dollar deployed.

**⑥ Altman Z = 1.096 — "Distress" zone.** X3 (EBIT/TA) = **0.006**. A $38.7B asset base generating essentially zero operating return.

**⑦ Insider selling at the top.** ~**$140M net insider selling** over 90 days. CEO Volozh sold at **$234.16** (1-Oct-26); COO Ophir Nave sold at **$234.21** (5-Oct-26). The stock is now $93.71 — those sales were ~2.5x the current price. **Caveat I must state honestly:** most are flagged as RSU-vest tax-withholding sales, largely automatic/10b5-1, which is a materially weaker signal than discretionary open-market selling. Direction is clear; intent is not.

**⑧ Governence/structure complexity.** Yandex N.V. successor entity; Dutch-domiciled with Russian-origin assets; serial divestitures and revaluations (ClickHouse, Toloka, Avride, Yandex) that have generated the bulk of all reported GAAP profit. Non-operating gains of this scale recurring across four years is an earnings-quality problem regardless of intent.

---

## 3. Beneish M-Score & Accruals Analysis

**M-Score = 2.479 → "HIGH RISK — likely manipulator" (> −1.78)**

**I do not accept this at face value, and the decomposition is why:**

| Index | Value | My read |
|---|---|---|
| SGI | **5.79** | Hypergrowth, genuine. Mechanically inflates M-Score. Not manipulation. |
| LVGI | **7.574** | Leverage genuinely exploded ($1.2B → $16.1B debt). Real risk, not fraud. |
| DSRI | **3.321** | **Genuine flag** — receivables outran revenue badly. |
| AQI | **2.883** | **Genuine flag** — rising non-current/non-PPE share, consistent with capitalised build-out costs. |
| DEPI | **1.451** | **Genuine flag** — depreciation rate on assets declining. |
| GMI | 0.761 | Margins *improved*. Not a manipulation signal. |
| SGAI | 0.257 | SG&A ratio fell — benign in a scaling business. |
| **TATA** | **−0.0243** | **Negative accruals — the classic manipulation channel is CLEAN.** |

**Verdict:** the M-Score is a *true positive on structural risk and a weak positive on manipulation*. Two of its three largest contributors (SGI, LVGI) reflect a real transformation, not accounting tricks; the accruals channel (TATA) is clean; and the Piotroski F-Score is **8/9**. **This is not a fraud story. It is a capitalisation-aggressiveness, leverage, and overvaluation story.** Any short thesis that leans on "Nebius is cooking the books" will lose; one that leans on "Nebius is under-depreciating a $21.5B GPU fleet funded with $16B of debt" will not.

---

## 4. Competitive Threat Assessment

- **No proprietary moat.** Nebius sells rented Nvidia GPUs plus power and speed-to-market. All three are purchasable with capital. Nvidia's allocation is a supply relationship, not a moat.
- **Customers are competitors.** Microsoft (~**$19.4B** contract, already **months behind schedule** per reporting) is simultaneously the anchor tenant and a hyperscaler building identical capacity. Insourcing at renewal is the structural terminal risk.
- **Circular financing.** Nvidia held ~$329M of NBIS stock at 30-Jun-26 and backstops neocloud projects. Revenue partly enabled by vendor capital = fragile demand.
- **Pricing compression.** GPU supply is normalising; industry capex is a simultaneous arms race (CoreWeave, IREN, Crusoe, hyperscalers). When everyone adds the same capacity with the same asset turns, industry ROIC converges to the cost of capital — or below.
- **Cost of capital is already signalling.** CoreWeave bonds traded past **16%** in Nov-2026. Nebius raised **$5.75B of converts** in Q3 into "unsettled" capital markets (CEO's own words). The credit market is pricing neocloud risk before the equity market does.
- **Siting/political risk.** Ballot initiatives restricting data-center development passed in dozens of jurisdictions in Nov-2026 — a direct threat to the power/permitting pipeline that is the actual constraint.

**Gross margin check:** Q3 GM 77.6%, but on recurring revenue only ~66.5%, and ~0% after D&A. Pricing power is unproven at scale.

---

## 5. Management & Governance

- Promotional framing vs delivery: "demand is real, everything else is just a task" (CEO, Q3 call) alongside a FY26 revenue guide trimmed to the *low end* and capex raised 20%. Language ahead of numbers.
- Serial reliance on non-operating revaluations to produce GAAP profit — a pattern across FY2022, FY2023, FY2025 and Q1/Q2 2026.
- ~$140M of net insider sales in 90 days at $234–235 (mitigant: largely RSU tax sales).
- Frequent structural churn (Yandex → Nebius, ClickHouse, Toloka, Avride). Complexity is not fraud, but it obscures.
- No auditor-change red flag surfaced in what I could retrieve.

---

## 6. Short Thesis Summary — is there a credible bear case?

**Yes, and it is arithmetic rather than narrative.**

1. **Earnings quality:** $1.37B of the last 8 quarters' GAAP profit is non-operating. The operating business has lost ~$1.0B.
2. **The depreciation cliff:** D&A must roughly **4x** from $1.4B to ~$5.4B/yr as the $21.5B fleet seasons. That step-up consumes **more than the entire current EBITDA line** ($1.6B annualised). Consensus 2027 EBITDA of $2.0B and 2028 of $7.2B require margins that only exist if you believe GPUs depreciate slower than they do.
3. **The funding gap:** FY2027 capex $40–45B against $7.4B cash, $16.1B debt, $12.3B book equity. They must raise ~$30–40B in 2027. With equity down 67%, the funding mix tilts to debt and dilution — into a market where the peer's bonds yield 16%.
4. **The per-share trap:** consensus 2030 revenue of $57.3B at ~0.3x asset turns implies **~$190B of gross PP&E**. Even if revenue is hit, the equity must absorb $50–70B+ of dilution. Today's 298M shares plausibly become 500–700M. The "4.4x 2030 EPS" screen is an illusion built on today's share count.

**Where the bears are wrong / the honest other side:**
- **Sequential revenue is genuinely extraordinary:** $55M → $105M → $146M → $228M → $399M → $582M → **$981M**. That is execution, not accounting.
- **Prepayments on Q3 deals covered >100% of associated capex**, up from 50–60% in Q2 and continuing into Q4. This is the single strongest fact against my financing-gap thesis — customers, not shareholders, may fund the build. **If this holds, leg 3 of my thesis breaks.**
- **Depreciation policy (~4 years) is *more conservative* than CoreWeave's 6 years.** The "aggressive D&A" critique has less force here than the sector-wide narrative suggests.
- Q3 adj. EPS **+$0.31 vs −$0.69 expected**; EBITDA margin 41%; F-Score 8/9; 2027 revenue guide ($12–13B) is *above* consensus ($11.98B).
- The stock has already fallen **67%**. Much multiple compression is done. A $7.4B cash pile makes a violent squeeze entirely plausible — this is a crowded, high-beta (1.66) short with expensive borrow.

---

## 7. Contrarian Rating: **SHORT** *(not Strong Short)*

**Rationale.** The bear case is credible and evidence-based on **earnings quality, the depreciation cliff, and the funding/dilution math** — three independent legs, each arithmetically checkable. But it fails as a *fraud* short: TATA is negative, F-Score is 8, receivables are growing but the accrual channel is clean, depreciation policy is conservative versus peers, and customer prepayments now exceed 100% of associated capex. The M-Score's 2.479 is largely a mechanical artifact of SGI 5.79 and LVGI 7.57.

I therefore size this as a **short, not a structural fraud short**, and I would not press it aggressively at $93 after a 67% drawdown. The cleanest expression is **short the equity against the credit/hyperscaler complex**, or a put-spread structure, given the reflexive link between the share price and the company's ability to fund $40–45B of 2027 capex.

**Kill criteria — I am wrong if:**
- Q4'26/Q1'27 prepayments continue to cover ≥100% of associated capex;
- the $4.04B receivable converts to cash and DSO normalises below ~90 days;
- recurring (ex-one-time) gross margin holds >65% and fully-loaded EBIT turns sustainably positive;
- FY2027 revenue lands at/above $13B *without* incremental equity issuance.

**Data gaps I could not close:** receivable composition (AR vs unbilled vs contract assets) in the Q3 10-Q; whether D&A is embedded in cost of revenue; exact insider-sale direction split (discretionary vs RSU tax). These matter — particularly the receivables question, which is the one item that could move this from "Short" to "Strong Short" or, if benign, to "No Edge."
