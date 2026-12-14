# Quant Analyst

- Symbol: UAL
- Elapsed: 39.4s

---
## UAL — Quantitative Factor & Risk Profile

**Data note:** prices through 2026-02-20 (last close $113.03; ratio engine used $111.54). Sample n = 252 trading days for all price statistics.

### 1. Factor Scores Table

| Factor | Score | Sector Rank | Signal |
|--------|-------|-------------|--------|
| **Value** | P/E 10.9x · EV/EBITDA 7.3x · P/FCF 14.3x · P/B 2.39 | **2 of 5** (≈80th pct) | Attractive (but see valuation trap flag) |
| **Momentum** | 12-1 return ≈ **+7.6%** (own calc) | **3 of 5** (≈50th pct) | Neutral — no trend |
| **Quality** | ROIC 10.2% · ROE 22.0% · GP/Assets 0.50 · Accruals **−0.066** · **F-Score 9/9** | **1 of 5** (top quintile) | Strong |
| **Low Vol** | Vol 51.2% · Beta 1.83 · Max DD −29.8% (engine) | **4 of 5** (bottom quintile) | Unattractive |
| **Earnings Revision** | +3.4% (engine) | **NR** | Unreliable — see flag #2 |

**Comp group:** DAL, AAL, LUV, ALK. *Note: `get_sector_peers` returns GICS "Industrials" (SpaceX, GE, RTX, CAT, UNP) — aerospace/defense and machinery, not airlines. I substituted the four major US carriers; n = 5, so quintile ranks are coarse.*

**Value detail vs peers:** UAL 10.9x P/E and 7.3x EV/EBITDA are 2nd-cheapest behind DAL (10.9x / 8.9x) and ALK (44x / 7.2x); AAL (75.8x) and LUV (54.3x) screen expensive with negative P/FCF. UAL and DAL are the only two with positive FCF multiples.

**Quality detail:** UAL's 9/9 Piotroski is the strongest in the group; ROE 22.0% (vs DAL 24.1%, AAL −3.0%, LUV 5.5%, ALK 2.4%); accruals −0.066 is the best (most negative) in the group and has been negative for four straight years (−0.079, −0.060, −0.085, −0.066) — cash conversion persistently exceeds earnings. **Caveat:** UAL's GP/Assets (0.496) vs DAL (0.178) is a cost-classification artifact, not a real margin gap — do not rank on this metric across carriers. ROIC has drifted down: 11.0% → 10.2% (2024→2025).

### 2. Price Statistics

| Metric | Value |
|---|---|
| Annualised volatility | 51.2% |
| Beta vs SPY | **1.83** (volatility calc) / 1.834 (OLS) |
| Alpha (annualised) | **+19.3%** |
| R² | 0.344 |
| Sharpe | 0.72 |
| Sortino | 1.61 |
| Sortino/Sharpe ratio | 2.24 (avg down-deviation ≈ 22.8% vs 51.2% total vol) |
| Max drawdown | −29.8% (engine) · **−43.7% verified** |
| Realised 252d total return | **+10.3%** (engine annualised: 36.9%) |

### 3. Composite Quant Signal

**BUY — moderate conviction.** Quality is genuinely top-decile (9/9 F-Score, 22% ROE, negative accruals, four years running) and value is cheap on headline multiples. But two of five factors are poor/neutral (low-vol, momentum), and the two headline "bullish" statistics — alpha and the revision upgrade — do not survive scrutiny.

### 4. Key Quant Risk Flags

1. **Peak-earnings / value-trap risk.** The 10.9x P/E uses FY2025 EPS of $10.57; consensus FY2026 EPS is **$7.06** (n=12), a **−33% contraction**, implying a **forward P/E of ~15.8x**. The stock is not cheap on forward earnings — the apparent value factor is a cyclical-peak artifact. Leverage is material: EV $55.3bn vs $36.5bn market cap (~$18.8bn net debt) against $8.4bn operating cash flow.

2. **Revision signal is a data artifact — do not use.** The engine compared 2030E ($22.17, n=**2** analysts) against the *2029E* prior ($21.43, n=3) — a roll-forward of the estimate curve, not a revision. A genuine 3-month-ago snapshot for the same forward period is absent from the dataset. No usable like-for-like revision evidence.

3. **Alpha is not statistically significant.** With R² = 0.344, residual vol ≈ 41%, daily intercept 0.077%, SE(intercept) ≈ 0.164% → **t ≈ 0.47**. Likewise Sharpe 0.72 has SE ≈ 1.12 over a one-year sample (**t ≈ 0.64**). The +19.3% alpha is indistinguishable from zero at any conventional level. Beta itself is highly significant (t ≈ 10).

4. **Momentum-reversal & drawdown understatement.** 12-1 momentum is only ~+7.6%, with the entire gain front-loaded into a +4.1% last month (2026-01-20 → 2026-02-20) — classic reversal setup. Verified peak-to-trough inside the trailing year is **110.52 (2025-01-21) → 57.67 (2025-04-04) = −47.8%**, versus the engine's −29.8%; the engine appears to be truncating the April 2025 crater. Real tail risk is roughly 1.5x what the tool reports.

5. **Data-integrity discrepancies (affect factor z-scores).** Three internal inconsistencies: engine 12-1 momentum +0.6% vs verified +7.6%; annualised return 36.9% vs realised +10.3%; max DD −29.8% vs −43.7%. Window alignment differs across tools — treat any cross-sectional z-score built on these series as directionally indicative only. Price targets ($125–$160, median ~$142, +26%) carry published dates (2026-10-xx) *after* the price sample end date, so I discount the implied upside.

6. **Factor crowding / structural cheapness.** Airlines trade structurally cheap on P/E and EV/EBITDA because of cyclicality and leverage — UAL's value rank reflects an industry-wide discount, not idiosyncratic mispricing. UAL is also in the highest-vol cohort of a high-vol sector (only ALK more volatile at 56.8%), so it offers no low-vol or quality-at-low-risk hedge.

7. **Liquidity: not a flag.** ~6m shares ADV (~$650m/day), $36.5bn cap — ample.

**Bottom line:** The quality factor is real and verified; the value factor is real only on trailing peak earnings; momentum, low-vol, and revision signals provide no support. With alpha statistically indistinguishable from zero at 1.83 beta and a verified −48% drawdown in the past year, this is a **high-beta, cheap-on-peak-earnings, high-quality cyclical** — a Buy only for an investor explicitly underwriting the 2026 EPS trough and willing to carry the volatility. Position sizing, not conviction level, is the operative decision.
