# Quant Analyst

- Symbol: NVDA
- Elapsed: 44.9s

---
# NVIDIA Corporation (NVDA) — Quantitative Factor Report

**Price $138.81 | Market cap ~$3.35T | Sector: Technology / Semiconductors | Data as of FY2026 (period end 2026-01-25)**

---

## 1. Factor Scores Table

| Factor | Score | Sector Rank | Signal |
|--------|-------|-------------|--------|
| **Value** | ~40th pct (mid) | **3 of 4** valid semi peers (behind MU, TSM; ahead AVGO, AMD); 10/25 universe | **Neutral** |
| **Momentum** | 1 / 5 | **4 of 4** — worst of peer set | **Strongly Bearish** |
| **Quality** | 4 / 5 | **1 of 4** on ROE (76.3%); 4/25 universe | **Positive (level) / cautionary (trend)** |
| **Low Vol** | 1 / 5 | 2 of 4 on beta (best of a bad set); bottom decile universe | **Strongly Bearish** |
| **Earnings Revision** | N/A — *signal invalid* | — | **Inconclusive (data artifact)** |

**Underlying factor inputs and peer comparison:**

| Metric | NVDA | AMD | AVGO | MU | TSM |
|---|---|---|---|---|---|
| P/E | 28.3 | 170.2 | 66.5 | **9.8** | *1.1 (corrupt)* |
| EV/EBITDA | 23.2 | 100.6 | 45.8 | **7.3** | *−0.1 (corrupt)* |
| P/FCF | 35.2 | 109.6 | 57.2 | **14.1** | *1.9 (corrupt)* |
| ROE % | **76.3** | 6.9 | 28.5 | 61.4 | 31.5 |
| GP/Assets | **0.742** | 0.223 | 0.253 | 0.549 | 0.288 |
| Accruals | **0.084 (warn)** | −0.044 | −0.026 | −0.024 | −0.073 |
| 12-1 Momentum % | −13.3 | −15.9 | −17.9 | −30.0 | −15.3 |
| Ann. Vol % | 57.2 | 80.2 | 51.6 | 92.9 | — |
| Beta vs SPY | 2.48 | 3.39 | 2.05 | 3.57 | — |

*TSM value multiples are unusable — an apparent TWD/USD currency mismatch produces a P/E of 1.08 and negative EV/EBITDA. Excluded from value ranking. This gaps one peer from the comparison.*

**Reading the factors:** NVDA has the *highest* gross-profit-to-assets (0.742 vs peer range 0.223–0.549) and highest ROE — a genuinely exceptional quality profile, not a leverage illusion (ROIC 77.3%, ROA 58.1%). The single highest-quality asset in the semiconductor peer set by a wide margin. But it pays up: 28x earnings and 35x free cash flow. Cheaper on *forward* numbers (see below), which is the entire bull case.

---

## 2. Price Statistics

| Metric | 1-Year (252d) | 2-Year (504d) |
|---|---|---|
| Annualised return | **−20.63%** | +2.10% |
| Alpha (annualised) | **−44.56%** | **−27.98%** |
| Beta vs SPY | 2.497 | 2.309 |
| R² | 0.494 | 0.459 |
| Sharpe ratio | **−0.358** | +0.044 |
| Sortino ratio | **−0.613** | +0.072 |
| Annualised volatility | 57.68% | 47.70% |
| Max drawdown | **−47.53%** | — |

**Correlation matrix (252d):** SPY 0.699 · TSM 0.716 · MU 0.541 · AMD 0.475 · AVGO 0.453

**Interpretation:** A beta of ~2.4–2.5 with **negative alpha** is the most damning combination in the data set. Over the trailing year NVDA delivered roughly 2.5x the market's downside without participating in its upside — the −44.6% alpha is the residual after paying for that beta. Only 49% of variance is market-explained, so there *is* a large idiosyncratic component (~51% unexplained), but over this window it has been pure negative idiosyncratic risk.

Sortino (−0.613) is materially worse than Sharpe (−0.358), meaning returns are concentrated in downside periods — bad-tail participation, not symmetric volatility. The 2-year figures (+0.044 Sharpe, +2.1% return) show the stock has round-tripped to roughly flat; all of the damage is recent. Max drawdown of −47.5% is roughly twice the market's.

---

## 3. Composite Quant Signal: **NEUTRAL (with negative bias)**

Component scores averaged: Value 3, Momentum 1, Quality 4, Low Vol 1 → **2.25 / 5**.

This is a stock where the two halves of the model disagree violently, and I weight the disagreement honestly rather than netting it away:

