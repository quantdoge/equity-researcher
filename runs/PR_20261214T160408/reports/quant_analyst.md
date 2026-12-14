# Quant Analyst

- Symbol: PR
- Elapsed: 28.4s

---
# PR — Permian Resources Corp. | Quantitative Factor Report

**Sector:** Energy / Oil & Gas E&P (Delaware Basin) · **Price:** $19.40 · **Mkt cap:** $14.2B (diluted) / $16.2B (profile) · **Div yield:** 3.3%

Peer set: FANG, EOG, DVN, OXY, COP (true E&P comparables — the sector endpoint returned mostly integrated majors, so I substituted actual Permian/Basin peers).

## 1. Factor Scores Table

| Factor | Score (0–5) | Sector Rank | Signal |
|---|---|---|---|
| **Value** | 3.5 | **3 / 6** | Mildly attractive — cheap on EV/EBITDA, expensive on FCF |
| **Momentum** | 2.0 | **3 / 6** | Neutral-negative (−2.25% 12-1) |
| **Quality** | 2.0 | **3 / 6** | Low absolute; offset by best-in-class accruals |
| **Low Vol** | 1.0 | **5–6 / 6 (worst)** | Negative — highest vol in peer group |
| **Earnings Revision** | n/a | n/a | Flat (0.0%) — **no statistical information** |

**Value detail** — P/E 15.2x (rank 2/6), **EV/EBITDA 4.79x (rank 2/6)**, P/B 1.23x, P/FCF 25.4x (**rank 6/6, worst**), FCF yield 3.9%. The split is the story: PR screens cheap on enterprise value but its cash conversion is capex-crushed. Forward P/E on 2027 consensus EPS of $2.59 is ~**7.5x** vs 15.2x trailing — the forward multiple is the more favourable read, but it rests on a single-digit analyst count.

**Quality detail** — ROE 8.11% (rank 4/6; peer median ~11%), gross profit/assets 9.25% (rank 3/6), **accruals −14.9% (rank 1/6 — best of group, and the only decisively bullish sub-metric)**. ROIC has deteriorated every year: 12.81% (2022) → 8.34% (2023) → 11.77% (2024) → **9.67% (2025)**. Piotroski F-score **5/9 (moderate)**; fails on ROA improvement, no dilution, gross margin improvement, asset turnover.

**Low Vol detail** — annualised vol **36.97%**, the highest of the six names (EOG 31.3%, FANG 34.6%, OXY 35.6%, DVN 37.0%, PR 37.0%). The tool reports beta of −0.31, which looks "low-beta favourable," but its R² is 0.019 — see §2. Score on realised volatility, not on that beta.

## 2. Price Statistics

| Metric | 1-Year (252d) | 2-Year (504d) |
|---|---|---|
| Alpha vs SPY (annualised) | **+13.94%** | **+34.50%** |
| Beta vs SPY | −0.309 | −0.073 |
| R-squared | **0.0187** | **0.0009** |
| Annualised return | 8.22% | 30.01% |
| Annualised volatility | 37.08% | 35.14% |
| **Sharpe** | **0.222** | **0.854** |
| **Sortino** | **0.291** | **1.253** |
| Max drawdown | 25.75% | 25.75% |

**Critical caveat on alpha:** R² of 0.019 (1yr) and 0.001 (2yr) means SPY explains essentially none of PR's return variance. Estimating annualised alpha standard error as σ/√T gives ≈37pp (1yr) and ≈25pp (2yr) → **t-stats of ~0.4 and ~1.4. Neither alpha is statistically significant.** The same applies to the negative beta: it is an artifact of low correlation (PR trades on crude, not on the equity tape), not evidence of defensive characteristics. Do not present this alpha as a skill or selection signal.

Sharpe improves materially over two years (0.22 → 0.85), driven by a strong prior-year return; the trailing year has been roughly flat. Note the divergence between 12-month total return (+8.2%) and 12-1 momentum (−2.25%), implying a **strongly positive last-month return (~+11%)** — a short-term reversal headwind for the momentum factor.

## 3. Composite Quant Signal: **NEUTRAL** (composite 2.6 / 5)

No factor reaches the top quintile. Value is the only supportive pillar and is internally contradictory (EV cheap, FCF dear). Momentum and revision momentum are non-signals; quality is below peer median; low-vol is the worst in the group. There is no cross-sectional configuration here that justifies a Buy on quantitative grounds alone.

**What would upgrade this to Buy:** sustained positive EPS revisions into the 2027 estimate (currently 10 analysts, flat), a P/FCF move toward the peer median (~12x), and/or ROIC stabilising back above 11%.

**What would downgrade to Sell:** an upward break in accruals toward zero/positive, or 12-1 momentum moving below −10% with vol expanding.

## 4. Key Quant Risk Flags

1. **Sample size / statistical power is inadequate.** The peer set is 6 names — "quintile ranks" are effectively terciles. Revision-momentum coverage is 1 analyst on 2029–2030 and 3 on 2028. **The revision score of 0.0% should be treated as missing data, not as a neutral reading.**
2. **Maximal factor crowding.** Correlation with E&P peers is **0.83–0.87** (FANG 0.851, EOG 0.870, DVN 0.872, OXY 0.830, COP 0.855). PR offers essentially zero diversification versus a basin-weighted E&P book — any position here is an oil-price expression, and correlation with SPY (~0.14 implied) confirms it is not an equity-beta hedge.
3. **Momentum reversal risk.** Negative 12-1 momentum paired with a ~+11% trailing month: the stock has bounced recently off a weak base, the classic setup for re-reversal. Energy is a late-cycle, oil-price-dependent sector where momentum fails hardest.
4. **Capital-intensity / FCF fragility.** P/FCF 25.4x and FCF yield 3.9% reflect a heavy development programme. If crude softens, FCF — and the 3.3% dividend — compress quickly. Value-screener output on this name flatters it.
5. **Data-integrity note.** Market cap is $14.18B from 731M diluted shares vs $16.2B in the company profile (UP-C structure likely explains the gap; ~830M total units). EV of $17.7B is therefore potentially understated by ~$1.8B, which would lift EV/EBITDA from 4.79x to roughly **5.3x — still cheap, but less extreme**. Flag before quoting the 4.79x in the memo.
6. **Reporting window.** Analyst price targets on file cluster at $27–34 (mean ≈ $29.13, median $28.5) versus a $19.40 spot, i.e. ~+47% implied upside — but those notes are dated through late 2026 and were struck at prices of $21.8–26.0. The stock has de-rated below the entire target cohort since publication. Treat the target gap as a **sentiment/estimate lag indicator, not a catalyst**, and reconcile the vintage before citing it.
