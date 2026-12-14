# Fin Risk Analyst

- Symbol: UAL
- Elapsed: 109.5s

---
# UAL — United Airlines Holdings, Inc.
## Complete Financial Risk Assessment
*Data as of latest reported period: Q3 2026 (quarter ended 2026-09-30); latest audited FY: 2025-12-31. Market data: price $113.19, market cap $36.77B, beta (profile) 1.35.*

---

## 1. Credit Risk Assessment

**Rating: SUB-INVESTMENT GRADE (crossover, improving)**

| Agency | Rating | Outlook |
|---|---|---|
| S&P | BB+ | Positive |
| Moody's | Ba1 | — (crossover) |
| Fitch | BB+ (unsecured) / BBB- senior secured | Positive (revised Jul-2026) |

UAL sits one notch below investment grade at all three agencies, but with positive outlooks and secured debt already at BBB-. This is a **deleveraging credit, not a deteriorating one**:

- Total debt + finance leases + other financial liabilities: **$26.4B at 9/30/26**, down from **$33.6B at YE2024** — roughly **$7B of net debt paydown in 21 months**. Adjusted total debt was $24.2B at Q1'26 vs $27.7B a year prior.
- Company raised revolver commitments from **$3.0B → $5.0B on 16-Oct-2026**, lifting stated available liquidity to ~**$19.7B**.
- Interest coverage (EBIT/interest) **3.8x FY25**, improving to **~4.1x LTM** (EBITDA/interest ~6.2x). Interest expense falling ($1.77B in 2023 → $1.22B in 2025) as debt is retired.
- Net leverage is the key ambiguity: on a cash-against-debt basis, $26.4B debt less $14.7B unrestricted cash = **~$11.7B net debt / $8.5B LTM EBITDA ≈ 1.4x**. On a lease-inclusive, tool-computed FY25 basis it is **2.5x** (or **3.3x** using the lease-inclusive $25.1B net-debt field). Reported non-GAAP adjusted-net-debt/EBITDAR was not retrievable (see gaps). **Treat 1.4x–3.3x as the credible range; 2.5x as the central estimate.**

**Conclusion:** Solvency is not the binding constraint today; the binding constraints are cyclical earnings volatility, capex intensity, and the structural sub-IG cost of capital.

---

## 2. Key Financial Risk Metrics Table

| Metric | Value | Period | Read |
|---|---|---|---|
| Debt / Equity | **2.03x** | FY25 | High but falling (equity $15.3B vs $6.9B in 2022) |
| Debt / Assets | **0.41x** | FY25 | 31% incl. finance leases per peer dataset (Delta 14.9%, AAL 45.6%) |
| Net Debt / EBITDA | **2.49x** (tool) / 3.3x lease-incl. / ~1.4x cash-netted | FY25 / Q3'26 | Manageable for an airline |
| Interest Coverage (EBIT/int.) | **3.86x** FY25 → **4.06x LTM** | — | Adequate; >3x is the comfort line |
| Current Ratio | **0.65x** | FY25 | Structurally <1 (airline norm) |
| Quick Ratio | **0.59x** | FY25 | Thin |
| Cash Ratio | **0.47x** | FY25 | OK standalone |
| Working Capital | **−$9.28B** | FY25 | **Key structural risk** — funded by unflown ticket float |
| Cash & ST Investments | **$12.2B** FY25 → **$14.7B** Q3'26 | — | Plus $3.0B (now $5.0B) undrawn revolver |
| Altman Z-Score | **1.16 → Distress zone** | FY25 | X1 = −0.121, X2 = 0.132, X3 = 0.060, X4 = 0.250, X5 = 0.773 |
| Piotroski F-Score | **9 / 9 — Strong** | FY25 | All nine criteria pass |
| FCF (FY25) | **$2.56B** (OCF $8.43B − capex $5.87B) | FY25 | 9M26 FCF $1.72B (co. basis $1.38B) |
| FCF Yield | **6.91%** | FY25 | Above-market; supports deleveraging |
| FCF Margin | 4.3% (FY25) vs 6.7% (FY24), −0.5% (FY23) | — | Volatile, currently mid-cycle |
| Capex / OCF | **70%** FY25; 75% 9M26 | — | Heavy fleet cycle, low discretionary flex |
| Dividends | **$0** (buybacks $637M FY25) | FY25 | No dividend obligation — a cushion |

