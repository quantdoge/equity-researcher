# Fin Risk Analyst

- Symbol: CRWV
- Elapsed: 55.7s

---
# CRWV — CoreWeave, Inc. | Complete Financial Risk Assessment

**Data as of:** balance sheet & P&L through **Q3 FY2026** (period ended 2026-09-30, filed 2026-11-12); market data through **2026-12-30** (last close $53.82, market cap ≈$30.1B on 559M shares).

> **Important methodological note:** the standard ratio tools return **FY2025 annual** figures (period ended 2025-12-31). Since the company has since added ~$36B of debt and grown revenue ~93%, *all* leverage/coverage metrics below are **recomputed by me on an LTM (Q4'25–Q3'26) basis** unless explicitly labelled "tool output."

---

## 1. Credit Risk Assessment

**Rating: Sub-Investment Grade — Distress-adjacent.** Altman Z-Score is **negative**, EBIT-based interest coverage is effectively **zero**, and the equity cushion is 4.4% of assets. This is not a business-model failure — gross margin is 66.8% and operating cash flow is +$7.2B LTM — it is a **capital-structure failure risk**: ~$27.6B/yr of capex funded with $66B of debt against $4.0B of equity.

| Credit signal | Reading | Verdict |
|---|---|---|
| Altman Z (tool, FY25) | **−0.14**, "Distress" | Fail |
| Altman Z (my LTM recompute, book equity) | **≈ −0.11** | Fail |
| Altman Z (market-cap equity substituted) | **≈ +0.07** | Still deep distress (<1.81) |
| LTM EBIT / interest | **0.03x** ($84M / $2,410M) | Fail |
| LTM EBITDA / interest | **1.43x** (~2.1x adjusted) | Fail (HY norm ≥2.5–3.0x) |
| Net debt / EBITDA | **17.6x** (~11.8x adjusted) | Fail |
| Equity / total assets | **4.4%** | Fail |

---

## 2. Key Financial Risk Metrics Table

| Metric | FY2023 | FY2024 | FY2025 | **LTM Q3'26** | Risk |
|---|---|---|---|---|---|
| Revenue ($M) | 229 | 1,915 | 5,131 | **9,886** | — |
| EBITDA ($M) | (427) | 480 | 2,468 | **3,457**¹ | — |
| EBIT ($M) | (530) | (383) | 14 | **84** | Critical |
| Interest expense ($M) | 28 | 361 | 1,229 | **2,410** | Critical |
| Net income ($M) | (594) | (863) | (1,167) | **(2,527)** | Critical |
| Total debt ($M) | 2,000 | 10,620 | 29,822 | **66,219** | Critical |
| Cash ($M) | 220 | 1,361 | 3,980 | **5,589** | Weak |
| Total equity ($M) | (597) | (414) | 3,335 | **4,025** | Critical |

