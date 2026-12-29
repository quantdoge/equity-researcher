# Quant Analyst

- Symbol: DG
- Elapsed: 44.0s

---
## DG (Dollar General) — Quantitative Factor Report
*Consumer Defensive / Discount Stores · Price $142.59 · Mkt cap $31.5B · FY ends late Jan*

### 1. Factor Scores

| Factor | Score (0–100) | Sector Rank* | Signal |
|---|---|---|---|
| Value | 88 | **1 / 4** | Strong Buy |
| Momentum (12‑1) | 45 | 4 / 4 | Neutral (lagging, accelerating) |
| Quality | 55 | 4 / 4 | Neutral |
| Low Vol | 40 | 3 / 4 | Weak |
| Earnings Revision | **n/a — artifact** | — | Unusable (see note) |

\*Rank within the discount-store cohort (DG, WMT, COST, DLTR), n=4. Too small for statistical rank confidence — treat as directional, not a true quintile.

**Value — the one top-tier factor.** DG is the cheapest name in its cohort on every multiple: P/E 20.8 vs DLTR 25.6 / WMT 45.5 / COST 50.7; EV/EBITDA 14.2 vs 16.0 / 22.7 / 31.8; P/FCF 13.2 vs 22.4 / 66.8 / 49.8. Caveat: 20.8x is on *trough* EPS. On FY2022 peak EPS ($10.68) it's 13.4x — the "cheapness" is entirely a bet on normalisation.

**Quality — absolute good, relative weak.** Piotroski **F‑Score 8/9** (only miss: no dilution/buyback). Accruals −0.0685 (cash earnings exceed reported — clean). But ROE 17.8% and GP/Assets 0.423 are both *lowest* in cohort, and ROIC has collapsed from 14.3% (FY22) → 9.9% → 6.9% → **9.1% (FY26)**. Margin recovery is real but early: net margin 3.54% vs 6.38% in FY23.

**Low Vol — the split that matters.** Beta is genuinely low (0.36–0.40, SPY correlation just **0.16**), yet total vol is **36.7%** vs WMT 25.9% / COST 20.3% / DLTR 45.9%. DG is low-*market*-risk, high-*idiosyncratic*-risk. It does not diversify a portfolio; it substitutes company-specific risk for market risk.

**Momentum — positive but last.** 12‑1 return +13.3% vs DLTR +31.6 / COST +24.2 / WMT +21.8. However the trailing 4 months are strongly positive (~$120 → $142.6), so short-term momentum has inflected upward even as the 12‑1 window lags.

**Earnings Revision — flagging as a data artifact.** The tool reports +5.52% (FY2031 $10.86 vs "prior" $10.292). Note that 10.86 / 10.292 = **exactly 1.0552** — these are simply *adjacent rungs of the forecast ladder* (FY31 vs FY30), not the same period three months apart. The reported "upgrade" is a labelling misalignment, not a revision. **I do not score it.** Directionally, genuine corroboration exists in the PT data: targets ratcheted $120→135→145→160→170→178 through 2026, with HSBC, Piper, UBS, Morgan Stanley, Citi and Stifel (Dec 21, to Buy, $170) all upgrading — mean of last 10 targets **$160.8 (+12.8%)**, last 5 **$169 (+18.5%)**.

### 2. Price Statistics

| Metric | 2y (504d) | 1y (252d) |
|---|---|---|
| Alpha (ann., vs SPY) | **+17.82%** | — |
| Beta | 0.397 | 0.36 |
| R² | **0.0257** | — |
| Annualised return | 26.79% | — |
| Annualised vol | 35.99% | 36.7% |
| Sharpe (0% rf) | 0.744 | 0.699 |
| Sortino | 1.28 | — |
| Max drawdown | 34.57% | 19.68% |

**The alpha is not statistically significant.** Residual vol = 35.99% × √(1−0.0257) = 35.5%; SE of annualised alpha ≈ 35.5/√2 = **25.1pp**, giving **t ≈ 0.71 (p≈0.48)**. R² of 2.6% means SPY explains essentially none of DG's variance. Do not treat the 17.8% as edge — over this window it is indistinguishable from noise. At a realistic ~4% risk-free rate, Sharpe falls to ~0.63.

Correlations (252d): DLTR **0.70**, WMT 0.39, COST 0.35, SPY 0.16.

### 3. Composite Quant Signal: **NEUTRAL** (57/100)

Equal-weighted (value 88, quality 55, momentum 45, low vol 40). This is a **single-factor value/recovery profile**, not a multi-factor buy. The classic "top quintile on value, momentum *and* quality" setup is absent — DG is top-quintile on value only, and bottom-half on quality and momentum in its cohort. The margin inflection (gross margin +107bp y/y, EPS +34%, F‑Score 8) and analyst PT ratchets are real and supportive, but the factor evidence does not yet justify a Buy on quantitative grounds alone. Upgrade trigger: two more quarters of gross-margin expansion taking ROIC back above ~11–12%.

### 4. Key Quant Risk Flags

1. **Momentum-reversal / crowding risk — highest concern.** DG–DLTR correlation 0.70: the "dollar-store turnaround" is effectively one crowded pair trade. After a +19% four-month run into universally upgraded ratings, the position is consensus-long into a print.
2. **Alpha not significant (t≈0.71, R²=2.6%)** — any narrative of durable outperformance is unsupported by the regression.
3. **Elevated leverage.** Net debt ≈ $14.6B (EV $46.1B − mkt cap $31.5B) ≈ **4.5x EBITDA** — though materially inflated by capitalised operating leases; still high for a retailer with 3.5% net margins and rising D&A ($725M→$1,047M).
4. **Optical cheapness.** Value score rests on trough EPS; P/E on normalised (~$9.50–10) earnings is ~14–15x. If the recovery stalls, DG is a 20x de-rating candidate, not a value stock.
5. **High idiosyncratic vol (36.7%) with 34.6% two-year drawdown** — tail risk is company-specific and not hedgeable with index exposure.
6. **Data-integrity gaps:** earnings-revision factor unusable (period misalignment); estimate vintage is ambiguous (FY"2026" estimate of $6.578 sits *below* the $6.85 actually reported for that period_end). Sector ranks rest on n=4; ~20 Consumer Defensive names exist but were not factor-scored.
7. **Dilution/buyback miss** (F7=0): share count flat at ~220M — no capital return beyond the 1.65% dividend (34% payout), so EPS growth must come entirely from operations.