**Note on the Z-score/F-score divergence:** This is the single most important interpretive point. A 9/9 F-score (perfect profitability, leverage, and efficiency improvement) alongside a 1.16 Z-score is not contradictory — Altman structurally penalises airlines for negative working capital and lease-heavy, asset-intensive balance sheets, and the tool's X4 uses *book* equity ($15.3B) rather than market cap ($36.8B). Substituting market cap into X4 lifts Z to roughly **1.35–1.4** — still grey/distress zone, but the F-score is the more informative signal about *direction of travel*.

---

## 3. Market Risk Profile (756-day window, vs SPY)

| Metric | Value | Interpretation |
|---|---|---|
| Annualised volatility | **53.3%** | ~2.5x a typical large cap; extreme |
| Beta vs SPY | **1.98** (daily) / 1.35 (5Y monthly, profile) | Highly cyclical; amplifies drawdowns |
| Max drawdown (3Y) | **−49.2%** | A 20% market fall implies ~35–40% UAL fall |
| Sharpe ratio (rf = 0%) | **0.64** | Positive but not compensating for the vol |
| Sortino | Not available from tool | Gap |

**Interpretation:** The equity is a levered, high-beta proxy on the air-travel cycle. A 50% drawdown is *within* the observed 3-year distribution — investors should size positions assuming that is repeatable, not tail. Note the dispersion between the two beta estimates (1.35 vs 1.98) — the daily estimate is more responsive and probably more current; the takeaway is beta is comfortably above 1.3.

---

## 4. Downside Scenario Analysis — Revenue −20%

Base: LTM revenue **$65.55B**, EBIT **$5.49B**, EBITDA **$8.54B**, D&A ~$3.0B, interest $1.35B. Total operating cost base ≈ $60.1B (91.6% of revenue). Assumed variable-cost share of revenue: 52% (fuel, airport/landing, variable labour, distribution) → $34.1B variable, $26.0B fixed.

