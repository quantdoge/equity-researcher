# Fin Risk Analyst

- Symbol: MOD
- Elapsed: 129.1s

---
# MOD (Modexus Solutions, Inc.) — Financial Risk Assessment
**Sector:** Industrials / Industrial–Machinery (thermal management, data-center cooling) | **FY End:** March 31 | **Latest FY:** FY2026 (ended 2026-03-31) | **Price (2026-06-01):** $288.52 | **Shares:** 54.0M | **Mkt cap:** ~$15.6B

> **Data-integrity flag up front:** the company-profile snapshot quotes a price of **$189.06 / $10.06B cap**, while the price feed closes at **$288.52** on 2026-06-01 (implied cap **$15.58B**). The FCF-yield tool used the $10.2B figure. All market-based metrics below use the **$15.58B** cap from the price series; the lower figure would flatter every valuation ratio by ~35%. Treat valuation conclusions as the higher-confidence, more conservative read.

---

## 1. Credit Risk Assessment — **INVESTMENT GRADE (lower tier / crossover)**

No agency rating or CDS spread is available in the data (explicit gap). On fundamentals the credit stands up well:

| Test | FY2026 | Verdict |
|---|---|---|
| Net debt / EBITDA | 1.70x | Comfortable; well inside a 3.0x threshold |
| Gross debt / EBITDA | 1.95x | Low |
| Interest coverage (Op. income / interest) | 11.1x | Strong |
| Interest coverage (reported EBIT / interest) | 6.9x | Adequate |
| EBITDA / interest | 9.4x | Strong |
| Debt / equity | 0.48 | Conservative |
| Equity / assets | 0.45 | Solid |

Leverage has been **flat-to-down in absolute terms** ($593.9M total debt in FY2020 → $580.1M in FY2026) while revenue grew 61%. This is a genuinely de-risked balance sheet versus the FY2020–21 period, when net leverage was materially higher and the company posted an operating loss. Absent the earnings-quality issues in §6, this would be a clean investment-grade credit.

---

## 2. Key Financial Risk Metrics

| Metric | FY2026 | FY2025 | FY2024 | Assessment |
|---|---|---|---|---|
| Revenue ($M) | 3,181 | 2,584 | 2,408 | +23.1% YoY |
| Gross margin | 23.0% | 25.0% | 21.9% | **-200bps YoY** |
| Operating margin | 11.0% | 11.0% | 10.0% | Flat |
| Net income ($M) | 121.8 | 184.0 | 161.5 | **-34% YoY** |
| EBITDA ($M) | 297.8 | 358.1 | 294.8 | **-17% YoY** |
| Net debt / EBITDA | 1.70x | 1.28x | 1.73x | Still low |
| Debt / equity | 0.48 | 0.58 | 0.76 | Improving |
| Interest coverage (op. inc.) | 11.1x | 10.7x | 10.0x | Stable/strong |
| **Altman Z-Score** | **2.76 (Grey)** | — | — | Book-equity X4; see note |
| **Piotroski F-Score** | **4 / 9 (Weak)** | — | — | Deteriorating quality |
| Current ratio | 1.94x | 1.78x | 1.64x | Adequate |
| Quick ratio | 1.25x | 1.15x | 0.98x | Adequate |
| Cash ratio | 0.10x | 0.13x | 0.11x | Thin |
| Cash ($M) | 73.5 | 71.6 | 60.1 | 2.3% of revenue |
| Working capital ($M) | 687.2 | 420.2 | 348.2 | Growing |
| FCF ($M) | 105.4 | 129.3 | 126.9 | **-18% YoY** |
| FCF margin | 3.3% | 5.0% | 5.3% | **Deteriorating** |
| Capex ($M) / % sales | 143.3 / 4.5% | 84.0 / 3.3% | 87.7 / 3.6% | Capex/D&A = 1.8x |
| FCF yield (on $15.6B cap) | **0.68%** | — | — | Tool reports 1.03% on stale $10.2B cap |
| EV / EBITDA | **54x** | — | — | Extreme |
| P/E (GAAP) | **128x** | — | — | Extreme |

**Altman Z nuance (important):** the 2.76 "grey" score is driven by **book** equity (X4 = 0.82) in a company carrying $489M of goodwill/intangibles against $1.2B of book equity. Re-running X4 at market equity ($15.58B / $1.47B liabilities = 10.6) lifts Z to **~8.6 — deep safe zone**. The bankruptcy signal is an artefact of the scoring convention, not a real credit signal.

