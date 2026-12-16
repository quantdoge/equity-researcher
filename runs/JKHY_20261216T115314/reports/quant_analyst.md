# Quant Analyst

- Symbol: JKHY
- Elapsed: 27.8s

---
## JKHY — Quantitative Factor & Risk Report

**Sector classification note:** the peer feed returned mega-cap semiconductors/hardware (AAPL, MSFT, NVDA, AVGO) as "sector peers" — not valid comparables for a bank/credit-union core processor. I substituted a purpose-built fintech-processing peer set (FIS, FI, QTWO, PAYS). Usable peer count is **n=3** (FI lacked price history and its valuation multiples were null) — cross-sectional ranks below are **not statistically meaningful** and should be read as directional only.

### 1. Factor Scores Table

| Factor | Score (0–100) | Sector Rank | Signal |
|--------|---------------|-------------|--------|
| Value | 55 | 2 of 4 | Neutral |
| Momentum | 22 | 2 of 4* | Negative |
| Quality | 92 | 1 of 4 | **Strong Positive** |
| Low Vol | 50 | n/a | Neutral |
| Earnings Revision | 45 (adj.) | n/a | Neutral / unverifiable |

**Value** — P/E 20.78, P/B 5.09, EV/EBITDA 12.78, P/FCF 15.04, div yield 1.68%. Cheapest on P/E of the four (FIS 30.7, QTWO 71.3, PAYS 100.4); second-cheapest on EV/EBITDA (FIS 8.5) and P/FCF (FIS 4.3). Relative — not absolute — cheapness. P/B of 5.1 is rich, so the value case rests entirely on earnings/FCF, not assets.

**Quality (the standout)** — ROE 24.5%, ROIC 28.98%, gross profit/assets 0.342, accruals ratio **−0.082**. ROIC has risen four consecutive years: 22.97 → 24.13 → 26.69 → 28.98%. CFO/NI = 1.52x (761.96 / 502.78), and accruals have been negative in all four years — clean, cash-backed earnings. Piotroski F-Score 7/9. JKHY's ROE is 1.6x the next-best peer (PAYS 15.6%); FIS (2.75%) and QTWO (7.86%) are not comparably profitable.

**Momentum — flagged for data inconsistency.** The tool reports +8.01%; I could not reproduce this. Computed directly from the retrieved price series, 12-1 momentum (2024-09-27 close 170.44 → 2025-09-02 close 157.20) = **−7.77%**. Full 12-month return 174.04 → 143.56 = **−17.5%**. Price is **−24.1%** from the 52-week high of 191.04 (2025-03-10) and made a new 52-week low on 2025-10-01. I weight the reproducible negative reading over the tool output.

**Earnings Revision — the +10.28% "upgrade" is a methodological artifact.** The tool compared current FY2029 EPS (8.99309) against the FY2028 estimate (8.15475) — **two different forward periods**, not a same-period revision. The +10.28% is simply the implied FY28→FY29 growth rate, not an estimate increase. Genuine revision momentum is **unverifiable** here. The estimate ladder (FY26 6.84 → FY27 7.49 → FY28 8.15 → FY29 8.99) implies a steady ~9–10% EPS CAGR — healthy, but no evidence of upward acceleration. Analyst coverage is thin (8–13 estimates).

### 2. Price Statistics

| Metric | Value | Comment |
|---|---|---|
| Alpha (ann., vs SPY) | −13.92% | Beta-adjusted; economically significant underperformance |
| Beta (1Y regression) | −0.081 | R² = **0.0015** — statistically meaningless |
| R² | 0.0015 | Only 0.15% of JKHY variance explained by SPY |
| Sharpe (1Y) | −0.262 | Tool alt: −0.413; two calcs disagree, see below |
| Sortino (1Y) | −0.379 | Downside dev > total vol ⇒ left-skewed returns |
| Annualised vol | 34.6–35.1% | Implausibly high; see flag |
| Annualised return (tool) | −9.2% | Actual 1Y price change: −17.5% |
| Max drawdown | 27.75% | Peak 191.04 → trough 142.92 = −25.2% on my series |

**Peer/market correlations (252d):** JKHY–QTWO **0.605** (the only genuine peer linkage), JKHY–FIS 0.222, JKHY–PAYS 0.127, **JKHY–SPY −0.038**. Over the trailing year JKHY traded essentially independently of the market — consistent with an idiosyncratic de-rating (multiple compression) rather than beta-driven drawdown.

### 3. Composite Quant Signal: **NEUTRAL**

Quality is top-tier and verifiable; value is reasonable relative to a rich peer group. But momentum is negative on both the reproducible and reported measures, price sits at a 52-week low after a −24% drawdown, and the sole "bullish" factor (revisions) doesn't survive scrutiny. Quality + value without momentum is the classic value-trap configuration — but F-score 7, rising ROIC, negative accruals, and 1.5x cash conversion argue this is a durable compounder de-rating, not a deteriorating business. Not enough confirmation to buy the falling knife; too much quality to sell.

### 4. Key Quant Risk Flags

1. **Momentum reversal risk — acute.** New 52-week low, −24.1% off high, below all major moving averages. Negative 12-1 momentum has historically persisted over 1–6 month horizons.
2. **Factor crowding: negative, not crowded.** JKHY–SPY correlation of −0.04 means it offers genuine diversification, but also that it won't be rescued by market beta if the de-rating continues.
3. **Data integrity — three separate issues, all listed above.** (a) Momentum tool +8.01% vs reproducible −7.77%; (b) beta of −0.081 with R²=0.0015 contradicts the profile's 5Y beta of 0.497 — **use 0.497 in any risk model**, the 1Y estimate is noise; (c) revision score compares mismatched fiscal years. Also note the financial statements are stamped FY-end 2026-06-30 while the price history ends 2025-10-01 — the fundamentals and price series are not contemporaneous.
4. **Realized vol (34.6%) looks overstated** — hand-sampling the daily series implies low-20s annualised. Vol, Sharpe, and Sortino are all window-sensitive and the two Sharpe calculations returned −0.413 vs −0.262. Treat risk ratios as indicative only.
5. **Small-sample warnings:** sector rank n=3; revision estimate n=8 analysts; all cross-sectional conclusions are directional, not statistically testable.

**Liquidity:** ~0.5–1.0M shares/day, ~$10.1B market cap — no liquidity constraint.
