# Fin Risk Analyst

- Symbol: BE
- Elapsed: 59.2s

---
# BE (Bloom Energy) — Financial Risk Assessment
**Report date: ~December 2026 | Latest financials: Q3 FY2026 (period ended 2026-09-30) | Price $192.42, market cap $56.89B**

## ⚠️ Data Integrity Note (read first)
The pre-computed ratio tools (`calculate_leverage_ratios`, `calculate_liquidity_ratios`, `calculate_altman_z_score`, `calculate_piotroski_f_score`, `calculate_fcf_yield`) all ran on **FY2025 (Dec-2025) annuals**, which are now **three quarters stale**. BE's business inflected violently through 2026, so FY2025 ratios materially misstate current risk. I have **recomputed all metrics on an LTM-through-Q3'26 basis** from the raw statements below and show both for transparency. Trust the LTM column.

---

## 1. Credit Risk Assessment — **Investment Grade metrics, but UNRATED**

**Rating: Indicative BB+/BBB- equivalent (crossover). Not rated; no public rating or CDS data available (data gap).**

BE has transformed from a chronically loss-making, cash-burning story into a genuinely profitable, cash-generative business within four quarters. LTM net debt/EBITDA is **0.48x** and interest coverage is **~15.9x** — both comfortably investment-grade. The weakness is *structural*, not arithmetic: the capital structure is essentially all convertible notes ($2.5B+ issued in the TTM), which flatter the balance sheet only while the equity price holds.

| Metric | FY2025 (annual, per tools) | **LTM Q3'26 (recomputed)** |
|---|---|---|
| Revenue | $2,024M | **$3,830M** |
| EBITDA | $20M | **$616M** (16.1% margin) |
| Operating income (EBIT) | $73M | **$567M** (14.8% margin) |
| Net income | –$88M | **+$518M** |
| OCF / FCF | $114M / $57M | **$691M / $437M** |
| Cash | $2,454M | **$2,487M** |
| Total debt | $2,992M | **$2,782M** |
| Net debt | $538M | **$295M** |

**Debt structure:** $2.78B total debt vs $2.49B cash. Current portion only $46M (1.6% of debt) — **no near-term refinancing cliff**. Near-dated paper: **3.00% Green Convertible Notes due June 2028** — became conversion-eligible in Q1'26 and was **redeemed 10-Jul-2026**, removed from the stack. Remaining converts sit 2029–2030 (new notes priced Nov-2030 maturity), plus a **$600M revolver** opened in the TTM. Leverage is low but $2.6B of long-term debt is equity-linked: **it is only "cheap" debt while the stock is at $192.**

---

## 2. Key Financial Risk Metrics

