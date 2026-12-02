# Fin Risk Analyst

- Symbol: CPRT
- Elapsed: 56.9s

---
## 1. Credit Risk Assessment

**Rating: Investment Grade (effectively AAA-profile balance sheet; not formally rated)**

Copart is one of the least levered large-caps in the US market. As of FY2026 (period end 31-Jul-2026):

- Total debt **$88.4M** against total equity **$9,113.9M** → Debt/Equity **0.01**
- Cash & short-term investments **$4,489.8M** → **net cash ≈ $4.4B**, Net debt/EBITDA **−2.13x**
- Interest expense **$0** in FY2025, FY2026 and every quarter shown → interest coverage **not meaningful (effectively infinite)**
- Altman Z-Score **8.75 (Safe zone)** vs 2.99 threshold; x4 (book equity/liabilities) = 9.97
- Assets/liabilities **10.97x**; equity/assets **91%**

There is **no refinancing cliff, no revolver dependency, no covenant risk, and no dividend obligation** (dividends paid = $0 all four years). The company funds capex and buybacks entirely from internal cash. Debt at 0.9% of assets is almost certainly lease obligations rather than borrowings. This is a structurally credit-risk-free enterprise — the only theoretical credit concern would be a multi-decade, industry-wide collapse in salvage volumes, which the downside analysis below shows it survives comfortably.

## 2. Key Financial Risk Metrics

| Metric | FY2026 | FY2025 | FY2024 | FY2023 | Assessment |
|---|---|---|---|---|---|
| Revenue ($M) | 4,666.2 | 4,647.0 | 4,236.8 | 3,869.5 | **+0.4% YoY — growth has stalled** |
| Gross margin | 44.7% | 45.2% | 45.0% | 44.9% | Eroding |
| Operating margin | 35.4% | 36.5% | 37.1% | 38.4% | **−385bp over 4 yrs** |
| Net income ($M) | 1,484.3 | 1,552.4 | 1,363.0 | 1,237.7 | −4.4% YoY |
| EBITDA ($M, as reported) | 2,064.5 | 2,111.4 | 1,904.9 | 1,714.0 | ~$182M is interest income, not operating |
| Debt/Equity | 0.01 | 0.01 | 0.02 | — | No leverage |
| Net debt/EBITDA | −2.13x | −1.27x | −0.73x | — | Net cash |
| Interest coverage | n/a (no interest) | n/a | n/a | n/a | Infinite |
| Current ratio | 7.91 | 8.25 | 7.03 | — | Exceptional |
| Quick ratio | 7.84 | 8.20 | 6.96 | — | Exceptional |
| Cash ratio | 6.38 | 6.85 | 5.35 | — | Exceptional |
| Working capital ($M) | 4,864.5 | 4,955.2 | 3,789.6 | — | +$4.9B |
| Altman Z | **8.75 (Safe)** | — | — | — | Distress threshold 1.81 |
| Piotroski F-Score | **5 / 9 (Moderate)** | — | — | — | See red flags |
| FCF ($M) | 1,267.1 | 1,230.8 | 961.6 | 847.6 | Rising |
| FCF margin | 27.2% | 26.5% | 22.7% | 21.9% | **Improving** |
| FCF yield | **4.4%** | — | — | — | vs $27.9B cap |
| Cash conversion (FCF/NI) | 86% | 79% | 71% | 68% | Improving |

**Piotroski decomposition — where it loses points:** F3 ROA improvement = 0, F5 lower leverage = 0, F6 positive equity change = 0, F8 gross margin improvement = 0. Note F5/F6 fail *because of buybacks*, not deterioration: $1,632.5M of repurchases in FY2026 shrank equity from $9,207M to $9,114M despite $1,480M of net income. That is a mechanical artifact, not a credit signal — but F3 and F8 are genuine operating negatives.

## 3. Market Risk Profile

| Metric | Value | Interpretation |
|---|---|---|
| Annualised volatility (3y) | **29.76%** | ~2x a typical large-cap; high for a "defensive compounder" |
| Beta vs SPY | **0.431** | Low market sensitivity |
| Implied idiosyncratic vol | **~29%** | ~95% of total variance is **stock-specific** |
| Max drawdown (3y) | **−58.85%** | Close: $63.80 (26-Nov-2024) → $26.27 (14-Oct-2026) |
| Sharpe ratio | **−0.733** | Negative risk-adjusted return over 3 years |
| Sortino | **not available** | Data gap |
| Current price / market cap | $30.07–30.13 / $27.9B | ~53% below Nov-2024 peak |

This is the single most important risk finding: **beta of 0.43 masks 29.8% total volatility.** Almost none of CPRT's risk is market risk — it is company-specific repricing risk. An index hedge or a "low-beta" allocation does not protect a holder here; the −59% drawdown occurred with a 0.43 beta. Twelve-month range is roughly $25.72–$41.79, i.e. the stock has been in a persistent downtrend with violent counter-trend rallies (e.g. +12% on 27-Jul-2026; +10% on 14-Aug-2026), which is characteristic of de-rating rather than a stable value range.

