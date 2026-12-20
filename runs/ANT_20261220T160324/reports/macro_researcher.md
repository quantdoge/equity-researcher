# Macro Researcher

- Symbol: ANT
- Elapsed: 61.1s

---
# MACRO ASSESSMENT — Anthropic PBC (NASDAQ: ANT)

**As of 20 December 2026** | FRED data through 18 Dec 2026

---

## 1. Macro Environment Summary

**Stance: TRANSITIONAL — "nominal boom, tightening financial conditions."** This is the most important framing for ANT. The real economy is running hot (Q3 2026 real GDP **+4.3%**), inflation is stuck near **3.7%**, and the Fed has stopped easing. But the *financial* side of the macro equation — which is what a $2.1T long-duration AI equity actually trades on — has deteriorated materially since September.

Three observations define the regime:

- **The Fed is done cutting, and may not be done hiking.** Effective fed funds sits at **3.88%** (Nov 2026), up from a **3.63%** trough held May–Jul 2026. The Fed cut from 5.33% to 3.63% through 2025/early-2026, then reversed 25bp in Aug/Sep/Oct 2026 as H1 inflation re-accelerated.
- **The curve is bear-steepening, not normalising.** 2Y **4.68%**, 10Y **4.97%**, 30Y **5.34%**, 2s10s **+29bp**. The front end sitting **80bp above** the funds rate is the market pricing *no cuts*, which is unusual and hostile to duration.
- **Credit has cracked even as equities melt up.** US HY OAS widened from **2.66% (21 Sep)** to **3.71% (17 Dec)** — **+105bp in under three months**. That divergence between record equity risk appetite and widening credit is the single most important macro signal of this quarter.

---

## 2. Key Macro Variables Table