- **The bull side (quality + forward value) is real.** Top-quartile ROE and the best gross-profitability in the peer set, at 14.4x FY2027E EPS ($9.63) and 8.4x FY2028E ($16.55). A 28x trailing multiple on a 71%-gross-margin franchise is not obviously expensive.
- **The bear side (price behaviour) is also real.** Negative and *accelerating* negative momentum (−13.3% 12-1, −21.3% 6-1), negative alpha, bottom-decile volatility, and a 47.5% peak-to-trough drawdown. Every one of NVDA's four semiconductor peers is also in negative momentum (−15% to −30%). This is a **sector-wide de-rating of the AI complex, not an NVDA-specific problem** — which is exactly why I stop short of Sell: the momentum signal is contaminated by a common factor.

I will not upgrade to Buy on quality alone while momentum, alpha, and the low-vol screen all sit at the bottom of their distributions. Falling knives that look cheap on trailing quality are the market's most expensive mistake. **Neutral.**

---

## 4. Key Quant Risk Flags

1. **Momentum reversal risk — HIGH and escalating.** 12-1 momentum −13.3%; 6-1 momentum −21.3%. The shorter window is materially worse, meaning the trend is deteriorating, not basing. Momentum factors exhibit persistence; this is the adverse kind.

2. **Accruals deterioration — the most under-appreciated flag.** Accruals ratio has risen 0.025 → 0.079 → **0.084** across FY2024–FY2026. Net income ($120.1B) exceeds operating cash flow ($102.7B) by **$17.3B** — the widest gap in the data. The tool's own quality flag reads *"low"* despite a 76% ROE for exactly this reason. Earnings are outrunning cash generation. Combined with gross margin compression (75.0% FY25 → 71.1% FY26, −390bps) and Piotroski components scoring 0 on *both* gross-margin improvement and asset-turnover improvement, this is the signature of a business at peak cyclical margin. **Piotroski F-Score 5/9 (moderate)** — fails on ROA improvement, accruals quality, margin trend, and turnover.

3. **The earnings revision signal is invalid — do not use it.** The tool reports **+7.42% upgrade, comparing $27.00 vs $25.13 prior**. Those are *different fiscal years*: $25.13425 is precisely the FY2030 consensus and $27.00 is the FY2031 consensus. This is a **growth artifact, not revision momentum**. No same-period revision data is available in this dataset. I am scoring it N/A rather than inheriting a false bullish signal — this number, if taken at face value, would have pushed the composite to Buy on pure noise.

4. **Growth deceleration is priced, and estimate confidence collapses out the curve.** Consensus EPS: FY2027 $9.63 → FY2028 $16.55 (+72%) → FY2029 $21.72 (+31%) → FY2030 $25.13 (+16%) → FY2031 $27.00 (+7.4%). Analyst coverage decays from 35 (FY2028) to **11 (FY2031)**, and FY2031 dispersion is ±20% ($19.75–$30.48). Long-dated estimates are thin and low-confidence; the forward "cheapness" rests on these.

5. **Factor crowding / sector correlation.** NVDA–TSM correlation of 0.716 is its highest peer linkage, and NVDA–SPY at 0.699 makes it a de facto levered index bet. With all four semiconductor peers in negative momentum simultaneously, this is a crowded, common-factor trade — diversification benefit within the complex is poor.

6. **Beta and drawdown risk.** Beta 2.48, vol 57.2%, max DD −47.5%. Size positions on risk contribution, not notional.

7. **Analyst targets are stale and should not be read as a quant input.** Median target ~$230 (range $170–$350) versus price $138.81, but these were posted at $152.86–$165.05 and the stock has since fallen a further 11–16% below the post levels. Buys dominate the ratings distribution (Rosenblatt, Raymond James, Wedbush, BMO, JPMorgan), which is a *sentiment* signal, not an estimate-revision signal — and note UBS, Piper Sandler, HSBC and Melius have been trimming targets or holding at Hold.

8. **Statistical caveats.** The cross-sectional universe is only **25 symbols** — percentile ranks are directional, not significant. R² of 0.494 means nearly half of NVDA's variance is unexplained by the market model, so the alpha estimate carries wide error bars; treat −44.6% as "significantly negative" rather than a precise figure. Single-window momentum and vol estimates on a 57%-vol name have wide confidence intervals.

---

**Bottom line:** NVDA is the highest-quality business in its peer group trading at a mid-pack multiple with a forward P/E in the mid-teens — and the market is refusing to pay for it. Negative alpha, accelerating negative momentum, bottom-decile low-vol scores, and deteriorating accruals all argue the de-rating is not finished. Quality earns it a Neutral rather than a Sell; momentum and cash-conversion prevent a Buy. **Watch the accruals and gross-margin lines — those are the leading indicators that will resolve this.**
