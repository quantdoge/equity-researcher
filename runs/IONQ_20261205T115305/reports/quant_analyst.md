# Quant Analyst

- Symbol: IONQ
- Elapsed: 37.2s

---
## IONQ — Quantitative Factor Report

**Data note:** Two price observations in the feed conflict. The profile/valuation module uses **$30.99** (stale, ≈2026‑11‑04); the price history through **2026‑11‑10** closes at **$34.99**. I anchor on $34.99 and rescale where needed. All ratios below are shown at the tool's $30.99 basis with a rescaled figure where it matters.

### 1. Factor Scores Table

| Factor | Score (raw) | Sector Rank | Signal |
|---|---|---|---|
| **Value** | P/E −17.0, EV/EBITDA −13.3, P/FCF −29.0 — *all negative, factor undefined*; P/B 2.28 (2.57 @ $34.99); EV/Sales 57x TTM, 14.6x 2026E, 8.4x 2027E | Bottom quintile (n/c) | **Strong Sell** |
| **Momentum** | 12‑1: **−33.97%**; 6M: **−39.92%**; 3M: **−15.45%** | Bottom quintile | **Strong Sell** |
| **Quality** | ROE −13.4%, ROIC **−16.5%**, GP/Assets **0.008**, Piotroski **F=3** (Weak), gross margin 63.2%→52.2%→**40.4%** | Bottom quintile | **Sell** |
| **Low Vol** | β 3.42 (vs SPY), vol **96.5%**, max DD **−71.3%** | Bottom decile | **Strong Sell** |
| **Earnings Revision** | Tool: +117.2% "upgrade" — **artifact, see flag** | Non-computable | **Neutral / invalid** |
| *Revenue Growth (context)* | 2025 rev $130.0M, **+202%** YoY; 2026E $511M (+293%); 2027E $890M (+74%) | Top quintile | **Strong Buy** |

**Ranking caveat:** `get_sector_peers` returns mega-cap tech (AAPL, NVDA, MSFT, TSM, AVGO…). This is **not** a valid peer set for a pre-profit quantum hardware firm — cross-sectional z-scores against it are meaningless. Ranks above are judgement-based against quantum peers (RGTI/QBTS/ARQQ/QUBT), not computed. Flagged as a genuine analytical gap.

### 2. Price Statistics

| Metric | vs SPY | vs QQQ |
|---|---|---|
| Alpha (ann., 252d) | **−23.10%** | **−21.37%** |
| Beta | **3.439** | 2.354 |
| R² | 0.329 | 0.390 |
| Ann. vol | 96.5% | 97.9% |
| Max drawdown | **−71.25%** | — |

**Sharpe / Sortino:** 252d Sharpe **0.272**, Sortino **0.554** (annualised return +26.58%). **These figures do not reconcile** — the same 252d window yields Sharpe **0.095** from the low-vol module, and the 126d window gives Sharpe **−0.107**, Sortino **−0.224** (ann. return −10.41%). A +26.58% annualised return is arithmetically incompatible with −33.97% 12‑1 momentum and the verified price path ($59 in June → $35 now). **Treat the 252d positive Sharpe/Sortino as unreliable; the 126d negative values are the defensible read.**

**Verified from raw tape:** close $38.85 (Aug 3) → $24.92 intraday low (Nov 5) → **$34.99 (Nov 10)**. A **+32% squeeze in four sessions** off the low. Momentum is deeply negative but *violently mean-reverting right now*.

### 3. Composite Quant Signal: **SELL** (high-conviction on fundamentals, low-conviction on timing)

Five of six factors score bottom-quintile; only top-line growth is strong. This is a long-duration, negative-ROIC, high-beta asset whose sole fundamental support is revenue compounding — with gross margin collapsing 23pts in two years as it shifts toward hardware-heavy systems sales. No factor offers a valuation floor: the book is mostly cash, not earning power.

### 4. Key Quant Risk Flags

1. **Data integrity — Earnings Revision signal is a false positive.** The +117.24% "upgrade" compares **2030E EPS of +$0.0875 (1 analyst)** against **2029E EPS of −$0.5075** — *different forward periods*, not a like-for-like revision. Actual revision evidence points the other way: FY2026E EPS **−$1.37**, FY2027E **−$1.60**, FY2028E **−$1.32**, and recent price targets were **cut** (Morgan Stanley $49→$43; Jefferies $85→$75; BofA to $50; Rosenblatt to $70) with the price at note date falling $59→$30. **Do not use this factor.**
2. **Dilution — the most quant-relevant risk.** Diluted shares **213.0M (2024) → 280.3M (2025) = +31.6% in one year**. Piotroski F7 fails on this. Per-share value is being structurally debased; EPS improvement can mask flat economics.
3. **Momentum reversal / squeeze risk.** β 3.42, 97% vol, −71% drawdown. Shorting after a −40% 6M move, into a +32% four-day squeeze, is a poor risk-adjusted entry. Factor crowding is *not* the issue — crowded **long** quantum exposure is unwinding (peer correlations 0.84–0.89 with RGTI/QBTS/QUBT make this a single-factor bet, not a stock pick).
4. **Cash burn accelerating.** OCF −$106M (2024) → **−$283M (2025)** (+168%). Implied net cash ≈$2.36B (EV $6.33B vs mkt cap $8.69B) gives ~8y of runway at the *old* burn, materially less at the current trajectory — dilution is likely structural, not one-off.
5. **Liquidity: not a constraint.** ~15–40M shares/day, $0.5–1.4B notional. Fails no liquidity screen.
6. **Small-sample/estimation caveats.** FY2030 estimate has **n=1 analyst**; FY2029 n=1; FY2028 n=5. Estimates beyond 2027 are not statistically meaningful. Beta R² of 0.33–0.39 means ~62–67% of variance is idiosyncratic — alpha estimates carry wide error bands.
