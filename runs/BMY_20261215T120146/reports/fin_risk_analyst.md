# Fin Risk Analyst

- Symbol: BMY
- Elapsed: 46.5s

---
# BMY — Bristol-Myers Squibb: Financial Risk Assessment

**As of:** 2026-02-20 | **Price:** $58.76 | **Mkt cap:** $112.2B | **Sector:** Healthcare / Drug Manufacturers–General
**Latest annual period:** FY2025 (filed 2026-02-11)

**Bottom line:** BMY is a *balance-sheet-strong, revenue-fragile* credit. Liquidity and refinancing risk are near-negligible; the entire risk concentration is the 2026–2028 revenue cliff (Eliquis IRA pricing + loss of exclusivity) colliding with a high fixed-cost base and a book equity base that is already negative on a tangible basis. This is a **cash-flow durability** question, not a solvency question.

---

## 1. Credit Risk Assessment

**Rating: INVESTMENT GRADE (upper-medium grade, high stability)**

| Source | Rating |
|---|---|
| Moody's | A2 / Prime-1 (per FY2025 10-K) |
| S&P | A, stable outlook (affirmed Jan-2025) |
| Fitch | A- (withdrawn 2021) |

Leverage is comfortably inside the stated rating tolerance: S&P's stable outlook assumes **2.0x–2.5x leverage**, and BMY sits at **2.4x net debt/EBITDA**. Net debt fell **$3.9B in FY2025** ($40.9B → $36.9B), i.e. deleveraging out of free cash flow. Interest coverage of 5.9x (EBIT basis) supports the A-category. No evidence of covenant stress, no CDS data available (gap).

**Caveat — the rating is protected by cash flow, not by the balance sheet.** Tangible book equity is **negative $22.4B** (equity $18.5B less goodwill/intangibles $40.9B). The 2024 net loss of **-$8.9B** (D&A/impairments of $9.6B vs. a normal ~$4.0B) demonstrates this is not theoretical: a single re-assessment of acquired intangible value can wipe out a year of book equity. Ratings are stable because EBITDA and FCF are large and predictable near-term; the rating is *exposed* from 2027 onward.

---

## 2. Key Financial Risk Metrics

| Metric | Value | Read |
|---|---|---|
| Total debt | $47.14B | ST $2.26B / LT $42.85B |
| Cash & ST inv. | $10.67B | |
| Net debt | $36.47–36.93B | |
| **Net debt / EBITDA** | **2.39x** | Conservative for A-category |
| Gross debt / EBITDA | 3.09x | |
| Debt / equity (book) | 2.55x | Inflated by thin equity |
| Debt / assets | 0.52 | |
| **Interest coverage (EBIT)** | **5.9x** *(tool: 7.26x)* | Adequate; see gap note |
| EBITDA / interest | 8.05x | |
| **Altman Z-Score** | **1.44 — "Distress"** | ⚠️ Misleading — see below |
| **Piotroski F-Score** | **8 / 9 — Strong** | Profitability 4/4, leverage 6/7, efficiency 2/2 |
| Current ratio | 1.26 | Adequate |
| Quick ratio | 1.14 | |
| Cash ratio | 0.46 | |
| Working capital | $5.97B | |
| Cash / total liabilities | 0.15 | |
| **FCF (FY25)** | **$12.85B** | OCF $14.16B − capex $1.31B |
| **FCF yield** | **11.47%** | Very high |
| FCF margin | 26.7% | Down from 32.8% (2021) |
| Dividend | $5.05B (4.5% yield) | **2.5x FCF coverage** |

**Critical adjustment to the Altman Z-Score.** The tool's 1.444 "Distress" reading is an artifact of the book-equity specification it warns about. Recomputing X4 at market value: market cap $112.2B / total liabilities $71.5B = **1.568**, versus the 0.259 book figure used. Substituting:

> Z = 1.2(0.0663) + 1.4(0.1877) + 3.3(0.1246) + 0.6(**1.568**) + 1.0(0.5353) = **2.23 → Grey zone**

