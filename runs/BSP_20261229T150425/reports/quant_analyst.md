# Quant Analyst

- Symbol: BSP
- Elapsed: 43.2s

---
## BSP — Quantitative Factor Report
**Bending Spoons S.p.A.** (Technology / Software–Application, Italy) · Price $43.41 (12/29/26 close) · Mkt cap $26.0bn · EV $28.0bn · Diluted shares 598.9m

### ⚠️ Data Integrity Warning — Read First
**BSP IPO'd 2026-07-01.** The usable price history is **~125 trading days, not 252.** Every default 252-day statistic below is computed on a truncated sample and is **not statistically reliable**. Sample size N≈124 ⇒ a 95% CI on annualised volatility is roughly ±19pp (±2σ/√(2N)), and on beta/alpha far wider. I re-ran all price statistics on a 120-day window matched to the actual data.

---

### 1. Factor Scores Table

| Factor | Score | Sector Rank | Signal |
|---|---|---|---|
| **Value** | **Very poor** — EV/EBITDA 68.3x, P/FCF 89.6x, P/B 26.2x, P/E n/a (FY25 NI −$136k) | Bottom quintile | **Strong Sell** (trailing) |
| **Momentum** | 12-1: **+13.2%**; 3-mo: **+6.4%**; 1-mo: **−3.6%**; −27% off Oct high | Middle / fading | **Neutral** |
| **Quality** | F-Score **4/9 (weak)**; ROIC 7.6% (↓ from 11.6%); ROE −0.01%; GP/assets 18.0%; accruals −6.1% (good) | Bottom third | **Sell** |
| **Low Vol** | Vol **102.7%** (252d) / **109.7%** (120d) ≈ 6x SPY | Bottom decile | **Strong Sell** |
| **Earnings Revision** | +53.0% reported (2.28 vs 1.49) — **period mismatch artifact**, see below | Unverifiable | **Neutral (unverified)** |

**Note on rank quality:** `get_sector_peers` returned only mega-cap semis/hardware (AAPL, MSFT, NVDA, TSM, ASML). BSP is a mid-cap Italian application-software conglomerate — **these are not valid comparables.** Ranks above are against absolute factor thresholds, not a true peer cross-section. This is a genuine gap, not a modelled output.

### The "Value" Score Needs Nuance
Trailing multiples are contaminated by acquisition-driven step-changes. On **forward consensus** the picture inverts:
| Metric | FY25A | FY26E | FY27E |
|---|---|---|---|
| Revenue | $1,306m | $2,950m (+126%) | $4,160m (+41%) |
| EBITDA | $411m | $1,636m | $2,380m |
| Net income | −$0.1m | $892m | $1,366m |
| EV/EBITDA | 68.3x | **17.1x** | **11.8x** |
| P/E | n/a | **29.1x** | **19.0x** |

So "68x EBITDA" is misleading — but the entire forward case rests on 6 analysts and on acquisition integration that has *never* been observed in public markets. Treat forward value as **unproven, not cheap.**

### Earnings Revision Score Is Likely a Bug
The tool returned forward period **FY2027** EPS of 2.28 vs "prior" of **1.49** — but 1.49 is *exactly* the FY2026 consensus mean (range 1.44–1.53). This is a **cross-period comparison (FY27 vs FY26), i.e. growth, not revision momentum.** Genuine 3-month-ago estimates are not available in the data set. **Do not credit this +53% as revision momentum.** Coverage of 6 analysts is thin.

---

### 2. Price Statistics

| Metric | 120-day (valid) | 252-day (truncated/unreliable) |
|---|---|---|
| Annualised vol | **109.7%** | 102.7% |
| Beta vs SPY | **0.801** | 0.889 |
| R² vs SPY | **0.018** | 0.023 |
| Alpha (annualised) | **+101.3%** | +61.5% |
| Sharpe | **−0.03** | 0.604 |
| Sortino | **−0.06** | 1.213 |
| Max drawdown | 40.06% (tool) | 40.06% |

**Alpha and beta are both statistically meaningless.** With R²≈0.02, only ~2% of BSP's variance is market-driven. Beta t-stat ≈ **1.5** (not significant at 5%). Annualised alpha SE ≈ residual vol / √years ≈ 105% / √0.48 ≈ **153%**, so the +101% alpha has **t ≈ 0.66** — indistinguishable from zero. BSP is 98% idiosyncratic; it is not a "high-alpha stock," it is a **coin flip with a wide distribution.**

**Reported Sharpe/Sortino are unstable and internally inconsistent.** The 252d panel shows Sharpe 0.60 / Sortino 1.21 / +62.1% annualised return; the 120d panel shows −0.03 / −0.06 / −3.0%. Neither reconciles with the raw series: **close-to-close since IPO is +7.2%** ($40.50 → $43.41). Annualising that over ~0.5yr gives ~+15%. The 62% and −3% figures are artifacts of annualising a short sample. **Use neither; the honest statement is: ~0% return since IPO, ~110% vol, i.e. Sharpe ≈ 0.0.**

**Drawdown:** my close-to-close calc shows −29.1% from the Oct 15 closing peak ($55.77) to Dec 10 ($39.55); the tool's 40.06% implies a peak-to-trough spanning different anchor points. Range since IPO: **$30.11 – $59.50**. Current price is −27% from the intraday high.

**Correlations (120d):** SPY 0.13 · MSFT 0.14 · AAPL 0.17 · NVDA 0.17. Diversifying, but also confirms no factor exposure to lean on.

---

### 3. Composite Quant Signal: **NEUTRAL** (high-variance / low-confidence)

Four of five factors are negative or unverified (value, quality, low-vol, revision); momentum is only mildly positive and already rolling over. The forward-multiple argument is the sole offset and is entirely analyst-model-driven. **Neutral — but this is a "cannot be scored reliably" Neutral, not a "balanced risk/reward" Neutral.**

### 4. Key Quant Risk Flags
1. **Momentum reversal risk — HIGH.** 12-1 momentum (+13%) sits on a deteriorating base: −3.6% over the last month, −27% off the October high, and the 40% drawdown occurred *within* the measurement window. Classic momentum-crash profile.
2. **Statistical insignificance / tiny sample.** 125 trading days ⇒ no factor score, beta, or alpha here is significant. Any backtested signal on BSP is noise.
3. **No true peer set.** Sector classification returns semis mega-caps; cross-sectional ranking is essentially unanchored. **Gap, not filled.**
4. **Liquidity thinning.** Median volume ~2–3m shares but repeated sub-1m sessions (612k on 12/24); 203m shares ≈ $8.8bn float turnover, plus lockup-expiry supply risk from a July 2026 IPO not yet visible in the tape.
5. **Quality/earnings quality.** ROIC compressing (11.6%→8.5%→7.6%), F-Score 4/9, negative FY25 net income on $1.3bn revenue, and FY23 accruals +10.9% (warning). FY25 accruals −6.1% are the one genuine positive (cash-backed earnings).
6. **Factor crowding.** Not crowded — zero correlation to tech megacaps and no index membership. The risk here is the opposite: no valuation floor from passive flows. Beta in the profile (1.48) disagrees with measured beta (0.80) — **the }  measured beta is the credible one and it explains nothing (R² 0.02).**

**Bottom line:** the data does not support a directional quant view on BSP. Every measured statistic is underpowered, and the one factor that looks attractive (earnings revisions) is a tooling artifact. Re-run after 12 months of trading history.