**Piotroski detail (4/9):** passes on positive ROA, positive operating cash flow, positive accruals quality, and no equity issuance. **Fails** on ROA improvement, lower leverage (leverage rose), gross-margin improvement, asset-turnover improvement, and dilution (diluted shares 52.6M → 54.0M). This is the single most concerning fundamental datapoint: the company is growing but *degrading* on five of the nine quality tests.

---

## 3. Market Risk Profile — **EXTREME (the dominant risk in this name)**

| Metric | Value | Interpretation |
|---|---|---|
| Annualised volatility (3y) | **76.9%** | ~4.5x a typical large-cap; among the highest in Industrials |
| Beta vs SPY (3y daily) | **2.16** | Profile beta 1.81 (longer window); use 1.8–2.2 band |
| Max drawdown (tool) | **70.2%** | See reconciliation below |
| Sharpe (rf = 0%) | 0.60 | ~0.36 on a 4% risk-free rate — **poor** risk-adjusted return |
| Sortino | **Not available** | Data gap |

**Max-drawdown reconciliation:** my own close-to-close reconstruction of the supplied series finds a peak-to-trough of **-51%** (high $143.22 on 2024-11-22 → low $70.08 on 2025-04-04). The tool's 70.2% is not reproducible from the same price series — flagged as a probable window mismatch. Both figures denote a severely drawdown-prone equity, so the conclusion holds; I report the verified -51% as the hard number and the 70.2% as an upper-bound stress marker.

**Gap-risk evidence:** single-session moves include **-25% (2025-01-27)**, **+20% (2026-01-29)**, **+19% (2025-07-31)**, **+14% (2026-05-26)** and **-17% (2025-11-13)**. This is an earnings-event-driven stock where a single print can remove or add a fifth of the equity. The stock is up roughly 10x from June 2023 ($27.14) to $288.52 — momentum, not margin of safety, is doing the work in this price.

**Implication for a portfolio:** at beta 2.16, a -20% market drawdown implies roughly a **-43% MOD drawdown**, on top of idiosyncratic risk. Position sizing, not fundamentals, is the binding risk control here.

---

## 4. Downside Scenario Analysis — Revenue −20%

Base FY2026: Revenue $3,181M, gross margin 23.0%, SG&A $360.1M, operating income $349.9M, EBIT (reported) $218.1M, D&A $79.7M, interest $31.6M, net debt $506.6M.

| | Base | −20% rev (GM holds ~21%) | −20% rev (historical decremental margins) | −35% rev / GM 18% |
|---|---|---|---|---|
| Revenue | 3,181 | 2,545 | 2,545 | 2,068 |
| Gross profit | 731 | 534 | 522 | 372 |
| SG&A | 360 | 324 | 324 | 288 |
| Operating income | 350 | 210 | 198 | 84 |
| EBIT (post other items) | 218 | 131 | 123 | 52 |
| EBITDA | 298 | 215 | 203 | 132 |
| Interest expense | 31.6 | 35 | 35 | 38 |
| **EBIT coverage** | 6.9x | 3.7x | **3.5x** | **1.4x** |
| **Net debt / EBITDA** | 1.70x | ~1.24x | ~1.29x | ~2.5x |
| Net income | 122 | 71 | 66 | ~5 |
| EPS | 2.25 | 1.31 | 1.22 | ~0.09 |

**Key mechanics:**
- **Liquidity improves in a downturn, not worsens.** A 20% revenue decline releases roughly **$180–250M of working capital** (receivables $731M + inventory $506M scale down proportionally). Net debt falls to ~$260–330M. There is **no refinancing cliff and no covenant stress** even in the −35% case.
- **But operating leverage is real.** In FY2021, a mere **−8.5% revenue decline** drove operating income from **+$37.9M to −$97.7M** — roughly a 21% decremental margin. That is why the middle column, not the left, is the honest stress case for a cyclical industrial with an 11% operating margin. Applying that empirical decremental rate to a −20% revenue decline puts EBIT coverage at ~3.5x — still serviceable, but a two-thirds EBITDA cut.
- **Cash runway is not the constraint.** Cash of $73.5M plus ~$26M/quarter of normalised FCF; FY2026 OCF was $248.7M. Even in the severe case the company does not need to raise equity to survive, only to fund growth capex.
- **The equity is the fragile layer.** At 128x GAAP earnings and 54x EV/EBITDA, the −20% scenario (EPS $1.22–1.31) implies a **50–70% equity drawdown** on plausible multiple compression, consistent with the historically realised −51% drawdown. **Credit risk is low; equity risk is severe.** These are not the same question and should not be conflated in the memo.