Still not "safe," but a full zone away from distress. The residual drag is structural to acquisitive pharma (X5 asset turnover 0.54 reflects a $40.9B intangible base producing $48.2B of revenue) — the Z-score is the wrong instrument here. **The F-Score of 8 is the more informative signal** and it agrees with the cash flow data, not the Z-score.

*Data gaps:* interest coverage reported by the tool (7.26x) is ~23% above the EBIT/interest arithmetic from the statements (5.93x) — possibly an EBITDA-adjacent or trailing definition. I have used the conservative 5.9x. R&D is not an itemized line in the income statement feed; I derive it as ~$9.3B (residual after COGS, SG&A, D&A) and flag that this is an estimate.

---

## 3. Market Risk Profile

| Metric | Value | Context |
|---|---|---|
| Annualised volatility (756d) | **29.6%** | High for large-cap pharma (sector ~18–22%) |
| Beta vs SPY | **0.26** | Very low |
| Max drawdown (tool) | 29.9% | ⚠️ Window appears understated |
| Max drawdown (own calc, close basis) | **≈ -43%** | $62.97 (Feb-2023) → $35.76 (May-2024) |
| Sharpe (0% rf, as computed) | 0.374 | |
| **Sharpe on real rf (4.68% 2Y)** | **≈ 0.22** | Meaningful deterioration |
| Sortino | *not available* | Gap |

**The beta is a trap.** At 0.26, BMY looks like a defensive, market-insensitive holding — and in a market drawdown that is genuinely true. But **29.6% realised volatility with a 0.26 beta means ~93% of BMY's risk is idiosyncratic**, driven by drug pricing policy, pipeline readouts and patent litigation, not by the market. Risk management that sizes BMY on beta will under-provision by a wide margin.

The three worst single days in the retrieved series confirm the source: **-6.4% (2023-10-26)**, **-10.2% (2024-04-25)**, **-6.2% (2025-07-31)** — all earnings/guidance events, not macro. The **-43% peak-to-trough drawdown** occurred while the S&P 500 rose; this is the empirical signature of policy/idiosyncratic risk. It has fully recovered (+64% off the low) and now sits near 3-year highs, so **the risk is priced-in-good-news, not in a defensive cushion.**

**Rate environment:** 2Y 4.68%, 10Y 4.97%, 30Y 5.34%, 2s10s **+29bp, no inversion**. BMY's blended cost of debt is already ~4.0% ($1.89B interest on $47.1B), reflecting 2024–25 acquisition financing at high coupons. Refinancing the $2.0B 2026 and $2.0B 2027 maturities at 4.7–5.0% is a modest, not material, incremental cost.

---

## 4. Downside Scenario: Revenue −20% (−$9.64B → $38.56B)

Assumptions: COGS flexes only 10% (pharma manufacturing is largely fixed / absorption-driven); SG&A flexes 15%; R&D (~$9.3B) and D&A held flat — R&D cannot be cut without destroying the backfill pipeline that is the entire growth thesis.

| Line | FY2025A | Stress (−20%) | Δ |
|---|---|---|---|
| Revenue | $48,195M | $38,556M | -20.0% |
| COGS (28.9% → 32.5%) | $13,936M | $12,542M | |
| Gross profit (71.1% → 67.5%) | $34,259M | $26,014M | -24.1% |
| SG&A | $7,267M | $6,177M | |
| R&D + other opex (fixed) | $13,268M | $13,268M | — |
| **EBIT** | **$13,724M** | **~$6,569M** | **-52%** |
| Interest | $1,891M | $1,891M | |
| **Interest coverage** | 5.9x *(7.3x tool)* | **~3.5x** | Still compliant |
| EBITDA | $15,230M | ~$10,580M | -31% |
| **Net debt / EBITDA** | 2.39x | **~3.5x** | Breaches 2.0–2.5x band |
| Net income (est.) | $7,054M | ~$4.0B | |
| **FCF (est.)** | $12,845M | **~$7.2B** | -44% |
| Dividend coverage | 2.5x | **~1.4x** | Covered, no buyback |

