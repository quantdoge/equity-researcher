# Value Researcher

- Symbol: CRWV
- Elapsed: 90.4s

---
I have what I need. Let me lay out the analysis.

---

# CoreWeave, Inc. (CRWV) — Value Investment Analysis

**Current price: $47.94 | Market cap: ~$26.8B (559M diluted sh.) | Funded net debt: ~$41.3B | Enterprise value: ~$68B**
*Last audited year: FY2025 (Dec-26 filing). Current period: LTM through Q3 2026.*

## 1. Business Quality Assessment — Moat Rating: **NONE**

CoreWeave rents GPU compute. Strip away the AI narrative and it is a **leveraged lessor of depreciating hardware** — economically closer to a shipping container lessor or an aircraft operating lessor than to a software company, despite FMP's "Software – Infrastructure" classification.

| Moat source | Assessment |
|---|---|
| Intangible assets | **None.** No proprietary silicon, no durable brand pricing power, no regulatory license. Its engineering (Tensorizer, Mission Control) is a service layer, easily replicated. |
| Switching costs | **Weak.** Long-term take-or-pay contracts create revenue *visibility*, not a moat — a contract is an order book, and it expires. Workloads are portable across clouds by design. |
| Cost advantage | **Modest and eroding.** Early NVIDIA allocation and power/land access gave a genuine head start. But gross margin has fallen from 74.3% (FY24) → 71.7% (FY25) → **66.7% LTM**, the opposite of a widening moat. |
| Network effects | **None.** |
| Efficient scale | **None.** This is a market where AWS, Azure, GCP, Oracle, and a dozen neoclouds are all adding capacity simultaneously. |

**The decisive evidence against a moat is the return on capital.** ROIC was **–0.14% in FY2025**, 3.17% in FY2024, –1.0% in FY2023. A moated business earns above its cost of capital *through a cycle*; CoreWeave has never earned its cost of capital in any year as a public or pre-public company. Growth here is purchased with capital, not earned through pricing power.

**Customer concentration is extreme.** Microsoft was the majority of 2024 revenue; the backlog is dominated by a handful of counterparties (Microsoft, OpenAI, Meta). A $132.5B backlog is only worth its face value if those specific counterparties remain solvent and funded — and one of the largest is a company whose own solvency depends on raising outside capital. That is not a moat; it is a correlated credit exposure.

## 2. Financial Quality Score: **2 / 10**

| Metric | FY2023 | FY2024 | FY2025 | LTM Q3'26 |
|---|---|---|---|---|
| Revenue | $229M | $1,915M | $5,131M | **$9,886M** |
| Gross margin | 69.9% | 74.3% | 71.7% | **66.7%** |
| Operating margin | –6.1% | 16.9% | –0.9% | **–0.8%** |
| Net income | –$594M | –$863M | –$1,167M | **–$2,527M** |
| Interest expense | $28M | $361M | $1,229M | **$2,410M** |
| Capex | $2,943M | $8,702M | $10,309M | **$27,618M** |
| Free cash flow | –$1,110M | –$5,953M | –$7,251M | **–$20,421M** |
| Owner earnings (NI+D&A–capex) | –$3,434M | –$8,702M | –$9,022M | **deeply negative** |

**Revenue growth is extraordinary and real** — 168% YoY, with adjusted EBITDA of $2.26B (62% margin) in Q3'26 alone. But the quality of those earnings is poor:

- **Depreciation is real, not accounting noise.** D&A is $5.25B LTM, ~53% of revenue. With an assumed 6-year GPU life, sustaining the current asset base requires capex of roughly 50% of revenue *forever*. Against a 62% EBITDA margin, that leaves roughly **9–12% of revenue as true pre-interest owner earnings** — about $1.0–1.2B against a $68B enterprise value. That is the single most important number in this analysis, and it is why I would not call the 62% "adjusted EBITDA margin" a profit margin.
- **Balance sheet is structurally fragile.** Total assets $91.5B against equity of **$4.0B — leverage of 96%.** Funded debt $46.9B (plus ~$19B of lease/other obligations, taking total liabilities to $87.5B). Short-term debt alone is $10.6B against $5.6B of cash — a refinancing wall, not a cushion.
- **Interest coverage is thin.** LTM interest $2.41B vs. LTM adjusted EBITDA ~$5.8B is ~2.4x — but interest is compounding at roughly 25% per quarter while EBITDA grows ~35%. Any deceleration in the build-out or a higher rate on refinancing compresses this quickly.
- **FCF conversion is negative and worsening**: –$20.4B LTM. Every quarter of growth requires new debt or equity.

There is no dividend and no buyback — correct for the stage, but it means the shareholder's only return path is a terminal valuation event that is many years away.

## 3. Valuation Analysis

Discounted cash flow on trailing FCF is meaningless here (the base is –$7.25B and growing more negative). I therefore used two approaches that respect the business's economics.

**A. Owner-earnings capitalisation (the Buffett lens).** LTM adjusted EBITDA ~$5.8B less maintenance capex ~$5.2B = ~$0.6B of pre-interest owner earnings. Against $68B EV, that is **~110x**. Even at 2030 scale — say $40B revenue, 58% EBITDA, ~$19–20B of replacement capex — owner earnings before interest are only $3–4B. Capitalise that at 15x and subtract $55B of debt, and you land near today's price *five years out*, with no return in between. **There is no margin of safety on this measure; there is barely a return of capital.**

