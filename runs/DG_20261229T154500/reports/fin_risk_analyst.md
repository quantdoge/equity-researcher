# Fin Risk Analyst

- Symbol: DG
- Elapsed: 45.2s

---
# DOLLAR GENERAL (DG) — Financial Risk Assessment

**Data as of:** most recent annual period FY2025 (period end 2026-01-30); market data latest available. Price $142.59, market cap ≈$31.1B.

---

## 1. Credit Risk Assessment

**Rating: INVESTMENT GRADE, LOW END (BBB / Baa3 equivalent) — Outlook: Negative**

- S&P: **BBB**, outlook **negative** (affirmed May 2025); S&P explicitly models *adjusted* debt/EBITDA of 3.1x for 2025 falling to ≤3.0x in 2026.
- Moody's: **Baa3** (stable).
- Both agencies place DG **one notch above sub-investment grade**. The negative outlook is the single most important credit signal here.

**Leverage is the crux.** My tool-derived net debt/EBITDA is **4.5x** ($14,580M / $3,242M), which diverges from S&P's 3.1x. The reconciliation matters: DG's reported `total_debt` of $15,719M is composed of only **$4,580M funded debt** ($14M short-term + $4,566M long-term) plus **~$11,139M of operating lease liabilities**. On a *funded-debt-only* basis, net debt is ≈$3.4B, or **~1.05x EBITDA** — very light. On a *lease-adjusted* basis, lease obligations are a genuine ~$1.2–1.5B/yr fixed cost, so 4.5x is the economically honest number. **The gap between 1.05x and 4.5x is the whole credit story: DG is a low-leverage borrower with a very high fixed-cost base.**

**Interest coverage is strong and improving:** 9.56x on FY2025 (EBIT $2,195M / interest $231M), and on a trailing-twelve-month basis through Q3 FY2026 (EBIT $2,482M / interest $185M) coverage is **~13.4x**. Interest expense has fallen every year ($327M → $274M → $231M → ~$185M TTM) as debt was repaid: funded debt dropped from $6,238M to $4,580M year-over-year, a ~$1.66B paydown. This is a deleveraging credit, not a deteriorating one.

**Refinancing risk: low.** Only $14M of debt is current; all $4,566M of funded debt is long-dated. There is no refinancing cliff in the data. *Data gap: the detailed maturity ladder and revolver covenant terms are not available from the tools — I cannot verify the fixed-charge coverage covenant or facility size.*

**Altman Z-Score: 2.076 — Grey Zone** (safe >2.99, distress <1.81). Note the tool's x4 uses *book* equity ($8.5B) rather than market cap ($31.1B). Recomputing x4 on market value (31.1/22.45 = 1.386 vs 0.379) adds ~0.60 to the score, giving an adjusted **Z ≈ 2.68** — still grey, but materially further from distress. The book-equity distortion is an artifact of two decades of buybacks, not of distress.

**Piotroski F-Score: 8/9 — Strong.** Positive ROA, positive operating cash flow, ROA improvement, clean accruals, lower leverage, positive equity change, gross-margin improvement, asset-turnover improvement. Only miss is F7 (no dilution avoided — i.e., no buyback in FY2025). **Caveat: this score is backward-looking and reflects FY2025, a recovery year. It does not capture the Q3 FY2026 margin deterioration discussed below.**

---

## 2. Key Financial Risk Metrics

