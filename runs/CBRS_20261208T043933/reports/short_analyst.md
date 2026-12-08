# Short Analyst

- Symbol: CBRS
- Elapsed: 77.5s

---
I have sufficient evidence. Two corrections to my own initial read matter for intellectual honesty, and I'll flag them explicitly below.

---

# CBRS — Cerebras Systems: Forensic Short Analysis
**Price $98.28 · ~226–239M sh · Mkt cap ~$22.3B · Net cash ~$5.9B · EV ~$16.4B**

---

## 1. Earnings Quality Assessment: **LOW**

| Metric | FY2025 | Signal |
|---|---|---|
| Accruals ratio | **+0.107** | Warning (>0.05) |
| Cash conversion (OCF/NI) | **−0.04x** | Severe failure |
| FCF conversion (FCF/NI) | **−1.65x** | Severe failure |
| Composite quality score | **19 / 100** | Poor |
| Beneish M-Score | **5.37** | "Likely manipulator" |
| Piotroski F-Score | 5 | Moderate |

**The headline FY2025 profit is an accounting artifact.** Revenue $510.0M (+75.7%), gross profit $199.1M — but an **operating loss of −$145.3M**, yet *reported net income of +$237.8M*. The entire ~$383M swing is non-operating. Drilling into Q2'25 alone: revenue $103.3M, operating income **−$57.2M**, net income **+$309.5M** — a ~$367M non-cash fair-value gain in a single quarter. Strip it and FY2025 was a ~$(130)M net loss. Management also reports "EBITDA" of $279.3M for a year in which **operating cash flow was −$10.5M**. That is not EBITDA; it is a mark-to-model gain wearing a capex costume. Note also a $1.10 computed EPS vs. $0.41 reported (~$150M of preferred accretion/dividends) — pre-IPO, benign, but it confirms the preferred sat ahead of common.

## 2. Key Red Flags Found

1. **Receivables have blown out on a quarterly basis — the single best forensic finding.** Annual data looks clean (FY25 AR −51% vs revenue +76%), which is why the annual screen misses it. But DSO by quarter: **38 days (Dec'25) → 46 → 83 → 109 days (Sep'26)**. AR went $71.5M → $252.8M (+254%) while quarterly revenue rose 171.4 → 210.8 (+23%). Q3'26 working capital drain: **−$432.3M** in one quarter, ~2x quarterly revenue. This is either extreme channel-stuffing into the OpenAI/AWS ramps or a collapse in collection quality. Follow the cash: it isn't arriving.
2. **Gross margin is in free-fall, not expanding.** 42.3% (FY24) → 39.0% (FY25) → 44.6% (Q1'26) → **14.2% (Q2'26) → 20.0% (Q3'26)**. Against guided "adjusted" GM of 36–38%, the GAAP gap is ~20+ points. Management response was that guidance was "misunderstood."
3. **Growth is dilutive, not accretive.** 9M'26 gross profit $153.9M (26.3%) vs. opex annualizing >$1.1B (Q3'26 R&D ≈$178M, SG&A $88M). Every incremental revenue dollar arrives at ~20% margin.
4. **Capex at 1.8x revenue.** 9M'26 capex ≈$1.05B vs. revenue $584M; Q3'26 alone capex $497M + OCF −$341M = **−$839M FCF**. Cerebras is converting from a chip designer into a depreciating compute landlord competing with CoreWeave and its own customers.
5. **Asset Quality Index 18.28 and DEPI 2.64** (Beneish components). AQI signals a huge build in "soft" non-current assets (prepaid wafer capacity, cloud equipment); DEPI signals a *declining depreciation rate* — assets being written off more slowly, which flatters margin. Both are classic capitalisation/earnings-management levers.
6. **Customer concentration / related-party cast.** FY2025: **MBZUAI 62% + G42 24% = 86%** of revenue — two UAE state-linked entities, and G42 is also a Cerebras *investor and convertible noteholder*. Revenue from a shareholder, in an export-control-sensitive jurisdiction, is the definition of a non-arm's-length loop. The OpenAI $20B+ / 750MW deal swaps one single-counterparty dependence for another.
7. **Q2'26 cash-flow anomaly:** $416.7M tagged as "share repurchase" in the same quarter capex was $416.9M — likely a tagging artifact, but I could not resolve it. Unverified; flagged, not asserted.

## 3. Beneish & Accruals — an important caveat

I will not oversell this. **A raw M-Score of 5.37 is mechanically inflated** for a hypergrowth, capex-heavy company: SGI 1.757, GMI 1.083, AQI 18.28, DEPI 2.64 all inflate the score by construction. This is *not* arithmetic proof of fraud. What survives that caveat, because it is growth-independent, is **TATA = 0.107** (accruals at 10.7% of assets, cash conversion negative) and **DEPI 2.64**. Those two are genuine.

