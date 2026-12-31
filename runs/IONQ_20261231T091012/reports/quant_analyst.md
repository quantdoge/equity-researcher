# Quant Analyst

- Symbol: IONQ
- Elapsed: 40.6s

---
## IONQ — Quantitative Factor Report

**Data caveats up front (material to interpretation):**
- The price-history feed I could retrieve ends **2026-01-30 at $39.98**, but the factor engines are running against a "current" price of **$33.92**. So the reported momentum/Sharpe windows extend beyond the observable history. I flag every affected number rather than presenting false precision.
- `get_sector_peers` returned GICS "Technology" mega-caps (AAPL, MSFT, NVDA…) — **useless as comparables** for a pre-revenue quantum pure-play. I substituted the three listed quantum pure-plays (IONQ, QBTS, RGTI), so "sector rank" below is an **n=3 rank within the quantum complex**, not a true sector percentile.

---

### 1. Factor Scores

| Factor | Score | Sector Rank (quantum, n=3) | Signal |
|---|---|---|---|
| **Value** | P/E **-18.64**, EV/EBITDA **-15.06**, P/FCF **-31.74**, ROE -13.4% | 1 of 3 | **Not investable / fails screen** — all multiples have negative denominators, so no value read is possible. Lowest |P/FCF| of the three (QBTS -37.3, RGTI -42.0) but "cheapest" among loss-makers is meaningless. |
| **Momentum (12-1)** | **-31.15%** | 1 of 3 | **Negative** — bottom quintile. But *best* in the complex (QBTS -50.3%, RGTI -40.0%). Short-term relative strength, absolute downtrend. |
| **Quality** | ROE **-13.38%**, GP/Assets **0.008**, Accruals **-0.0346**; Piotroski **3/9** | 1 of 3 | **Low** — classic quality screen fails on ROE and Novy-Marx GP/Assets. Offsets: negative accruals (conservative accounting) and ROE improving -86.4% → -13.4% y/y. |
| **Low Vol** | Vol **99.6%**, Beta **3.285**, Max DD **-71.25%** | 1 of 3 | **Worst quartile** — the inverse of a low-vol stock. Beta 3.3 means a 10% market drawdown implies ~33%. |
| **Earnings Revision** | 2030E EPS **+0.0875** vs prior **-0.5075** (+117%) | n/a | **Upgrade — but statistically meaningless.** `num_analysts = 1`. A single analyst's 2030 estimate is not a factor signal. |

**Revision momentum, properly weighted:** the near-term path is still losses — 2027E **-1.585**, 2028E **-1.307**, first positive EPS in **2030** (one analyst). Consensus is not being revised up on a cash-earnings basis; it is being revised on a terminal-year TAM extrapolation.

---

### 2. Price Statistics (252-day window)

| Metric | Value |
|---|---|
| Alpha (annualised, vs SPY) | **-3.00%** |
| Beta (OLS vs SPY) | **3.302** (R² = **0.309**) |
| Beta (vol model) / profile beta | 3.285 / **3.422** |
| Annualised volatility | **99.6–100.1%** |
| Sharpe ratio | **0.684** |
| Sortino ratio | **1.396** |
| Reported annualised return | +68.47% |
| Max drawdown | **-71.25%** |
| Correlation vs QBTS / RGTI / SPY | **0.877 / 0.888 / 0.553** |

**Critical interpretation — the Sharpe is not believable.** A 0.684 Sharpe with 100% vol and a **-71% max drawdown**, against **-31% 12-1 momentum**, cannot be reconciled with a +68% annualised return. The Sharpe/Sortino pair is internally consistent (68.47/100.12 = 0.684) but it is computed on an **arithmetic mean of daily returns** on a distribution with extreme positive skew — a handful of explosive up-days (Sep–Oct 2025: $41 → $82) drive the mean while the compounded path is deeply negative. Sortino (1.396) being **2× Sharpe** is the tell: nearly all variance is upside-volatile, which flatters both ratios. **Treat Sharpe/Sortino as not usable for IONQ.** On a geometric basis the trailing 12-month return is roughly **-25% to -30%**, not +68%.

Alpha is **-3.0% annualised** despite beta 3.3 — IONQ delivered *less* than its beta-implied return. R² of 0.31 means 69% of variance is idiosyncratic: this is a **single-idea options proxy**, not a diversifying equity.

---

### 3. Composite Quant Signal

# SELL
*(Strong Sell on pure factor composite: 0 of 5 factors positive, bottom-quintile momentum and quality, alpha negative, beta 3.3. Marked up one notch to Sell only because relative momentum is best-in-class vs pure-play peers and the accruals/revision directions are technically positive.)*

Supporting fundamentals: FY2025 revenue **$130.0m (+202% y/y)**, gross profit $52.5m, but operating income **-$633.7m**, net income **-$510.4m**, OCF **-$283.2m**. Price/sales ≈ **121x**. ROIC **-16.5%** (improved from -57.9%), still massively value-destructive.

---

### 4. Key Quant Risk Flags

1. **Dilution — the most under-priced risk.** Share count **213.0m (2024) → 280.3m (2025), +31.6%**. Worse: market cap $15.7bn ÷ $33.92 implies **~463m shares outstanding**, ~65% above the 2025 weighted average. Per-share value is being diluted faster than enterprise value grows; Piotroski F7 = 0. Any EPS-based thesis is a moving target.
2. **Factor crowding / quantum beta is one trade.** IONQ correlates **0.88 with QBTS and 0.89 with RGTI**. Holding it for quantum exposure buys nothing diversifying; holding it alongside peers is a leveraged single bet. Add beta 3.3 and 99.6% vol → position sizing, not stock selection, dominates outcomes.
3. **Momentum reversal risk is currently *realized*, not prospective.** -31% 12-1 after a +474% run from $6.96 (Sep 2024) to $82.09 (Oct 2025), now back to ~$34. This is a broken momentum name in the distribution phase; the mechanical 12-1 signal is negative and *accelerating* on the shorter window.
4. **Quality deterioration despite revenue growth.** Gross margin **63.2% (2023) → 52.2% (2024) → 40.4% (2025)**. Scale is arriving with *worse* unit economics — Piotroski F8 = 0. Revenue +202% with gross margin -12pp is a bad-quality mix signal.
5. **Statistical significance failures (explicit).** (a) Earnings revision score rests on **1 analyst** and a **2030** period — do not use. (b) Sector ranks are **n=3**. (c) The 252-day price window available to me ends 2026-01-30, so momentum/Sharpe rest on data I cannot independently verify. (d) Negative-denominator multiples make value and EV/EBITDA arithmetic non-comparable across the group.
6. **Liquidity is adequate but reflexive.** Volumes routinely 20–70m shares/day with spike days >100m — fine for entry, but the 71% historical drawdown occurred on exactly this profile. Exit liquidity evaporates in the drawdown, not the rally.

**Bottom line:** the numbers support the story only in the terminal-year TAM sense. On every testable factor — value, quality, low-vol, momentum, realised alpha — IONQ screens in the bottom quintile. The only bullish quantitative evidence (revision upgrade) fails on sample size, and the headline Sharpe/Sortino are artifacts of positive skew that the max drawdown directly contradicts.
