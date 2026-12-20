# Quant Analyst

- Symbol: NKE
- Elapsed: 53.0s

---
## NKE — Quantitative Factor Report

**Data vintages disagree; reconciled below.** The ratio engine quotes NKE at **$31.75**, while the raw price feed ends **2026-06-30 at $40.16**. Multiples below are shown on both bases. Material for interpretation.

### 1. Factor Scores

| Factor | Score | Sector Rank | Signal |
|---|---|---|---|
| Value | P/E 15.1 (19.1 @ $40.16); EV/EBITDA 10.8 (13.6); P/FCF 21.6 (27.3); P/B 3.17 (4.01) | **3 of 4** | Neutral / mildly negative |
| Momentum | 12-1 = **−34.6%** (tool printed −6.27%, see flag) | **4 of 4** | Strong negative |
| Quality | ROE 20.9%, GP/A 0.518, accruals 0.0062; Piotroski **6/9** | **4 of 4** | Negative (deteriorating) |
| Low Vol | Vol 38.2%, beta 0.62, max DD 40.6% (47.2% close-to-close) | **2 of 4** | Mildly positive |
| Earnings Revision | +29.1% (FY2031 vs FY2030) — **invalid window** | n/a | Inconclusive |

Peer set = **LULU, DECK, TJX** (apparel/footwear + apparel retail, n=4). Ranks are ordinal on 4 names — **not statistically robust**; treat as directional only.

**Value:** NKE is 3rd of 4 on every sub-multiple — LULU (EV/EBITDA 3.94, P/FCF 11.7) and DECK (6.77, 10.1) are cheaper; TJX (19.3, 32.0) is richer. Absolute multiples look reasonable vs. NKE's own history, but the P/E is flattered by trough earnings: FY26 EPS $2.10 vs $3.73 in FY24. On a normalized ~$2.8 EPS, $40.16 = ~14x — genuinely not expensive.

**Quality:** degradation is the story. ROIC 22.6% → 23.9% → 15.3% → **14.7%** (FY23–FY26); ROE 36.2% → 39.5% → 24.4% → **20.9%**. Piotroski 6/9 fails on ROA improvement, accruals quality, and asset-turnover improvement. Revenue $51.4B (FY24) → $46.4B (FY26).

**Momentum:** genuinely bad. −40.6% over the 12 months to 6/30/26; −34.6% on standard 12-1.

**Earnings Revision — reject the signal.** The +29.08% "upgrade" compares **FY2031** ($2.94) against **FY2030** ($2.28) consensus — a 5-year-out pair with 12 analysts, not a 3-month revision for a near-term period. The estimate curve (FY27 $1.24, FY28 $1.22, FY29 $1.62, FY30 $2.28) describes a long-dated recovery, not near-term revision momentum. The one bullish datapoint: FY26 consensus was $1.50 vs **$2.10 delivered** — a large positive surprise, i.e., estimates were stale-low.

### 2. Price Statistics (252d, vs SPY)

| Metric | Value |
|---|---|
| Alpha (annualized) | **−66.7%** |
| Beta | 0.62 (1y daily) / 1.03 (profile, 5y) |
| R² | **0.075** |
| Sharpe | −1.46 |
| Sortino | −1.86 |
| Annualized return | −56.2% |
| Annualized vol | 38.2–38.5% |
| Max drawdown | −40.6% (engine) / **−47.2%** peak-to-trough closes (75.45 on 7/28/25 → 39.87 on 6/26/26) |

**Alpha is statistically hollow:** R² of 0.075 means only 7.5% of NKE's variance is explained by the market. The −66.7% alpha is an artifact of a low-beta, high-idiosyncratic-risk regression — the intercept is barely identified. Do not treat it as a precise estimate. Sortino (−1.86) worse than Sharpe (−1.46) confirms left-tail dominance: downside vol exceeds upside by a wide margin.

### 3. Composite Quant Signal: **SELL**

Bottom-half value on trough earnings, worst-in-class quality with a four-year ROIC collapse, deeply negative momentum, and negative risk-adjusted returns. The only supports are a 0.62 beta / 2-of-4 low-vol rank and a cheapening absolute multiple. Not a Strong Sell — beta is low, the dividend is real (~4.1% at $40.16), and earnings are cyclically depressed rather than structurally impaired.

### 4. Key Quant Risk Flags

- **⚠️ Price vintage conflict.** $31.75 (ratio engine) vs $40.16 (price feed, 6/30/26) = 21% gap. All volatility/Sharpe/alpha figures use the $31.75 series (which reconciles: −56.2%/38.5% = −1.46 Sharpe exactly); my momentum and drawdown figures use the raw OHLC feed. Resolve the quote date before sizing any position.
- **⚠️ Momentum tool unreliable.** `lookback_days=252` returned −6.27%, which reconciles to a ~1-month return (40.16/42.85−1 = −6.28%), not 12-1 momentum. Verifiable 12-1 from raw data is **−34.6%**. The reported signal was directionally right but understated magnitude ~5x.
- **⚠️ Earnings revision window invalid** (FY2031 vs FY2030). Do not carry the +29% into a thesis.
- **Alpha not significant** (R² 0.075). Beta is unstable across windows (0.62 vs 1.03).
- **Momentum reversal / falling-knife risk:** −47% drawdown with no positive momentum inflection; buying here is a mean-reversion bet, not a momentum trade.
- **Low liquidity is not a concern:** 73,000 employees, $47B cap, 15–35M shares/day. Volume spikes (117M on 6/27/25, 114M on 4/1/26) mark earnings/news shocks, not illiquidity.
- **Peer set of 4** makes all sector ranks ordinal and fragile — no quintile math is defensible on this sample.
