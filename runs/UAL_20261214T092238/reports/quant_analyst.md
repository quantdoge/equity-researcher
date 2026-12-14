# Quant Analyst

- Symbol: UAL
- Elapsed: 32.7s

---
## UAL — Quantitative Factor & Risk Report

**Price $113.19** (last tape $109.31, 11/13) · Mkt cap $36.8B · EV $55.8B · Industrials / Airlines · FY25 net inc. $3.35B, OCF $8.43B

Peer set used: **DAL, LUV, AAL, ALK** (true industry comps). Note: `get_sector_peers` returned GICS *Industrials* (GE, RTX, CAT, BA, UNP) — aerospace/rail are not valid airline comparables, so the 5-name airline cohort is used for all ranks. **n=5 → ranks are ordinal only; z-scores carry large standard errors and are directional, not statistically robust.**

### 1. Factor Scores

| Factor | Score | Sector Rank | Signal |
|---|---|---|---|
| **Value** | P/E 11.08 · EV/EBITDA 7.40 · P/FCF 14.48 · P/B 2.42 | **1–2 of 5** | **Strong** |
| **Momentum** | 12-1: +2.68% · 6-1: +3.55% · 21d: +7.9% | **3 of 5** | Neutral |
| **Quality** | ROE 21.9% · ROIC 10.2% · accruals −0.066 · **F-Score 9/9** | **2 of 5** | Strong |
| **Low Vol** | vol 51.3% · beta 1.83 · max DD 29.8% | **4 of 5** | **Weak / negative** |
| **Earnings Revision** | +3.43% | n/a (see flag) | **Unreliable — Neutral** |

**Value detail (low = attractive):** UAL is the cheapest or second-cheapest on every metric. P/E 11.08 vs DAL 11.17, ALK 44.9, LUV 55.4, AAL 76.0. EV/EBITDA 7.40 second only to ALK (7.23) and well inside DAL (9.06), AAL (9.20), LUV (12.15). UAL and DAL are the only two peers with *positive* P/FCF (14.5) — LUV (−29.4), AAL (−12.6), ALK (−13.5) are burning FCF. P/B 2.42 vs DAL 2.70. Forward P/E on FY27 consensus EPS of $12.33 is **9.2x**, which is the cheapest large-cap airline multiple.

**Quality detail:** ROE 21.9% (vs DAL 24.1%, LUV 5.5%, AAL −3.0%, ALK 2.4%); ROIC 10.2% (DAL 13.9%, ALK 2.75%) — ranks 2nd, and above WACC-ish territory but not by much. Accruals ratio **−0.066 is the best in cohort** (−0.06 to −0.085 across FY22–25, consistently negative = cash earnings exceed reported net income, high earnings quality). **Piotroski F-Score 9/9** — full marks, the single cleanest fundamental screen in the data.
 - ⚠️ *Data-integrity flag:* UAL's gross-profit/assets of 0.4955 vs cohort 0.17–0.42 is a reporting-classification artifact (UAL books catering/ground-handling revenue differently), not a real margin advantage. Excluded from ranking.

**Momentum detail:** the weak spot. +2.68% 12-1 vs **LUV +17.7%, DAL +11.1%**, AAL +1.5%, ALK −6.1%. UAL is a laggard in a group that is otherwise working. The +7.9% over the last 21 days is a short-term bounce off the October low ($95.60) — i.e., **momentum is coming from the exact window the 12-1 construction deliberately excludes.** Classic reversal-driven, not trend-driven.

### 2. Price Statistics

| Metric | 252d | 756d |
|---|---|---|
| Annualised return | 39.06% | 32.38% |
| Annualised vol | 51.27% | 53.57% |
| **Beta vs SPY** | **1.841** | **1.980** |
| **Alpha vs SPY (ann.)** | **+22.68%** | **+11.19%** |
| R² vs SPY | 0.347 | 0.415 |
| **Sharpe** | **0.762** | **0.604** |
| **Sortino** | **1.702** | **1.073** |
| Max drawdown | −29.76% | — |

52-week range: **$85.21 – $136.11** (intraday low $84.64). Currently −19.7% from the June closing high, +28.3% off the March low.

**Statistical significance — the key caveat.** Despite a 22.7% headline alpha, it is **not significant**:
- 252d: residual vol ≈ 51.3%×√(1−0.347) = 41.4% → SE(α) ≈ 41.4%/√1yr ≈ 41.4% → **t ≈ 0.55**
- 756d: residual vol ≈ 41.0% → SE(α) ≈ 23.7% → **t ≈ 0.47**
- Sharpe t-stat ≈ SR×√years: **0.76 (1y), 1.05 (3y)** — both short of 1.96

Translation: the alpha is **indistinguishable from zero** and is economically just levered market exposure (beta ~1.84–1.98). Beta is also *rising* (1.84 → 1.98) and the profile's stated 5-yr beta of 1.348 understates current realised sensitivity. Sortino/Sharpe look respectable only because it was a strong up-market for airlines; the Sortino–Sharpe gap (1.70 vs 0.76) confirms return came with fat left-tail episodes.

**Correlations (252d):** DAL 0.905, ALK 0.890, AAL 0.864, LUV 0.826, SPY 0.586. Pairwise R² ~0.75 with every peer — **near-zero idiosyncratic diversification within the cohort**; owning UAL plus any peer is largely one position.

### 3. Composite Quantitative Signal: **BUY** (moderate conviction)

Quintile-coded (+2 best → −2 worst): Value **+1.7**, Quality **+1.0**, Momentum **0.0**, Low-Vol **−1.0**, Revisions **0.0** → **composite ≈ +0.34** (scale ±2). Cheap + high-quality + full-marks F-Score earn the Buy; mediocre trend, high beta and a 30% drawdown profile cap it below Strong Buy.

### 4. Key Quant Risk Flags

1. **Earnings-revision score is not usable.** The +3.43% figure compares the **FY2030** estimate ($22.17, **2 analysts**) against FY2029 ($21.43, 3 analysts) — a 4-year-out consensus, not a 3-month revision for a near-term period. Required sample: none. **Discard.**
2. **Price-target revisions point the OTHER way.** Of the last 8 notes: BMO 140→135, Argus 140→125, Bernstein 162→160, Wells 165→160, BMO 157.5→140 (**5 cuts**); Jefferies 134→142, UBS 137→146 (**2 raises**). Target momentum is negative even though the mean target ($146, +29% upside) stays well above spot. **Analyst direction contradicts the raw estimate score — treat estimate momentum as neutral-to-negative.**
3. **Beta/factor crowding.** Beta 1.84–1.98, correlation 0.83–0.90 with peers. This is a levered bet on the airline cycle, not a diversifier.
4. **Momentum reversal risk.** 12-1 momentum of +2.7% is entirely dependent on the last 21 days (+7.9%); strip that out and the trailing trend is negative.
5. **Drawdown asymmetry.** −29.8% in 4 months (June–Oct) on 51% vol. A 1-sigma annual move is ±51%.
6. **Leverage/EV sensitivity.** EV $55.8B vs mkt cap $36.8B → net debt ~$19B (52% of EV). ROIC 10.2% is the margin above cost of capital that the whole multiple rests on; a 1pt ROIC slip compresses equity value far more than EV.
7. **Small-sample limitation.** Every rank in this report is over n=5 and every risk ratio over ≤3 years. No factor rank or Sharpe here is statistically significant at 5%.

**Bottom line:** the numbers support a value-and-quality thesis with full F-Score backing, but NOT the alpha story. Own it for cheapness and cash conversion, size it as a high-beta cyclical — not as an alpha generator.