| Line | Base (LTM) | Stress A: −20% rev, 52% variable | Stress B: −20% rev, 45% variable (capacity held) |
|---|---|---|---|
| Revenue | 65,552 | 52,442 | 52,442 |
| EBIT | 5,494 | **−799** | **−1,716** |
| EBITDA | 8,537 | **~2,200** | **~1,300** |
| EBIT / interest | 4.1x | **0.6x** | **0.0x (EBIT negative)** |
| EBITDA / interest | 6.2x | 1.6x | 1.0x |
| Net debt / EBITDA (Q3'26 net debt $11.7B) | 1.4x | **5.3x** | **9.0x** |
| OCF (est.) | ~$8.0B | ~$0.9B | ~$0.1B |
| FCF after $4.0B capex (deferred from $5.5B) | ~$2.0B | **≈ −$3.1B** | **≈ −$4.0B** |
| FCF if capex held at $5.5B | — | **−$4.6B** | **−$5.4B** |

**Liquidity runway under stress:** Available liquidity **$17.7B at 9/30/26 → ~$19.7B pro forma** with the upsized $5.0B revolver. Against a $4–5.5B annual burn, less an estimated $2.0B minimum-liquidity covenant floor and $1.85B of maturities due within one year (9/30/26): **roughly 2.5–3.5 years of runway.** That is a materially better position than 2020 and is the primary mitigant to the Altman distress reading.

**What breaks first:** not liquidity, but (a) the **$1.85B near-term maturity wall** plus revolver minimum-liquidity covenants, (b) **customer-float erosion** — UAL, like all US carriers, funds its −$9.3B working capital with unflown tickets; industry-wide unflown ticket and mileage liabilities are **$77B**, ~1.5x reported liquidity. A demand shock forces refunds *while* cash generation stops. (c) Rating momentum reverses — a 20% revenue decline would likely stall the upgrade path toward BBB-/Baa3 and re-widen secured-debt spreads.

**Flex levers:** $5.5B+ annual capex is largely aircraft deliveries (deferrable, with deposits at risk); capacity cuts (~15%) restore 10–15pts of margin; no dividend to cut; $637M buyback was discretionary and reversible; MileagePlus remains a substantial (partly unpledged) financing asset.

---

## 5. Overall Financial Risk Rating: **MODERATE**
*(Low / Moderate / High / Critical — "Moderate," with a High market-risk overlay)*

**Why not High:** 9/9 Piotroski, $19.7B pro-forma liquidity, 4.1x interest coverage, ~$7B of debt repaid in under two years, 6.9% FCF yield, positive rating outlooks, no dividend obligation, and a 2.5–3.5-year stressed runway.

**Why not Low:** sub-investment-grade ratings, Altman Z in the distress zone, 53% volatility with a 49% realised max drawdown, negative $9.3B working capital funded by customer float, capex at 70–75% of operating cash flow, and earnings that go negative on a 20% revenue decline.

---

## 6. Key Red Flags

1. **Sub-investment-grade at all three agencies** (BB+/Ba1) — structurally higher cost of capital; a cyclical downturn re-widens spreads before fundamentals actually deteriorate.
2. **Altman Z = 1.16 (distress zone)** — notwithstanding benign interpretation of airline balance sheets, this is a genuine covenant-relevant warning on book-value leverage.
3. **Negative working capital of −$9.3B and current ratio 0.65x** — liquidity is dependent on the *continuation* of advance ticket sales. This is a liquidity risk that inverts precisely when demand falls.
4. **Customer float liability** — ~$77B industry-wide unflown tickets/miles vs ~$50B industry liquidity; refund obligations can crystallise faster than costs can be cut.
5. **Capex intensity** — $5.9B FY25, $5.2B in 9M26 against $2.56B FY25 FCF; free cash flow is thin relative to $26–31B of debt and is the first thing to vanish in a downturn.
6. **Equity tail risk** — 53% annualised vol, beta ~1.5–2.0, −49% max drawdown in 3 years; a repeat is plausible, not a tail.
7. **Lease/off-balance-sheet opacity** — leverage ranges from 1.4x to 3.3x depending on definition; economic leverage is higher than GAAP ratios imply.
8. **Data-quality caveat:** Q1'26 SG&A of $7,879M (vs $571–644M in other quarters) appears to be a cost-classification artefact; gross-margin analysis FY24 vs FY25 is likewise distorted by cost-of-revenue reclassification (FY24 COGS $37.6B vs FY25 $21.2B). Use operating income, not gross profit, for trend work.

---

## Explicit Data Gaps

- **Reported non-GAAP net leverage (adjusted net debt / adjusted EBITDAR):** not retrieved — SEC EDGAR and ir.united.com returned 403/timeout on three attempts. Recomputed proxies only.
- **Debt maturity schedule beyond next-12-months ($1.85B at 9/30/26):** unavailable. Longer-dated wall (2027–2030) unknown — a material gap for refinancing-cliff analysis.
- **Covenant terms:** revolver minimum-liquidity levels and any leverage maintenance tests not confirmed; assumed ~$2.0B floor.
- **CDS spreads / secured-debt yields:** not available.
- **Sortino ratio, 5Y vol, peer airline multiples:** not available from tools; peer set returned by the sector tool was mega-cap Industrials (GE, RTX, CAT, UNP) — not airline comparables. Peer context used instead from filings-based research (Delta debt/assets 14.9%, American 45.6%, United 31.0%).
- **LTM FCF** is an approximation: FY25 FCF rolled forward using 9M26 FCF of $1.72B; 9M25 comparable not directly retrieved.
