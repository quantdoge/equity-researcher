# Value Researcher

- Symbol: IONQ
- Elapsed: 62.8s

---
I now have everything needed. The picture is unambiguous, and I can write the analysis.

---

# IonQ (NYSE: IONQ) — Value Investment Analysis
**Price:** ~$28.88 (Nov 13, 2026 close; latest profile quote $31.21) | **Market cap:** ~$12.5–13.5B | **Shares out:** ~432M
**Sector/Industry:** Technology / Computer Hardware (quantum computing + SkyWater foundry)

## 1. Business Quality Assessment — Moat Rating: **None** (yet)

IonQ is a genuine technology pioneer: trapped-ion quantum computers, a vertically integrated stack (computing, networking, sensing, security), the only trapped-ion firm advanced to Stage C of DARPA's Quantum Benchmarking Initiative (up to $300M program value), an NVIDIA on-premise Superion 256 deployment, and a $1.2B remaining performance obligation (backlog). Revenue is real and compounding violently — FY2026 guidance raised to **$505–515M** from $130M in FY2025, with Q3 2026 revenue of $173.8M (+336% YoY), the sixth consecutive record quarter.

That is an impressive *commercial trajectory*. It is not a moat. The evidence against a durable competitive advantage:

- **No pricing power — the opposite.** Gross margin has compressed relentlessly: **63.2% (2023) → 52.2% (2024) → 40.4% (2025) → 21.9% (Q3 2026)**. A business with pricing power does not see gross margin halve twice while revenue triples. Mix is shifting toward hardware deployments and — critically — the **SkyWater foundry**, which supplied $83.5M of Q3 revenue at inherently low semiconductor-foundry economics.
- **Growth is materially inorganic.** Half of Q3 revenue came from SkyWater (acquired July 31, 2026). Oxford Ionics, ID Quantique, Capella, Vector Atomic and Elisity were all acquired. Goodwill + intangibles ballooned to **$4.37B — 56% of total assets**. Organic "IonQ Platform" growth of 127% is good but half the headline rate.
- **Switching costs are low.** Access is delivered through AWS Braket, Azure Quantum and Google Cloud — IonQ sits *inside* a distribution channel it does not control, alongside IBM, Rigetti, Quantinuum and others. Customers can and do multi-source.
- **Returns on capital are catastrophically negative** — ROIC of **-16.5% (2025)** and worse before the equity cushion arrived. There is no "ROIC > WACC consistently" test to pass here; the test hasn't begun.
- **The core technical question — which qubit modality wins at fault-tolerant scale — is genuinely unknowable today.** That is, by definition, outside my circle of competence. I can underwrite a business model; I cannot underwrite a physics race.

**Verdict on moat:** Intangible assets exist (patents, talent, government validation, brand with the DoD), but they have not translated into pricing power or returns on capital. Rate **None / unproven**.

## 2. Financial Quality Score: **1 / 10**

| Metric | FY2023 | FY2024 | FY2025 | 9M 2026 |
|---|---|---|---|---|
| Revenue | $22.0M | $43.1M | $130.0M | $318.6M |
| Gross margin | 63.2% | 52.2% | 40.4% | **21.9% (Q3)** |
| Operating income | -$157.8M | -$232.5M | -$633.7M | **-$1,041.8M** |
| Free cash flow | -$92.5M | -$123.7M | -$299.6M | **-$605.3M** |
| Owner earnings (NI + D&A – capex) | -$161.1M | -$331.0M | -$444.8M | deeply negative |
| Stock-based comp | $69.7M | $106.9M | $312.0M | **$417.3M** |

- **FCF conversion:** Not applicable — FCF has been negative every year of public life and **Q3 2026 alone burned $331.9M**, an annualized >$1.3B run-rate. Adjusted EBITDA was **-$133.6M in the quarter**.
- **The one genuine strength — the balance sheet.** Pro forma for the $2.0B October 2026 offering, IonQ holds **~$3.7B in cash and investments** against only $154M of debt: roughly **$3.5B net cash**. That is real optionality and buys years of runway.
- **Dilution is the hidden tax.** Diluted shares went from **197.7M (2022) to 400.9M (Q3 2026) to ~432M now — ~119% dilution in four years**, with another 12% added by the October offering. Per-share value creation has lagged enterprise progress dramatically.
- **SBC is 130%+ of revenue.** $417M of non-cash comp against $319M of 9M revenue is not a rounding error; it is the business model funding itself with shareholder equity.
- **Reporting quality:** GAAP net income of +$564M in Q3 and +$805M in Q1 2026 — while operating losses exceeded $1B — are **non-cash warrant mark-to-market swings**. Any investor anchoring on headline EPS is being misled. Ignore it; the operating line is the truth.

**Score: 1/10.** (One point for the fortress liquidity position.)

## 3. Valuation Analysis — Intrinsic Value ≈ **$10–16/share** (base), Bull ceiling ~$40

The supplied DCF model is unusable (negative base FCF, so it discounts negative numbers to a nonsensical -$21M). I'll build the valuation on scenario economics, which is the only honest method for a pre-profit growth asset.

**Current setup:** Market cap ~$12.5B at $28.88; net cash ~$3.5B → **EV ≈ $9.0B**. That is **~17.5x FY2026E sales** ($510M) and **~9x** even on an aggressive $1.0B 2027 estimate — for a business with 22% gross margins and negative EBITDA.

**Scenario analysis (2030 earnings power, discounted 4 years at 13%):**

