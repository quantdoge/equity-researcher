# Quant Analyst

- Symbol: NET
- Elapsed: 50.2s

---
## Cloudflare, Inc. (NET) — Quantitative Factor Report
Price $343.69 · Mkt cap $119.7B · Technology / Software–Infrastructure · Data as of 15-Dec-2026

### 1. Factor Scores

| Factor | Score (0–100) | Sector Rank | Signal |
|--------|---------------|-------------|--------|
| **Value** | 3 | 6 of 6 | **Very Bearish** |
| **Momentum** | 55 | 2 of 6 | **Neutral / deteriorating** |
| **Quality** | 25 | 5 of 6 | **Bearish** |
| **Low Vol** | 8 | 5 of 5 (beta) | **Strongly Bearish** |
| **Earnings Revision** | 75 | n/a (top quartile) | **Bullish** (fragile — see caveat) |
| **Composite** | **39 / 100** | — | **Neutral (borderline Sell)** |

*Sector rank = cross-sectional within a 6-name software-infrastructure cohort (NET, CRWD, ZS, DDOG, SNOW, MDB, PANW). Sample is too small for true quintiles — ranks are indicative. `rank_universe_by_factor` returned a 25-name mega-cap universe that excludes NET, so ranks were rebuilt manually.*

**Value — 3/100.** No valuation support on any metric: P/E −1,185 (GAAP loss), P/B **82.0x**, EV/EBITDA **1,126x**, P/FCF **460x**, EV/Sales **40.2x** FY26E, 30.4x FY27E, 23.5x FY28E. Forward P/E: 254x (FY26E EPS $1.352), 186x (FY27E $1.848), 138x (FY28E $2.484), 73x (FY30E $4.68). Negative GAAP earnings means there is **no downside anchor**. Peer multiples unavailable (data gap), but no cohort of profitable software comps trades near 40x EV/Sales.

**Momentum — 55/100, rank 2/6.** 12-1 month return **+5.26%**, ahead of ZS +12.4%, CRWD +4.7%, MDB −14.1%, SNOW −16.8%, DDOG −18.8%. But 6-month momentum (126d, ex-last-21d) is **−16.33%**. The stock has de-rated over the past two quarters while the 12-month figure is flattered by gains from 6–12 months ago. **Decelerating.**

**Quality — 25/100.** ROE **−7.0%**, operating margin **−9.6%** (worsened from −9.3%), net income −$102M. Gross margin fell **77.3% → 74.5%** (−2.8pp) and gross profit/assets is 26.8%. Piotroski **F-Score 4/9 (Weak)**: fails positive ROA, lower leverage, no dilution, gross-margin improvement, asset-turnover improvement. Offsetting genuinely good marks: **accruals ratio −11.7%** (cash earnings well above accounting earnings; −13.9%, −15.9%, −12.3% prior years — consistently clean), and operating cash flow +58% to $603M. ~2% annual share dilution (333.7M → 348.4M shares).

**Low Vol — 8/100.** Annualised volatility **74.31%**, beta **1.553** (highest in cohort; profile shows 1.645). Peers: CRWD 64.5%/1.16, SNOW 70.9%/1.29, DDOG 75.1%/1.31, ZS 76.6%/1.32. Max drawdown **−32.26%** (≈ $361 Sep-Oct peak → $244.51 on 5-Nov). ~2.2x market risk.

