# Value Researcher

- Symbol: CBRS
- Elapsed: 66.8s

---
I now have a coherent picture. Writing the analysis.

---

# Cerebras Systems (CBRS) — Value Investment Analysis
**Price used:** $105.36 (post-Q3'26, −47% from IPO) · **Market cap:** ~$23.9B · **EV:** ~$19B (net cash ~$4.5–5B post-IPO) · **Sector:** Semiconductors

> **Data note:** The ratios feed's price ($105.36) initially conflicted with the price series (~$219 in Aug-2026). Resolved via filings/news: CBRS IPO'd May 2026, traded $170–350, and has since fallen ~47% to ~$98–109. The $105.36 is current; the Aug price series is simply older data. The SEC/IR press releases returned HTTP 403, so Q3'26 specifics come from CNBC/earnings calendar rather than the primary release. The DCF tool returned an unusable output (it parsed my WACC as 1100% and compounded a *negative* FCF base), so I substituted a reverse-DCF and scenario work by hand. Peer set is unhelpful — the "Technology" sector returns AAPL/NVDA/MSFT/TSM, not AI-infrastructure comparables.

---

## 1. Business Quality Assessment — Moat Rating: **Narrow and Unproven** (could widen fast, or vanish)

**What it is:** Cerebras sells the Wafer-Scale Engine (WSE) — a dinner-plate-sized chip, ~58x Nvidia's B200, that keeps communication on-silicon to beat GPU clusters on inference latency. Two revenue lines: **Hardware** (systems/racks into customer datacenters, ~70% of 2025 revenue) and **Cloud/inference services** (~30%).

**Evidence for a moat:**
- Genuine intangible assets: a decade of wafer-scale IP, a co-developed TSMC process that "had never existed before," defect-routing engineering. A real 5+ year head start.
- Timing luck meeting structural demand shift: reasoning models moved the bottleneck from training to inference — precisely the latency problem they solved.
- Revenue proves product-market fit: $24.6M (2022) → $78.7M (2023) → $290M (2024) → $510M (2025) → **~$950M FY26E**, with Q3'26 revenue +70% YoY and guidance to **triple revenue in 2027 (~$2.85B)**.

**Evidence against a moat — and I weight this heavily:**
- **Gross margin of 39% (FY25) is the tell.** Nvidia earns ~70–75%; TSMC ~58%. A business with proprietary, hard-to-build technology and no substitutes should not earn sub-40% gross margins. That is the signature of a price-taker selling into customers with enormous leverage. Management guides to 47–49% (Q4'26) — better, still commodity-ish for "best-in-class" silicon.
- **No switching costs or network effects.** The ecosystem lock-in in AI compute is CUDA, and that is Nvidia's, not Cerebras'. Hyperscalers multi-source by design (they buy Nvidia, AMD, TPUs, and now Cerebras).
- **Customers are also counterparties.** G42 was 85% of 2024 revenue, and separately lent the company ~$1B and received 33M shares for fractions of a penny. MBZUAI (G42-affiliated) was 62% of 2025 revenue. The $24.6B backlog is "essentially one customer" (OpenAI, $20B deal Dec-2025), who also holds warrants. Microsoft (Oct-2026), AWS, and Oracle diversify this somewhat, but this is a business where any single counterparty can reset the story in one quarter.
- **Single-source manufacturing** (TSMC) and a hardware model management itself describes as lumpy: "each individual sale tends to be large as a proportion of our overall sales, which has impacted our ability to accurately forecast revenue and manage cash flows."

**ROIC test:** The reported 45.9% ROIC is a data artifact — book equity is *negative* (−$579M), so invested capital is distorted. Economically, the company has consumed cash every year of its existence. There is no ROIC > WACC record to point to.

**Verdict:** Narrow, and I would not underwrite it as durable for 10 years. This is a technology bet, not a franchise.

## 2. Financial Quality Score: **3 / 10**

| Metric | FY2025 | FY2024 | FY2023 |
|---|---|---|---|
| Revenue | $510.0M (+76%) | $290.3M (+269%) | $78.7M |
| Gross margin | 39.0% | 42.3% | 33.5% |
| Operating margin | **−28.5%** | −35.0% | −170% |
| GAAP net income | **+$237.8M** | −$481.6M | −$127.2M |
| Operating cash flow | −$10.0M | +$452.0M | −$79.0M |
| Capex | −$382.7M | −$23.4M | −$6.6M |
| **Free cash flow** | **−$392.8M** | +$428.5M | −$85.6M |
| Owner earnings | −$110.5M | −$493.5M | −$123.2M |
| Total equity | **−$578.7M** | −$966.8M | −$559.0M |

Three things must be said plainly:
1. **The 2025 "profit" is not real.** GAAP net income of +$237.8M includes a **$363.3M one-time, non-cash gain** from extinguishing a forward-contract liability tied to preferred stock. Strip it and the company lost ~$125M (management's non-GAAP: −$75.7M). The 257x P/E is therefore meaningless; on a normalized basis earnings are negative. The reported EBITDA of +$279M is likewise an artifact of that non-operating item sitting between operating income (−$145M) and net income.
2. **The 2024 "cash flow" is not real either.** +$452M operating cash flow was driven by **$640.3M of customer prepayments from G42**, not earnings. In 2025 those prepayments unwound (−$286M), flipping OCF negative. Customer prepayments have been funding the business.
3. **FCF is deeply negative and structurally so.** Capex jumped 16x to $383M as they build manufacturing capacity ("expects to exit 2026 with more than 10x manufacturing capacity") and are "evaluating financing options." FCF conversion from net income is meaningless here; owner earnings have been negative four years running.

Balance sheet: pre-IPO cash $1.11B vs $262M debt; the ~$5.5B IPO raise leaves an estimated **$4.5–5B net cash**, which is genuine strength — it buys time and funds the ramp. But equity is negative, retained earnings −$905M, and SBC runs ~10% of revenue. Growth is excellent (10/10); everything about profitability, cash conversion, and capital intensity is poor. Hence 3/10.

## 3. Valuation Analysis — No Margin of Safety

Multiples are the only workable lens, since owner earnings are negative:

| Metric | CBRS | Comment |
|---|---|---|
| P/E (reported) | 257x | On gain-inflated EPS; real earnings negative |
| EV/TTM revenue (~$803M) | ~24x | ~30x on gross market cap |
| EV/FY26E revenue (~$950M) | ~20x | |
| EV/FY27E revenue (~$2.85B) | **~6.7x** | Company guidance, "triple" |
| FCF yield | **−1.7%** | Negative and worsening with capex |
| Peer median P/E | 25x | 925% premium to "peers" |

**What the price implies (reverse DCF, 11% required return):** To justify a ~$19B EV, CBRS must reach roughly **$7–8B of revenue by 2031 at ~18–20% net margins**, then be valued at ~25x. That is roughly a 28% revenue CAGR off 2027 guidance, with margin expansion from ~breakeven today to best-in-class-hardware levels — while competing with Nvidia, AMD, and in-house hyperscaler silicon, and while funding heavy capex.

**Scenario intrinsic value (my own, 11% discount):**

| Scenario | 2031 revenue | Net margin | Exit multiple | Value/share |
|---|---|---|---|---|
| Bear (Nvidia defends, GM stuck ~45%, dilution) | ~$4B | 8% | 18x | **~$30** |
| Base (guidance roughly met, then decelerates) | ~$6B | 15% | 22x | **~$65** |
| Bull (share gains, margins to 22%, multiple holds) | ~$9B | 22% | 28x | **~$150** |

Probability-weighted (25/50/25): **~$78/share**. Against $105.36, the stock trades at a **~25–35% premium to my central intrinsic value**, and the dispersion around that value is enormous — the range of outcomes spans −70% to +40%. For a value investor, the requirement is the opposite: buy at a 20–30% *discount* to a *reasonably narrow* range. On both counts this fails.

I'll also note the reported 38–46% "ROE/ROIC" figures and the analyst price targets ($170–$240, all cut sharply from $273–$330 in August) should not be mistaken for value support — targets fell as the stock fell, from ~$262 to ~$100.

## 4. Management Quality Assessment — 6/10
**Positives:** Founder-led (Andrew Feldman, CEO since 2015) — exactly the owner-operator profile I favor. Extraordinary technical vision, decade-long persistence through a market that didn't want the product, and candid S-1 language ("our solutions struggled to find a home," "lumpy" revenue). Execution on the ramp and capacity build is impressive; new wins at Microsoft, AWS, and Oracle show commercial credibility.

**Concerns, and they are serious:**
- **Related-party value transfer.** G42 was 85% of 2024 revenue, lent ~$1B, and received 33M shares for fractions of a penny. Whether or not it was necessary capital, it transferred an enormous amount of the equity upside to a concentrated insider/customer. Related-party concentration of that scale requires a governance discount.
- **Dilution discipline absent.** Customer warrants (OpenAI, AWS), a large RSU pool, SBC ~10% of revenue, and an explicit plan to raise more capital to fund the ramp. Per-share value is being financed partly by giving away per-share value.
- **Financial conservatism is not cultural.** Negative book equity, customer prepayments funding operations, and a headline GAAP profit that depends on a non-cash accounting gain. All disclosed, but the presentation flatters.
- No buybacks, no dividend, no capital-return track record — unavoidable at this stage, but it means there is no history of disciplined capital allocation to evaluate.

## 5. Investment Verdict: **SELL / AVOID**

Cerebras is a genuinely impressive company with real technology, real customers, and revenue compounding ~70–100%. If it executes on tripling revenue in 2027, this could be worth considerably more. **But it fails every test in my framework:**

- **Circle of competence:** The durability of wafer-scale inference economics against Nvidia over 5–10 years is not something I can underwrite with confidence. The technology is understandable; the *outcome* is not.
- **Moat:** Narrow and unproven. 39–49% gross margins and heavy customer concentration are the opposite of pricing power.
- **Financial quality:** Negative FCF, negative owner earnings, negative book equity, cash flow historically propped up by customer prepayments.
- **Valuation:** ~20x FY26E sales, and my central intrinsic value (~$78) sits ~25–35% *below* the current price. No margin of safety — a negative one.
- **Management:** Excellent on vision and execution; weak on dilution and related-party economics.

At $45–65 I would be interested in learning more. At $105, after a 47% decline, the stock is still priced for a successful outcome with none of the downside priced in. **A falling price is not a margin of safety if intrinsic value is falling too.** Sell, or do not initiate. Rating would move to Hold only on a durable, multi-quarter demonstration of gross margin above 50% and positive operating cash flow — or on a price near $60.

## 6. Key Risks to the Value Thesis
**Risks to the downside (why I avoid it):**
1. **Customer concentration** — OpenAI dominates the $24.6B backlog ($20B deal); G42/MBZUAI was 62–85% of revenue. One renegotiation, delay, or in-sourcing decision resets the thesis.
2. **Nvidia's response** — the incumbent has CUDA lock-in, ~3x the gross margin, and the balance sheet to price aggressively. Jensen Huang's departure is a wildcard that cuts both ways.
3. **Margin structure** — hardware-heavy mix with 39–49% GM plus heavy capex. If margins stall near 45%, the 2031 math breaks.
4. **Financing/dilution** — management is "evaluating financing options" for the ramp; equity issuance plus existing warrants caps per-share upside.
5. **Backlog ≠ revenue** — only ~15% of the $24.6B backlog is expected in the next 24 months; the rest is far-dated and conditional.
6. **Single-source TSMC manufacturing**, export controls, and Mid-East geopolitical exposure.
7. **Lockup expiry** (IPO May 2026) — supply overhang may explain part of the 47% drawdown.
8. **Valuation compression** — the stock has no valuation floor; it trades on narrative.

**Risks to my cautious view (the honest bull case):** revenue tripling in 2027 to ~$2.85B against a ~6.7x forward EV/sales is not an absurd price for a company growing this fast, and margin guidance (47–49%) is improving. Microsoft revenue starting Q1'27 plus AWS and Oracle wins would convert a concentration problem into a diversified customer base. If Cerebras becomes the de facto inference-latency standard while Nvidia is capacity-constrained, my $78 central value is too low and the bull case (~$150) becomes the base case. That is a real possibility — it is simply not one I can buy with a margin of safety, and it is a growth bet rather than a value investment.
