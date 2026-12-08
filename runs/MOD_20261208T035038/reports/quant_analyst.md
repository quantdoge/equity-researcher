# Quant Analyst

- Symbol: MOD
- Elapsed: 92.3s

---
## MOD (Modexus Solutions, Inc.) — Quantitative Factor Report
*Industrials / Industrial–Machinery · Price $189.06 · Mkt cap $10.06B · FY-end Mar · No dividend*
*Sample: ~278 trading days of OHLCV (2025-02-03 → 2026-03-13). Sufficient for 1-yr stats, insufficient for multi-regime inference.*

### ⚠️ Data-integrity flag (read before the tables)
The vendor factor engine's **price-derived outputs are irreconcilable with the raw OHLCV feed.** Verified endpoint arithmetic on `get_price_history` gives a 12-1 momentum of **+167.5%** ($82.06 → $219.50); the momentum tool returns **−48.15%** (and −45.79% at a 126-day lookback — nearly identical across windows, a hallmark of a misaligned series). Likewise the volatility tool reports **90.1% vol and a 70.2% max drawdown**, but *no* peak-to-trough decline on closing prices in the window exceeds **−33.7%**. Market cap ($10.06B / 53.2M sh), profile price and volume all reconcile to the OHLCV feed, so the raw feed is the trustworthy one. I therefore report **both** and trade on neither until lineage is resolved.

### 1. Factor Scores

| Factor | Score | Sector Rank (vs 8 largest Industrials) | Signal |
|---|---|---|---|
| Value | P/E 84.4 · P/B 8.49 · EV/EBITDA 36.0 · P/FCF 96.9 | **Bottom decile** (peers 18–35x P/E) | **Strong Sell** |
| Momentum | **+167.5%** 12-1 (raw) / −48.2% (vendor) · −14.1% last 21d · −21.0% from high | **Top quintile** (raw) | Buy, but **deteriorating** |
| Quality | ROIC 19.6% · ROE 10.1% · GP/Assets 0.273 · Accruals −0.047 · F-Score **4/9** | Mid (ROIC good, ROE/margins weak) | **Neutral** |
| Low Vol | β 2.35 (tool) / 1.81 (5y profile) · vol 90% (tool) / ~50–60% (raw est.) · MDD −70% (tool) / −33.7% (raw) | **Bottom quintile** | **Strong Sell** |
| Earnings Revision | +17.0% "upgrade" — **INVALID** | n/a | **No signal (data error)** |

**Why the revision score is void:** it compares FY**2031E** EPS of $26.13 against FY**2030E** of $22.33 — a cross-period growth differential, not a revision of the same forward period. Both are covered by **one analyst** (`num_analysts: 1`). The curve is also internally inconsistent: FY2027E revenue $3.14B vs FY2026A $3.18B (flat) while net income is modelled at $259M vs $122M actual — a ~430bp margin jump with no revenue support. Forward multiples built on this curve are not usable.

### 2. Price Statistics

| Metric | Vendor engine | Recomputed from raw OHLCV |
|---|---|---|
| Alpha (ann., vs SPY) | −11.53% | not computed (no SPY series) |
| Beta vs SPY | 2.35 | — (profile 5y: 1.81) |
| R² vs SPY | 0.178 | — |
| Sharpe | 0.34 | ≈1.2–1.5 (est.) |
| Sortino | 0.57 | > Sharpe (downside vol < total) |
| Ann. return | 30.8% | ≈84% (geometric, +95.4% cumulative) |
| Ann. vol | 90.1% | ≈50–60% (est.) |
| Max drawdown | −70.2% | **−33.7%** (2/5/25 → 4/4/25) |

**Alpha/beta significance:** with R² = 0.178 only 18% of variance is market-explained, so the alpha estimate is fragile. SE(alpha) ≈ 5.7pp → **t ≈ −2.0**, marginally significant at best. Beta is far better identified: SE(β) ≈ 0.32 → **t ≈ 7.4**, so high market sensitivity is a real, robust characteristic. Do not rely on the negative alpha as a standalone short thesis.

**Intraday/catalyst risk:** single-session gaps of −11.0% (3/3/26), −8.5% (3/6/26), +20.0% (1/29/26). Realized vol is event-clustered, not diffuse.

### 3. Composite Quant Signal: **NEUTRAL** (2.0 / 5)
Only one factor (momentum) is positive, and it is simultaneously the most unstable right now — a +168% 12-1 run has already rolled over into a −21% drawdown and −14% 21-day return. Value and low-vol are bottom-quintile; quality is split (ROIC 19.6% at a 4-year high, versus F-Score 4/9, ROE halving 20.0%→10.1%, and gross margin −200bp). Nothing here confirms the price. **Not a quantitative buy; a momentum-only hold, sized small.**

### 4. Key Quant Risk Flags
1. **Momentum reversal risk (highest).** Post-parabolic rollover — classic crash-profile setup; expect 2x market drawdowns given β 2.35.
2. **No valuation support.** 84x earnings / 97x FCF gives zero de-rating cushion; multiple compression alone can produce −40% without an operating miss.
3. **Earnings quality deterioration.** FY2026 net income −34% YoY on revenue +23%; gross margin 25.0%→23.0%; F-Score components fail on margin, leverage, turnover and share count. ROIC stability (19.6%) is the sole offset.
4. **Estimate base is uninvestable.** 1 analyst on long-dated years; internally inconsistent revenue/NI relationship. Treat consensus with suspicion.
5. **Thematic crowding.** Correlation with GEV 0.47 / CAT 0.57 — moderate data-center-cooling cluster overlap; R² vs SPY only 0.18 means little of the risk is factor-hedgeable.
6. **Liquidity adequate, but gappy.** Avg ~1.0–1.3M sh/day (~$190–250M); the 2.5–5.6M share days all coincide with >7% gaps — exit liquidity thins precisely when you need it.

**Gaps:** no SPY return series available to me, so alpha/beta/R² and Sharpe/Sortino are single-sourced (vendor) and flagged unreliable; no full cross-sectional fundamental screen was run, so sector ranks are estimated against the eight largest Industrials peers rather than computed from a ranked universe.
