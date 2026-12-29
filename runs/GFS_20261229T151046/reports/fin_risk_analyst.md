# Fin Risk Analyst

- Symbol: GFS
- Elapsed: 65.8s

---
All data gathered. Writing the assessment now.

---

# GLOBALFOUNDRIES Inc. (GFS) — Financial Risk Assessment

**Data as of:** FY2025 (period end 2025-12-31, filed 2026-02-27); market data through 2026-02-27 close ($47.22)
**Analyst note:** Credit ratings, CDS spreads, and detailed debt maturity schedules could not be retrieved (investor.gf.com returned HTTP 403; no rating action surfaced in search). Those are flagged as gaps rather than inferred.

---

## 1. Credit Risk Assessment

**Rating: Sub-Investment Grade profile — but *upper-tier / crossover quality on current metrics***

This is the central tension in GFS. The balance sheet is objectively strong — **net cash of ~$1.34B**, debt/equity of **0.14x**, debt/assets of **0.10x**, and negative net debt/EBITDA of **-0.58x**. Interest coverage is **8.6x** on operating income (~10.8x on EBIT of $1,004M), and the implied average cost of debt is only ~5.4% ($93M interest on $1.71B debt). Total liabilities are just 30% of assets, and equity covers liabilities 3.3x.

Yet the **Altman Z-Score is 1.241 — deep in the Distress zone**. This is almost entirely a mechanical artifact, and it is important to say so plainly rather than let the headline number drive the narrative:

| Z Component | Value | Weight | Contribution |
|---|---|---|---|
| X1 (WC/Assets) | 0.224 | 1.2 | +0.269 |
| **X2 (RE/Assets)** | **-0.722** | **1.4** | **-1.011** |
| X3 (EBIT/Assets) | 0.059 | 3.3 | +0.193 |
| X4 (Book equity/Liabilities) | 2.323 | 0.6 | +1.394 |
| X5 (Sales/Assets) | 0.396 | 1.0 | +0.396 |
| **Total** | | | **1.241** |

The single term X2 contributes **-1.01 points**, because retained earnings are **-$12.38B** against $17.14B of assets. That deficit is a legacy of pre-IPO losses under prior ownership — a historical accounting scar, not a cash obligation. **Excluding X2, the Z-Score is 2.25, i.e. grey zone / near-safe.** X4 (equity/liabilities of 2.32x) is the strongest single indicator and the one that actually reflects solvency. I regard the true bankruptcy probability as **very low**, but I flag that the score will remain locked in "distress" territory for years until the deficit is worked down ($885M of FY25 net income only reduced it by $885M).

**Piotroski F-Score: 7/9 (Moderate-strong).** Points lost on F7 (no dilution — share count drifted 553M → 555M) and F9 (asset turnover deterioration). All four profitability tests pass, and leverage/liquidity tests all pass. This corroborates the "strong balance sheet, mediocre momentum" read.

---

## 2. Key Financial Risk Metrics

| Metric | FY2025 | FY2024 | FY2023 | Assessment |
|---|---|---|---|---|
| Revenue | $6,791M | $6,750M | $7,392M | **Stagnant** — +0.6% YoY, -16% vs FY22 peak ($8,108M) |
| Gross margin | 24.9% | 24.4% | 28.4% | Structurally below peak; modest recovery |
| EBITDA | $2,318M | $1,504M | $2,636M | Still -12% below FY23 |
| EBITDA margin | 34.1% | 22.3% | 35.7% | FY24 depressed by impairments |
| EBIT / operating income | $1,004M / $797M | -$64M / -$214M | $1,185M | FY24 loss shows earnings fragility |
| Net income | $885M | -$265M | $1,020M | Swings hard with cycle |
| **Debt/Equity** | **0.14x** | 0.21x | 0.25x | **Very low, improving** |
| **Net debt/EBITDA** | **-0.58x** | 0.09x | 0.14x | **Net cash** |
| **Interest coverage** | **8.57x** | 0.4x | 8.6x | Strong (FY24 distorted by charge) |
| Debt/Assets | 0.10x | 0.14x | 0.15x | Low |
| **Current ratio** | **2.62** | 2.11 | 2.04 | **Strong, improving** |
| **Quick ratio** | **1.95** | 1.67 | 1.56 | Strong |
| Cash ratio | 1.29 | — | — | Ample |
| Working capital | $3,837M | $3,372M | $3,228M | Rising |
| Cash & ST investments | $3,050M | $3,386M | $3,472M | Declining but ample |
| Total debt | $1,707M | $2,320M | $2,754M | **Deleveraging steadily** |
| Altman Z | **1.241 (Distress)** | — | — | Mechanically distorted by RE deficit |
| Piotroski F | **7/9** | — | — | Moderate-strong |
| FCF | $1,009M | $1,097M | $321M | Solid |
| FCF yield | 4.7% (at $38.55) / **~3.9%** (at $47.22) | — | — | ~3.9% on current price |
| SBC | $200M (2.9% of rev) | $186M | $150M | Modest but persistent |