---

## 5. Overall Financial Risk Rating: **MODERATE**
*(Decomposed: Balance-sheet/solvency risk **Low**; liquidity risk **Low–Moderate**; earnings-quality risk **High**; market/valuation risk **Critical**.)*

The company can survive a prolonged downturn. It cannot be assumed to protect capital while doing so, given the multiple.

## 6. Key Red Flags

1. **Unexplained ~$132M earnings-quality gap (highest-priority gap).** Operating income rose 23% to $349.9M, yet reported **EBIT is only $218.1M** and net income **fell 34%** to $121.8M. Implied effective tax rate is 34.7% on an EBIT-minus-interest base — roughly 10 points above a normal rate. Something between operating income and net income (impairment, divestiture loss, one-time tax charge, or other non-operating expense) consumed >$100M. **This is not visible in the available data and must be resolved from the 10-K before relying on FY2026 earnings.**
2. **Working-capital haemorrhage.** Change in WC of **−$222.6M (7.0% of revenue)** vs −$89.7M (3.5%) prior year. **DSO jumped 16 days to 83.9**; **DIO rose 11 days to 75.4**. Receivables grew **+53%** on revenue growth of **+23%**. Either a mix shift to longer-dated project/data-center receivables, or a collection-quality problem — the former is benign, the latter is a serious leading indicator. Undetermined from available data.
3. **Gross margin compression at peak volume.** 25.0% → 23.0% (−200bps) despite 23% volume growth — negative operating leverage at the gross line in the best of times implies worse in the bad times.
4. **FCF deteriorating while revenue accelerates.** FCF −18% YoY to $105.4M; FCF margin 3.3% (from 5.0%); capex up 71% to $143.3M (1.8x D&A). Cash conversion is being funded by the balance sheet.
5. **Piotroski F-Score 4/9.** Fails on ROA trend, leverage, gross margin, asset turnover and dilution. Standard & Poor's-style quality screens would classify this as weakening.
6. **Thin unrestricted liquidity relative to near-term maturities.** Cash $73.5M (cash ratio 0.10) against **$77.7M of short-term debt due inside 12 months** — cash alone does not cover the current portion. Presumably a revolver covers it, but **revolver size, covenant terms and the full maturity ladder are NOT in the data — material gap.**
7. **Debt total does not foot.** Total debt $580.1M vs short-term $77.7M + long-term $383.1M = $460.8M. **~$119M unexplained** (likely finance/operating leases). Maturity schedule and fixed/floating split unavailable.
8. **Dilution headline.** Diluted weighted shares 52.6M → 54.0M (+2.7%) alongside continued buybacks ($7.0M, down from $30.9M) — buybacks are not offsetting SBC ($22.1M).
9. **Concentration in the AI/data-center capex cycle.** The description shows a large data-center cooling franchise (CDUs, rear-door HX, immersion, precision air handling). No segment revenue disclosure is available in this dataset, so cyclical concentration cannot be quantified — **flag as data gap**, but the 2.16 beta and 2025–26 volatility pattern are consistent with an AI-capex-sensitive multiple.
10. **No dividend and no cash buffer.** Payout $0; the entire shareholder return depends on multiple expansion.

## Data Gaps (explicit)
No quarterly statements (tools returned annual only), no segment revenue/margin, no debt maturity schedule or revolver capacity, no covenant details, no Altman market-cap version, no Sortino, no agency rating/CDS, no peer multiples benchmarked (sector peer list returned market caps only, and the peer set is dominated by multi-hundred-billion-cap Aerospace names that are not comparable to a $15.6B thermal-solutions company).

**Bottom line for the memo:** MOD is a **solvent, low-leverage (1.7x net), well-covered (11x) business priced as a high-multiple growth story (54x EV/EBITDA, 0.7% FCF yield) with 77% volatility and a 51–70% realised drawdown.** The credit is not the risk. The equity is — and the FY2026 earnings-quality divergence, 16-day DSO expansion, and 4/9 F-Score say the operating quality is deteriorating *into* that valuation.
