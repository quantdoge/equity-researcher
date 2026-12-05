# Fin Risk Analyst

- Symbol: CLS
- Elapsed: 65.2s

---
## Celestica Inc. (CLS) — Financial Risk Assessment

**Snapshot:** Technology / Hardware & EMS · Canada-domiciled, USD reporting · Price $205.10 · Market cap ≈$25.9B (on ~126M shares — likely stale post-offering count; ~136M × $205 ≈ $27.9B) · FY2025 revenue $12.39B, Q3'26 revenue $5.83B (annualizing toward guided $21.0B FY26).

⚠️ **Data currency caveat:** the annual statement tools return **FY2025 (Dec-2025)** as the latest annual period, but quarterly data extends to **Q3'26 (Sep-30-2026)**. All ratios below are shown on both bases. The TTM/Q3'26 figures are my own computation from the reported quarterly rows, and they materially change the picture — Q3'26 included a **$3.45B equity offering** (9.68M shares at $310) that converted the company from modest net debt to a large net-cash position.

---

## 1. Credit Risk Assessment — **Sub-Investment Grade** (balance sheet is functionally investment-grade)

S&P: **BB+, upgraded, outlook stable, recovery rating '2'** (expects leverage below 0.5x in 2026). That is one notch below investment grade on the rating letter, but the operating reality is much stronger than the rating implies: **net cash of $3.14B** as of Q3'26, gross debt/EBITDA of **0.48x**, and interest coverage of **~20x**. No distress signals whatsoever. Moody's/Fitch ratings unavailable — **data gap**.

## 2. Key Financial Risk Metrics

| Metric | FY2025 (tool, 12/31/25) | TTM / Q3'26 (computed) | Assessment |
|---|---|---|---|
| Debt / Equity | 0.41x | **0.13x** | Very low |
| Net Debt / EBITDA | 0.26x | **–1.83x (net cash)** | Fortress |
| Gross Debt / EBITDA | 0.75x | **0.48x** | Very low |
| Interest coverage (EBIT/int.) | 20.0x | **20.6x** ($1,529M / $74M) | Strong |
| Debt / Assets | 0.13x | **0.05x** | Minimal |
| Current ratio | 1.44x | **1.61x** | Adequate |
| Quick ratio | 0.88x | **1.03x** | Adequate |
| Cash ratio | 0.15x | **0.51x** | Strong |
| Working capital | $1,730M | **$4,774M** | Ample |
| Cash / total debt | — | **4.8x** | No refinancing risk |
| Altman Z (book equity) | **2.83 (Grey)** | ~2.45 (cash-inflated) | Misleading — see note |
| Altman Z (market equity) | — | **≈3.9 (Safe)** | True credit position |
| Piotroski F-Score | **7 / 9** | — | Moderate-strong |

**On the Z-score "grey zone":** the tool's book-equity variant penalizes CLS structurally. Post-offering, total assets ballooned to $15.1B (from $9.8B), diluting the EBIT/TA and Sales/TA terms, while book equity understates a company trading at ~4.5x book. Substituting market cap for book equity lifts Z to **~3.9, solidly safe**. I do not treat the grey-zone reading as a genuine signal here.

**F-Score 7/9** — the two misses were F4 (accruals: NI $832.5M > OCF $659.5M) and F5 (leverage increased during FY25). **F5 is now resolved** by the equity raise; **F4 remains unresolved** (see FCF section).

**Refinancing:** $27.3M current debt vs $791.5M long-term, against $3.96B cash. **No refinancing cliff.** Maturity schedule not disclosed in the data feed — **data gap**, but immaterial at 0.48x gross leverage.

## 3. Market Risk Profile — *the dominant risk in this name*

| Metric | 1-Year (252d) | 3-Year (756d) |
|---|---|---|
| Annualised volatility | **83.8%** | **78.8%** |
| Beta vs SPY | **3.01** | **2.48** |
| Max drawdown | **–59.4%** | **–59.4%** |
| Sharpe (rf=0) | **–0.05** | **+1.12** |

This is a **high-beta, high-volatility AI-capex derivative**, not a diversified tech holding. A 3.0 beta means a 20% SPY drawdown mechanically implies ~60% downside. Note the **Sharpe sign flip** (−0.05 over 1Y vs +1.12 over 3Y): the last twelve months delivered earnings growth but *negative* risk-adjusted return — pure multiple compression. The stock was priced at **$310** in the August 2026 offering and trades at **$205** today, a **~34% decline from the raise price**; the 59.4% max drawdown captures that de-rating. **Profile beta of 1.345** (FMP 5Y monthly) conflicts sharply with the 2.5–3.0 daily betas — use the daily figures for forward drawdown modelling.

## 4. Downside Scenario Analysis — Revenue –20%

Fixed cost base (SG&A ~$364M + D&A ~$185M + interest $74M) ≈ **$623M**. At an 11.5% gross margin, revenue of ~$5.4B covers fixed costs — i.e., revenue could fall **~70%** before EBIT turns negative. This company cannot be killed by a demand shock at current cost structure.

