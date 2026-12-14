# Quant Analyst

- Symbol: RIVN
- Elapsed: 35.1s

---
## RIVN (Rivian Automotive) — Quantitative Factor Report
Sector: Consumer Cyclical / Auto – Manufacturers | Price feed: $11.98 (see data-integrity flag) | Mkt cap ≈ $14.2B

**⚠️ Data integrity warning up front.** Three mutually inconsistent price references appeared in this run: the quote feed says $11.98 (which also reconciles to the stated P/B of 3.10 × BVPS $3.87 = $11.98), the profile implies ~$14.75, and the daily OHLCV series ends at **$19.71 on 2025-12-31**. This materially changes P/B (3.1x vs 5.1x) and EV/Sales (2.8x vs 4.5x). I report vendor figures at face value and flag sensitivity. Ranks below are qualitative quintiles, not z-scores — no cross-sectional distribution was computable.

### 1. Factor Scores
| Factor | Score | Sector Rank | Signal |
|---|---|---|---|
| Value | Unscoreable — P/E −3.9, EV/EBITDA −5.77, P/FCF −5.71 (all negative = no earnings/EBIT/FCF base); P/B 3.10 (5.13 at $19.71) | Bottom quintile (no earnings denominator; P/B highest in auto group ex-TSLA) | **Negative / not a value candidate** |
| Momentum | Vendor: **−18.0%** (12-1) → "negative." My recompute from daily series: **+29.0%** 12-1, +43.4% 6M, +34.3% 3M, +48.2% 12M | Mid-to-upper on my calc; bottom on vendor calc | **Neutral — unresolved conflict (47pp gap)** |
| Quality | ROE −79.4%, ROIC −31.9%, ROA −24.5%, GP/Assets 0.97% (first positive year), F-Score 4/9 "Weak" | Bottom quintile | **Strong negative** |
| Low Vol | Vol 62.1% ann., beta 1.74 (profile beta 1.61), max DD 48.7% | Worst quartile (vs TSLA 51.7% vol) | **Strong negative** |
| Earnings Revision | Vendor +210.4% "upgrade" — **methodologically invalid** | n/a | **Unreliable — see note** |

**Revision note (important):** the +210% "upgrade" compares the **FY2030** consensus of $0.531 (only **4 analysts**) against a prior figure of −$0.481 that matches the **FY2029** estimate. That is a fiscal-year mismatch, not a revision. The genuine consensus path is 2025E −2.69 → 2026E −2.12 → 2027E −1.89 → 2028E −1.35 → 2029E −0.48 → 2030E +0.53: losses narrowing toward breakeven **four years out**. Directionally constructive, but far beyond an investable revision horizon and built on 4–12 analyst samples. I assign this factor **zero weight**.

### 2. Price Statistics (252-day window vs SPY)
| Metric | Value |
|---|---|
| Alpha (annualised) | **−30.2%** (t ≈ **−0.55 — NOT statistically significant**) |
| Beta | **1.744** (2nd run: 1.735) |
| R² vs SPY | **0.2125** — only ~21% of variance is market-explained |
| Annualised vol | 62.1% (return series 61.8%) |
| Annualised return | −18.1% |
| Sharpe | **−0.293** |
| Sortino | **−0.418** (downside dev ≈ 43.4%, i.e. 70% of total vol) |
| Max drawdown | **−48.7%** |

Correlations: SPY **0.459**, TSLA **0.452**, TM **0.262**. RIVN's 0.46 market correlation against a 1.74 beta and R² of 0.21 confirms the return stream is dominated by **idiosyncratic, not systematic, risk** — beta is a poor hedge-ratio tool here. With ~55% residual vol, the alpha estimate carries a standard error larger than the alpha itself; no statistical claim of skill or anti-skill is defensible on one year of data.

### 3. Composite Quant Signal
**SELL (low conviction).** Score built as: Quality (strong neg) + Low Vol (strong neg) + Value (neg, disqualifying) + Revision (null) + Momentum (unresolved). Two of five factors are bottom-quintile and one is unscoreable; the only offsetting evidence is recent price action. Beta 1.74 with Sharpe −0.29 and Sortino −0.42 means the position has delivered *negative* risk-adjusted return while carrying ~1.7x market risk — the worst combination. Not a Strong Sell only because (a) the alpha is statistically insignificant and (b) the raw series shows a violent positive turn in late 2025 that the vendor factor score contradicts.

### 4. Key Quant Risk Flags
- **Momentum reversal risk (high).** On the OHLCV series, RIVN ran from $12.50 (2025-11-04) to $22.45 (2025-12-19) — **+80% in six weeks**, trading volume spiking to 197M shares on 2025-11-05. A stock at 62% annualised vol after an 80% six-week impulse is the classic short-term-reversal setup; the 12-1 factor deliberately excludes the last 21 days for exactly this reason.
- **Factor crowding / no factor support.** Low quality + high beta + negative value is the anti-factor profile. There is no valuation floor: with FY2025E revenue of $5.36B and market cap $14.2–23.4B, the stock trades at **2.8x–4.5x EV/Sales** while generating **negative EBITDA (−$2.11B FY2025E)**.
- **Balance-sheet/earnings-quality caveat.** Accruals ratio −19.3% is *favorable* by construction (operating CF −$779M vs net income −$3,646M → non-cash charges dominate), but F-Score of 4 with zero marks on positive ROA, positive operating CF, leverage, equity change, **and dilution** is a bright red flag — 9-point scale, 4 points, and the missing points are the ones that matter for a pre-profit manufacturer.
- **Liquidity is not the issue** (~$200M+ ADV); **estimate depth is** — 4 analysts on the long-dated years, and the near-year revisions likely absent from the signal entirely.
- **Peer-data quality.** TM returned P/E of **0.07** (should be ~7–10x) — that field is corrupt, so any sector-multiple comparison to Toyota is unusable. TSLA (P/E 323, EV/EBITDA 102, P/FCF 198) is not a valid multiple comp either; it trades on narrative, not earnings. RIVN's peer set has **no usable multiples anchor**.
- **Sample size.** One 252-day window, single benchmark, ~21% R². Alpha, Sharpe and Sortino are all **statistically indistinguishable from zero/noise**; treat as descriptive, not inferential.

**Bottom line for the memo:** the quantitative evidence supports avoiding or shorting RIVN on quality, volatility and risk-adjusted-return grounds, but the alpha is not significant and the momentum signal is internally contradictory across two vendor feeds. I would not size a position on this factor stack until the price-feed discrepancy is reconciled — that single unresolved input swings P/B by 65%.