## 4. Downside Scenario Analysis — Revenue −20%

Applied to FY2026 (revenue −$933M to $3,733M), assuming a **45% decremental operating margin** (conservative for a fixed-cost yard/real-estate/transport network), 5% SG&A reduction, and ~$180M interest income at prevailing rates (2Y 4.68%, curve positively sloped at +29bp):

| Line item | Base (FY26) | −20% revenue | Change |
|---|---|---|---|
| Revenue | $4,666M | $3,733M | −20% |
| Operating income | $1,653M | **~$1,233M** | −25% |
| Operating margin | 35.4% | ~26.4% | −900bp |
| Net income | $1,484M | **~$1,088M** | −27% |
| EBITDA | $2,065M | **~$1,463M** | −29% |
| OCF | $1,604M | ~$1,318M | −18% |
| FCF (capex cut 25%) | $1,267M | **~$1,065M** | −16% |
| FCF yield on today's cap | 4.4% | ~3.8% | Still healthy |
| Net cash | $4.4B | **~$5.4B (grows)** | — |
| Altman Z | 8.75 | **>5 (Safe)** | No distress |

**Break-even stress:** at a 45% decremental margin, operating income reaches zero only if revenue falls **~79%** (to ~$980M). Copart could lose four-fifths of its revenue and still not post an operating loss. **Cash runway is effectively infinite** — there is no burn; quarterly OCF was ~$401M in FY2026.

**Rate sensitivity (genuine, quantifiable risk):** reported EBITDA of $2,064.5M exceeds operating income + D&A ($1,882.1M) by ~$182M. Roughly **9% of EBITDA is interest income on the cash pile, not operating profit.** A 150bp decline in short rates would remove ~$67M pre-tax (~2.6% of net income). This is the one place where the 4.68% 2Y yield is doing real work in the P&L.

**The real downside is valuation, not solvency.** At $30.07 the stock trades ~20x TTM EPS ($1.49) and 4.4% FCF yield — a multiple that still discounts mid-teens growth while FY2026 revenue grew **0.4%**. If the market re-rates CPRT to a 15x "no-growth" multiple, that is another ~25% of downside with zero change in the financials. That, not credit, is what produced the −59% drawdown.

## 5. Overall Financial Risk Rating: **LOW**

Solvency and liquidity risk are effectively nil (net cash $4.4B, Z-score 8.75, current ratio 7.9, no maturities, no covenants). Earnings-quality and equity-market risk are **Moderate**. The composite is Low, and the binding constraint on the investment case is the *earnings trajectory and multiple*, not the balance sheet.

## 6. Key Red Flags

1. **Revenue growth has flatlined.** FY2026 +0.4% after a 7.5% four-year CAGR. Two consecutive quarters of contraction in profitability (Q1 FY2027 net income $327.0M vs $403.7M, **−19% YoY**; EPS $0.35 vs $0.41).
2. **Sharp gross-margin break in the latest quarter.** Q1 FY2027 gross margin **41.4% vs 46.5%** a year earlier (−504bp) — the worst in the dataset and far outside the 44.7–45.9% band of FY2022–FY2026.
3. **SG&A discipline breaking.** Q1 FY2027 SG&A **$137.5M vs $92.3M (+49% YoY)**, and FY2026 SG&A +23.6% on flat revenue. If this is structural (technology, litigation, or international build-out) rather than one-off, operating margin has further to fall.
4. **Buybacks funded above FCF, at prices above today's.** $1,632.5M repurchased in FY2026 = **129% of FCF**, average cost ~$35/share vs $30 today, and cash fell $299M. Capital was deployed into a de-rating stock rather than held for the downturn. Not a solvency issue (net cash still $4.4B) but a capital-allocation negative, and it is what drags the F-Score to 5.
5. **~9% of EBITDA is interest income, not operations.** Falling rates directly compress reported profitability on top of any operating weakness.
6. **Risk is almost entirely idiosyncratic (beta 0.43, vol 29.8%).** Index-level hedging provides minimal protection; the −58.85% drawdown happened at low beta. Position sizing, not beta, is the control here.

**Data gaps flagged:** (i) **No credit rating or CDS spread available** — CPRT carries no public debt, so agencies do not rate it; treat "Investment Grade" as an inferred equivalent, not an assigned rating. (ii) **Interest coverage, Sortino ratio not computable** (zero interest expense; tool does not return Sortino). (iii) **Debt maturity schedule unavailable** — the tool reports short-term and long-term debt both as $0 while total debt is $88.4M, so the composition (leases vs borrowings) cannot be verified; immaterial at 0.9% of assets. (iv) **No valid peer set** — `get_sector_peers` returns diversified mega-cap Industrials (GE, CAT, UNP, DE) rather than salvage-auction/remarketing comparables (IAA, Ritchie Bros, ADESA), so relative credit and multiple benchmarking could not be performed. (v) Three-year price history only; longer-cycle drawdown behavior (e.g. 2008–09) is not observable from these tools.