| Scenario | Revenue | Gross margin | EBIT | Interest cov. | Net income | FCF | Verdict |
|---|---|---|---|---|---|---|---|
| Base TTM | $18,230M | 11.5% | $1,529M | 20.6x | $1,246M | $545M | — |
| **–20%, GM holds 11.5%** | $14,584M | 11.5% | $1,107M | 15.0x | ~$826M | ~$250M | Comfortable |
| **–20%, GM → 9.5%** (under-absorption) | $14,584M | 9.5% | $821M | 11.1x | ~$598M | ~$100M | Comfortable |
| **Severe: –30%, GM 7.0%** | $12,761M | 7.0% | $529M | 7.1x | ~$364M | ~breakeven | Survives on $3.96B cash |

**Credit conclusion:** even a draconian scenario leaves coverage above 7x with net cash. **The balance sheet is not the risk; the equity is.**

The genuine downside is **asset-side, not cash-flow-side**: receivables ($3.76B) + inventory ($4.51B) = **55% of total assets**, and inventory rose **34% in a single quarter** (Q2'26 $3.40B → Q3'26 $4.51B) while revenue rose 24%. In a –20% demand scenario, AI accelerator inventory (short life cycles, rapid obsolescence) is the impairment risk, not solvency. Working capital is the transmission channel.

## 5. FCF Sustainability — *mixed, and the key soft spot*

- FY25 FCF $458M on FCF yield **1.92%** (TTM FCF $545M ≈ **2.0%** yield) — thin for a 20x+ earnings multiple.
- **Cash conversion is deteriorating:** TTM net income $1,246M vs TTM FCF $545M = **44% conversion**.
- **Capex is ramping violently:** $94.7M → $229.5M → $263.8M → **$274.1M** per quarter (Q4'25 through Q3'26). Annualised run-rate >$1.1B vs FY25's $201M — a **5x increase**.
- Quarterly FCF is flat-to-falling ($155.9M → $126.8M → $147.1M → $115.6M) *despite* revenue rising 60% over the same span.
- Gross margin peaked at 12.29% (Q2'26) and has compressed to **10.99%** (Q3'26) as hyperscaler volume mixes in — a classic large-program margin-dilution pattern.
- No dividend; modest buybacks ($153M FY25, ~$86M TTM) — effectively suspended relative to the $3.45B raise.
- FY25 SBC reported as $0 (vs $57M in FY24) — almost certainly a **data error**; SBC of ~$13–30M/quarter appears in the quarterly rows. **Flagged as a data gap** — true dilution is understated.

## 6. Overall Financial Risk Rating: **MODERATE**

- **Credit / solvency risk: LOW.** Net cash $3.14B, 0.48x gross leverage, 20x coverage, no maturity cliff, BB+ stable with recovery rating 2.
- **Liquidity risk: LOW.** $3.96B cash (4.8x total debt), current ratio 1.61x, positive FCF.
- **Market risk: VERY HIGH.** 84% vol, 3.0 beta, –59.4% drawdown, negative 1Y Sharpe.
- **FCF quality risk: MODERATE–HIGH.** 44% conversion, 5x capex ramp, working capital consuming cash.

The blend is Moderate, but the composition matters: **this is a low-credit-risk, high-equity-risk business.** Any credit-focused screen should pass it; any volatility-aware screen will reject it.

## 7. Key Red Flags

1. **Inventory build vs. demand durability.** +$1.11B in one quarter to $4.51B (~102 days of COGS). If the AI ramp slips, this is write-down risk, not going-concern risk.
2. **Customer concentration.** The description explicitly names hyperscalers/cloud service providers; the AI platform collaboration with AMD (Helios) implies program-level concentration. Exact top-customer concentration **not available from tools — data gap**, and it is the single most important missing disclosure.
3. **$3.45B equity raise at $310, now $205.** Capital raised at a premium the market has since rejected; **8% dilution** plus unresolved SBC dilution (FY25 SBC reported as $0 — erroneous).
4. **FCF conversion collapse** (44%) with capex up 5x. Growth is being bought with cash, and the equity raise signals management expects working-capital intensity to keep rising.
5. **Gross margin compression** from 12.29% peak to 10.99% — revenue growth outrunning margin, the opposite of the FY23–FY25 trend.
6. **Accruals quality flag** (F4 = 0): net income exceeds operating cash flow by $588M TTM.
7. **Beta discrepancy** (profile 1.35 vs computed 2.5–3.0) — if risk models use the 5Y monthly figure, the stock's downside is understated by roughly half.

**Bottom line:** Celestica will survive any plausible downturn — the fixed-cost base is covered at ~30% of current revenue and the balance sheet holds $3.96B of cash against $819M of debt. The financial risk is not default risk; it is **inventory, concentration, and a 3-beta valuation** that has already drawn down 59% in twelve months while earnings grew 91%. Rate it a credit-quality **pass** and an equity-risk **fail**.
