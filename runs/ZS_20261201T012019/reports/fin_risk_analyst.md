# Fin Risk Analyst

- Symbol: ZS
- Elapsed: 34.0s

---
## ZS (Zscaler, Inc.) — Financial Risk Assessment
*Price $260.46 | Market cap $42.7B | FY2026 (Jul) revenue $3.35B | Net cash $1.62B*

---

### 1. Credit Risk Assessment — **INVESTMENT GRADE (not rated, net-cash)**

Zscaler carries **$1.86B of total debt against $3.47B cash & short-term investments = $1.62B net cash**. Debt is almost entirely long-dated, low-coupon **convertible senior notes** ($1,696M long-term; **$0 short-term/current maturities**, $159M current portion). Quarterly interest expense of $2.1–4.2M (≈1% effective coupon; run-rate ~$13M/yr) confirms these are near-zero-cash-coupon converts — conversion is the real cost, not interest.

There are no near-term refinancing cliffs (nearest maturity 2028, secondary 2030), no financial maintenance covenants typical of converts, and FCF covers cash interest **~72x**. The company is unrated by the agencies and has no observable CDS — **data gap**, but the balance sheet obviates agency coverage.

Caveat: a mechanical **Altman Z-Score of 0.813 ("Distress")** is a false signal here. It is driven by a -$1.25B accumulated deficit (x2 = -0.159) and book-equity x4. Recomputing x4 on **market** equity ($42.7B / $5.27B liabilities = 8.12) gives **Z ≈ 3.89 — the safe zone**. The Altman output should be disregarded for this issuer.

### 2. Key Financial Risk Metrics

| Metric | FY2024 | FY2025 | FY2026 | Assessment |
|---|---|---|---|---|
| Revenue ($M) | 2,167.8 | 2,673.1 | 3,352.5 | +25.4% YoY |
| Gross margin | 77.9% | 76.9% | 76.8% | Stable, best-in-class |
| Operating margin (GAAP) | -5.7% | -4.8% | -4.0% | Loss every year since IPO |
| FCF ($M) | 585.0 | 726.7 | 852.4 | +17.3% YoY |
| FCF margin | 27.0% | 27.2% | 25.4% | **Deteriorating** |
| Stock-based comp ($M) | 527.7 | 661.4 | 821.9 | +24% YoY |
| **FCF less SBC ($M)** | **57.3** | **65.3** | **30.4** | **Red flag** |
| Cash + ST investments ($M) | 2,409.7 | 3,572.4 | 3,474.2 | Net cash |
| Total debt ($M) | 1,238.0 | 1,796.6 | 1,855.8 | All long-dated converts |
| Net cash ($M) | 1,171.7 | 1,775.8 | 1,618.3 | — |
| Diluted shares (M) | 149.6 | 154.4 | 160.2 | +3.8% dilution |

| Ratio | Value | Read |
|---|---|---|
| Debt / equity | 0.71x | Low |
| Debt / assets | 0.24x | Low |
| Net debt / EBITDA | **-8.67x** (net cash) | No leverage risk |
| Interest coverage (EBIT/interest) | **-11.3x** | Mechanical — EBIT is negative |
| FCF / cash interest | ~72x | True coverage is strong |
| Current ratio / quick ratio | 1.70x / 1.70x | Understated (see below) |
| Cash ratio | 1.17x | Cash alone covers current liabilities |
| Working capital | $2,070M | — |
| Altman Z (book) / (market-x4) | 0.813 / ~3.89 | Book reading invalid |
| Piotroski F-Score | **5 / 9** (Moderate) | Fails ROA, ROA trend, dilution, GM trend |

The **1.70x current ratio materially understates liquidity**: $2.96B of current liabilities is dominated by **deferred revenue**, a non-cash obligation settled by delivering service. Ex-deferred revenue the ratio is well above 3x. *Data gap: deferred revenue and RPO are not broken out by the feed.*

**Cash runway: not applicable** — the company is FCF-positive ($434M FCF in Q1 FY27). At zero revenue, $3.47B of cash would cover the entire FY2026 operating expense base ($2.71B) for **~15 months**.

### 3. Market Risk Profile — **HIGH**

| Metric | Value |
|---|---|
| Annualised volatility (750d) | **56.6%** |
| Beta vs SPY (750d daily) | **1.31** (FMP 5y monthly reports 0.94 — stale/lagged; use 1.31) |
| Max drawdown (3y) | **-64.9%** (Nov 2025 $336.27 → Apr 2026 $118.05) |
| Sharpe ratio | 0.53 |
| Sortino ratio | *not returned — estimated ~0.7–0.8* |
| 52-week range | $114.63 – $336.99 |
| Current vs high | **-22.7%** below high; **+121%** off the low |