| Metric | FY2023 | FY2024 | FY2025 | Assessment |
|---|---|---|---|---|
| Revenue ($M) | 38,692 | 40,612 | 42,724 | +5.2% latest |
| EBITDA ($M) | 3,295 | 2,686 | 3,242 | Recovered but < FY2023 |
| EBIT margin | 6.32% | 4.22% | 5.14% | Structurally lower |
| Net income ($M) | 1,661 | 1,125 | 1,512 | — |
| **Debt/Equity** | — | — | **1.85x** | Elevated (lease-heavy) |
| **Debt/Assets** | — | — | **0.51x** | OK |
| **Net debt/EBITDA** | — | — | **4.5x** | ⚠ Stretched (lease-adj.) |
| **Interest coverage** | 7.5x | 6.2x | **9.56x** | ✓ Strengthening |
| **Current ratio** | — | — | **1.13x** | Thin |
| **Quick ratio** | — | — | **0.22x** | ⚠ Very thin |
| Cash ratio | — | — | 0.16x | Weak |
| Working capital ($M) | — | — | 937 | Positive |
| Cash ($M) | — | 933 | 1,139 | — |
| **Altman Z** | — | — | **2.08 (grey)** | 2.68 mkt-adj. |
| **Piotroski F** | — | — | **8 / 9** | ✓ Strong |
| FCF ($M) | 692 | 1,686 | 2,393 | ✓ Improving |
| FCF margin | 1.8% | 4.2% | 5.6% | ✓ Expanding |
| FCF yield | — | — | **7.6%** | ✓ Attractive |
| Capex ($M) | 1,700 | 1,310 | 1,241 | Disciplined |
| Dividends ($M) | 518 | 519 | 520 | 22% of FCF |

**Liquidity read:** The 0.22x quick ratio looks alarming but is structural for discount retail — DG carries essentially no receivables ($17M) and funds itself on payables and inventory turns ($6,332M inventory). The true liquidity source is **$3.6B of annual operating cash flow**, not the balance sheet. Cash of $1,139M covers ~2.2 years of dividends alone. Liquidity risk is **Low** as long as operations are cash-generative.

---

## 3. Market Risk Profile

| Metric | Value | Read |
|---|---|---|
| Annualised volatility (756d) | **36.76%** | Very high for Consumer Defensive |
| Beta vs SPY | **0.095** | Near-zero market sensitivity |
| Max drawdown (3y) | **−34.57%** | Severe |
| Sharpe ratio | **0.943** | Adequate, not compensating for vol |
| Profile beta | 0.226 | Consistent with low systematic risk |

**Key insight: DG's risk is almost entirely idiosyncratic.** With 36.76% total volatility and a 0.095 beta, systematic (market) variance explains under 1% of DG's return variance — the denominator of β²σ²m ≈ 0.009 × 36.76² ≈ 0.4% annualised vs 36.8% total. This means DG offers **little portfolio diversification benefit** but is also **not a market-drawdown amplifier**. Its −34.6% max drawdown occurred despite a rising market. The Sharpe of 0.943 on 36.8% vol implies an annualised return around 35% over the window — recovery-driven, and therefore vulnerable to mean reversion.

*Caveat: a beta this low for a large-cap retailer is unusual; treat it as a statistical artifact of a stock whose price was driven by company-specific repricing rather than a fundamental defensive characteristic.*

---

## 4. Downside Scenario Analysis: −20% Revenue

Start point: FY2025 revenue $42,724M, gross margin 30.66%, SG&A $10,896M, D&A $1,046M, interest ~$200M.

**Structural warning first:** in FY2024, DG grew revenue +5.0% yet EBIT fell −30%. A 1% revenue swing moved EBIT by multiples of that. Operating leverage is extreme.

Assumptions: COGS 85% variable; SG&A 45% variable (hourly store labour, card fees) and 55% fixed (occupancy/leases, salaried); D&A fixed; capex cut to $800M; dividend maintained.

| | Base (GM held) | Severe (GM −200bp) |
|---|---|---|
| Revenue | $34,179M | $34,179M |
| Gross profit | $10,479M | $9,796M |
| SG&A | $8,964M | $8,964M |
| EBIT | **$469M** (1.4% margin) | **−$214M** |
| EBITDA | $1,515M | $832M |
| Interest coverage | **2.3x** | **<0x** |
| Net debt/EBITDA | **~10.2x** | **~18.7x** (meaningless) |
| FCF after capex | ~$365M | ~$0M |
| Dividend ($520M) | Not covered — ~$155M shortfall | Suspended |

