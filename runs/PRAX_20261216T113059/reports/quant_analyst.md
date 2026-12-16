# Quant Analyst

- Symbol: PRAX
- Elapsed: 537.6s

---
## PRAX — Praxis Precision Medicines | Quantitative Factor Report
**Price $388.65 (15-Dec-2026) · Clinical-stage CNS biotech · Pre-revenue · 70% annualized vol**

> **Data-integrity note up front:** two feed inconsistencies materially affect the scorecard. (1) `get_price_history` for 2025 and 2026 are on different scales (Sep-2025 close $48.33 vs Sep-2026 $312.90) — consistent with a ~5x re-rating in late 2025, so the 252d momentum of **-11.81%** reflects a comparison against an already-inflated base (Dec-2025 ~$247), not a stock that has fallen over the year. (2) The earnings-revision tool's "prior estimate" of **$28.596 for FY2030 is identical to the FY2029 consensus** — that +83.9% is a **period-mismatch artifact, not a genuine 3-month revision**. Both are flagged rather than accepted at face value.

### 1. Factor Scores Table

| Factor | Score | Sector Rank (est.) | Signal |
|---|---|---|---|
| **Value** | Not measurable — P/E –28.8x, EV/EBITDA –26.9x, P/FCF –35.1x, P/B 9.96x (BVPS $39.02) | Bottom decile / unscorable (no positive denominator) | **Bearish / N/A** |
| **Momentum** | –11.81% (12-1) | ~Bottom 30–40th pct of Healthcare | **Bearish** (12-1) but **+24.2% 3m, +62.6% off Oct-14 low, +18.4% last 21d** |
| **Quality** | Piotroski F-Score **4/9 (Weak)**; ROE –34.5%, ROIC –37.1%, GP/Assets –0.01% | Bottom quintile | **Bearish** — structurally inapplicable pre-revenue |
| **Low Vol** | 70.1% annualized vol, β 1.38 vs SPY / 1.24 vs XBI, max DD **–38.1%** | Bottom quintile | **Bearish (hard fail)** |
| **Earnings Revision** | +83.9% (artifact); **PT revisions genuinely positive** | Top quintile on PT revision | **Bullish, caveated** |

**Revision detail (the only constructive factor):** Analyst coverage for FY2030 expanded 8 → 14. Price targets revised up broadly: Wells Fargo $323→$362, Baird $400→$514, RBC $449→$462, Goldman $470→$575, Raymond James →$945, Guggenheim →$1,050; JPMorgan initiated OW at $700, UBS at $706, Piper Sandler at $1,200. **Median PT ≈ $580 vs $388.65 spot = +49% implied.** But this is *target* momentum, not *estimate* momentum — the EPS consensus is unusable (see Risk Flag 4).

### 2. Price Statistics

| Metric | 252d | 90d |
|---|---|---|
| Annualized return | 60.9% | 62.1% |
| Annualized vol | 70.8% | 67.9% |
| **Sharpe** | **0.86** | **0.92** |
| **Sortino** | **1.37** | **1.94** |
| **Alpha vs SPY (annualized)** | **+48.1%** | — |
| **Beta vs SPY** | **1.383** | — |
| **R²** | **0.105** | — |
| Beta vs XBI (90d) | — | 1.243 |
| Max drawdown | –38.1% | –38.1% |

- **Alpha is not statistically significant.** With R² of 0.105, residual vol ≈ 67%; the standard error on a 1-year annualized alpha is roughly the same magnitude, giving **t ≈ 0.7**. The +48% alpha is a point estimate, not evidence of skill or edge. 90% of the variance is idiosyncratic.
- Correlations (252d): **XBI 0.64**, SPY 0.32, LLY 0.25, AMGN 0.19. The correct risk benchmark is XBI, not SPY — versus XBI beta is 1.24, so PRAX amplifies biotech sector moves while adding concentrated single-asset risk.
- Note the profile's 5-year beta of **2.73** vs 1-year daily beta of **1.38** — the risk character has *fallen* post-re-rating, but from a very high base.
- Sortino substantially exceeds Sharpe (1.37 vs 0.86; 1.94 vs 0.92 in the 90d window) → the return distribution has a positive skew with large up-moves; typical binary-catalyst biotech signature. Sharpe understates, but so does the downside risk it hides.