**Verdict on the mandated −20% case: survivable without equity issuance or dividend cut.** Coverage stays at 3.5x, FCF covers the dividend 1.4x, and net leverage rises to ~3.5x — a one-notch downgrade scenario (A → A-/BBB+), not a credit event. Note the sharp operating leverage: a 20% revenue decline cuts EBIT by **52%**. That asymmetry is the core structural risk.

**Tail case (−35%, approximating a 2028 Eliquis-LOE year):** Revenue ~$31.3B → GP ~$20.0B, SG&A ~$5.7B, fixed opex $13.3B → **EBIT ≈ $1.0B, coverage ≈ 0.6x — a covenant breach and dividend suspension.** This is why the A-rating's stability is genuinely time-limited rather than merely conservative. Management's own 2026 guide ($49–50B revenue; older portfolio — Abraxane, Revlimid, Sprycel — declining 12–16%) is the first step of this path.

**Liquidity/refinancing stress — not a concern.** Cash $10.7B + FCF $12.8B/yr versus maturities of **$2.0B (2026), $2.0B (2027), $0.5B (2028)** — one year of operating cash flow covers the entire three-year maturity stack ~3.2x. Cash runway is not a meaningful metric here (FCF is positive); the relevant test is coverage of maturities, which is 3x+.

---

## 5. Overall Financial Risk Rating: **MODERATE**

Split assessment — the aggregate score hides a barbell:

- **Solvency & liquidity risk: LOW.** A-rated, 2.4x net leverage, 5.9x coverage, $12.8B FCF, 11.5% FCF yield, maturities trivially covered, deleveraging. No refinancing cliff. F-Score 8.
- **Revenue/earnings durability risk: HIGH.** Zero revenue growth over five years ($46.4B 2021 → $48.2B 2025, +1.9% cumulative) *before* the cliff even begins. Eliquis (~30% of revenue) faces Medicare Maximum Fair Price from Jan-2026 and loss of exclusivity ~2028; older portfolio guided down 12–16% in 2026. A 52% EBIT sensitivity to a 20% revenue decline.
- **Market/tail risk: MODERATE-HIGH.** 29.6% vol on a 0.26 beta; -43% realised drawdown; real-rf Sharpe ~0.22; currently trading near 3-year highs, so downside cushion is thin.

---

## 6. Key Red Flags

1. **Eliquis concentration + dual policy trigger.** IRA negotiated pricing effective 2026 *and* LOE ~2028 — two separate revenue shocks on ~30% of the base. This is the single dominant risk and it is calendar-certain, not probabilistic.
2. **Negative tangible book equity (-$22.4B).** Goodwill + intangibles = 45% of total assets ($40.9B vs. $90.0B). FY2024's **-$8.9B net loss** is proof of recurring impairment risk; expect further charges as the cliff assets are revalued.
3. **Severe operating leverage.** 20% revenue shortfall → 52% EBIT shortfall. Fixed R&D (~$9.3B) cannot be cut without forfeiting the pipeline backfill.
4. **Zero revenue growth for five years** *pre-cliff* — there is no organic momentum cushion.
5. **Altman Z-Score signals distress on a book basis** (1.44; 2.23 market-adjusted). Mitigated, but it correctly identifies the thin equity base.
6. **FCF trend deteriorating:** $15.2B (2021) → $12.8B (2025), -4.5% CAGR, while capex rose 35% ($973M → $1,311M). FCF margin 32.8% → 26.7%.
7. **Risk-adjusted return is poor on a real basis** — Sharpe ~0.22 net of a 4.68% risk-free rate. The stock is being paid for as a bond proxy at a price that no longer offers bond-proxy downside protection.
8. **Minor:** Piotroski F7 = 0 — share count rose 0.7% (2,027M → 2,041M) from stock comp and the Karuna/RayzeBio deals; dilution is small but non-zero. Buybacks are currently zero (2025) versus $5.2B in 2023, correctly prioritising deleveraging.

**Explicit data gaps:** no quarterly statement data (the feed returns annual only, ignoring `period_type`); no covenant terms, revolver size, or CDS spreads retrieved; Sortino ratio unavailable; peer benchmarking not pulled; R&D line derived rather than reported; interest-coverage discrepancy between tool (7.26x) and statement arithmetic (5.93x) unresolved — conservative figure used throughout.
