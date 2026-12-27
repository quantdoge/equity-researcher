# Quant Analyst

- Symbol: LVS
- Elapsed: 48.6s

---
## LVS — Quantitative Factor Report
**Price $36.61 | Mkt cap $22.95B (diluted $25.37B) | EV $37.67B | Sector: Consumer Cyclical / Gambling, Resorts & Casinos | Data as of 2026-10-22**

Peer comparison set is the gaming operator cohort (WYNN, MGM, MLCO, CZR), **n=5 — too small for robust z-scores; ranks below are ordinal and indicative only.** The broad "Consumer Cyclical" universe the API returns (AMZN, TSLA, HD…) is not a valid comp set for a Macao/Singapore casino operator.

### 1. Factor Scores Table

| Factor | Score (0–100) | Gaming Peer Rank | Signal |
|--------|---------------|------------------|--------|
| Value | 62 | 2 of 5 | Modest positive |
| Momentum | 15 | 5 of 5 | Strongly negative |
| Quality | 88 | 1 of 5 | Strong positive |
| Low Vol | 58 | 2 of 5 | Neutral / mixed |
| Earnings Revision | 20 | 5 of 5 | Negative |
| **Composite** | **46** | — | **Neutral** |

**Value (62) — cheap on EBITDA, expensive on cash flow.** EV/EBITDA 8.37x vs WYNN 10.53x, CZR 9.61x, MGM 36.86x (distorted), MLCO 6.45x → 2nd cheapest. P/E 15.58x. Dividend yield **3.28%, highest in the group** (WYNN ~1%, MGM/MLCO/CZR ~0%). The offset: **P/FCF 14.25x is the worst in the cohort** (MGM 6.31x, MLCO 3.16x, CZR 11.88x, WYNN 12.19x) — Marina Bay Sands capex is consuming conversion. P/B 13.12x is not a valuation input here (see Quality caveat).

**Momentum (15) — the weakest reading in the group.**
- 12-1 month momentum: **−20.9%** (recomputed from raw closes: $49.14 on 2025-10-21 → $38.87 on 2026-09-23).
- 12-month total return **−25.0%** (adj. close 48.28 → 36.23).
- **−46.7% from the 52-week high of $68.68** (2025-12-01); trading $1.87 (**+5.4%**) above the 52-week low of $34.74, set intraday today.
- Peer ordering (WYNN +2.5%, CZR −1.4%, MLCO −8.6%, MGM −9.7%) — LVS is last on the tool's figures and materially worse on recomputation.

**Quality (88) — genuinely best-in-class, with a caveat.**
- ROIC **17.09%**, the only clearly positive return on capital in the cohort, and rising: 12.99% (2023) → 14.58% (2024) → 17.09% (2025); ROA 7.42%.
- Gross profit/assets (Novy-Marx) **0.2957**, highest in group (MLCO 0.2496, MGM 0.1883, WYNN 0.1782).
- Accruals ratio **−0.0637** (negative = cash earnings exceed book earnings = high quality; three straight years negative).
- Piotroski **F-Score 7/9** (moderate-strong). Weak components: F5 lower leverage = 0 (leverage rising) and F6 positive equity change = 0 (buyback-driven).
- **Caveat: the 84.13% ROE is an artifact** of a $2.79 book value per share (BV crushed by buybacks), not superior economics. Any ROE-based screen will mechanically over-rank this stock. Use ROIC.

**Low Vol (58) — low market beta, high total risk.** Beta vs SPY 0.332 (252d) / 0.469 (504d); LVS–SPY correlation only **0.180**. But annualised vol is 31.0% (1Y) / 33.6% (2Y) and **max drawdown −49.45%** over 504d. Low *systematic* risk, high *idiosyncratic* risk — it is not a defensive name in the sense that matters.

**Earnings Revision (20) — downgrade cycle in progress.**
- **6 of 6 sell-side targets were cut on 2026-10-22**: Mizuho 61→54, JPM 54→50, Stifel 54→52, BofA 50→45, Susquehanna 51→47, Wells Fargo 44→40. Mean cut **−8.3%**; median −8.45%; 6/6 negative (two-sided sign test p=0.031 — directional signal, not noise).
- FY2026 consensus EPS **2.769 vs FY2025 2.922 = −5.3%** expected decline.
- Targets nonetheless still average **$48.00 (median $48.50, range $40–54) = +31.1% implied upside** — the sell side is cutting but not abandoning the value case.
- Dispersion is wide: FY2028 EPS range $2.31–$3.99 on 8 analysts (±26%), and coverage is thinning (11 analysts on FY2027 → 8 on FY2028).

### 2. Price Statistics (regression / risk)

| Metric | 1Y (252d) | 2Y (504d) |
|--------|-----------|-----------|
| Alpha (ann., vs SPY) | — | **−19.68%** |
| Beta vs SPY | 0.332 | **0.469** |
| R² vs SPY | — | **0.0413** |
| Correlation vs SPY | 0.180 | — |
| Annualised return | — | **−11.15%** |
| Annualised volatility | 31.04% | 33.55–33.79% |
| Sharpe (rf=0) | −1.309 | **−0.33 to −0.39** |
| Sortino (rf=0) | — | **−0.427** |
| Max drawdown | −39.38% | **−49.45%** |

