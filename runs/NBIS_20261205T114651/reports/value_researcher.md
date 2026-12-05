# Value Researcher

- Symbol: NBIS
- Elapsed: 64.2s

---
## NBIS — Nebius Group N.V. | Value Investment Analysis
**Price $101.65 | Shares out 292.9M (259.6M A + 33.3M B) | Market cap ~$29.8B | Net debt $8.65B (Q3'26) | EV ~$38.4B**

*Note: FMP's displayed $24.4B market cap counts only Class A. I use the company-reported total of 292.9M shares. Price is 65% below the June 2026 peak (~$287 close).*

---

### 1. Business Quality Assessment — Moat Rating: **None**

Nebius is a European AI cloud ("neocloud"): it buys Nvidia GPUs, builds/leases data centres, and rents compute by the hour to AI developers, plus small optionality in Avride (autonomous driving) and TripleTen (edtech). Revenue has gone from $9.8M (2023) to $529.8M (2025) to a $3.9B annualised run-rate in Q3 2026.

That growth is real and impressively executed. It is not, however, a moat. Going through the five sources:

- **No intangible assets.** No proprietary chip, no exclusive licence, no brand that commands a price premium. The critical input (GPUs) is bought from one vendor on standard terms, available to every competitor.
- **No switching costs.** AI compute is rented by the hour, often on spot or short commitments. Workloads are portable — the industry standard is Kubernetes/Slurm on commodity stacks. Customers dual-source by design.
- **No network effects.** A GPU cluster gets no more valuable because other customers use it.
- **No cost advantage.** Nebius is sub-scale versus hyperscalers (Microsoft, Amazon, Google) that have lower cost of capital, their own silicon, and can subsidise compute to protect their cloud franchises.
- **No efficient scale.** This is the most brutally competitive capital cycle in technology today. Dozens of well-funded entrants (CoreWeave, Crusoe, Lambda, IREN, Oracle, plus every hyperscaler) are pouring hundreds of billions into identical capacity.

The only genuine edge is **speed-to-power** — securing land, grid interconnects, and shell capacity ahead of rivals — plus real operating competence (Nebius built the highest-density GPU deployments in Europe). That is a *temporal* advantage measured in quarters, not a durable one measured in decades.

**Customer concentration is the decisive flaw.** The order book is dominated by a handful of counterparties — most prominently Microsoft (a multi-billion-dollar take-or-pay style capacity agreement) and Meta (~$3B). These are the two best-capitalised companies on earth. They are simultaneously Nebius's customers, its competitors, and its landlords' most likely future self-builders. A supplier deriving most of its revenue from two buyers who could insource has no pricing power. Buffett's test — "would I be terrified if a well-funded competitor appeared with a price 20% lower?" — is failed conclusively: they already have.

**Moat trend over five years:** wide-open → crowded. The moat has *narrowed* as capital has flooded in.

---

### 2. Financial Quality Score: **3 / 10**

| Metric | FY2023 | FY2024 | FY2025 | 9M 2026 |
|---|---|---|---|---|
| Revenue | $9.8M | $91.5M | $529.8M | $1,962.1M |
| Gross margin (ex-D&A) | neg | 52% | 68.6% | 76.7%* |
| GAAP operating margin | -2915% | -437% | -115% | -12.9% |
| D&A | $36M | $86M | $418M | $826M |
| SBC | $31M | $57M | $83M | $197M |
| Operating cash flow | $830M | $246M | $385M | $4,231M |
| **Capex** | $83M | $808M | **$4,066M** | **$15,431M** |
| **Free cash flow** | $746M | -$562M | **-$3,681M** | **-$11,200M** |
| ROIC | -7.4% | -12.1% | -6.4% | n/m (negative) |

*\*Q3 2026 gross margin 77.6%. Note H1-2023/22 figures reflect the pre-divestment Yandex perimeter, not comparable.*

**What is genuinely good:** revenue growth of 571% y/y in Q3 2026; adjusted EBITDA of $465.8M in Q3 (47.5% margin, up from 40.6% in Q2); a GAAP operating *profit* of $50.4M in Q3; gross margin (before depreciation) near 78%; and refusal to pay dividends or buy back stock.

**What disqualifies it as a "great business" on my framework:**

1. **The adjusted EBITDA is an accounting comfort blanket.** It excludes $354.7M of quarterly depreciation — 36% of revenue and rising 258% y/y. After D&A, Q3 gross profit of $761M becomes $406M (41% of sales), and operating margin is 5%. The reported "47.5% EBITDA margin" is not the economics of the business; it is the economics *before paying for the assets that produce the revenue*. For a business whose assets are GPUs with a 5–6 year productive life, D&A *is* a real operating cost — arguably the most important one.

2. **Free cash flow conversion is not poor — it is negative $11.2 billion in nine months.** Owner earnings, on my calculation, were **-$3.57B in FY2025**. That is not a business "reinvesting for growth" in the way a See's Candies or a GEICO reinvests; it is a business consuming capital faster than it generates it and financing the gap externally. Reported operating cash flow of $4.2B in 9M 2026 is flattered by roughly $3.5–4B of working-capital inflow — customers prepaying for capacity. That is a superb funding source and real cash, but it is not repeatable earnings power; note that in Q3 itself, OCF was **-$273M** despite $466M of adjusted EBITDA.

3. **Balance sheet has gone from fortress to levered.** Debt: $0.05B (Dec 2024) → $16.07B (Sep 2026), plus a $3.5B Citi facility announced in October 2026. Net debt $8.65B, up from *net cash* of $2.4B eighteen months ago. Total assets $38.7B against $12.3B of equity — a 3.2x assets/equity ratio and rising. Shareholders' equity has been diluted ~20% in a year (247.7M → 298.0M diluted shares), and 9M 2026 "net income" of $393M is almost entirely non-operating gains (Q1 2026 alone booked +$621M of net income on an operating *loss*), while the company's own **adjusted net loss was -$42.6M**.

4. **Capital intensity is the whole story: 7.9x revenue.** FY2026 capex guidance is ~$27B (raised from $20–25B), and management has guided **$40–45B for 2027** — that is more than 4x my estimate of 2026 revenue, and roughly 1.4x the entire current market capitalisation, spent in a single year.

---

### 3. Valuation Analysis

**The DCF does not work, and that is the point.** With trailing FCF of -$3.7B the standard DCF returns a meaningless output (I ran it; it produces -$0.3B, i.e. garbage). Intrinsic value therefore has to be triangulated from forward economics. Here is the arithmetic that matters:

Q3 2026 PP&E was $21.5B net. Cumulative capex of ~$27B (2026) plus $40–45B (2027) takes gross PP&E toward roughly **$85–90B by end-2027**. On a ~6-year average GPU/server life, **steady-state depreciation alone approaches $14–15B per year.** To earn a 10% pre-tax return on that capital, Nebius would need ~$15B of EBIT plus $15B of D&A — i.e. **~$30B of EBITDA**, which at an *excellent* 50% adjusted EBITDA margin implies **~$60B of revenue.** That is 20x the current annualised run-rate, on assets that are obsolete before they are half-paid-for.

Alternatively, on a unit basis: a GPU costing ~$30k gross (roughly $55–60k fully loaded with networking and datacenter shell) rents for perhaps $8–12k per year at achievable utilisation. That is a ~15–20% gross cash yield on installed cost — before depreciation, power, and overhead. Net of a 6-year life, fully-loaded AI cloud economics land at or *below* cost of capital at prevailing rental prices. There is no margin of safety in a business whose incremental returns hover around WACC and where the marginal dollar of capex is funded by debt at 6–8% and equity issued at whatever price the market offers.

**What the current $38.4B EV is discounting:** ~$1.45B of 2026E adjusted EBITDA (26x), ~11–14x 2026E revenue — but more relevantly, a bull-case where 2027 capex of $40–45B is deployed at a return above cost of capital, funded without punitive dilution, in a market where prices do not fall. That is a reasonable *hope*; it is not a valuation with a cushion.

**Scenario framework (per share, ~298M diluted):**

| Scenario | Assumptions | Value |
|---|---|---|
| **Bear** (AI capacity oversupply 2028; pricing -30%; utilisation 70%) | Revenue stalls ~$6B; D&A $12B+ crushes EBIT; dilution to shore up balance sheet | **$0–25** |
| **Base** (guidance delivered, returns ≈ WACC) | FY2028 revenue ~$12–14B, adj EBITDA ~$6B, D&A ~$11B, interest ~$1.5B | **$60–110** (no margin of safety) |
| **Bull** (compute scarcity persists to 2030; 50% EBITDA margins hold on $25B+ revenue) | ROIC recovers above 12% by 2029 | **$200–280** |

Even the **base case at the midpoint (~$85)** is below the current price. I require a 25–30% discount to intrinsic value; the base case offers none, and the dispersion between bear and bull is a factor of ten — which is itself the definition of a speculation rather than an investment.

**Peer comparison:** the tool returned a peer median P/E of 25.1x against Nebius's meaningless trailing 308x. Sector-peer screens group NBIS with AAPL/NVDA/MSFT, which is analytically useless here; there is no clean multiple-based read-across. I flag this as a data gap rather than pretend otherwise.

---

### 4. Management Quality Assessment — **Good operators, questionable allocators**

**Positives:** Founder-led — Arkady Volozh (who built Yandex) is genuinely one of the most capable technical operators in Europe, with deep personal share ownership and skin in the game. Execution against impossible timelines has been real: revenue up 7x in nine months, adjusted EBITDA from -$5.2M to +$466M in four quarters, and the Microsoft and Meta agreements are evidence of commercial credibility. Disclosure is above average (quarterly shareholder letter, segment detail, ARR disclosure). No dividends when cash is needed — correct.

**Negatives, and they are material:**
- **Capital allocation is the anti-Buffett.** Debt has gone from ~zero to $16B and equity issuance is running at ~20% of shares per year. Growth is being *bought* with other people's money.
- **Guidance discipline:** capex guidance has been marked up repeatedly and violently ($2B → $5B in 2025; $20–25B → $27B in 2026; $40–45B for 2027). Each raise has required fresh financing. This is the classic signature of a capital-intensive land-grab whose cost is only visible in arrears.
- **Empire-building risk** is high: Avride (robotaxis) and TripleTen (edtech) are unrelated to the core and consume attention and capital. Combined with the practice of raising capital *into* a rising share price, the incentive to prioritise scale over per-share value is strong.
- **Q3 2026 was the tell:** revenue beat, adjusted EBITDA beat, and the stock fell — on delayed deliveries and the capex raise. The market is beginning to price what the income statement already told us: this is a financing story as much as a growth story. Baird cut its target from $340 to $200 in November.

---

### 5. Investment Verdict: **SELL / AVOID (a pass, not a short)**

I cannot underwrite Nebius, and the reason is structural rather than cyclical.

**It fails every gate in my process:**
- **Circle of competence:** the duration of AI compute demand, GPU rental pricing five years out, and the residual value of depreciating silicon are not knowable. Not within my competence, and I suspect not within management's either.
- **Moat:** none. Commodity product, commodity input, two dominant customers who are also competitors, and a widening field of identical competitors.
- **Returns on capital:** ROIC has been negative in each of the last four years; the incremental build-out is unlikely to clear WACC at current rental economics.
- **Balance sheet:** net debt $8.65B and rising, against $27B then $40–45B of annual capex. This is a business that is now structurally dependent on capital markets remaining open and generous.
- **Margin of safety:** my base case (~$60–110/share) sits at or below the $101.65 price. There is no discount to intrinsic value — there is a wide distribution of outcomes masquerading as one.

A fair price for a wonderful business is a bargain. A fair price for a capital-destroying, leverage-dependent, no-moat business is overpayment. The 65% drawdown from June's peak does not create value here, because the intrinsic value fell faster than the price.

**What would make me revisit:** (1) GPU rental pricing holding firm for four-plus consecutive quarters *while* Nebius reports positive GAAP EPS after D&A and SBC; (2) free cash flow approaching breakeven, with capex falling as a percentage of revenue; (3) revenue reaching ~30% of gross PP&E, demonstrating the asset base can actually support itself; (4) net debt/EBITDA below 1.5x. At that point the business — perhaps at a much higher share count — might be investable. Today it is a well-run, intelligently financed capital incinerator with excellent top-line optics.

---

### 6. Key Risks to My Thesis (i.e. how I could be wrong)

1. **Compute scarcity persists into 2029–2030.** If AI inference demand keeps outrunning supply, pricing holds, and Nebius's revenue compounds 100%+ for two more years, the asset base gets "grown into" fast and the bear math inverts. Revenue really did grow 7x in nine months; 5x more is not fantasy.
2. **Contracted backlog de-risks utilisation.** The Microsoft and Meta agreements are large, long-dated, and partially prepaid — the $4.2B of 9M-2026 operating cash flow is evidence of real customer commitment, not just paper.
3. **Longer useful lives than I assume.** If GPUs remain productive for 7–8 years (some A100s have), my depreciation cliff is overstated by 25–40% and base-case intrinsic value rises into the $150–200 range.
4. **Software mix shift.** The Token Factory / inference stack and acquisitions like Inferize could lift margins above commodity levels and create genuine switching costs over time.
5. **Strategic scarcity value.** A hyperscaler short of capacity could acquire the platform — a floor that fundamental value does not provide.
6. **The stock is already down 66%.** Screens will show it as "cheap on 2028 estimates." Momentum reversals of this magnitude are expensive to be on the wrong side of, and I would not initiate a short at these levels even though I would not own the equity.

---

**Data gaps (noted honestly):** exact year-end 2026 ARR target and 2027 revenue guidance were not retrievable from primary sources within budget (one page blocked); sector-peer EV/EBITDA comparables are unavailable, so all valuation work is absolute/asset-based. Figures for FY2021–2022 in the income statement reflect the pre-divestment Yandex perimeter and should be disregarded for trend purposes. All other figures are from company-reported Q3 2026 results (filed 12 Nov 2026).