**Interpretation:** DG survives a 20% revenue collapse — cash of $1.1B plus undrawn facilities plus the ability to suspend the $520M dividend and the newly resumed $300M buyback (Q3 FY2026) means no liquidity crisis for 2+ years. But the credit would **not** survive intact: leverage of 10x+ would force a downgrade to **BB/BB−**, and a fixed-charge covenant (if tested) would likely be breached. The severe case — where gross margin erodes 200bp on promotional intensity and shrink, precisely what happened in FY2024 — takes EBIT to zero and EBITDA below $1B, at which point DG is a **fallen angel** requiring asset/lease restructuring.

**The critical asymmetry: DG has only ~5% EBIT margin of cushion.** Roughly a 16–17% revenue decline with stable gross margin exhausts all EBIT. There is very little room for error.

---

## 5. Overall Financial Risk Rating: **MODERATE** (upper end / watch list)

**Why not High:** Investment-grade ratings, 13.4x TTM interest coverage, funded debt of only $4.6B and falling, no near-term maturities, F-Score of 8, FCF up 3.5x in two years, FCF yield 7.6%, dividend covered 4.6x by FCF.

**Why not Low:** 4.5x lease-adjusted leverage, 0.22x quick ratio, Z-score in the grey zone, 36.8% volatility, and a cost structure where a 1% revenue miss is roughly a 20%+ EBIT miss.

---

## 6. Key Red Flags

1. **Q3 FY2026 margin break — the most important finding.** Quarter ended 2026-10-30: revenue $11,133M (+2.0% YoY) but operating income **$476.5M vs $606.3M a year earlier (−21.4%)**, an operating margin of 4.28% vs 5.56%. Revenue grew while profit fell sharply — the exact pattern that preceded the FY2024 drawdown. The Piotroski 8/9 and FY2025 recovery narrative **do not capture this**.

2. **BBB / Baa3 with negative S&P outlook.** One notch of cushion. A downgrade to BB raises funding costs and, for a lease-heavy retailer, pressures landlord and vendor terms.

3. **Buyback resumption into deteriorating margins.** $299.9M of repurchases in Q3 FY2026 while operating income fell 21% YoY. Capital returns ahead of margin stabilisation is a governance/capital-allocation risk.

4. **4.5x lease-adjusted leverage vs 1.05x funded-debt leverage.** The $11.1B lease liability is a fixed obligation that behaves like debt in a downturn but is invisible in most coverage ratios. Interest coverage of 9.6x **excludes** lease interest (it sits in SG&A), so true fixed-charge coverage is materially lower than reported — I estimate roughly 3.5–4x on a rent-inclusive basis.

5. **Structural gross-margin fragility.** Gross profit is only 30.7% of sales and EBIT 5.1%. Shrink, markdowns, and promotional response to Walmart/trade-down competition flow almost entirely to the bottom line.

6. **Quick ratio 0.22x / cash-to-liabilities 0.05.** No balance-sheet buffer to absorb a shock; DG depends entirely on continuous operating cash generation.

---

## Data Gaps (explicitly flagged)

- **Debt maturity schedule and revolver covenant terms** unavailable — cannot verify the fixed-charge coverage covenant threshold or facility capacity. This is the single largest analytical gap.
- **Q3 FY2026 D&A reported as zero**, making that quarter's EBITDA equal to EBIT — a feed error; Q3 EBITDA is understated and TTM EBITDA cannot be built cleanly from quarters.
- **CDS spreads** unavailable.
- **No true peer comparables.** Sector peers returned (WMT, COST, KO, PG, PM, PEP) are mega-cap staples, not discount-retail comps. The correct comps (DLTR, BIG, FIVE) were not returned, so leverage and coverage are assessed on absolute and historical-own basis only.
- **Q1 FY2026 cash flow** missing, so FY2026-to-date FCF is built from two of three quarters.

**Bottom line:** DG is a survivable, cash-generative, investment-grade credit with a genuinely light funded-debt load — but it is one bad gross-margin year away from a downgrade, because 5% EBIT margins and $11B of lease obligations leave almost no margin for error. The Q3 FY2026 print is the number to watch. **Financial Risk Rating: MODERATE.**