**Debt maturity / refinancing cliff: effectively none.** Short-term debt of **$86M** against **$3,050M** of cash is **~35x covered**. Long-term debt of $1,065M is spread against a 2029+ horizon. There is no refinancing wall. The company deleveraged from $2.75B (FY23) to $1.71B (FY25) — a 38% reduction — funded entirely from internally generated cash.

> **Data inconsistency flagged:** The balance sheet shows short-term debt $86M + long-term debt $1,065M = $1,151M, but a separate `total_debt` field of $1,707M. The ~$556M gap is likely finance leases/other borrowings. Net debt is reported as -$1,343M by the leverage module and -$102M by the balance-sheet module. I use **-$1.34B** (cash minus total debt) throughout, which is the more conservative and internally consistent definition. Even at the less favorable -$102M reading, the conclusion (net cash) is unchanged.

---

## 3. Market Risk Profile

| Metric | Value | Interpretation |
|---|---|---|
| Annualised volatility (3Y) | **57.3%** | Extreme — ~3.5x a broad index; equity is priced as a high-beta cyclical |
| Beta vs SPY | **1.88** | A 20% market drawdown implies ~38% downside |
| Max drawdown (3Y) | **-60.3%** | Confirmed by price data: $71.99 (Feb-23) → $29.56 (Apr-25) |
| Sharpe ratio | **0.34** | Poor risk-adjusted return — investors have not been paid for the volatility |

Price action confirms the data: GFS fell from ~$72 (Feb 2023) to a low of $29.56 (April 2025), then rallied **+60%** to $47.22. Despite that rally, the stock is still **~34% below its 3-year peak** and roughly **-8% over three years** — a full cycle of zero-to-negative total return with a 60% peak-to-trough ride.

This is the **most serious financial risk in the profile**: not solvency, but equity volatility. What matters for the downside case is that beta 1.88 combined with a 57% idiosyncratic vol means a semiconductor downcycle plus a market de-rating can compound into a 50-60% equity loss even with an intact balance sheet. There is also acute tariff/export-control and mature-node oversupply sensitivity (China capacity additions in trailing-edge nodes), and customer concentration is high in mobile/RF and communications infrastructure — **I could not retrieve the customer concentration table, so this is unquantified.**

---

## 4. Downside Scenario: Revenue -20%

Applied to FY2025 actuals ($6,791M revenue, 24.9% GM, $797M operating income, $2,318M EBITDA, $93M interest).

**Key modeling assumption:** foundry cost structure is heavily fixed. D&A alone is $1,314M (19% of revenue) and does not flex. I assume a 50% variable gross margin on lost revenue.

| Line item | Base FY25 | **-20% Revenue** | Change |
|---|---|---|---|
| Revenue | $6,791M | **$5,433M** | -$1,358M |
| Gross profit (GM%) | $1,690M (24.9%) | **$1,011M (18.6%)** | -$679M |
| Opex (R&D + SG&A, -10% cut) | $893M | $804M | -$89M |
| **Operating income** | $797M | **$207M** | **-74%** |
| Interest expense | $93M | $93M | flat |
| **Interest coverage** | 8.6x | **2.2x** | Still compliant |
| EBITDA | $2,318M | **$1,521M** | -34% |
| **Net debt/EBITDA** | -0.58x | **-0.88x** | Remains net cash |
| Net income (est.) | $885M | **~$180M** | -80% |
| Operating cash flow | $1,731M | ~$1,130M | -35% |
| Capex (maintenance ~$700M) | $722M | ~$700M | sticky |
| **FCF** | $1,009M | **~$430M** | **-57%** |
| FCF yield (at $25.9B mkt cap) | 3.9% | **~1.7%** | Thin |

**Verdict: the company survives a 20% revenue decline comfortably.** No covenant pressure (leverage is negative), no refinancing need, coverage stays above 2x, and it still generates positive FCF. Critically, **this is not a hypothetical — GFS already lived it.** Revenue fell 9.2% in FY23 and a further 8.7% in FY24 (-16.8% cumulative from FY22), and the company remained cash-generative throughout (FCF of $321M then $1,097M), cut capex from $3.06B to $625M, and *reduced* debt. That is a proven stress-test result.

**Severe case — revenue -35% (a true 2023-style downcycle with the 2026 capex ramp):** Revenue $4,414M, GM ~14%, operating income roughly **-$150M**, EBITDA ~$1,164M, OCF ~$700M. If 2026 net capex runs at the guided **15-20% of revenue** ($660-880M on depressed revenue) plus government incentive offsets, **FCF turns negative by roughly -$100M to -$200M.** Even here: cash of $3.05B funds ~15-30 years of that burn, and there are no maturities to meet. **Liquidity risk is not a real risk for this company within a 3-5 year horizon.**

