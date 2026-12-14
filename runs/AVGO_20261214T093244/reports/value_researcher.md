# Value Researcher

- Symbol: AVGO
- Elapsed: 62.5s

---
I have what I need. The DCF tool mis-parsed my WACC input (garbage output at 1000%), so I built the valuation by hand — which is more appropriate here anyway since the trailing FCF base is distorted by FY26's working-capital swing and VMware amortization.

---

# Broadcom Inc. (AVGO) — Value Analysis
**Price $350.80 · Market cap ~$1.71T · EV ~$1.74T · FY26 (ended Nov 1, 2026)**

## 1. Business Quality Assessment — Moat Rating: **WIDE**

Broadcom is two very different businesses bolted together, and both are moated.

**Semiconductor Solutions (custom AI XPUs + networking).** The moat here is not the chip — it's the *co-design relationship*. Hyperscalers (Google, Meta, ByteDance, OpenAI, Anthropic) come to Broadcom with a workload and leave with a custom accelerator plus the SerDes, 3.5D packaging, and Tomahawk/Jericho Ethernet switching fabric it must talk to. Once a customer's software stack, rack architecture, and supply chain are built around a Broadcom XPU, switching means a multi-year re-architecture. That is a textbook **switching cost + intangible asset** moat, reinforced by efficient scale: there are perhaps two credible custom-ASIC design houses on earth.

Evidence the moat is *widening*, not narrowing: FY2027 AI semiconductor guidance was raised to **$125B** (from $115B) in December 2026, with four different XPUs reaching high-volume production for four major customers and five-plus new XPUs in development. AI semis likely ran ~$60B in FY26 on ~$106.5B of total revenue — roughly doubling again. That is share *gaining* against merchant GPUs.

**Infrastructure Software (VMware, ex-Symantec/CA).** Mission-critical, high-switching-cost, subscription-converted, and now very high margin. Broadcom's aggressive relicensing is a one-time price harvest that works precisely *because* the installed base cannot leave. High margin, low reinvestment need — the perfect Buffett asset. But the harvest is finite; expect software growth to decelerate as renewals lap.

**The honest caveat on moat width:** the moat is wide but *narrow-based*. It is not a network effect; it's a handful of deep bilateral relationships with the world's largest, most technically capable, and most determined-to-diversify buyers. A moat that rests on 4–6 counterparties is wide, but it is not unassailable.

**ROIC discipline check:** FY26 ROIC **32.3%** vs. ~10% WACC — a ~22-point spread, and the hallmark of a genuinely moated business. The FY24 dip to 9.95% was VMware purchase-accounting distortion, now fully digested.

## 2. Financial Quality Score: **8 / 10**

| Metric | FY23 | FY24 | FY25 | FY26 |
|---|---|---|---|---|
| Revenue ($B) | 35.8 | 51.6 | 63.9 | **106.5** |
| Gross margin | 68.9% | 63.0% | 67.8% | **68.5%** |
| Operating margin | 45.3% | 26.1% | 39.9% | **51.4%** |
| Net income ($B) | 14.1 | 5.9 | 23.1 | **45.5** |
| FCF ($B) | 17.6 | 19.4 | 26.9 | **45.3** |
| ROIC | 25.5% | 10.0% | 17.4% | **32.3%** |

**What earns the 8:**
- **FCF conversion 99.6%** of net income — exceptional, and the cleanest quality marker in the file.
- **Extraordinarily capital-light:** capex of just $1.96B on $106.5B of revenue (**1.8%** of sales) because TSMC manufactures for them. This is an asset-light design house, not a fab.
- **Balance sheet transformed:** net debt down to **$28.6B** from $58.2B two years ago. Net debt/EBITDA **0.45x**. EBIT/interest **18x**. Total debt $57.2B against $28.6B cash. The VMware leverage story is effectively over.
- **Margins holding** at 68%+ gross despite a massive mix shift into lower-margin-than-software silicon — proof of pricing power.

**What caps it at 8 (not 10):**
- **Stock-based comp $8.3B = 18% of net income.** Diluted shares went from 4.15B (FY23) to 4.88B (FY26). This is a real transfer of value from shareholders, and it's the single largest gap between GAAP and the "adjusted" numbers management promotes.
- **Goodwill & intangibles $122.5B** — 61% of equity and 60% of total assets. Tangible book equity is roughly *negative*. Reported ROIC and ROE are flattered until amortization rolls off.
- **Working capital is becoming volatile:** inventory $2.3B → $5.7B, receivables $12.2B → $19.9B. FY26 had a **$15.2B working-capital drag**. As AI volumes scale, cash conversion will wobble below 100%.
- **Revenue concentration** is intense and undisclosed at the granularity I'd want (the 10-K was not retrievable in this system).

## 3. Valuation Analysis — **Full Price. No Margin of Safety.**

Trailing multiples are misleading here because FY26 is a leap year in earnings, so I valued off FY2027E.

**FY2027E build:** AI semis $125B (guided) + non-AI semis ~$21B + software ~$27B ≈ **$170B revenue**. At a 54% operating margin → EBIT ~$92B; interest ~$2.5B; ~13% tax → net income ~$78B (~$15.90/sh). Adjusting for SBC (~$10B), adding back acquisition amortization, and allowing a ~$10B working-capital drag: **economic owner earnings ≈ $65–68B.**

**Hand-built DCF** (base $68B, 10% discount, 3% terminal, growth fading 30%→22%→15%→10%→8%→7%→6%→5%→4%→3%): PV of FCFs $854B + PV of terminal $1,066B = EV $1,920B; less $28.6B net debt; ÷ 4.883B shares = **~$387/share**.

**Scenario-weighted intrinsic value:**