Likewise, **Altman Z of 0.327 is a model artifact, not a solvency signal.** It is computed on FY2025 book equity, which was negative (−$579M) only because ~$1.93B of convertible preferred was carried as a liability (the two 2025-12-31 balance-sheet snapshots differ by exactly that amount). Post-IPO the company holds **$7.36B cash, $9.16B equity, current ratio 5.3**. Anyone shorting this on a "distress" Z-score is shorting the wrong thing.

## 4. Competitive Threat Assessment: **Elevated**

The 20% GAAP gross margin *is* the competitive read-through. Inference is in a price war: Nvidia's Rubin/Blackwell with 192GB+ HBM per package against Cerebras's 44GB on WSE-3, Groq and SambaNova at low latency, and hyperscaler ASICs (TPU, Trainium, MTIA) whose owners are simultaneously Cerebras's announced customers. WSE-3 is a genuine engineering moat — but the moat is at the *chip*, while the margin erosion is at the *system*: irrelevant if you can't price it. Shift to cloud (nearly 4x YoY) is a shift toward lower-margin, capital-hungry, commoditising revenue.

## 5. Management & Governance: **Amber → Red**

- **30 Form 4 filings between Aug 25 and Dec 3, 2026**, clustered post-lockup expiry (~Nov 10, 2026): 3 on 9/8, 3 on 9/30, 4 on 11/20, and 12/1–12/3. Post-lockup clusters of this density are overwhelmingly sales. **Gap: my data source returns filing metadata only, not transaction direction or size — I could not verify net insider selling.** Treat as a timing red flag, not proof.
- Serial promotion vs. delivery: "record revenue" press releases alongside a 20% GAAP gross margin and −106% GAAP operating margin.
- No 10-K available (foreign/private history, first public year), so no audited risk-factor text to review — a genuine diligence gap for a $22B issuer.
- Q1'26 10-Q filed 2026-06-24, weeks after the quarter, in the IPO window. Not a violation, but a compressed reporting calendar worth monitoring.

## 6. Short Thesis Summary

**The credible bear case:** CBRS is not a fraud; it is a *quality-of-earnings and unit-economics* short. Reported growth is being purchased at ~20% gross margin while receivables, at 109 days DSO, outrun collections by 10x. The one "profitable" year in the record was manufactured by a $367M mark. Consensus needs $3.06B of 2027 revenue (+~283% from FY26E ~$800M) and $7.47B by 2028 at a 30% EBITDA margin — on a business that currently delivers 20% GAAP GM with a >$1B opex base. When OpenAI and the UAE sovereigns are your counterparties *and* your shareholders, revenue quality is not arm's length until cash proves it.

**The case against me — and it is strong:**
1. **It is already down 68%.** $311 day-one close → $98.28. From the $386 high, −72%. The Strong Short was in May, not December.
2. **Contracted backlog is real:** OpenAI $20B+ through 2028 (750MW), AWS Bedrock distribution. At 5.4x 2027E sales and 2.2x 2028E, the stock is *not* expensive if even half the ramp lands.
3. **$5.9B net cash** = ~8–9 quarters of runway at Q3'26 burn. No solvency clock, no forced raise, no bankruptcy catalyst. Shorts have no timer.
4. Q2'26's 14.2% GM is probably distorted by IPO-window SBC ($377M) and depreciation timing; Q1'26 at 44.6% shows the underlying can be better. Mean reversion to the high-30s guts the bear margin thesis.
5. Beta 1.85, ±18% single-day moves, 30M-share IPO float — a crowded, expensive borrow with vicious squeezes (it went $78 → $128 in two weeks in November).

## 7. Contrarian Rating: **SHORT — but sized small, and it is a valuation short, not a fraud short**

Not "Strong Short": the accounting red flags are real but *known-by-now* red flags, the balance sheet is fortress-like, and the contracted backlog could genuinely produce hypergrowth. Not "No Edge": the quarterly DSO blowout and the 20-point GAAP/non-GAAP gross margin gap are materially underappreciated, and consensus 2027–28 numbers are hockey sticks with no demonstrated path to margin.

**How I would express it:** short into strength on any rally above $130 (where EV/S returns to ~28x TTM), not at $98 after a 68% drawdown. Size ≤50bps — the volatility and squeeze risk argue for a small, index-hedged position. **Kill the thesis** if two consecutive quarters show DSO falling back under 60 days *and* GAAP gross margin holding above 35%. **Add** if Q4'26 shows DSO above 110 days, AR growth again exceeding revenue growth by >2x, or any restatement of the OpenAI contract's accounting.

---
**Honest gaps:** insider transaction direction unverified (metadata only); no 10-K/risk-factor text available; Q2'26 $416.7M "repurchase" line unresolved; peer multiple comparison limited to megacap semis (NVDA $3.15T, AVGO $1.48T) which are not true comparables.