The genuine downside is **earnings and equity destruction, not default.**

---

## 5. Overall Financial Risk Rating

# MODERATE

Decomposed, because a single label understates the dispersion:

| Risk category | Rating | Rationale |
|---|---|---|
| **Credit / solvency risk** | **LOW** | Net cash $1.34B, D/E 0.14x, coverage 8.6x, no maturities. Z-score distress is an accounting artifact. |
| **Liquidity risk** | **LOW** | Current 2.62x, quick 1.95x, cash 1.29x, ST debt 35x covered. Zero refinancing cliff. |
| **FCF sustainability** | **MODERATE–HIGH** | FCF positive but propped up by a capex holiday now ending; revenue stagnant. |
| **Market / equity risk** | **HIGH** | 57% vol, beta 1.88, -60% max drawdown, Sharpe 0.34. |

**This is a survivable, well-capitalized balance sheet attached to a highly volatile, structurally challenged earnings stream.** The risk is not that GFS goes bankrupt — it is that capital gets chewed up by a capex cycle into end-markets that haven't grown in three years.

---

## 6. Key Red Flags

1. **FCF quality is deteriorating at the margin and capex is about to inflect up.** FCF fell from $1,097M (FY24) to $1,009M (FY25) *while capex was held artificially low at $722M*. Management has guided 2026 net capex to **~15-20% of revenue** (~$1.02-1.36B on $6.8B revenue) — a **40-90% increase**. Netting CHIPS Act offsets ($300M finalized award; a reported ~$955M reallocation), **FCF could compress to roughly $400-700M, halving the FCF yield to ~2%.** This is the single most likely negative surprise.

2. **Persistent working-capital cash drain — a genuine yellow flag.** Change in working capital has been negative for four straight years: **-$166M, -$507M, -$619M, -$538M** (cumulative ~-$1.83B). OCF of $1,731M is only achievable because D&A of $1,314M far exceeds capex. Cash conversion is poorer than headline OCF implies, and inventory rose to $1,577M on flat revenue (inventory +15% on +12% receivables — worth monitoring for obsolescence).

3. **Revenue has not recovered from the downcycle.** FY25 revenue of $6,791M is +0.6% YoY and **-16.3% below FY22**. Gross margin of 24.9% remains **350bps below FY23's 28.4%**. The company is bigger in capital but no bigger in revenue — capital intensity is rising against a flat top line.

4. **Earnings fragility is demonstrated, not theoretical.** FY2024 produced a **net loss of -$265M and negative operating income of -$214M on $6.75B of revenue** — driven by impairment/restructuring charges. With only ~11.7% operating margin, a modest revenue miss plus a restructuring charge can swing the company to a loss. Opex is 13.2% of revenue and R&D (implied ~$518M) is a fixed commitment.

5. **Altman Z-Score of 1.24 reads "Distress" and will keep reading that way.** Mechanically driven by the -$12.4B retained earnings deficit. Expect screens and quant models to flag GFS as distressed; this is a *false positive* that nonetheless may affect cost of capital and index/screen inclusion. **Do not treat as a credit signal.**

6. **Equity risk is extreme and uncompensated.** Beta 1.88, vol 57.3%, max drawdown 60.3%, Sharpe 0.34. A 3-year holder is down ~8% with a 60% intra-period drawdown. Any position sizing must assume a 50%+ drawdown is a routine, not a tail, event.

7. **SBC dilution and capital returns competing for cash.** SBC of $200M (2.9% of revenue) with share count rising (553M → 555M, F7 scored zero). A **$500M buyback was authorized in Feb 2026** — sensible at 3.9% FCF yield, but it competes directly with the capex ramp. Watch that buybacks are not debt-funded or cash-depleting ahead of the capex cycle.

8. **Unquantified gaps:** (a) no credit rating / CDS spread retrieved — the "Sub-Investment Grade" characterization is my own inference from cyclicality and scale, **not a confirmed agency rating**; (b) no debt maturity ladder beyond ST/LT split; (c) **no customer concentration disclosure** — a material omission for a foundry with heavy mobile/RF exposure; (d) no covenant detail. None of these change the "net cash, no cliff" conclusion, but the maturity wall claim rests on the $86M/$1,065M split alone.

---

**Bottom line:** GFS is a low-credit-risk, high-market-risk name. It can absorb a 20% revenue decline without breaching anything, and it has *already* absorbed a 17% one while deleveraging from $2.75B to $1.71B of debt. The financial risk is concentrated in **FCF compression from the 2026 capex step-up against a flat revenue base**, and in **equity volatility that is severe and has not been rewarded**. The "Distress" Z-score should be explicitly discounted as a retained-earnings artifact — the solvency evidence (X4 of 2.32x, net cash, 8.6x coverage) points the other way.
