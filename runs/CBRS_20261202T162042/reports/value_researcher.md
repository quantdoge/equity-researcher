# Value Researcher

- Symbol: CBRS
- Elapsed: 117.9s

---
I have enough to build the valuation. One note: the automated DCF tool returned garbage (it parses WACC as 1200%, and trailing FCF is negative), so I built the valuation by hand from the segment economics.

---

# Cerebras Systems (CBRS) — Value Investment Analysis
**Price $119.03 (Dec 2, 2026) | Market cap ~$26.9B | EV ~$21.4B | IPO May 14, 2026 at ~$311**

---

## 1. Business Quality Assessment

**Moat rating: NARROW — and unproven, not durable**

Cerebras builds the Wafer-Scale Engine (WSE-3), a chip spanning an entire silicon wafer, sold as rack-scale CS-3 systems plus a fast-inference cloud. The technology is genuinely hard to replicate — five-plus years of custom TSMC engineering, proprietary packaging, and a compiler stack. That is a real intangible/technical barrier, and it has produced something Nvidia cannot match: extremely low-latency token generation.

But a moat requires **pricing power sustained over time**, and the evidence there is weak:

- **Gross margin ~39% GAAP in 2025, and 20% GAAP in Q3 2026.** Management guides "core" gross margin of 47–49%. Nvidia runs ~75%. A business with a true technology moat does not earn systems-integrator margins. Cerebras' economics look closer to a high-end hardware vendor than an IP licensor.
- **Gross margin trajectory is volatile and non-monotonic:** 11.7% (2022) → 33.5% → 42.3% → 39.0% (2025) → 20.0% (Q3'26 GAAP). That is not the signature of a widening moat.
- **No switching costs yet.** The "core" vs. GAAP revenue gap, and the fact that customers buy clusters rather than subscribe to a standard, means the software lock-in story is aspirational.
- **Customer concentration is existential, not incidental.** Two UAE-linked entities — G42 and MBZUAI — accounted for ~86% of 2025 revenue (one source puts G42 alone at 85%). This is not a competitive win in an open market; it is a relationship with a sovereign-backed anchor tenant.
- **The competitive set is the deepest in the world:** Nvidia (CUDA network effects + annual roadmap), AMD, and every hyperscaler's in-house ASIC (TPU, Trainium, Maia). Cerebras' own pivot to a *partnership* with Nvidia rather than displacement is telling.

**Genuine positives:** $26.1B in remaining performance obligations (Sept 30, 2026), 700 MW of contracted data-center capacity through 2027, and a Microsoft cloud-inference agreement signed October 2026 (revenue from Q1 2027) — its third hyperscaler relationship and the first real evidence of diversification beyond the UAE. Q3 core revenue of $230.9M grew 70% YoY, with cloud revenue up 265%.

Verdict: a differentiated technology with **no demonstrated durable economic moat.** Moat trend over the last five years: **widening on capability, unproven on economics.**

---

## 2. Financial Quality Score: **3 / 10**

| Metric | 2025 | Q3 2026 (annualized) | Assessment |
|---|---|---|---|
| Revenue | $510M (+76%) | ~$843M run-rate | Excellent growth |
| Gross margin (GAAP) | 39.0% | 20.0% | Poor, deteriorating |
| Operating margin | −28.5% | −106% | Deeply negative |
| Net income | +$238M | −$161M/qtr | 2025 profit was **non-operating**, not operating |
| Free cash flow | −$393M | −$839M/qtr | Cash incinerating |
| Owner earnings | −$110M | — | Negative |
| FCF / Net income | negative | negative | Fails the 80% test outright |
| Stock-based comp | $50M | $155M/qtr (~$620M/yr) | ~65% of revenue — extreme |
| Share count | 215M | 239M diluted | ~11% dilution in three quarters |
| Cash & investments | $1.1B | $7.36B | Post-IPO fortress |
| Total debt | $262M | $1.45B | Manageable |
| Shareholders' equity | −$579M | +$9.16B | Equity is IPO proceeds; retained earnings still −$1.53B |

**The critical accounting point:** 2025's reported $238M net profit is a mirage. Operating income was **−$145M**; the swing came from ~$383M of non-operating income. On a GAAP operating basis this company has never earned a dollar.

Capex is brutal: $497M in Q3 alone (building its own inference cloud), $1.05B year-to-date 2026. This is a capital-intensive business masquerading as a software-margin story. Free cash flow is negative and widening — the opposite of what a Buffett framework wants.

**The balance sheet is the one genuine strength:** ~$5.9B net cash after the IPO. There is no solvency risk. But note that $5.9B of the $9.2B equity is cash the company raised, not cash it generated.

---

## 3. Valuation Analysis

The automated DCF is unusable (negative trailing FCF), so I modeled the business on revenue-and-margin build-out. I use ~240M fully diluted shares and 13% discount rate (beta 1.85, single-customer concentration, technological obsolescence risk).

**Base case** (2027 revenue $2.0B — roughly street consensus, below management's "triple" target; operating margin reaching 21% by 2031; terminal growth 4%):

| Year | Revenue | Op margin | FCF |
|---|---|---|---|
| 2027 | $2.0B | −8% | −$450M |
| 2028 | $3.0B | 3% | −$150M |
| 2029 | $4.2B | 12% | +$150M |
| 2030 | $5.4B | 17% | +$450M |
| 2031 | $6.5B | 21% | +$800M |

PV of FCFs $0.3B + PV of terminal value $5.0B = **EV $5.3B + net cash $5.5B = $10.8B equity → ~$45/share.**

**Bull case** (management's $2.85B in 2027 achieved, 30% operating margin by 2031, 11% discount): **~$95–100/share.**

**Bear case** (UAE concentration impairs, 2027 revenue $1.5B, margins never exceed 15%): **~$15–20/share.**

**Intrinsic value range: $45–100, midpoint ~$70.** At $119 the stock trades **~70% above** my midpoint and above even the bull case.

**What the current price implies:** EV of $21.4B on 2027E revenue of $2.0B is **10.7× EV/Sales** — for a 45%-gross-margin hardware business with negative operating margins. To justify $119 you need 2027 revenue of $2.85B *and* a glide to ~30% operating margins *and* no competitive erosion. That is the bull case being priced as the base case.

**Peer context:** sector peer median P/E is 26.3×; CBRS trades at 290× trailing earnings (a meaningless multiple given the earnings quality issue) and 88.7× EV/EBITDA. The premium is 1,004% to peer median. Even granting hyper-growth, this is priced for perfection.

---

## 4. Management Quality Assessment

**Rating: Strong operators, unproven capital allocators, governance watch-item.**

- **Andrew Feldman (founder/CEO)** — serial entrepreneur, previously founded SeaMicro (sold to AMD). Technically credible, deeply invested, communicates clearly. Founder-led is a positive.
- **Execution has been real:** revenue grew from $25M (2022) to ~$950M guided (2026), a ~40× increase in four years, with a $26.1B RPO. That is not luck.
- **Capital allocation is the problem.** SBC of ~$620M/year against ~$950M of revenue is a ~65% transfer of ownership to employees. Share count rose from 215M to 239M in nine months. Buyers of this stock are funding compensation. There are no dividends and no buybacks of consequence.
- **Governance red flag:** the MBZUAI purchase-order amendment filed with the Q3 10-Q restructures delivery so the training cluster goes to a *storage facility* at an undisclosed location, is "not intended to be deployed, operated or otherwise used by MBZUAI in the United States," and is explicitly not to be shipped into the UAE — with Cerebras acting as "exporter of record." That structure exists to navigate export controls and CFIUS. It is a material regulatory overhang, and the disclosure quality (nearly all terms redacted as `[***]`) is poor.
- **Disclosure quality generally:** heavy reliance on "core" revenue and "core" gross margin metrics that are not GAAP and reconcile to large gaps (Q2: $209.9M core vs. $180.1M GAAP revenue; Q3: 47–49% core GM guided vs. 20% GAAP actual). A conservative analyst should discount non-GAAP framing here.

---

## 5. Investment Verdict: **SELL / AVOID**

CBRS is a genuinely impressive technology company and a poor value investment at this price. The stock is already down 62% from its IPO close and 69% from its high — but a falling price is not the same as a margin of safety, and at $119 the shares still discount a flawless decade.

Against my five tests:
- **Circle of competence — fail.** The durability of any AI-inference hardware architecture over a 5–10 year horizon is not something I can underwrite. Nvidia's annual cadence and hyperscaler ASICs make obsolescence a live risk, not a tail risk.
- **Economic moat — fail.** Narrow at best, with 45% gross margins and 86% of revenue from two related sovereign entities.
- **Financial quality — fail.** Negative FCF, negative owner earnings, negative operating income, ~65% SBC-to-revenue, 11% annual dilution.
- **Management — partial pass.** Excellent operators, poor capital allocators from a shareholder's perspective.
- **Margin of safety — fail, decisively.** Intrinsic value ~$70 midpoint vs. $119 market price. You are paying a ~70% *premium* to intrinsic value, not a 20–30% discount.

**I would not own this at $119. My buy price — where a 30% margin of safety to the $70 midpoint exists — is roughly $49/share.** Below that, the risk/reward becomes interesting, but only for an investor comfortable underwriting technology-cycle risk. That is not a Buffett business.

---

## 6. Key Risks to the Value Thesis

**Risks to owning it (why I'd avoid):**
1. **Customer concentration (highest severity).** ~86% of 2025 revenue from G42/MBZUAI. A single non-renewal, a shift in UAE AI policy, or a CFIUS/export-control action could remove most of the revenue base. The $26.1B RPO is almost certainly concentrated in the same counterparties.
2. **Export controls / geopolitics.** The MBZUAI delivery structure is a live regulatory exposure.
3. **Competitive obsolescence.** Nvidia's inference roadmap plus hyperscaler ASICs could compress Cerebras' performance advantage within 2–3 years — and 45% gross margins offer little buffer.
4. **Dilution.** ~65% SBC-to-revenue means per-share value grows far more slowly than enterprise value.
5. **Capital intensity.** Owning the cloud means owning the data centers; capex of $1B+/year against negative FCF.
6. **Guidance credibility.** Management's "triple revenue in 2027" sits well above street consensus (~$1.8–2.0B). Missing it would be catastrophic at 10.7× EV/Sales.
7. **Lockup overhang.** Post-IPO supply continues to hit the market (note the 34M-share day on Dec 1).

**Risks to my bearish thesis (what would change my mind):**
1. Microsoft, and a genuinely *fourth* hyperscaler, ramping to >10% of revenue each — proving the moat is portable beyond the UAE.
2. GAAP gross margin converging toward the 47–49% "core" figure without SBC gamesmanship.
3. Free cash flow turning positive on a trailing basis.
4. Revenue concentration falling below ~50% from the top two customers.
5. Price falling below ~$50, creating an actual margin of safety.

**Data gaps (disclosed honestly):** SEC 10-K/10-Q full text returned HTTP 403, so I could not read the complete risk-factor language or the GAAP-to-"core" reconciliation. The balance-sheet `total_debt` field is internally inconsistent across sub-fields ($1.45B total vs. $707M short-term + $123M long-term), so my net-cash figure of ~$5.9B carries some uncertainty; I used $5.5B in the valuation to be conservative. Precise RPO concentration by customer is not publicly disaggregated.

---

**Bottom line:** Great technology, real revenue momentum, fortress balance sheet — and a stock priced for a scenario that requires everything to go right. No moat proven, no free cash flow, no margin of safety. **Avoid.**