**Earnings Revision — 75/100, upgrade.** Tool reports **+31.81%** revision (FY2030 EPS $3.551 → $4.68). **Critical caveat: this is measured on a 5-analyst, 4-year-forward estimate** — low statistical reliability. Corroborating evidence is stronger: 8 of 10 price targets raised 15–16 Dec (consensus mean $373, median $382.5 → only **+8.5% / +11.3%** implied upside; ex-Guggenheim's $203 outlier, mean $392, +14.0%). FY26E EPS $1.352 vs FY25 actual −$0.29 (swing to profit); FY26E revenue +36.7% to $2.96B, accelerating from +29.8% in FY25.

### 2. Price Statistics (252-day window, vs SPY)

| Metric | Value |
|---|---|
| Alpha (annualised) | **+90.32%** — but **t ≈ 1.28, NOT significant** |
| Beta | **1.561** (OLS) / 1.553 (vol model) |
| R² | **0.1193** — only 12% of variance is market |
| Annualised volatility | **75.29%** (74.31% in vol model) |
| Sharpe | **1.169** |
| Sortino | **1.698** (Sortino/Sharpe 1.45 → upside vol > downside vol) |
| Max drawdown | **−32.26%** |
| Annualised return | 88.02% (see caveat) |

**Alpha is not statistically significant.** With R² = 0.119, residual volatility is 70.7%, giving an alpha t-statistic of ~1.28 — inside the null distribution. The 90% "alpha" is noise-dominated, and 88% of the return stream is idiosyncratic. Treat as an *unproven* active return, not an edge.

**Data-integrity caveat:** the 88.02% trailing return is inconsistent with the +5.26% 12-1M momentum — both cannot describe the same price series. Observed OHLC shows **+21.6% from 3-Aug ($282.74) to 15-Dec ($343.69)**, which supports the lower momentum read. I therefore treat Sharpe 1.169 / Sortino 1.698 as **upper bounds**, not reliable point estimates. Recent path: $244.51 (5-Nov) → $384.01 (4-Dec, +57% in 20 sessions) → $309.43 (11-Dec, −19.4%, 21.1M shares = washout) → **$343.69 (+10.3% in one session on 11.9M shares)**.

### 3. Composite Quant Signal: **NEUTRAL (borderline Sell)**

Weights: Momentum 25%, Revision 25%, Quality 20%, Value 20%, Low Vol 10% → **39/100**.

The two supportive factors are both weak at the root: momentum is negative on a 6-month basis, and the revision score rests on a 2030 estimate with five contributors. Meanwhile value is effectively zero (40x EV/Sales, no earnings anchor) and volatility is bottom-decile with the highest beta in its cohort — a combination that historically delivers poor risk-adjusted forward returns. The business is genuinely inflecting (positive OCF, clean accruals, 36.7% growth), but **the equity already prices a decade of flawless execution**. Quant stance: own the fundamentals, not the multiple — do not add at 40x sales; a position is defensible only sized for a 35–40% drawdown.

### 4. Key Quant Risk Flags

1. **Momentum reversal risk (HIGH).** 12-1M +5.3% vs 6M −16.3%. The 15-Dec +10.3% gap on 11.9M shares after an 11-Dec capitulation on 21.1M shares is event-driven chop, not a trend. Chasing a single-session gap in a 74%-vol name is negative-expectancy.
2. **Alpha statistically indistinguishable from zero (HIGH).** t ≈ 1.28, R² = 0.119. Any "outperformance" narrative is unsupported by this sample. Requires 3+ years of data to test properly.
3. **Factor crowding / cohort contagion (MEDIUM-HIGH).** Correlations: CRWD 0.596, ZS 0.565, PANW 0.563, SNOW 0.533, DDOG 0.520, MDB 0.489. The cohort itself is tightly coupled (PANW–CRWD 0.875). A growth/high-multiple unwind hits all names simultaneously; NET's beta 1.55 amplifies it. Diversification within this peer set is largely illusory.
4. **Beta/vol asymmetry (HIGH).** Beta 1.55–1.65 with 74% vol implies a 10% SPY decline maps to roughly a 15–16% NET decline, with fat tails beyond that (observed −32.3% max DD).
5. **No earnings anchor + capex intensity (MEDIUM-HIGH).** Negative GAAP EPS; FY25 capex ≈ $342M, **15.8% of revenue** (implied from $603M OCF and $261M FCF behind the 460x P/FCF), so cash conversion is compressing precisely when the multiple demands perfection. ~2%/yr dilution compounds the gap.
6. **Gross-margin erosion (MEDIUM).** −2.8pp to 74.5% (F-Score F8 = 0) alongside flat-to-worse operating margin — scale is not yet producing operating leverage.
7. **Small-sample caveats (MEDIUM).** Revision score built on 5 analysts for FY2030; peer cohort only 6 names; factor-ranker universe excluded NET. Sector ranks should be read as directional, not as rigorous quintile placements.
8. **Liquidity: NOT a constraint.** ~$1.0–1.4B daily traded value (3–4M shares avg); no execution-risk flag.