**Statistical significance — stated plainly:**
- The **alpha is not statistically significant.** With R²=0.041, residual vol ≈33.1%; over 2 years SE(alpha) ≈ 33.1%/√2 ≈ 23.4%. **t ≈ −0.84.** The −19.68% is directionally damning but indistinguishable from noise at this sample size.
- Beta is significant (SE ≈ 0.10, **t ≈ 4.6**) but **explains only 4% of LVS variance** — the market is a poor risk model for this stock. Three estimates disagree widely (0.33 1Y, 0.47 2Y, 0.73 5Y-monthly from the profile), so I would not use any single beta for cost of equity.
- Where the risk actually lives: **LVS–WYNN 0.682, LVS–MLCO 0.669, LVS–MGM 0.451** vs SPY 0.180. This is a **Macao/China policy beta, not an equity-market beta** — hedge with Macao comps or accept jurisdiction risk outright.
- Negative Sharpe *and* negative Sortino, with Sortino worse than Sharpe (−0.427 vs −0.33), means downside deviation is exceeding total-vol scaling: the loss distribution is left-skewed. No return is being earned per unit of downside risk over 2 years.

### 3. Composite Quant Signal: **NEUTRAL** (composite 46/100)

Weighting: Value 20%, Momentum 25%, Quality 20%, Low Vol 15%, Revision 20%.

The tension is real and unresolved in the data: **the two factors with the strongest empirical support — momentum and estimate revisions — are both negative and both rank last in the peer group. The two factors supporting the stock — value and quality — are the slower-moving, longer-horizon factors.** A 8.4x EV/EBITDA, 17% ROIC, 3.3%-yielding asset with best-in-group margins is cheap *for a reason the tape has already identified*, and six analysts cutting targets in one day is not a bottom-calling signal. It is not a Sell because quality is genuinely superior, cash generation is real (OCF $3.02B vs net income $1.63B), and the stock sits on its 52-week low with targets 31% above price — asymmetry is improving. Upgrade trigger: two consecutive months of positive 12-1 momentum **and** the first upward FY2027 EPS revision. That combination is absent today.

### 4. Key Quant Risk Flags

1. **⚠ Data integrity — earnings-revision tool is broken.** `calculate_earnings_revision_score` returned +8.38% "upgrade" for LVS. That figure is exactly FY2028 EPS ÷ FY2027 EPS (3.22969/2.97998). Confirmed across the cohort (MGM +17.06% = 1.54284/1.31804; WYNN +25.26% = 4.77038/3.80829) — it reports **two-year-forward growth, not a 3-month same-period revision**, and labels all three "upgrade." I discarded it and scored revisions from price targets and estimate levels. Any revision factor computed with this tool for any name should be treated as invalid.
2. **⚠ Momentum tool understates the decline.** The tool returned −2.38%; raw closes give **−20.9%** for 12-1 and −25.0% for 12 months. A ~18-point gap is too large to be a definitional quirk — treat the momentum factor output as unreliable and defer to the recomputed figure. Peer momentum values come from the same tool and are likely biased in the same direction, so peer *ordering* is more trustworthy than peer *levels*.
3. **Momentum reversal vs. continuation.** At −46.7% off the high and 5.4% off the low, LVS is at maximum sensitivity to either a mean-reversion bounce or a fresh leg down. Position sizing should assume a fat left tail (−49.5% realized drawdown).
4. **Factor crowding: low.** Contrary to a typical crowded-momentum risk, nobody is long this on momentum. The crowded trade is the *de-rating* — but note LVS correlates 0.67–0.68 with WYNN and MLCO, so gaming-sector exposure is effectively concentrated, not diversified.
5. **Quality metric distortion.** ROE 84% / P/B 13.1x are accounting artifacts of a $2.79 BVPS. Any screen ranking LVS as a top-decile quality name on ROE is measuring capital structure, not moat.
6. **Leverage and capital returns.** Net debt ≈ $12.3B (EV $37.67B − mkt cap $25.37B), ≈2.5x EBITDA — serviceable, but Piotroski F5=0 and F6=0 flag rising leverage with a shrinking equity base, while the 3.28% dividend and buybacks compete with ~$8B of Singapore capex for the same cash. That is the direct cause of the group-worst 14.25x P/FCF.
7. **Concentration risk (not captured by any factor here).** Essentially all EBITDA derives from Macao and Singapore — single-jurisdiction concession, licensing, and China-visitation risk that shows up as 33% annualised vol and a −49% drawdown rather than as market beta (R²=0.04).
8. **Liquidity is not a flag** — $23B cap, ~5M shares/day, no execution constraint.

**Sample-size disclaimer:** factor ranks rest on n=5 gaming peers, alpha/Sharpe on 504 daily observations (2 years — one regime, insufficient for the −19.68% alpha to clear significance at t≈−0.84), and the revision read on 6 target changes over a single day. All directional, none conclusive.