| Scenario | Prob. | IV/Share | Key assumption |
|---|---|---|---|
| Bull — AI ASICs compound through decade | 40% | ~$450 | 9.5% discount, 3.5% terminal |
| Base — decelerates after FY28 | 40% | ~$340 | 10% discount, 3% terminal |
| Bear — 2028 capex digestion, mean reversion | 20% | ~$190 | AI revenue halves off peak, 15x ex-cash |
| **Weighted** | | **~$354** | |

**Current price $350.80 ≈ weighted intrinsic value.** The market is pricing AVGO almost exactly efficiently. There is no discount.

| Metric | AVGO | Peer Median | Premium |
|---|---|---|---|
| P/E (FY26) | 37.7x | 24.5x | **+54%** |
| EV/EBITDA (FY26) | 27.2x | — | — |
| P/FCF (trailing) | 37.8x | — | — |
| FCF yield | 2.64% | — | — |
| Forwards (~FY27E) | P/E ~23x, EV/EBITDA ~18x, FCF yield ~3.9% | — | Still not cheap |

**What the price implies:** To earn 10% annually from $350.80, you need roughly a decade of low-to-mid-20s FCF growth with the AI franchise intact through a full cycle. That's achievable — but it is the *optimistic* path, not the expected one. As Buffett puts it, the price already assumes the good news.

**My buy point: ~$265–$280** (a 25% discount to $354 weighted IV). That is where a genuine margin of safety appears.

## 4. Management Quality Assessment — **Excellent (with one caveat)**

**Hock Tan is the best capital allocator in semiconductors, full stop.** The evidence is in the numbers, not the narrative: he bought VMware at $61B when skeptics called it a career-ending price, tripled margins, cut net debt nearly in half in two years, and restored ROIC to 32%. He runs the company like an owner, not a steward. He is famously hostile to low-return reinvestment and returns nearly everything: FY26 dividends **$12.4B** plus buybacks **$8.45B** = $20.9B, only 46% of FCF, with the remainder retiring debt. That is textbook discipline.

**Dividend:** $0.72/quarter ($2.88 annualized), 0.76% yield, ~31% of earnings. Grown from $0.36 quarterly six years ago (~16%/yr) — but note the yield has compressed from 3.1% to 0.76% as the stock tripled. Broadcom is no longer an income holding; it's a compounding vehicle.

**The caveat — the playbook is not infinitely repeatable.** Broadcom's model is: acquire a franchise with captive customers, slash R&D and overhead, raise prices, harvest. It works brilliantly, but (a) it requires large targets that no longer exist at attractive size, (b) it is now being run on VMware with customer/regulator backlash (licensing changes and EU scrutiny), generating reputational and regulatory tail risk, and (c) a company with $170B of revenue is a price-setter, not a bargainer. Tan is also 73+. **Key-man risk is real and underappreciated.** Finally: buybacks of $8.45B barely offset $8.3B of SBC — net share count is roughly flat, so capital return is more maintenance than accretion.

## 5. Investment Verdict: **HOLD**

This is one of the five best businesses in the world, trading at a fair-to-full price. Those are two separate facts and the discipline is to hold them apart.

**Why not Buy:** At $350.80 you are paying 100% of a probability-weighted intrinsic value that already assumes a decade of AI execution. Buffett's rule is 20–30% off intrinsic value, and the current 25% margin-of-safety price is ~$265. Buying here means your return comes entirely from the business *beating* an optimistic forecast — that's speculation dressed as investment.

**Why not Sell:** The moat is genuinely widening (XPU share gains against merchant GPUs), ROIC is 32% and durable, the balance sheet is now conservatively financed at 0.45x net debt/EBITDA, and management is elite. Selling a 32%-ROIC compounder at 23x forward earnings to avoid a possible 20% drawdown is how you miss the next decade. The stock is already **-28% from its June 2026 high of ~$490**, so some froth has been released.

**Action: Hold existing positions. Do not add. Accumulate below $280; buy aggressively below $250.**

## 6. Key Risks to the Value Thesis

1. **Customer concentration (the dominant risk).** Four to six counterparties drive the AI franchise. If Google accelerates in-house silicon or dual-sources to MediaTek, or OpenAI diversifies, a single design loss could remove 15–25% of revenue and a larger share of profit. I could not retrieve the 10-K to quantify top-customer percentages — **treat that as an outstanding diligence gap.**
2. **AI capex cyclicality.** Hyperscaler capital budgets are the single input to this thesis. A digestion year in FY2028 would simultaneously cut revenue *and* compress the multiple — a classic double-hit. My bear case ($190) is roughly 46% below today's price, and it is not a remote scenario.
3. **TSMC single-source dependency.** Broadcom owns no fabs. Every leading-edge XPU runs through one company in a geopolitically exposed geography. This is uninsurable and outside management's control.
4. **Multiple compression.** At 37.7x P/E vs. a 24.5x peer median (+54%), AVGO carries ~1.5x the sector multiple. Reverting halfway toward peers costs ~35% of the price with no change in fundamentals.
5. **SBC dilution.** $8.3B/year (~18% of net income, ~4-5% of shares annually) is a permanent, real tax on per-share value that management's preferred non-GAAP metrics exclude.
6. **VMware harvest exhaustion and regulatory backlash.** The price-increase engine cannot run forever; EU/UK scrutiny and customer revolts could cap it.
7. **Key-man risk.** Hock Tan is 73 and is the strategy. There is no obvious successor with his allocation instinct.
8. **Accounting quality.** Negative tangible book, $122.5B of goodwill (61% of equity), and a large GAAP-to-adjusted gap. A future impairment is not impossible if the AI cycle turns.

---

**Bottom line:** Wide moat, 32% ROIC, elite allocator, fortress balance sheet — and a stock priced for everything to go right. Wonderful company, full price. **HOLD, buy below $280.**
