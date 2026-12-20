# Quant Analyst

- Symbol: APP
- Elapsed: 49.7s

---
## APP (AppLovin Corp.) — Quantitative Factor Report
Price $491.71 (close 2026-12-18) · Mkt cap $148.1B · Technology / Software–Application

### ⚠️ Data integrity flags (read before the scores)
Three vendor-tool inconsistencies materially affect interpretation. I verified each against raw OHLCV:

1. **Momentum tool contradicts the price series.** `calculate_momentum_score` returns **+20.5%** (252d). Computing 12-1 momentum directly from `get_price_history` ($677.30 → $390.91, t-252 to t-21) gives **−42.3%**. The tool also returns +35.7% (126d) where raw data gives −24.9%, and +54.4% (63d) vs raw +17.9%. The price series is authoritative (its 2026-12-18 close of $491.71 exactly matches the profile price). **I use the raw-data numbers.**
2. **Earnings-revision score is likely a period-mismatch artifact.** The tool reports a +15.08% "revision" for FY2030 (est 36.51) vs prior 31.725 — but 31.725 is *identically* the current FY2029 consensus. It is comparing two different fiscal years, not a same-period revision. The upgrade signal is **unverified**.
3. **The rank engine's universe is only 25 names and excludes APP** ($148B), so no true sector percentile was returned. Ranks below are my own estimates vs. the 13 Technology peers reviewed; peer multiples were not retrievable, so value/quality ranks are **directional, not computed**.

### 1. Factor Scores

| Factor | Score (raw) | Sector Rank (est.) | Signal |
|---|---|---|---|
| **Value** | P/E 50.4 · EV/EBITDA 38.9 · P/FCF 42.7 · FCF yield 2.3% | ~11th/13 (≈15th pct) | **Sell** |
| **Momentum** | 12-1 **−42.3%** (raw); 3M **+59.6%**; −33.0% from 52wk high | ~13th/13 on 12-1; top pct on 3M | **Sell** (12-1 basis) |
| **Quality** | ROIC 73.1% · ROE 156.2% · GP/Assets 0.663 · Accruals −0.088 · **F-score 9/9** | ~2nd/13 (≈90th pct) | **Strong Buy** |
| **Low Vol** | Ann. vol 77.3% · max DD −62.8% (tool) / −68.9% (my 12M calc) · β 0.99 daily (R²=0.05) / **β 2.50** (5Y monthly) | ~13th/13 (bottom pct) | **Sell** |
| **Earnings Revision** | +15.1% "revision" — **artifact, see flag #2**; FY27→FY30 EPS CAGR +20.3% (20.98→36.51) | n/a — not verifiable | **Neutral** |

Quality detail: ROIC 73.1% (2025) vs 41.1% (2024), 17.4% (2023), −0.9% (2022) — a genuine, monotonic inflection. Accruals negative four years running ⇒ cash earnings exceed reported earnings; high earnings quality. **Caveat:** ROE 156% is arithmetically inflated by a ~$2.1B equity base (aggressive buybacks); ROIC and GP/Assets are the trustworthy quality reads.

### 2. Price Statistics

| Metric | Value | Note |
|---|---|---|
| Alpha (ann., vs SPY, 252d) | **+22.46%** | **Not significant**: R²=0.047 ⇒ residual vol ≈75%, t ≈ 0.3 |
| Beta (252d daily) | **0.986** | R²=0.048 — only 4.8% of variance is market-driven |
| Beta (5Y monthly) | **2.50** | Far more representative of true market sensitivity |
| Ann. volatility | **77.3%** | ~4.5× SPY; extreme |
| Sharpe | **0.494** | Below 1.0 hurdle |
| Sortino | **0.821** | Sortino/Sharpe 1.66 — downside vol contained vs total |
| Ann. return (tool window) | +38.19% | Conflicts with raw 12M of **−29.2%**; treat as unreliable |
| Max drawdown | **−62.8%** (verified: $613.70 → $228.50) | 12M peak-to-trough on closes: $733.60 → $228.50 = **−68.9%** |
| 52-wk range | $228.50 – $733.60 | Price at **52nd percentile** of range |
| Liquidity | ADV ≈ 5M sh ≈ **$2.3B/day** | No liquidity constraint |

Trailing returns (raw closes): 1M **+25.8%** · 3M **+59.6%** · 6M **+4.7%** · 12M **−29.2%** · YTD **−27.0%** · from 10/30 low **+115.2%**.

### 3. Composite Quant Signal: **NEUTRAL** (tilt negative)
Equal-weighting quality (+1.6σ), momentum (−1.5σ), low-vol (−1.5σ), value (−1.2σ) gives a composite of roughly **−0.65σ** → bottom third of a sector screen. Offset: Best-in-class quality metrics and a 20%+ three-year EPS CAGR keep this out of outright Sell territory.

**Verdict: Neutral / Hold.** The single strongest signal (top-decile quality at 9/9 F-score) is fully offset by top-decile expensiveness and a broken 12-1 momentum trend at 77% volatility. Any long should be sized as a high-beta idiosyncratic position, not a core holding.

### 4. Key Quant Risk Flags
- **🔴 Event/gap risk dominates.** Single-day moves of −20% (2026-08-06), −16% (2026-02-04) and **+31%** (2026-11-05, 22.2M sh). Earnings dates are the primary return driver — vol is idiosyncratic, not systematic. Options-implied risk is likely rich.
- **🔴 Momentum reversal risk.** 12-1 momentum is deeply negative with the stock 33% below its high; the +60% three-month thrust is a counter-trend rebound inside a downtrend, historically the least reliable momentum signature. Horizon choice flips the sign of this factor — do not average across horizons.
- **🔴 Factor crowding into low-quality/high-beta.** R² of 0.05 means no diversification benefit vs. a market hedge; β of 2.50 (5Y) makes it a leveraged bet on any growth-factor drawdown.
- **🟠 Valuation vs. consensus aggressiveness.** FY27 consensus implies an **84.7% EBITDA margin** and **68.6% net margin** on $10.6B revenue. FY30 carries only **6 analysts** — thin, low-confidence anchor. At 50× trailing earnings, any estimate reset is amplified.
- **🟠 Quality-metric distortion.** ROE of 156% is a buyback artifact; the equity base is too small to make ROE a meaningful rank input.
- **🟡 Not statistically resolvable.** With R²=0.048 the alpha estimate is noise; 6-analyst FY30 coverage is below any significance threshold. All revision conclusions are withheld pending a clean same-period series.

**Gaps:** peer multiples, correlations, short interest, and a clean same-period revision history were unavailable. The correlation matrix and true sector percentiles should be re-run before this feeds a position size.
