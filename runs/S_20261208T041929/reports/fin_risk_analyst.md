# Fin Risk Analyst

- Symbol: S
- Elapsed: 74.2s

---
I now have a complete, pro-formed picture. Writing the assessment.

---

# Financial Risk Assessment — SentinelOne, Inc. (S)

**Sector:** Technology / Software – Infrastructure (Cybersecurity) · **Price:** $32.22 · **Market cap:** ~$11.0B · **FY end:** Jan 31

> **Critical framing note:** The standardized ratio tools (leverage, liquidity, Altman, FCF yield) key off the **FY2026 annual balance sheet (Jan 31, 2026)**. In **October 2026** SentinelOne issued **$1.25B of zero-coupon senior unsecured convertible notes due Oct 2031** (total carrying debt now $1,408M incl. overallotment). This materially changes leverage and liquidity. All figures below are shown **pro forma to the Q3 FY2027 balance sheet (Oct 31, 2026)** where relevant.

---

## 1. Credit Risk Assessment — **Investment Grade (balance-sheet basis); unrated**

SentinelOne carries **essentially zero net leverage**. Pro forma (Oct 31, 2026):

| Item | Value |
|---|---|
| Gross debt | $1,408M (all long-term; **zero-coupon**, due 2031) |
| Cash + short-term investments | $1,637M |
| Net cash (incl. ST investments) | **~+$229M** |
| Net debt (cash-only basis) | +$142M |
| Gross debt / equity | 1.19x |
| Cash interest expense | $0 (zero-coupon) |

**Assessment:** The company cannot plausibly fail on solvency in the foreseeable future. It has **$1.64B of liquidity**, **no debt maturity until October 2031**, **no cash interest burden**, and no financial maintenance covenants on zero-coupon converts. Customer-funded deferred revenue keeps working capital self-financing.

**The Altman Z-Score says "Distress" (tool: −0.155; my pro-forma recompute: ~−0.06) — this is a mechanical artifact, not a credit signal.** The Z-score is driven by negative retained earnings (X2 = −0.65), negative EBIT (X3), and the fact that book equity — not enterprise value — sits against liabilities that now include $1.4B of debt that is fully offset by cash. For a net-cash, no-maturity company, Z is not interpretable. I explicitly **discount the "Distress" label**.

**Earnings quality is the real caveat, not solvency risk.** This is a speculative-grade *earnings* profile on an investment-grade *balance sheet*.

---

## 2. Key Financial Risk Metrics

| Metric | Value | Read |
|---|---|---|
| Debt / Equity (PF) | 1.19x gross / ~0x net | Very low net leverage |
| Net debt / EBITDA | n.m. (negative EBITDA; net cash) | Tool's +2.73 is a double-negative artifact — ignore |
| Interest coverage (EBIT/int.) | **n.m. — zero cash interest** | No coverage risk |
| Current ratio (PF) | **2.92x** (tool FY26: 1.39x) | Strong |
| Quick ratio (PF) | 2.92x | Strong (no inventory) |
| Cash ratio (PF) | 2.42x | Strong |
| Working capital (PF) | ~$1,301M | Ample |
| Altman Z (PF) | ~−0.06 (tool −0.155) | **Mechanical artifact — disregard** |
| Piotroski F-Score | **3 / 9 (Weak)** | Losses, dilution, equity decline |
| Gross margin (TTM) | 73.0% (peak 74.3% FY25) | High but **compressing** |
| Operating margin (TTM) | −21.0% (FY26 −30.9%, FY23 −95%) | **Strongly improving** |
| EBITDA margin (TTM) | −15.1% (latest Q: **−5.9%**) | Nearing breakeven |
| SBC (TTM) | **$318M** | ~28% of revenue — very high |
| Revenue growth | FY24 +47% → FY25 +32% → FY26 +22% | **Decelerating** |

**F-Score detail (3/9):** ✅ positive operating cash flow, ✅ accruals quality, ✅ asset-turnover improvement. ✗ negative ROA, ✗ ROA not improving (on a net-income basis), ✗ leverage rose (convertible), ✗ equity declined, ✗ **dilution** (shares 314.8M → 345.8M, ~+5%/yr), ✗ gross margin compression.

---

## 3. Market Risk Profile — **High**

| Metric | Value |
|---|---|
| Annualised volatility (3yr) | **53.4%** |
| Beta vs SPY (756d) | **1.35** (company-reported beta: 0.71 — see note) |
| Max drawdown (3yr) | **−58.4%** |
| Sharpe ratio | 0.44 |

The stock is a high-beta, high-volatility growth name: **53% annualized vol and a −58% peak-to-trough drawdown** mean an investor must underwrite losing more than half their capital in a risk-off regime. The positive Sharpe (0.44) reflects the recovery, not downside protection. **Data conflict:** the calculated 756-day beta is 1.35 vs. 0.707 reported in the profile — likely different windows/benchmarks; I weight toward 1.35 as the current measured sensitivity. Tail risk is material; options-implied vol likely exceeds realized.

---

## 4. Downside Scenario: Revenue −20%