| Scenario | 2030 Revenue | Gross margin | Op margin | Owner earnings | Exit multiple | Value/share |
|---|---|---|---|---|---|---|
| **Bear** (competitor wins; commoditized hardware) | $1.2B | 30% | 5% | ~$50M | 20x | **~$2** |
| **Base** (solid niche leader) | $2.0B | 35% | 15% | ~$200M | 25x | **~$7** |
| **Bull** (fault-tolerant leadership) | $4.0B | 45% | 28% | ~$800M | 35x | **~$40** |

Probability-weighted at 35% / 45% / 20%: **~$12–14/share**. Even the *bull* case — a genuinely successful, $4B-revenue, 28%-margin quantum leader — yields only ~$40, i.e., ~35% above today's price after four years of flawless execution. **You are being asked to pay today's price for the bull case.**

**Implied expectations:** At $28.88 the market is discounting ~$4B+ of 2030 revenue at high margins with near-certainty. There is no margin of safety — there is a **negative** margin of safety. Applying my required 25–30% discount to a $13 central estimate gives a maximum acceptable purchase price of **$9–10/share**.

**Peer framing:** The sector-peer tool returned mega-cap Technology (AAPL, MSFT, NVDA) — not meaningful comparables. The `compare_peer_valuations` median P/E of 25.6x is likewise a cross-sector artifact. I note the gap honestly: **no valid peer multiple exists for pre-revenue-profit quantum computing**; EV/Sales against a basket of unprofitable deep-tech names would simply reveal that the entire group trades on narrative. Sell-side price targets of $43–80 are momentum/optionality markers, not intrinsic-value work.

## 4. Management Quality Assessment — **Poor on capital allocation**

Niccolo de Masi is a formidable promoter and capital raiser. That is not the same as a good steward.

- **Serial acquisition / empire building:** Oxford Ionics, ID Quantique, Capella, Vector Atomic, SkyWater (~$1.4B+), Elisity — within roughly 18 months. Goodwill is now 56% of assets. None of these has a track record inside IonQ, and integration risk is being layered on top of technology risk on top of commercial risk. Buffett's test — "value-accretive vs. empire building" — tilts clearly toward the latter.
- **The dilutive instinct is reflexive:** ~119% share count growth since 2022, then a **$2.0B equity raise in October 2026** — executed after the stock had already fallen from ~$80 to ~$34. Raising capital into weakness, while still holding ~$1.7B, is not disciplined stewardship; it is defense of the growth narrative at shareholders' expense.
- **Compensation:** SBC of $417M in nine months against $319M of revenue tells you who is being paid and with whose ownership stake.
- **Positives:** CEO/Chairman combined role, heavy government/defense relationships, genuine DARPA and NVIDIA validation, no debt abuse, a founder-adjacent technical bench post-Oxford Ionics. Dividends and buybacks: none, and appropriately so — though that offers no shareholder return.

Net: **honest about the technology, undisciplined with the balance sheet.** Management quality: poor for a value investor.

## 5. Investment Verdict: **SELL / AVOID**

This is a remarkable company and an unattractive investment.

- **Business quality:** no demonstrable moat; gross margins *falling* as revenue scales; growth substantially acquired.
- **Financial quality:** 1/10 — negative owner earnings, accelerating cash burn (~-$330M/quarter), SBC exceeding revenue, and a shareholder base diluted ~120% in four years.
- **Valuation:** intrinsic value ~$10–16/share versus ~$29 today; **EV ~17.5x forward sales** for a 22%-gross-margin, EBITDA-negative business. My required entry price is **under ~$10**.
- **Circle of competence:** the winning qubit modality is unknowable. Buffett's rule applies directly — when you cannot underwrite the outcome, you pass, no matter how exciting the story.

**Action:** Sell / avoid. For anyone who insists on maintaining exposure to quantum optionality, size it as a venture-style lottery ticket (≤1% of a portfolio, sized to zero, with the explicit acknowledgment that the cash flow value is deeply negative) — never as a core value holding.

**What would change my mind:** sustained gross margin *expansion* toward 50%+ on organic revenue; FCF breakeven visible on a 24-month horizon; a demonstrated fault-tolerant system with paying enterprise customers; and capital allocation that stops issuing shares at trough prices. Until then, the price already discounts the miracle.

## 6. Key Risks to the Value Thesis (i.e., to my Sell call)

1. **Technology inflection:** a credible fault-tolerant milestone (e.g., logical qubits at scale) would justify re-rating the entire model upward — my bull case is deliberately generous, but a true breakthrough could exceed it.
2. **Government anchor contracts:** DARPA Stage C (up to $300M), AFRL, and defense relationships can create large, lumpy, high-visibility revenue that surprises to the upside.
3. **Balance sheet optionality:** $3.7B of cash lets management buy growth, subsidize pricing to win share, or survive a downturn that kills smaller rivals — a legitimate competitive weapon.
4. **Short squeeze / narrative dynamics:** beta of 3.4, ~40% drawdowns within weeks, and heavy retail/ETF ownership mean the stock can trade far above fundamental value for extended periods. Being right on value and early on timing is indistinguishable from being wrong.
5. **Consolidation:** as the best-capitalized pure-play, IonQ could become the sector's consolidator and, in the bull case, own the standard.

**Data caveats:** Peer-multiple comparison is not meaningful (sector tool returns mega-cap hardware/software). FY2026 figures are 9M actuals plus company guidance; the DCF tool was unusable on negative FCF and was replaced with scenario analysis. All figures reported in USD.
