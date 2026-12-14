# Fin Risk Analyst

- Symbol: AVGO
- Elapsed: 39.0s

---
# Broadcom Inc. (AVGO) — Financial Risk Assessment
**Data as of FY2026 (period ended 2026-11-01); market data as of 2026-12-14**

---

## 1. Credit Risk Assessment

**Rating: INVESTMENT GRADE** (S&P: A-, Moody's: A3, Fitch: A- affirmed 27-Oct-2026)

Broadcom is not a credit story — it is the strongest balance sheet in large-cap semis on almost every solvency measure, and it has deleveraged violently since the VMware acquisition trough.

| Metric | FY2022 | FY2023 | FY2024 | FY2025 | FY2026 |
|---|---|---|---|---|---|
| Total debt ($B) | — | 39.6 | 67.6 | 65.1 | 57.2 |
| Net debt ($B) | — | 25.5 | 58.2 | 49.0 | **28.6** |
| Net debt / EBITDA | — | 1.24x | 2.44x | 1.41x | **0.45x** |
| EBIT / interest | 8.2x | 10.3x | 3.51x | 8.08x | **18.2x** |
| EBITDA ($B) | 19.2 | 20.6 | 23.9 | 34.7 | **64.0** |

The FY2024 print (3.5x interest coverage, 2.4x net leverage) is the genuine stress reference point — that was the post-VMware integration low. FY2026 coverage is 5x higher and net leverage is ~1/5th. EBITDA margin is 60.1% on $106.5B revenue; operating margin 51.4%.

**Debt structure:** short-term debt is **$0** (vs $3.15B in FY2025) — no refinancing cliff inside 12 months. All $57.2B sits in long-term senior notes. The 2027–2028 maturities identified publicly have been pre-funded/refinanced (`Fitch: proceeds to refinance upcoming debt maturities maturing in 2027-2028`). Implied blended cost of debt = $3.005B / $57.2B ≈ **5.25%**, marginally *above* the current 10Y (4.97%) — refinancing is approximately rate-neutral, a benign backdrop. The 2Y–10Y curve at +29bp is positively sloped, so no recession signal from the rate market.

**Watch item:** D&A of $8.76B is overwhelmingly acquisition amortization, so EBITDA is a flattering number. On an EBIT basis coverage is still 18x — the conclusion holds.

---

## 2. Key Financial Risk Metrics

| Category | Metric | Value | Read |
|---|---|---|---|
| **Leverage** | Debt / equity | 0.51x | Conservative |
| | Debt / assets | 0.28x | Conservative |
| | Net debt / EBITDA | **0.45x** | Lowest in 5 yrs |
| **Coverage** | EBIT / interest | **18.2x** | Very strong |
| **Liquidity** | Current ratio | 2.94x | Strong |
| | Quick ratio | 2.69x | Strong (low inventory) |
| | Cash ratio | 1.25x | Strong |
| | Working capital | $44.2B | Ample |
| | Cash & ST inv. | $28.6B | 3.4x ST liabilities |
| **Insolvency** | Altman Z-Score | **2.67 (Grey)** | ⚠️ See caveat |
| | Piotroski F-Score | **8 / 9 (Strong)** | Best-in-class |
| **Cash gen.** | FCF | $45.3B | FCF margin 42.5% |
| | FCF yield | 2.57% | Low — valuation |
| | Capex / revenue | 1.8% | Fab-light, flexible |

**Critical caveat on the Z-Score (2.67, "Grey"):** this is an artifact, not a signal. Altman's x4 uses *book* equity, giving 0.74 of the 2.67. Substituting market cap ($1.728T / $90.7B liabilities) yields x4 ≈ 19.05 and a Z of roughly **13** — off the scale. The low Z is purely because $122.5B of goodwill/intangibles (60.3% of assets) sits against only $112.5B of book equity, producing **negative tangible book equity of ≈ -$10.0B**. That is real, but it is a *reported* capital structure issue, not a solvency one: those intangibles are backed by genuine, currently-accelerating cash flows.

**Piotroski 8/9:** the only failed test is F7 (no dilution) — share count rose from 4.712B to 4.758B (+1.0%). Every profitability, leverage, and efficiency test passed, including ROA improvement, accruals quality, and declining leverage.

---

## 3. Market Risk Profile

| Metric | Value | Interpretation |
|---|---|---|
| Annualised volatility (756d) | **53.98%** | Extremely high for a mega-cap |
| Beta vs SPY (calculate, 3Y) | **1.895** | ~1.9x market drawdown |
| Beta (profile, long-run) | 1.502 | Range 1.5–1.9; elevated either way |
| Max drawdown (3Y) | **-41.15%** | Severe peak-to-trough |
| Sharpe ratio | 0.887 | Mediocre risk-adjusted return |
| Sortino ratio | n/a | **Data gap — not computable from tools** |
| Market cap | $1.728T | Debt/mkt cap 3.3% |

This is the real risk in AVGO, and it is a *market* risk, not a *financial* one. A 54% vol / 1.9 beta means a garden-variety 20% market correction plausibly produces a 35–45% AVGO drawdown, matching the observed 41% max. With P/E ≈ 38x ($1.728T / $45.5B) and FCF yield of only 2.57% (P/FCF ~39x), the equity discounts sustained AI-driven hypergrowth. **The risk is multiple compression, not default.**

---

## 4. Downside Scenario Analysis: Revenue -20%

FY2026 base: revenue $106.53B, COGS $33.52B (GM 68.5%), total opex $18.27B, EBIT $55.26B, EBITDA $64.02B, interest $3.01B, FCF $45.28B.

Assumptions: COGS 70% variable; opex 90% fixed (R&D/engineering is contractual); D&A and interest fixed.

| Line item | Base | Revenue -20% | Δ |
|---|---|---|---|
| Revenue | $106.53B | $85.22B | -20.0% |
| Gross profit | $73.01B | $56.41B | -22.7% |
| Gross margin | 68.5% | 66.2% | -230bp |
| Opex | $18.27B | $17.27B | -5.5% |
| **EBIT** | $55.26B | **$39.41B** | **-28.7%** |
| **EBITDA** | $64.02B | **$48.17B** | -24.7% |
| Interest expense | $3.01B | $3.01B | flat |
| **EBIT / interest** | 18.2x | **13.1x** | Still A-rated |
| **Net debt / EBITDA** | 0.45x | **0.59x** | Still < 1x |
| Est. FCF (74% EBITDA conversion) | $45.28B | **~$33.6B** | -26% |
| FCF / dividends ($12.4B) | 3.65x | 2.71x | Covered |
| FCF / (div + buyback $20.8B) | 2.17x | 1.61x | Still covered |

**Result: a 20% revenue decline is entirely survivable with no covenant stress, no dividend cut, and no equity raise.** Revenue decline transmits ~1.4x into EBIT (operating leverage), but starting leverage of 0.45x and 18x coverage absorbs it easily.

Stress-testing further: at **-40% revenue** ($63.9B), EBIT falls to ~$22.8B, EBITDA ~$31.6B, coverage ~7.6x and net debt/EBITDA ~0.91x — *still* comfortably investment grade. The credit does not break until revenue falls well below half of current levels.

The equity, however, would not survive that scenario gracefully: a -20% revenue event likely strips out 50–65% of market value on a 38x multiple, even though the bonds would trade up.

---

## 5. Overall Financial Risk Rating: **MODERATE**

Split explicitly, because the two halves point opposite directions:

- **Credit / solvency / liquidity risk: LOW.** A-rated, 0.45x net leverage, zero near-term maturities, $28.6B cash, 18x coverage, F-Score 8, 42.5% FCF margin. One of the safest large-cap balance sheets available.
- **Market / valuation risk: HIGH.** 54% vol, 1.9 beta, -41% max drawdown, Sharpe 0.887, 2.57% FCF yield at 38x earnings.

The composite is **Moderate** only because the asset is priced for a growth outcome its own downside scenarios could invalidate. There is no financial distress risk here; there is substantial equity-impairment risk.

---

## 6. Key Red Flags

1. **Earnings concentration in AI custom silicon.** Revenue grew +66.7% in FY2026 (and Q4 alone +97% YoY to $35.4B) on an AI accelerator ramp that is concentrated in a small number of hyperscaler customers. No segment or customer-disclosure data was available via the tools — this is an **analyst-judgment flag**, and it is the single largest unquantified risk: a single program cancellation or in-sourcing decision could drive the -20% scenario above.
2. **Working-capital intensity is rising fast.** Change in WC was **-$15.2B** in FY2026 (vs -$8.5B FY2025, -$4.6B FY2024), with -$6.25B in Q4 alone. Receivables rose $12.2B → $19.9B and inventory $2.27B → $5.73B. DSO is stable (68.2 days vs 69.4) — receivables simply track revenue — but **inventory days jumped 40 → 62 days**, a genuine build worth monitoring. Cash conversion (OCF/net income) slipped to **0.91x in Q4** from 1.04x for the full year.
3. **SBC is a large, hidden cost.** $8.33B = 7.8% of revenue and **18.4% of FCF**. SBC-adjusted FCF is $36.95B, cutting the effective FCF yield from 2.57% to **~2.1%**. This is the sole F-Score failure (dilution, +1.0% shares).
4. **Negative tangible book equity (-$10.0B).** All equity is goodwill and intangibles from the VMware deal. Not a solvency issue given current cash generation, but it removes any balance-sheet cushion if an acquisition needed goodwill impairment.
5. **Valuation leaves no margin of safety.** 38x P/E, 2.6% FCF yield, with a 3Y Sharpe of 0.887 on 54% volatility — investors are being paid poorly for the risk taken.

---

## 7. Data Gaps (explicitly flagged)

- **CDS spreads** — not available from any tool; credit-market pricing of AVGO risk is unverified.
- **Full debt maturity ladder and covenant package** — the tools report only short-term ($0) vs long-term debt. Maturity-by-year detail and any leverage covenants were not retrievable; only public rating-agency commentary was used.
- **Sortino ratio** — not calculable with available tools.
- **Segment/customer concentration disclosure** — unavailable; flag #1 above rests on qualitative judgment, not tool data.
- **FY2026 balance-sheet date (2026-11-01)** — metrics reflect fiscal year-end, not the 2026-12-14 market date; a ~6-week lag applies.