Base = TTM revenue **$1,154.6M**, gross margin 73.0%, TTM opex $1,085.8M, TTM FCF **+$55.5M**.

| | Revenue −20% → $923.7M |
|---|---|
| Gross profit @73% | $674.3M |
| Case A: opex held flat | Operating loss **−$411M** (−44.5% margin) |
| Case B: 15% opex cut (−$163M) | Operating loss **−$249M** (−26.9% margin) |
| FCF (Case A, no cost action) | **≈ −$113M** (swing from +$55M) |
| FCF (Case B, with cuts) | **≈ breakeven to modestly positive** |
| Cash runway @ −$113M/yr burn | **>14 years** ($1,637M liquidity) |
| Debt maturities before 2031 | **None** |

**Conclusion:** A 20% revenue decline produces an ugly P&L but is **entirely survivable** — liquidity covers it many times over, there is no refinancing cliff, and no covenant to breach. Management has demonstrated real operating leverage (op margin −95% → −21% over three years; latest quarter EBITDA margin −5.9%), so discretionary opex cuts are a credible lever. **The downside risk here transmits through equity valuation (multiple compression on a ~0.5% FCF yield), not through solvency.**

---

## 5. Overall Financial Risk Rating: **MODERATE**

Split rating, because the two risk vectors diverge sharply:

- **Solvency / credit risk: LOW** — net-cash balance sheet, $1.6B liquidity, zero-coupon debt maturing 2031, no covenants.
- **Market / equity risk: HIGH** — 53% vol, 1.35 beta, −58% drawdown, ~0.5% FCF yield, no valuation cushion.
- **Earnings & cash-quality risk: MODERATE–HIGH** — FCF is positive *only* because $318M of SBC is added back; on a fully-loaded basis the business consumes ~$263M/yr.

Weighting the business-model and valuation concerns against the fortress balance sheet, the composite is **MODERATE**.

---

## 6. Key Red Flags

1. **FCF is an SBC artifact.** TTM FCF +$55.5M vs. TTM SBC **$318M**. Ex-SBC, "true" cash generation is **≈ −$263M**. Positive FCF is not evidence of economic profitability.
2. **Persistent dilution plus buybacks.** Shares +5%/yr (314.8M→345.8M weighted). Meanwhile management repurchased $200M (FY26) + $150M (Q3 FY27) of stock — funded partly by the convertible. Buying back equity while issuing SBC and $1.25B of converts is a capital-allocation inconsistency.
3. **Goodwill & intangibles $1,010M = 85% of equity ($1,186M).** A growth deceleration or multiple reset creates real impairment risk to book equity.
4. **FCF is lumpy, not durable.** Q2 FY27 FCF was **−$13.2M**; working capital swings ($117.6M → −$42.8M → −$33.0M) drive the volatility. Not yet a smooth cash engine.
5. **Growth deceleration.** +47% → +32% → +22% over three years — a decelerating trend against a ~0.5% FCF yield leaves no margin for error on valuation.
6. **Gross margin compressing** (74.3% → 73.0%) — slight but consistent with F8 scoring 0.
7. **Altman Z in "distress" zone** — flagged for completeness; **I judge it non-credit-relevant** given net-cash and 2031 maturity. Do not let this headline mislead the memo.
8. **The $1.25B senior unsecured convertible now ranks ahead of equity** in a liquidation scenario — modestly reduces equity's claim, though the cash raised more than offsets it.

---

## Data Gaps & Caveats (explicit)

- **Standardized ratio tools are stale** — they use the FY2026 (Jan 2026) balance sheet and exclude the Oct 2026 $1.25B convertible. I manually pro-formed from the Q3 FY27 balance sheet (Oct 31, 2026); leverage, liquidity and Z-scores above are my recomputations, not the raw tool outputs.
- **No credit rating or CDS spread available** — SentinelOne is unrated by the agencies, and no traded CDS surfaced. Credit assessment is therefore balance-sheet-derived only.
- **Peer multiples unavailable / not meaningful** — the sector tool returned mega-caps (AAPL, MSFT, NVDA, TSM), not cybersecurity comparables (e.g., CrowdStrike, Palo Alto, Zscaler). No peer-relative leverage or valuation benchmarking was possible.
- **Capex data anomaly** — FY2026 capex reported at just **$0.7M** vs. $27.1M in FY2025. This looks like a data error; if normalized to ~$25M, FY2026 FCF is closer to **~$50M** than $76M, reinforcing the weak-cash-generation conclusion.
- **Revenue is highly recurring (subscription/deferred-revenue model)** but the deferred-revenue balance and ARR/pipeline detail were not available, so the 20% downside scenario is applied to total reported revenue rather than modeled by cohort.

**Bottom line:** SentinelOne is **not a credit risk — it is a valuation and cash-quality risk**. The balance sheet can absorb a severe multi-year downturn without any refinancing or solvency event. But equity holders are underwriting 53% volatility, 1.35 beta, a −58% historical drawdown, and near-zero FCF yield on cash flows that only exist because of a $318M stock-comp add-back.
