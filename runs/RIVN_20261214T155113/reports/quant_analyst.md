# Quant Analyst

- Symbol: RIVN
- Elapsed: 35.1s

---
## RIVN — Quantitative Factor Scorecard

Price: **$12.18** (2026-11-13 close; 60-session range $11.43–$17.16) | Mkt cap ~$14.5B on 1.186B diluted shares (profile shows $17.84B → see Flag 6)

### 1. Factor Scores Table

Peer set = Auto Manufacturers / EV (GM, F, TSLA, LCID). Sector-level "Consumer Cyclical" is unusable as a comparison group (AMZN, HD, MCD).

| Factor | Score | Sector Rank | Signal |
|---|---|---|---|
| Value | **N/M** — P/E −3.98, EV/EBITDA −5.88, P/FCF −5.83 (all negative); sole usable metric P/B 3.16 | **4 / 5** | **Negative** |
| Momentum (12-1, 252d) | −23.44% | **4 / 5** | **Negative** |
| Quality | ROIC −31.9%, ROE −79.4%, GP/Assets 0.97%, F-Score 4/9 (Weak) | **4 / 5** | **Low** |
| Low Vol | 61.95% vol, β 1.738, MaxDD −48.7% | **4 / 5** | **Negative** |
| Earnings Revision | +210.4% "upgrade" — **artifact, not a revision** (Flag 1) | Unrankable | **Discard** |

Peer comparison, 252d, identical methodology:

| | RIVN | GM | F | TSLA | LCID |
|---|---|---|---|---|---|
| 12-1 Momentum | −23.4% | −1.2% | −16.4% | +3.7% | −35.7% |
| Ann. Vol | 62.0% | 35.1% | 39.5% | 51.8% | 95.7% |
| Beta | 1.74 | 0.93 | 0.80 | 2.13 | 1.81 |
| Max DD | −48.7% | −15.8% | −34.5% | −33.0% | −78.3% |
| Sharpe | −0.25 | **+0.61** | +0.18 | +0.04 | −1.32 |
| ROE | −79.4% | +4.3% | −22.7% | +4.6% | −376% |
| GP/Assets | 1.0% | 7.1% | 7.9% | 12.4% | −15.0% |
| Accruals | −19.3% | −8.6% | −10.2% | −8.0% | +3.1% |

RIVN is 4th of 5 on all four computable factors. Only LCID is worse. GM beats it on every dimension.

### 2. Price Statistics (252d daily, vs SPY)

| Metric | Value |
|---|---|
| Annualised return | −15.23% |
| Annualised volatility | 61.7–62.0% |
| Beta (252d) | **1.747** (R² 0.213) |
| Alpha (annualised) | **−28.46%**, t ≈ **−8.2** |
| Sharpe (0% rf) | **−0.247** |
| Sortino (0% rf) | **−0.351** |
| Max drawdown | **−48.71%** |
| Implied downside deviation | ~43% annualised |

Beta 1.747 is statistically solid (t ≈ 22), but **R² of 0.213 means 79% of RIVN's variance is idiosyncratic** — SPY hedging removes very little risk. Alpha t-stat of ~−8 looks overwhelming, but it rests on a single 252-day window; treat magnitude as directionally reliable, not precise. Recent tape confirms: +23% rally $11.43→$14.06 (Oct 26–Nov 4) fully given back to $12.18 — a failed breakout, −9% over the last month.

**Genuine positive divergence:** sell-side PTs are 15/15 above spot, mean **$16.87 (+38%)**, median $16.00, dispersion $13–$22. The quant factors and the analyst community disagree sharply.

### 3. Composite Quant Signal: **SELL**

Four of five factors in the bottom quintile of a five-name peer group, negative alpha, negative Sharpe/Sortino, negative 12-1 momentum, and an unrankable value profile. Not "Strong Sell" only because operations are genuinely inflecting: ROIC −43.9% → −40.3% → −38.1% → **−31.9%** and GP/Assets just crossed positive (0.97%), with F-Score components F3/F8/F9 (ROA improvement, gross margin improvement, asset turnover improvement) all scoring 1. That is a turnaround *trajectory*, not a turnaround *result*. For a systematic mandate, this is a Sell / avoid. The 38% PT upside is a catalyst bet, not a factor signal.

### 4. Key Quant Risk Flags

1. **The earnings revision score is a data artifact — do not use it.** The tool reports +210.4% comparing **FY2030 EPS (+$0.53) against the FY2029 estimate (−$0.48)** — two different forward periods, not a like-for-like revision. The real revision read: consensus never turns positive until **FY2030**, and that number carries only **n = 4 analysts** (vs 12 on FY2026). FY2026 −$2.12, FY2027 −$1.89, FY2028 −$1.35, FY2029 −$0.48 — a 2027 EBITDA estimate of ~$7M, i.e. essentially breakeven. Near-term estimate direction is not measurable from this feed.
2. **Value factor is a value-trap artifact.** A naive ascending sort on EV/EBITDA would rank the *most negative* multiples as cheapest. RIVN has no earnings denominator; P/B 3.16 is the only honest metric and it is the highest in the peer group apart from TSLA.
3. **Dilution and equity shrinkage.** F-Score component F7 (no dilution) = 0. ROE deteriorated −48.9% → −79.4% over four years *while ROIC improved* — the gap is a shrinking equity base from accumulated losses, which mechanically worsens ROE and increases future financing/dilution risk. Beta the ROIC path, not the ROE path.
4. **Accruals signal is uninformative here (don't score it as quality).** −19.3% accruals looks "high quality" only because net loss (−$3.65B) is far below operating cash flow (−$0.78B) due to ~$2.9B of D&A on a capital-intensive asset base. It reflects capex intensity, not earnings conservatism.
5. **High idiosyncratic risk, not hedgeable.** β 1.74 with R² 0.21 and 62% vol → a 1σ annual range of roughly ±62%. Max drawdown −48.7% in the last twelve months alone. Position sizing must use idiosyncratic vol, not beta-adjusted.
6. **Capitalisation inconsistency.** Profile market cap $17.84B vs $14.50B (1.186B sh × $12.22) implies ~1.46B fully diluted shares — a ~23% convert/option overhang. EV is understated if the larger count is correct.
7. **Low liquidity: NOT a flag.** ~24.4M shares/day (~$300M dollar volume) over the last 60 sessions, with no thin days. Liquidity and market-impact risk are genuinely negligible for any realistic position.
8. **Small-sample caveats.** 252 daily observations, one 12-month window, and a hand-built 5-name peer set — rank positions are coarse (effectively sign-based) and peer-relative claims carry no statistical significance. Sector classification (Consumer Cyclical) is too broad to support cross-sectional ranking; the auto/EV set above is a manual substitute.