| Variable | Latest | Prior / Reference | Direction | Source |
|---|---|---|---|---|
| Real GDP growth (SAAR) | **4.3%** (Q3 2026) | 2.2% Q2; 2.5% Q1; 0.2% Q4'25 | ▲ Re-accelerating | A191RL1Q225SBEA |
| CPI y/y | **+3.73%** (Nov 2026)¹ | +3.72% Sep; 6-mo annualised **+1.93%** | ▬ Sticky, decelerating | CPIAUCSL |
| CPI m/m | **−0.08%** (Nov 2026) | −0.08% Oct; +0.35% Sep | ▼ Cooling | CPIAUCSL |
| Fed Funds (effective) | **3.88%** (Nov 2026) | 3.63% trough (May–Jul '26) | ▲ Hiked, on hold | FEDFUNDS |
| 2Y / 10Y / 30Y UST | **4.68 / 4.97 / 5.34** | 10Y 4.13% (Feb '26) | ▲ +84bp since Feb | GS10 / curve |
| 2s10s spread | **+29bp** | Not inverted | ▲ Bear steepener | Yield curve |
| Unemployment | **4.0%** (Nov 2026) | 4.5% Nov '25 | ▼ Tightening | UNRATE |
| Nominal PCE y/y | **+6.4%** (Oct 2026) | +4.8% (Jan '26) | ▲ Nominal boom | PCE series |
| Broad USD (DTWEXBGS) | **125.16** (11 Dec) | 118.66 (1 Sep); 120.92 (30 Jun) | ▲ **+5.5% since Sep** | DTWEXBGS |
| HY OAS | **3.71%** (17 Dec) | 2.66% (21 Sep) | ▲ **+105bp widening** | BAMLH0A0HYM2 |
| Real fed funds | **≈ +0.15%** | — | Neutral, mildly restrictive | Calc |

¹ *Feed reports 3.42% y/y; my calculation from index levels (337.196 vs 325.063) gives 3.73%. Oct 2025 CPI/UNRATE observations are null (collection gap), so I use Sep 2025 as reference. I use 3.73% throughout.*

**Inflation's internal structure matters:** Jan→May 2026 ran at a ~7% annualised pace (326.6 → 334.0), then May→Nov 2026 ran at **+1.93% annualised** (334.0 → 337.2). The Fed hiked into a spike that had already broken.

---

## 3. Company-Specific Macro Impact

Anthropic is the **maximum-duration asset in the U.S. equity market**: $2.13T market cap, IPO'd 19 Nov 2026, near-zero current earnings, with ~85–90% of intrinsic value in a terminal value beyond 2032. That single fact dictates which macro variables matter.

| Macro Variable | Impact on ANT | Mechanism |
|---|---|---|
| **30Y at 5.34% / 10Y at 4.97%** | **Strongly NEGATIVE** | Longest-duration equity in the market. Illustratively, in a Gordon framework (WACC 9%, g 4%), a **+50bp WACC is worth roughly −18%** of value. The 10Y is +84bp since Feb 2026 — a valuation headwind of the order of 20–25%, offset only by earnings revisions. |
| **Fed on hold / 2Y 80bp over funds** | **NEGATIVE** | No policy tailwind priced. Market is discounting hikes. Removes the multiple-expansion lever ANT's 2027 story leans on. |
| **Real GDP +4.3%, UNRATE 4.0%** | **POSITIVE** | Enterprise IT/AI budgets are pro-cyclical. Strong nominal GDP (+6.4% PCE y/y) and a 4.0% unemployment rate support seat expansion, up-tiering, and token-consumption growth. This is the strongest macro support for the model. |
| **CPI 3.7% / sticky** | **NEUTRAL to POSITIVE** | Cost base is *compute + talent*, not goods. Inference cost per token falls structurally faster than CPI. Pricing power is exceptional. Wage inflation for ML talent is real but immaterial vs. compute. |
| **HY OAS +105bp; AI credit supply** | **Strongly NEGATIVE** | **The key second-order risk.** ANT's compute is rented from AWS (Trainium) and Google Cloud (TPUs) — balance sheets financed in credit markets. AI-related debt issuance is running >$500bn with hyperscaler capex plans of $1.2–1.5T for 2027. Wider spreads raise that funding cost and can force capex trims → **direct constraint on ANT's revenue ceiling**. Note also the ~$575bn of ANT equity held by AMZN/GOOG: a circular funding loop that transmits an ANT drawdown back into its own suppliers. |
| **Broad USD +5.5% since Sep** | **NEGATIVE** | Translation headwind on international revenue (enterprise AI is ANT's international growth engine), plus a price-competitiveness edge for non-US alternatives. |
| **Memory/HBM & foundry costs** (MU $912bn, SKHY $939bn, TSM $1.84T) | **NEGATIVE (input inflation)** | Rising HBM/advanced-packaging costs feed directly into inference COGS. Tariffs on semis transmit here indirectly — ANT is asset-light on hardware but not insulated from its price. |
| **Geopolitical / export controls** | **NEGATIVE (tail)** | News flow around restricting Claude use for training competing models ("distillation", China model training) plus the states' AI safety lawsuit represent policy risk with macro-geopolitical roots. |

**Market context:** ANT opened its 19 Nov IPO at $111.50, closed day one at **$97.17** (−13%), bottomed at **$73.85** on 25 Nov, and closed **$155.07** on 18 Dec — **+110% off the low, +60% in 14 sessions**, driven by Nasdaq-100 inclusion (~$19bn of forced JPMorgan-estimated index buying). That rally is *company-specific and flow-driven, not macro-driven*. Beta is reported as 0 due to insufficient trading history — a data gap; do not rely on it.

---

## 4. Macro Risk Rating: **UNFAVOURABLE (mildly)**

**Rationale:** Real-economy conditions are genuinely supportive — 4.3% growth, 4.0% unemployment, 6.4% nominal consumption growth. If ANT traded at 20x earnings, this would be a *Favourable* backdrop.

It does not. At $2.13T on back-end-loaded cash flows, the dominant macro transmission channel is the **discount rate and the cost of AI-infrastructure credit**, and both moved against the company in Q4 2026:

- 30Y at **5.34%** with the 10Y **+84bp** from its February trough
- The market pricing **hikes, not cuts** (2Y 80bp over funds)
- HY OAS **+105bp** in three months, with AI-specific spreads diverging from the broader market
- Broad USD **+5.5%** in 3.5 months

Net: strong demand tailwind, hostile valuation/credit headwind. The headwind is larger at this multiple. **Rating: Unfavourable**, with the explicit caveat that this is a *discount-rate and financing* judgement, not a demand judgement.

---

## 5. The Macro Scenario That Could Materially Surprise — **BULL: The Front End Is Priced Wrong**

The consensus trade embedded in the curve is that the Fed's next move is a hike. **The inflation data does not support it.** CPI has run at **+1.93% annualised over the last six months**, headline fell **−0.08% m/m in both October and November**, and real fed funds is already marginally positive at **+0.15%**. The 2026 inflation spike was an H1 event that has already broken.

If the Fed's next move is a **cut rather than a hike**, the **2Y at 4.68%** has 75–100bp of excess premium to unwind. For an asset whose value is 85–90% terminal value, a 100bp rally in the 2Y with a concurrent 50bp decline in the 10Y is worth roughly **+20–30% on the multiple alone** — on top of whatever the earnings trajectory delivers. Add a compression in HY OAS back toward 3.0%, which restores hyperscaler capex financing, and you get a double-barrelled re-rating. **Nothing in the equity price reflects this: the market is positioned for hikes while the inflation run-rate is 1.9%.**

**Bear tail (secondary, lower probability, higher severity):** if HY OAS extends from 3.71% toward 5%+ and the 30Y breaks 5.75% on fiscal supply, the AI-capex financing chain seizes. Hyperscalers trim 2027 capex guidance, compute availability to ANT tightens, and a $2.1T multiple with no earnings cushion de-rates violently — my estimate is **−40% to −55%**, transmitted simultaneously through the discount rate *and* the revenue ceiling. Watch HY OAS as the leading indicator; it is the single cleanest early warning for this position.

---

### Data gaps (disclosed)
- Beta reported as **0** — no reliable trading history; factor sensitivity cannot be estimated.
- No financial statements tool available; leverage, cash burn, and debt maturity profile unverified. Rate-sensitivity conclusions rest on market cap and business model, not balance-sheet data.
- PCE provided only as a nominal level series (not a price index); used for nominal-growth cross-check only.
- Oct 2025 CPI and UNRATE observations are null (collection gap) — Sep 2025 used as reference base.