**Leverage (LTM):** Debt/equity **16.5x** · Net debt/EBITDA **17.6x** · Debt/assets **72%** · Net debt **$60.7B**
**Coverage (LTM):** EBIT/interest **0.03x** · EBITDA/interest **1.43x** · (EBITDA−capex)/interest **negative**
**Liquidity (Q3'26):** Current ratio **0.44x** · Quick ratio **0.44x** · Cash ratio **0.23x** · Working capital **−$13.6B** · Equity/liabilities **0.046x**
**Cash vs. near-term claims:** Cash **$5.59B** against **$10.57B** short-term debt + **$6.7B** of FY2026 maturities → **~$11B+ shortfall covered only by new issuance**.
**Piotroski F-Score:** **5/9** (tool, FY25) — passing F5 (lower leverage) and F6 (equity issuance); failing F1 (ROA), F7 (dilution), F8 (gross margin), F9 (asset turnover). On LTM data leverage has **risen** and shares are up 10.5%, so the true current score is likely **3–4**.
**FCF:** LTM FCF **−$20.4B** (OCF +$7.2B − capex $27.6B). FCF yield **≈ −68%** LTM (tool: −31% on FY25). Q3'26 alone: FCF **−$7.47B**.

¹ *Reported Q3'26 income statement carries D&A = $0 (clear data error — cash-flow statement shows $1.889B). LTM EBITDA is therefore understated; adjusted LTM EBITDA is ~$5.2B. Every ratio above is shown on both bases.*

---

## 3. Market Risk Profile

| Metric | 252-day | 90-day |
|---|---|---|
| Annualised volatility | **105.2%** | **113.9%** |
| Beta vs SPY | **3.63** | **3.64** |
| Max drawdown | **71.4%** | **60.4%** |
| Sharpe ratio (rf=0) | **−0.02** | **−0.55** |

- **Peak-to-trough:** $137.98 (2026-05-06) → $39.28 (2026-11-20) = **−71.5%**, consistent with the tool.
- **Current:** $53.82 = **−61% from peak**, **+37% off the low**; 1-year return **−24.8%**.
- **Event risk is visible:** CRWV fell from $87.39 (Oct 5) to $53.50 intraday low (Oct 22) — **−38% in ~3 weeks on 100M+ share days**, then a further leg to $37.40 by late November. This is a security that trades on **financing headlines, not cash flows**.
- **Implied daily 95% VaR ≈ 10.8%** — a 2-sigma day moves ~$6B of market cap.
- **Beta of 3.6–7.4** (profile field says 7.39) means a 20% SPY drawdown plausibly costs 70–100%+ in CRWV — there is effectively **no defensive value** in a risk-off tape.
- *Data gap:* profile beta (7.39) and computed beta (3.63) disagree sharply; I trust the computed 252-day/90-day values (they agree with each other), but the dispersion itself is a red flag on estimate stability.

---

## 4. Downside Scenario Analysis: Revenue −20%

Base: LTM revenue $9,886M, GM 66.8%, EBITDA $3,457M (reported) / ~$5,157M (adjusted), interest $2,410M, equity $4,025M.

A −20% revenue scenario removes **$1,977M of revenue**. Because cost of revenue contains largely **fixed GPU depreciation and contracted power/datacenter commitments**, drop-through is worse than proportional — I assume 70–75% of the lost revenue hits EBITDA:

| Line item | Base (LTM) | **−20% revenue** |
|---|---|---|
| Revenue | 9,886 | **7,909** |
| Gross profit (66.8%→~52%) | 6,599 | **~4,100** |
| EBITDA (reported) | 3,457 | **~2,000** |
| EBITDA (adjusted) | 5,157 | **~3,700** |
| EBIT | 84 | **~(1,300)** |
| Interest expense | 2,410 | **2,410+** (higher if refinanced) |
| Net loss | (2,527) | **~(3,800)** |
| Net debt / EBITDA | 17.6x | **~30x** (16x adj.) |
| EBITDA / interest | 1.43x | **~0.83x — below 1.0x** |
| Total equity | 4,025 | **~250–650 — effectively wiped** |

**Findings:**
1. **Coverage breaks at a revenue shortfall of only ~15%** on reported EBITDA (EBITDA falls to the $2.41B interest line). On adjusted EBITDA the trigger is ~25–35%. **A mid-teens revenue miss is sufficient to put interest coverage below 1.0x.**
2. **One year of downside consumes the entire equity base.** A −20% scenario generates ~$3.8B of annual losses against $4.0B of equity. By Q4 of the scenario year the company is balance-sheet insolvent.
3. **The funding gap does not close.** Even at −20% revenue the company must still fund committed capacity; the capex program would need to be cut by >$20B to reach neutral FCF. That means walking away from contracted backlog — i.e., the downside is "insolvency or strategic retreat," not "lower earnings."
4. **No self-help lever via cost-cutting:** SG&A is only ~$950M LTM — 10% of revenue. The cost base is **depreciation and power**, both contractual.
5. **The equity is the shock absorber, and it is ~6 months of losses thick.**

---

## 5. Overall Financial Risk Rating: **CRITICAL**

Separating the two things that are often conflated here:
- **Business economics: viable.** 66.8% gross margin, OCF positive and growing (Q3'26 OCF $1.98B, +26% Q/Q), revenue +93% Y/Y, contracted backlog.
- **Financial structure: not survivable through a prolonged downturn.** $60.7B net debt, 0.03x EBIT coverage, −$13.6B working capital, $5.6B cash vs $17B+ of 12-month claims, $20.4B annual FCF deficit, 4.4% equity/assets.

CRWV is a **leveraged, capital-markets-dependent lessor of depreciating GPU assets**. It is solvent only while (a) debt markets stay open, (b) revenue grows fast enough to stay ahead of the interest bill, and (c) GPU useful lives hold. All three are simultaneously live risks.

---

## 6. Key Red Flags

1. **Interest expense ($2.41B LTM) is 29x EBIT ($84M).** The company services debt with borrowed money, not earnings.
2. **−$20.4B LTM FCF; capex ($27.6B) is 3.8x operating cash flow.** Every dollar of growth is externally financed.
3. **Debt up $36.4B in three quarters** ($29.8B → $66.2B). Velocity of leverage growth is itself the risk.
4. **Current ratio 0.44x, working capital −$13.6B, cash ratio 0.23x.** Cash covers 23% of current liabilities.
5. **Refinancing wall:** $6.7B due FY2026 and ~$13.4B over three years (10-K, per third-party summary); ~$10.6B due through end-2027. Cash $5.59B does not cover the FY2026 tranche alone. **Any refinancing at wider spreads compounds the coverage problem directly.**
6. **~$19.3B of obligations sit outside the $46.9B notes/loans lines** (total debt $66.2B vs. ST+LT breakdown $46.9B) — lease/financing obligations that rank alongside debt but are easier to under-appreciate.
7. **Dilution despite the story:** shares out 506M → 559M (**+10.5% in 3 quarters**) while losses accumulated; F-Score F7 fails. Equity is being issued to fund a cash deficit, not to accelerate a self-funding model.
8. **Asset concentration:** PP&E $75.7B = **83% of total assets**. The single largest accounting judgment is **GPU useful life**; D&A already runs ~$1.9B/quarter. A 1-year reduction in assumed GPU lives would materially impair both EBITDA and the collateral value underpinning the debt.
9. **Negative Sharpe in both windows; −71% max drawdown.** No risk-adjusted compensation for equity holders across the trailing year.
10. **Customer/backlog concentration** (revenue dependent on a small number of hyperscale contracts) — structurally material, but **not quantifiable with the available tools.**

---

## Explicit Data Gaps

- **Yield curve unavailable** — `fetch_yield_curve` returned nulls for 2Y/5Y/10Y/30Y as of 2026-12-31. I cannot quantify the rate environment driving the refinancing cost, which is the pivotal variable. *(Material gap.)*
- **No live credit ratings or CDS spreads** in the toolset; "Sub-Investment Grade" is my inference from leverage, coverage and Altman Z, not a quoted agency rating.
- **Q3'26 income statement reports D&A = $0** (vs. $1.889B in the cash-flow statement). All EBITDA-based ratios are shown on both reported and adjusted bases.
- **No comparable neocloud peers available** — `get_sector_peers` returned AAPL/MSFT/NVDA/AVGO/TSM, which are customers, suppliers or competitors, not leverage comparables. No peer multiple benchmarking performed.
- **Debt maturity schedule** taken from a third-party 10-K summary (mlq.ai / stocktitan), not from the filing itself; the ST/LT debt line items do not reconcile to the $66.2B total debt figure, leaving ~$19.3B unexplained within the tool data.