### 3. Composite Quant Signal: **NEUTRAL** (factor tilt: negative)

A generic multi-factor model outputs **Sell**: four of five factors fail, and the one pass is compromised by a data artifact. But that model is **structurally mis-specified for a pre-revenue clinical-stage company** — negative P/E, ~zero gross profit, and –250M cash flow make Value and Quality mathematically uninformative, not bearish-in-fact.

The honest quant read: **no measurable statistical edge (alpha t ≈ 0.7), negative 12-1 momentum, 70% vol, and 90% idiosyncratic variance.** What the market is actually paying for is execution on a 2027–2030 earnings stream: at $388.65 the stock trades at **77x FY2028E EPS ($5.03), 13.6x FY2029E ($28.60), 7.4x FY2030E ($52.59)** — i.e., ~5x 2030 earnings on a PV basis. This is a probability-weighted, event-driven asset, not a factor-portfolio candidate. **Neutral as a factor holding; unsuitable for any low-vol, quality, or value mandate.**

### 4. Key Quant Risk Flags

1. **Momentum reversal + gap risk (high).** –38% peak-to-trough Aug–Oct 2026, then +63% off the Oct-14 low ($239.02) in nine weeks, now stalled at the $400–408 resistance (failed at $408.74 on 2-Dec). Realized daily gaps of –41% (28-Feb-2025), –13% (8-Sep-2025), +20% (9-Nov-2026). Short-horizon re-acceleration (+18.4% / 21d) against negative 12-1 momentum is a classic **late-stage chase** setup.
2. **Factor crowding / concentration.** R² vs SPY of 0.105 and XBI correlation of 0.64 mean PRAX offers almost **no diversifying benefit** inside a biotech sleeve while carrying 1.24x XBI beta. Any sector de-rating hits a levered, single-pipeline beta.
3. **Financing & dilution (high, quantified).** Cash + ST investments **$599M**, debt $0.11M, **net cash $357M = only 4.1% of market cap** → ~96% of the equity value is option value. FY2025 operating/FCF burn **–$249M, up 89% y/y** from –$132M, vs net income –$303M. Simple runway = 2.4 years, but with burn accelerating into Phase 3/ASO expansion realize **~1.5–2 years to a raise**. Diluted shares went **17.9M → 22.5M (+25.7%) in one year**; Piotroski F7 (no dilution) = **0**. Direct equity-value leakage risk.
4. **Estimate dispersion makes consensus non-diagnostic.** FY2030 EPS range **$12.13 to $114.13 across 14 analysts (9.4x spread)**; FY2028 range –$12.49 to +$36.73. No statistically meaningful revision series can be built from this; the +83.9% "upgrade" must be **discarded**. Price-target dispersion ($362 to $1,200) is equally wide and should be treated as sentiment, not signal.
5. **Liquidity: adequate, not a constraint.** ~500k–1.0M shares/day ≈ **$200–300M notional**. No position-sizing issue for institutional capital; slippage risk is concentrated entirely in event-day gapping, not baseline ADV.
6. **Accounting quality: the one genuine positive.** Accruals ratio **–5.8%** (improving from –10.6%, –13.8%, –25.2%) — cash burn exceeds book losses, i.e., **conservative, non-manipulated earnings**. Offset by FY2023–25 ROIC of –175% → –44.8% → –37.1%: losses narrowing but capital destruction remains extreme.
7. **Market-cap discrepancy unresolved.** Profile reports $10.86B; 22.5M diluted shares × $388.65 = **$8.75B** (EV ≈ $8.15B). The $2.1B gap implies ~27.9M shares — likely post-period issuance or converts. **Verify share count before sizing**; if 27.9M is correct, dilution risk and per-share economics are materially worse than reported.