This is a high-beta (1.31), high-vol (57%) name that has already realized a **-65% peak-to-trough drawdown within 12 months** and recovered more than half of it. Drawdown risk is **event-concentrated, not gradual**:

- **2026-05-27: -31.5% in a single session** (close $184.60 → $126.41, 31.8M shares, ~10x normal volume) — an earnings/billings gap.
- 2026-02-23: -10.3% in one day.
- 2026-11-23: **+17.7%** in one day (Q4/Q1 print).
- 2026-09-14: +12.1%.

Roughly half the 65% drawdown occurred in two gap days. Position sizing, not just beta, is the control here.

### 4. Downside Scenario — Revenue -20% (FY2026 base)

| Line item | Base FY26A | Stress (-20% rev) |
|---|---|---|
| Revenue | $3,352M | $2,682M |
| Gross margin | 76.8% | ~73.8% (300bp compression; cloud COGS semi-fixed) |
| Gross profit | $2,575M | $1,979M |
| Opex (after ~12% cost action) | $2,708M | $2,383M |
| GAAP operating income | -$133M | **~-$404M** |
| SBC (partially retained) | $822M | ~$780M |
| Non-GAAP operating income | ~$688M | **~+$376M** |
| Capex | $277M | ~$220M |
| **FCF** | **$852M** | **~$250–400M (still positive)** |
| Cash interest | $11.8M | $13M → covered **~20–30x** |
| Net cash | $1,618M | **>$1.4B** |

**Conclusion of scenario:** a 20% revenue decline is a *growth and valuation* event, not a solvency event. The company would remain FCF-positive, hold >$1.4B net cash, face no maturities before 2028, and breach no covenant. A true solvency stress (zero revenue) still affords ~15 months of full opex coverage. **The downside is borne by equity holders via multiple compression and dilution, not by creditors.**

Note the observed May 2026 tape validates this: the stock fell 31.5% on an earnings event while the balance sheet was untouched — precisely the risk profile described.

### 5. Overall Financial Risk Rating: **MODERATE**
- **Solvency / credit risk: LOW** (net cash, no maturities, no covenants, 72x cash-interest cover)
- **Liquidity risk: LOW** (cash ratio 1.17x, FCF positive, $3.47B cash)
- **Earnings-quality risk: MODERATE-HIGH** (GAAP losses, FCF dependent on SBC)
- **Market / valuation risk: HIGH** (57% vol, -65% realized drawdown, 1.31 beta, gap risk)

### 6. Key Red Flags

1. **FCF is almost entirely a stock-based-compensation artefact.** FY2026 FCF of $852M vs SBC of $822M → **96% of free cash flow is the SBC add-back**. FCF less SBC was **$30M on a $42.7B market cap = 0.07% "true" FCF yield**. Headline FCF yield of 2.04% overstates distributable cash by ~28x. Q1 FY27 is better ($434M FCF vs $233M SBC) but the annual structure is the concern.
2. **Persistent dilution with no offset.** Shares +3.8% in FY26 (160.2M vs 154.4M), no buyback (Piotroski F7 = 0; only a small $21.5M repurchase appeared in Q4 FY26). Convertible notes add contingent dilution if the stock re-rates above conversion prices — *conversion prices not disclosed in the available data (gap)*.
3. **Growth deceleration is the live risk.** FY24 +34% → FY25 +23% → FY26 +25% → **Q1 FY27 +20.4%**, the slowest rate in the dataset. The May 2026 -31.5% gap is a direct read on market tolerance for this trajectory.
4. **Goodwill & intangibles +208% in one year** ($465M → $1,432M), now **55% of book equity** (and book equity is what props up the balance sheet after a -$1.25B accumulated deficit). Integration/impairment risk is new to the story and reduced asset quality (intangible-heavy) even as reported leverage improved.
5. **FCF margin trend deteriorating**: 27.2% → 25.4% despite 25% revenue growth — SBC growth (+24%) and capex are outpacing revenue conversion.
6. **Accounting-driven false negatives to ignore**: Altman Z 0.813 and interest coverage of -11.3x are both artefacts of GAAP operating losses; neither is a cash-flow signal. Do not act on them — but also do not let them be presented as credit evidence in the memo.
7. **Data-quality flag:** the balance-sheet feed reports FY2026 `net_debt` of **$927M**, which contradicts its own components ($1,855.8M debt − $3,474.2M cash = **-$1,618M net cash**). The ratio engine's -$1,618M is the correct figure. Any downstream model consuming the raw `net_debt` field will overstate leverage by ~$2.5B.

**Data gaps:** no agency rating/CDS; Sortino not computed; deferred revenue, RPO and billings not available from the feed; convertible conversion prices and maturity-by-maturity schedule not confirmed; no peer benchmarking run.
