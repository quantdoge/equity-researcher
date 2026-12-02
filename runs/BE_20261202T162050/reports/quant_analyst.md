# Quant Analyst

- Symbol: BE
- Elapsed: 64.0s

---
## BE (Bloom Energy) — Quantitative Factor Report
**Price $222.90 (2026-12-02) | Sector: Industrials / Electrical Equipment | Mkt cap $53.6B–66.0B (see flag)**

### 1. Factor Scores

| Factor | Score | Sector Rank (of 5: BE, GEV, CAT, DE, RTX) | Signal |
|---|---|---|---|
| **Value** | **Bottom decile.** P/E −602x (negative EPS), P/B **67.6x**, EV/EBITDA **2,699x**, P/FCF **937x** | **5 / 5 (worst)** | **Strong negative** |
| **Momentum** | **12-1 momentum +98.4%** (196.25 / 98.93); 12-mo total +125.3% | **1 / 5 (best)** — GEV −2.5%, CAT −22.9%, DE +2.9%, RTX −2.6% | **Strong positive** |
| **Quality** | ROE **−11.2%**, GP/assets 13.4%, accruals −4.6%, ROIC 1.9%, **Piotroski F = 4 (Weak)** | **5 / 5 (worst)** — CAT ROE 41.6%, GEV 39.7%, DE 17.2%, RTX 10.0% | **Negative** |
| **Low Vol** | Ann. vol **117.0%**, beta **4.31** vs SPY, max DD **58.8%** | **5 / 5 (worst)** — peers ~1.0 beta | **Strong negative** |
| **Earnings Revision** | Tool reports +23.0% "upgrade" — **NOT VALID, see flag** | n/a | **Not established** |

**⚠ Revision score is a data artifact.** The tool compared the FY2030 estimate ($13.54) against a "prior" of $11.01344 — which is *identical to the current FY2029 consensus* ($11.01344). This is a period roll-forward mismatch, not a genuine estimate revision. Coverage is also thin (7 analysts on FY2030 vs 14 on FY2026). **Do not treat as an upgrade signal.** The genuine signal is that the *short-dated* estimates are intact and steep (FY26 $3.11 → FY27 $5.33 → FY28 $8.54), but with 16–26% dispersion between low/high.

**⚠ Momentum tool discrepancy.** `calculate_momentum_score` returned **+4.9%**, which is irreconcilable with the OHLCV series (98.93 → 196.25 excl. last 21 sessions = **+98.4%**). I use the raw-price figure, which is verifiable. Treat the 4.9% print as a corrupt/stale feed.

### 2. Price Statistics (252 trading days)

| Metric | Value |
|---|---|
| Annualised return | **+112.0%** (simple 12-mo +125.3%) |
| Annualised volatility | **117.9%** |
| **Sharpe ratio** | **0.95** |
| **Sortino ratio** | **1.70** (Sortino/Sharpe 1.79 → positive skew, upside vol concentration) |
| **Beta vs SPY** | **4.33** (regression; profile beta 3.62) |
| **Alpha (annualised)** | **+54.5%** |
| R² vs SPY | 0.351 |
| **Max drawdown** | **−58.8%** (peak close $345.85 on 2026-06-22 → trough $142.45 on 2026-11-20) |
| Correlation: BE/GEV 0.63, BE/CAT 0.60, BE/SPY 0.59 | High theme correlation |

Alpha t-stat ≈ **9.1** (residual vol 94.9%, n=252) — statistically significant even after penalising the high vol, but OLS alpha at beta 4.3 with a fat right tail is fragile: a handful of up-days (2026-04-14 +24%, 2026-04-29 +27%, 2026-12-01 +18%) drive it.

### 3. Composite Quant Signal: **NEUTRAL — high-risk, negative tilt**

Top-quintile momentum, bottom-quintile on value, quality *and* low-vol. That combination is the textbook **momentum-crash corner** (Daniel-Moskowitz): high-beta, low-quality, junk-rally momentum. Factor breadth is **1 of 5 positive**. Fundamentally, EV/EBITDA of 2,699x trailing / **47.8x FY26E** (58.7x on the $66B share count) and P/B of 67.6x price in flawless execution of a revenue ramp from $2.02B (2025) to $4.48B (2026E) to $10.9B (2028E). Gross margin is genuinely improving (12.4% → 14.8% → 27.5% → 29.0%), and accruals are negative (cash earnings > book) — the operating trajectory is real. But ROIC of 1.9% is below WACC, F-score is 4, and there is no valuation support.

### 4. Key Quant Risk Flags

1. **Acute short-term reversal risk.** Stock is **+56.5% in 8 sessions** ($142.45 → $222.90) and +13.6% in the last month. Price now sits ~1.8% below the most recent (Dec 1) analyst target of $227. Median PT $267 (+20%), but the *direction* of revisions has flipped: 5 of the last 10 notes **lowered** targets (Jefferies 289→242→227, JPM 314→292, Roth 260→230, BTIG).
2. **Beta 4.33 / vol 117%.** A 10% SPY drawdown implies a ~43% hit. Position sizing must be a fraction of a normal-weight name. 58.8% drawdown already realised in the last 6 months.
3. **Factor crowding.** 0.63 correlation to GEV and 0.60 to CAT — this trades as a levered AI-datacenter-power proxy, not an idiosyncratic fuel-cell story. Crowded-theme unwind is the dominant risk.
4. **Estimate reliability.** FY28E EPS range $4.07–$12.22 (±43% around the mean). The 2026E revenue band is tight ($4.43–4.54B), so near-term is de-risked; the terminal value is not.
5. **Share-count inconsistency.** Profile implies ~296M shares ($66.0B cap) vs 240.4M diluted ($53.6B). If the higher count is correct, every EV multiple above is understated by ~23%. Resolve before sizing.
6. **Liquidity: NOT a concern** — ~15M shares/day ≈ $3.3B notional.

**Bottom line:** strong momentum, no valuation floor, no quality cushion, extreme beta. Quantitatively this is a **trade, not a holding** — and the entry point is poor after a +56% 8-day squeeze.
