# Fin Risk Analyst

- Symbol: RIVN
- Elapsed: 51.8s

---
# RIVN — Rivian Automotive, Inc. | Financial Risk Assessment

**Data note:** Fundamentals are current through **Q3 2026 (period end 2026-09-30, filed 2026-10-29)**. Market/price data from the tool chain ends **2026-02-27** — market risk metrics are therefore ~7 months stale relative to the fundamentals. Static ratio tools (leverage, liquidity, Z-score, F-score, FCF yield) are computed on **FY2025 (12/31/2025)** annual data. I use TTM/Q3-2026 figures where more current. Gaps flagged at the end.

---

## 1. Credit Risk Assessment

**Rating: SUB-INVESTMENT GRADE (deep high-yield / crossover distress)**

Rivian is a pre-profitability, cash-consuming manufacturer with negative EBITDA and negative EBIT. Every conventional coverage and solvency metric is below any investment-grade threshold. What keeps this out of outright "Distress" is a genuinely strong liquidity position, an unencumbered maturity ladder (nothing due until 2029), and a visibly improving gross margin trajectory.

| Dimension | Evidence | Verdict |
|---|---|---|
| Profitability | FY2025 operating income **-$3,585M** on $5,387M revenue; TTM operating loss **-$3,431M** | Fails |
| Interest coverage | **-13.08x** (EBIT -$3,346M / interest $274M) — negative, i.e. debt service funded entirely from balance sheet | Fails |
| Leverage trend | D/E **1.45x → 0.95x** (Q3'26); total debt $6,651M → $5,431M; net cash ≈ **-$71M** on total-debt basis | Improving, but only via equity issuance |
| Altman Z | **-2.255 (Distress zone)**, vs. 1.81 threshold. Even substituting market cap for book equity in x4 raises Z only to ≈ **-1.35** — still deep distress | Fails hard |
| Piotroski F | **4/9 (Weak)** | Fails |
| Maturity profile | 2029 converts **$1.3B @ 4.625%** (Mar-2029); 2030 green converts **$1.5B @ 3.625%** + **$1.725B** (Oct-2030) | **No near-term refinancing cliff** |
| Liquidity | $5.502B cash+ST investments; **$6.095B total liquidity** incl. $593M revolver; **~$7.095B pro forma** after $1.0B raise | Strength |

**Key credit read-through:** the balance sheet is being recapitalised through the equity market, not through cash generation. Share count went 947M (FY23) → 1,013M (FY24) → **1,186M (FY25) → 1,446M (Q3'26)** — roughly **+22% dilution per year**. This is not deleveraging in an economic sense; it is the equity holder absorbing the cash burn. Convertibles are unsecured/senior with minimal maintenance covenants, so a covenant-breach scenario is unlikely — the risk here is *dilution and equity-value impairment*, not a debt default.

---

## 2. Key Financial Risk Metrics Table

| Metric | FY2023 | FY2024 | FY2025 | TTM (Q3'26) | Assessment |
|---|---|---|---|---|---|
| Revenue | $4,434M | $4,970M | $5,387M | **$6,480M** | +20% TTM — growth intact |
| Gross profit / margin | -$2,030M (-45.8%) | -$1,200M (-24.1%) | +$144M (**2.7%**) | **+$594M (9.2%)** | **Genuine inflection** |
| Operating income | -$5,739M | -$4,689M | -$3,585M | **-$3,431M** | Narrowing |
| Net income | -$5,432M | -$4,747M | -$3,646M | -$2,973M | Loss narrowing |
| EBITDA | -$4,274M | -$3,392M | -$2,562M | **-$1,811M** | Negative |
| EBIT / Interest coverage | -23.7x | -13.9x | **-13.08x** | ≈ -12.7x | **No coverage** |
| Debt / Equity | 0.56x | 0.87x | **1.45x** | **0.95x** | Improved via issuance |
| Debt / Assets | 0.30x | 0.37x | **0.45x** | **0.35x** | Improved |
| Net debt / EBITDA | n.m. (net cash) | n.m. | **-0.22x** (n.m., EBITDA<0) | n.m. | **Not meaningful — flag** |
| Current ratio | — | 4.70x | **2.33x** | **2.18x** | Strong |
| Quick ratio | — | — | **1.89x** | ≈1.40x est. | Strong |
| Cash ratio | — | — | **1.65x** | **1.47x** | Strong |
| Working capital | — | $8,332M | **$4,899M** | $4,396M | Ample |
| Total equity | $9,141M | $6,562M | **$4,594M** | **$5,718M** | Rebounded via issuance |
| Retained earnings | -$18,558M | -$23,305M | **-$26,951M** | **-$29,113M** | Accumulated deficit > 2x equity |
| Altman Z | — | — | **-2.255 (Distress)** | — | Distress zone |
| Piotroski F | — | — | **4/9 (Weak)** | — | Weak |
| FCF | -$5,892M | -$2,857M | **-$2,489M** | **-$4,192M** | **Re-deteriorating** |
| FCF yield | — | — | **-17.16%** | ≈ -23.5% | Deeply negative |

**Two critical observations that the headline FY2025 improvement conceals:**

1. **FY2025 FCF was flattered by working capital.** FY2025 operating cash flow of -$779M included a **+$1,440M working-capital *release***. TTM operating cash flow is **-$2,629M** with working capital a **-$944M drag**. Stripping the one-off, the underlying FY2025 operating burn was closer to **-$2.2B**, not -$0.8B.
2. **Cash burn is re-accelerating, not decelerating.** Quarterly FCF: Q4'25 -$1,144M → Q1'26 -$1,075M → Q2'26 -$849M → **Q3'26 -$1,124M**. Capex is not the culprit — TTM capex ($1,563M) is *below* FY2025 ($1,710M). The deterioration is operating.

**Cash runway:** $5.502B cash / TTM FCF burn of $4,192M ≈ **1.3 years (~16 months)** on cash alone. Pro forma liquidity of ~$7.095B extends this to roughly **19 months**, but only if burn stabilises. On Q3'26's annualised $4.5B burn, sub-two-year runway stands — a further capital raise is close to a structural certainty, not a tail risk.

---

## 3. Market Risk Profile

| Metric | Value | Comment |
|---|---|---|
| Annualised volatility (730d) | **65.4%** | ~4x market — top-decile risk |
| Beta vs SPY | **1.43** (tool) / **1.61** (profile) | High sensitivity; use 1.5x as working assumption |
| Max drawdown (tool, 730d) | **54.0%** | Tool window understates full cycle |
| Max drawdown (3-yr, hand-computed) | **-73.3%** ($31.48 → $8.40, Dec'22→Apr'24) | **Severe** — from tool price history |
| Sharpe ratio | 0.443 (approximate, 0% rf) | **Flag: unreliable.** Over the 3-yr window the stock fell ~51% ($31.48 → $15.33), which is inconsistent with a positive Sharpe. Treat as tool artefact. |
| Sortino ratio | **Not available** | Data gap |
| 3-yr price return | **≈ -51%** | Peak-to-now still deeply negative |
| Largest single-day move | **+26.6%** (2026-02-13, 128M shares) | Extreme event risk in both directions |

The volatility profile is characteristic of a levered, cash-burning, single-product-cycle growth name. **At beta 1.43–1.61, a 20% market drawdown implies a ~29–32% RIVN drawdown** before any company-specific shock — and the 3-year realised drawdown of -73% confirms the stock has no defensive floor. There is no floor from a dividend, buyback, or earnings multiple to anchor valuation; the equity is a call option on the R2 ramp.

---

## 4. Downside Scenario Analysis — Revenue -20%

Applied to TTM revenue of $6,480M → **$5,184M** (-$1,296M).

**Modelling assumptions (stated, not observed):** gross margin 9.2% today embeds heavy fixed-cost absorption; I infer an incremental vehicle contribution margin of ~30%. A 20% volume cut therefore does not fall through at the current margin — it destroys fixed-cost absorption and flips gross margin **negative to roughly -5%**.

| Line item | TTM Actual | Revenue -20% Scenario | Change |
|---|---|---|---|
| Revenue | $6,480M | $5,184M | -$1,296M |
| Gross profit (margin) | $594M (9.2%) | **≈ -$260M (-5.0%)** | -$854M |
| Operating income | -$3,431M | **≈ -$4,300M** | -$870M |
| EBITDA | -$1,811M | **≈ -$2,700M** | -$890M |
| Interest expense | $271M | $271M (fixed) | — |
| Net loss | -$2,973M | **≈ -$4,000M** | -$1,030M |
| Operating cash flow | -$2,629M | **≈ -$3,400M** | -$770M |
| Capex (contracted) | $1,563M | ~$1,600M (largely committed) | +$40M |
| **FCF** | **-$4,192M** | **≈ -$5,000M** | **-$810M** |
| Cash + ST investments (end) | $5,502M | **≈ $1,300M** (before raise) | -$4,200M |
| Total equity | $5,718M | **≈ $2,700M** | -$3,000M |
| Debt / Equity | 0.95x | **≈ 2.0x** | ~2.1x worse |
| Interest coverage | -12.7x | ≈ -15.9x | Worse |
| Altman Z | -2.255 | **≈ -3.0 or lower** | Deeper distress |

**Survival conclusion:** in a -20% revenue scenario, the company burns ~$5.0B of FCF against $5.5B of cash, leaving ~**$1.3B of liquidity and a ~4-month runway** before a forced raise. Management would be raising equity into a demand shock at a depressed price — the dilution spiral accelerates. **The company survives, but only by issuing equity at distressed valuations.** Bondholders are protected by secured status and 2029/2030 maturities; *equity holders bear essentially all of the downside.*

**Amortising mitigants:** gross margin has improved 4 consecutive periods (FY24 -24.1% → FY25 +2.7% → Q2'26 +10.8%), so the starting point is better than at any prior point; and the $593M undrawn revolver plus convertible market access remain open.

---

## 5. Overall Financial Risk Rating

# **HIGH**

Reasoning: negative EBITDA, negative EBIT, -13x interest coverage, Altman Z in the distress zone and Piotroski F of 4 are all consistent with "Critical." I stop short of Critical because (a) liquidity is genuinely robust — current ratio 2.18x, cash ratio 1.47x, $6.1B total liquidity; (b) there is **no debt maturity before March 2029**, so no refinancing cliff through the forecast horizon; (c) convertibles are unsecured with no meaningful maintenance covenants, so technical default risk is low; and (d) the gross-margin inflection is real and measured, not narrative.

The residual risk is concentrated in **equity dilution and cash-burn duration**, not creditor impairment. That is the correct frame for this name.

---

## 6. Key Red Flags

1. **Dilution as a business model.** Shares outstanding +22% in FY2025 and another +22% annualised through Q3'26 (1,186M → 1,446M). Total equity *rose* from $4,594M to $5,718M despite a TTM net loss of $2,973M — implying ~$4.1B of net issuance in nine months. Piotroski F5 (lower leverage) and F7 (no dilution) both score **0**.
2. **FY2025 FCF improvement was not real.** The +$1,440M working-capital release masked an underlying burn near -$2.2B. TTM CFO has swung to -$2,629M.
3. **Cash burn re-accelerating.** Q3'26 FCF of -$1,124M annualises to -$4.5B, giving ~16 months of runway on cash and ~19 months on pro forma liquidity — **a further raise is structural, not contingent.**
4. **Accumulated deficit of -$29.1B is 5.1x total equity.** Altman x2 = -1.813 and alone mathematically guarantees the distress-zone reading.
5. **Interest expense is sticky at ~$290M/yr** while EBIT is -$3,346M. Coverage is not a ratio — it is an absence.
6. **Extreme market risk**: 65.4% vol, beta ~1.5, 3-yr drawdown -73%, single-day moves of +27%. No defensive floor for holders.
7. **Gross margin remains thin (~9%) against a -66.6% operating margin** — SG&A of ~$1.84B and D&A of ~$784M means the company needs roughly **2.5x current revenue** to reach operating break-even at present cost structure.

---

## Data Gaps (explicit)

- **No credit rating or CDS spread** returned by any tool. Rating characterised as Sub-Investment Grade by inference from metrics only, **not** from a rating agency source.
- **Sortino ratio** not computed by the volatility tool.
- **SEC primary filing (Q3'26 8-K/exhibit) returned HTTP 403** — liquidity figures ($5.502B cash, $6.095B total liquidity, $7.095B pro forma, $593M revolver) come from secondary aggregators, not the primary document. Treat as high-confidence but unverified.
- **Debt maturity schedule is partial.** Confirmable: $1.3B 4.625% converts due Mar-2029; $1.5B 3.625% + $1.725B green converts due Oct-2030. A reference to "approximately $13 billion" of capital access appears in a secondary summary and is **unverified** — I have not included it in any computed metric.
- **Balance-sheet `net_debt` field is internally inconsistent** with `total_debt` minus `cash_and_short_term_investments` (FY2025: $3,072M field vs. $569M computed; Q3'26: $1,922M vs. -$71M). I used the computed figure and flag the discrepancy.
- **Market metrics are ~7 months stale** (price data ends 2026-02-27; fundamentals end 2026-09-30). Profile price ($12.22) also does not reconcile to the last close ($15.33), so the FCF-yield denominator is ambiguous ($14.5B vs. $17.8B market cap) — FCF yield therefore quoted as a range (-17.2% to -23.5%).
- **Yield curve tool failed** on input-schema validation; refinancing-cost context unavailable.
- **No peer benchmarking performed** — sector peer list returned only mega-caps (AMZN, TSLA, HD, TM, BABA, MCD), none of which are comparable to a pre-revenue-scale EV startup. No meaningful auto-EV pure-play comps available from the tool.