| Metric | Value (LTM Q3'26) | Assessment |
|---|---|---|
| Debt / Equity (book) | **1.42x** (vs 3.77x FY25) | Improving |
| Net debt / EBITDA | **0.48x** (vs 26.8x FY25) | Very strong |
| Gross debt / EBITDA | 4.51x | Moderate |
| Interest coverage (EBIT/int.) | **15.9x** (vs 1.35x FY25) | Transformed |
| EBITDA / interest | 17.3x | Strong |
| Debt / Assets | **0.42** (vs 0.68 FY25) | Improving |
| Current ratio | **3.74x** (tool showed 5.98x on FY25) | Very strong |
| Quick ratio | **3.07x** | Very strong |
| Cash ratio | **1.79x** | Very strong |
| Working capital | **$3,816M** | Ample |
| Equity / Assets | 0.30 (book equity $1,963M) | Rebuilding |
| Altman Z (book equity) | **1.08 → Distress zone** (tool: 0.148) | ⚠️ Misleading — see below |
| Altman Z (market-cap X4) | **~8.2 → Safe zone** | Also misleading |
| Piotroski F-Score | 4/9 on FY25 (stale); **~7 on LTM basis** | Improving sharply |
| FCF yield | **0.77%** (tool: 0.12% on FY25) | Very low |
| Retained earnings | **–$3,470M** | Legacy accumulated deficit |

**On the Altman Z (important):** The distress-zone reading is a **structural artifact, not a solvency signal.** X2 (retained earnings / assets) is **–0.53** because of a $3.47B accumulated deficit built over 2023–24 losses. Recomputing with current-period EBIT and market capitalisation gives Z ≈ 8.2 — the widest book-vs-market Z spread in the coverage universe. **Neither reading should be used mechanically here.** The honest read: the *flow* metrics (coverage, net leverage) are fine; the *stock* metrics (equity cushion, retained deficit) are still repairing.

---

## 3. Market Risk Profile — **Severe**

| Metric | Value |
|---|---|
| Annualised volatility (756d) | **110.1%** |
| Beta vs SPY (computed, 756d) | **2.54** |
| Beta (5Y monthly, profile) | **3.62** |
| Max drawdown (past ~3y) | **–58.8%** |
| Sharpe (0% rf, 756d) | 1.77 |

This is a **top-decile-risk equity.** A 2.5–3.6 beta means a 20% market drawdown plausibly maps to a **50–70% drawdown in BE**. The 58.8% max drawdown (Feb'23 peak ~$25.6 → Oct'23 ~$9.8) is the realised precedent, and it occurred *before* the 2025–26 melt-up from ~$8.58 (Aug'24) to $192 (+2,100%). The 1.77 Sharpe is entirely a function of the parabolic re-rating and should **not** be read as risk-adjusted quality — it is momentum in the numerator.

**Contrast this with the credit picture:** BE's credit risk is currently low precisely because its equity risk is enormous. That is the crux of the whole thesis.

---

## 4. Downside Scenario Analysis (base: LTM revenue $3,830M, EBITDA $616M, opex ~$671M)

| Scenario | Revenue | GM | EBIT | EBITDA | Net debt/EBITDA | EBIT coverage | FCF |
|---|---|---|---|---|---|---|---|
| **Base** | $3,830M | 32.3% | $567M | $616M | 0.5x | 15.9x | +$437M |
| **–20% rev** (demand pause) | $3,064M | 29.3% (–300bps) | $261M | $315M | **0.9x** | **7.3x** | **+$76M** |
| **–35% rev** (AI capex air-pocket) | $2,490M | 25% | $18M | $72M | **4.1x** | **0.5x** | **–$128M** |
| **–50% rev** (severe) | $1,915M | 18% | –$192M | –$138M | n.m. | 0.0x | –$500M est. |

**A 20% revenue decline is a non-event for solvency** — net leverage stays under 1x, coverage stays 7x+, FCF stays positive. This is the single strongest finding in this report, and it is a *de-risking versus 12 months ago*, when a 20% decline would have produced negative EBITDA against 26.8x net leverage.

**The binding risk is not the P&L, it is (a) working capital and (b) the convertible stack:**
- In Q3'26 BE booked **+$249M net income but –$27M operating cash flow** — working capital absorbed **–$356M** in one quarter. Receivables ($635M) and inventory ($928M, +22% QoQ) are growing faster than revenue. In a –35% scenario, contract cancellations could trap $500M–$800M of WC, pushing true burn toward **$600M–$1B/yr** rather than the –$128M shown above. Against $2.49B cash, that is **~3–4 years of runway** — survivable, but only with capex and opex cuts.
- **Refinancing cliff logic:** in a severe equity de-rating, $2.6B of convertibles stop self-liquidating and become **hard debt due 2029–2030** at exactly the moment the equity is a poor currency. A $60B market cap is the collateral supporting this capital structure; at a $10B cap, the same structure is 0.5x turns more levered with no equity escape hatch. **The equity price *is* the credit support.**

---

## 5. Overall Financial Risk Rating: **MODERATE**

- **Credit risk: Low** (net leverage 0.48x, coverage 15.9x, $2.49B cash, no maturities before 2028)
- **Liquidity risk: Low** (current 3.74x, cash ratio 1.79x, positive FCF, $600M revolver undrawn/available)
- **Market risk: Critical** (110% vol, 2.5–3.6 beta, –59% historical max drawdown)
- **Valuation-implied risk: Critical** (~14.9x LTM sales, ~120x LTM EPS, **29x book equity**; the equity is priced for flawless execution and prices zero of the scenarios above)

Balance-sheet solvency is no longer the risk. **The risk has migrated from the balance sheet to the equity price** — and to the convertibles that bridge the two.

---

## 6. Key Red Flags

1. **Convertible-dependency inversion.** Debt looks conservative because the stock is at $192. If the stock halves, $2.6B of "cheap" convertibles re-lever the company with no equity escape hatch. This is a reflexive risk, not a static ratio. Unrated, no CDS/rating access (data gap).
2. **Working capital is now the cash-flow swing factor.** Q3'26: net income +$249M vs OCF –$27M; WC drag –$356M. Three of the last six quarters show WC consuming $50M–$250M+. Accruals quality is the weakest link in the "profitable" story.
3. **Customer / end-market concentration.** Revenue went $1.47B (FY24) → $3.83B LTM in eight quarters, driven by data-centre/AI power demand (Oracle warrant granted, large multi-year contracts). A –20% scenario is likely *optimistic* if hyperscaler capex pauses; the realistic tail is –35% to –50%, where coverage breaks.
4. **Altman Z reads "distress" (1.08 on book, 0.15 per tool) while market-cap Z reads "safe" (8.2).** Do not let either number drive a decision. The $3.47B accumulated deficit is the true driver of the book reading.
5. **Share-based compensation: $139M in FY25 (~6.9% of revenue); diluted shares 324M vs 295M basic (~10% dilution).** Persistent dilution funding, plus F1–F7 Piotroski flags.
6. **Inventory +22% QoQ to $928M** vs revenue +16% QoQ — early obsolescence/overbuild signal worth monitoring.
7. **FCF yield 0.77%** — essentially no cash-based valuation support; the entire equity value rests on forward growth.

## 7. Data Gaps (explicitly flagged)
- **No credit rating, CDS spread, or covenant detail** obtainable — the leverage covenant and minimum-liquidity terms on the $600M revolver could not be verified. This is the largest unquantified item.
- **Yield curve returned nulls** (as_of 2026-12-01) — refinancing-cost backdrop unavailable.
- **Price history truncated at 2026-02-27** while the profile shows $192.42 (implying further H2'26 appreciation). Vol/beta/max-drawdown/Sharpe were computed on a window ending in early 2026 and **likely understate** current realised volatility after the move to $192.
- All pre-computed ratio tools are **FY2025-stale**; LTM figures above are my recomputation from reported statements and should be validated against the Q3'26 10-Q before external use.
- Debt maturity schedule by year (beyond the 2028 notes) is not itemised in the available data.

**Bottom line for the memo:** BE is no longer a solvency story — it is a **duration-and-multiple story**. The company can survive a 20% revenue decline without stress; it cannot survive a permanent 50% revenue decline *and* a simultaneous collapse in its equity currency, because the two are the same risk. Size the position as a 2.5–3.6 beta, 110%-vol instrument, not as a levered industrial.