**B. Forward EV/EBITDA sensitivity (2027E revenue ~$22B, adj. EBITDA ~$13B).**

| EV/EBITDA | Implied EV | Less net debt | Equity | Per share |
|---|---|---|---|---|
| 6.0x | $78B | $60B | $18B | **~$32** |
| 7.0x | $91B | $60B | $31B | **~$55** |
| 8.0x | $104B | $60B | $44B | **~$79** |
| 10.0x | $130B | $60B | $70B | **~$125** |

My point estimate is **$45–55/share**, using 7x — a discount to data-center REITs (~20x) justified by asset obsolescence, no moat, and 96% leverage. **At $47.94 the stock trades at approximately intrinsic value. There is no 20–30% discount, therefore no buy.**

Cross-checks: P/B of **6.7x** on $7.20/share of book for a business earning negative returns on capital is indefensible on asset grounds — you are paying $6.70 for each $1.00 of equity in a levered structure. P/FCF is negative. Sell-side targets span $45 (D.A. Davidson) to $160 (Rosenblatt), median ~$75–85 — a 4x spread that itself signals how little anyone can actually underwrite here.

## 4. Management Quality Assessment — **Mixed**

**Positives:** Founder-led (Michael Intrator, CEO) with meaningful insider ownership and supervoting Class B control — genuine owner-operator alignment and a willingness to bet the firm on a thesis. Execution velocity is exceptional: revenue up 30x in three years, $132.5B of contracted backlog, 4.6GW contracted power. That is not luck.

**Serious reservations:**
- **Capital allocation is the whole story, and it has been aggressive to the point of fragility.** Equity of $4B supporting $91B of assets, with $10.6B of debt maturing inside twelve months, is not a conservative posture. Buffett's test — "would I sleep well if this were my only asset?" — fails.
- **Growth is being purchased at a negative spread.** Issuing debt at ~8–9% to build assets whose true owner-earnings yield is ~9–12% *before* interest leaves almost nothing for equity. Empire-building risk is real when the CEO's scoreboard is gigawatts and backlog rather than per-share value.
- **Structural entanglement with suppliers and customers** (NVIDIA as investor and supplier; Microsoft and OpenAI as customers and sometimes investors) creates related-party dynamics that are hard to police from outside.
- **No track record through a downcycle.** Management's 2028 profitability target is aspirational; it has never managed this business through an AI capex digestion.

## 5. Investment Verdict: **SELL / AVOID**

This is a legitimate, fast-growing, well-run-by-operator-standards infrastructure company. It is also the clearest example I can construct of a business that **fails every Buffett test simultaneously**:

1. **Outside my circle of competence** — the value rests on GPU residual values in 2031 and the durability of AI compute pricing. Neither is knowable with any confidence. When the investment case requires a forecast I cannot make, the answer is no.
2. **No moat** — never earned its cost of capital in any year; gross margins compressing.
3. **Poor financial quality** — negative owner earnings, negative FCF, 96% leverage, negative ROIC.
4. **No margin of safety** — price ≈ intrinsic value, not a 30% discount to it.

At $47.94 the market is paying $26.8B for $4.0B of equity in a $91B asset base that produces no free cash flow. To earn a satisfactory return an investor must be right about three independent, unknowable things at once: GPU useful lives hold at 6+ years, AI compute pricing does not deflate, and the $47B debt stack refinances on acceptable terms. I am not willing to underwrite that combination at any price, and certainly not at fair value.

**I would only revisit this below ~$25/share** — roughly a 45% discount to my point estimate — where the equity's option value is priced as an option rather than as a certainty. Note that cited analyst targets above are for *context*; they reflect growth-multiple thinking, not owner-earnings thinking.

## 6. Key Risks to the Value Thesis

*Risks to my bearish view (i.e., ways I could be wrong):*
- **The backlog is real and take-or-pay.** $132.5B with escalation clauses, 4.6GW contracted. If it converts at 60% margins, my 2030 owner-earnings estimate is too low.
- **GPU lives may genuinely exceed 6 years** for inference workloads, which would cut required replacement capex roughly in half and transform the economics.
- **Deleveraging via scale** — if EBITDA compounds faster than debt, interest coverage improves faster than I model, and equity value accrues rapidly to a small equity stub.

*Risks to owning it (the reason I don't):*
- **Counterparty failure.** A large backlog customer unable to fund its commitments converts contracted revenue into impairment.
- **Refinancing risk.** $10.6B due within a year against $5.6B cash, in a business with negative FCF and no ability to self-fund.
- **Obsolescence.** Each NVIDIA generation (Rubin and beyond) re-prices the existing fleet; the bears' 3–4 year economic life claim, if right, is catastrophic for equity.
- **Dilution.** Equity raises are the pressure valve; a 559M share count already up from 435M.
- **Demand digestion.** A single year of hyperscaler capex discipline breaks the growth-and-refinance flywheel.
- **Beta 7.4** — this is a levered option on AI sentiment, not a compounding asset.

---

**Bottom line:** A wonderful growth story and a poor *investment* on value principles — no moat, no free cash flow, no return on capital, and no discount to a generous estimate of intrinsic value. **Avoid.**
