# Quant Analyst

- Symbol: AKAM
- Elapsed: 71.9s

---
## AKAM — Quantitative Factor Report

**⚠️ Data-integrity gate (read first).** The price-return feed is internally inconsistent and I have down-weighted every statistic derived from it:
- Annualised vol **67.0%** (252d) / 60.9% (126d) / 56.3% (504d) vs. company-profile **beta 0.664**. A $15.7B large-cap infrastructure-software name does not carry 67% vol.
- Max drawdown **51.69% identical** on both the 252d and 504d windows — a 2-year drawdown exactly equal to the 1-year drawdown is a splice artifact.
- Sharpe tool reports **+30.9% annualised return** while momentum is negative at *every* lookback (−13.2% 63d, −27.2% 126d, −28.0% 252d). Those cannot coexist without an ~80% 21-day spike, which price-target records (prices of $77.84–$92.72 in Oct–Nov 2026) contradict.
- Multiples use **$108.82**, but PT records and news place AKAM at **$77–$94** during Oct–Dec 2026. Multiples are likely overstated ~15% (see footnote).

### 1. Factor Scores

| Factor | Score | Sector Rank | Signal |
|---|---|---|---|
| Value | P/E 35.45 · P/B 3.21 · EV/EBITDA 16.19 · P/FCF 22.88 | **2 of 4** | **Neutral/Positive** — cheapest in comp set on EV/EBITDA & FCF (vs FFIV 22.5/26.3, CSCO 22.5/34.2), but *most expensive on earnings* (35.5 vs 31.6, 32.9) |
| Momentum | −27.97% (12-1) · −27.2% (6-1) · −13.2% (3-1) | **4 of 4** | **Strong Negative** — worst of AKAM/FFIV(−22.0)/NET(−14.2)/CSCO(−14.5); negative at all three horizons = persistent downtrend, not noise |
| Quality | ROE 9.08% · ROIC 4.77% · GP/A 0.216 · accruals −0.093 · F-score 5/9 | **3 of 4** | **Negative** — ROIC has fallen monotonically 8.98%→6.98%→5.61%→**4.77%** (2022-25); below cost of capital. Only accruals are strong (cash earnings > net income) |
| Low Vol | Reported beta 0.664; computed 1.52 (252d)/1.28 (504d) — **conflicted** | **1–2 of 4** (low conf.) | **Positive but unverified** — profile beta genuinely low; price-feed beta is not credible |
| Earnings Revision | Tool: +19.11% "upgrade" — **invalid** | **4 of 4** | **Strong Negative** — see below |

**Earnings revision score is a data artifact and I am overriding it.** The tool compared FY**2030** EPS ($14.99, *4 analysts*) against FY**2029** ($12.585) — two different fiscal years, not one forward period 3 months apart. The +19.1% is just the FY30/FY29 growth rate. The real revision evidence is unanimous and negative: **6 of 8 recent price targets were cut** in a 3-week window (Piper $158→$120, UBS $148→$100→$90, MS $149, RBC $85, FBN $120), and FY26 EPS guidance came in **below consensus** at the Q4 print despite the beat. FY2028 consensus dispersion is 5.18–13.13 (2.5× range on 10 analysts) — estimates are not usable beyond FY2027.

### 2. Price Statistics *(all flagged unreliable — do not size positions on these)*

| Metric | 252d | 504d |
|---|---|---|
| Alpha (ann., vs SPY) | +18.52% | +17.68% |
| Beta | 1.527 | 1.284 |
| R² | 0.135 | 0.101 |
| Sharpe | 0.455 | — |
| Sortino | 0.743 | — |
| Max drawdown | 51.69% | 51.69% (identical → artifact) |

**The alpha is statistically indistinguishable from zero.** With R²≈0.13, residual vol ≈63%, monthly residual σ ≈18.2% → SE on monthly alpha ≈5.25%, monthly alpha ≈1.54% → **t ≈ 0.29**. R² of 0.10–0.13 means ~90% of AKAM's variance is idiosyncratic; it is a poor market hedge and a poor beta expression either way. Sortino (0.743) > Sharpe (0.455) is the one internally coherent relationship — upside/downside vol ratio ≈1.6 — but both inherit the corrupted return series.

### 3. Composite Quant Signal: **SELL** (moderate conviction)

Three of five factors are negative (momentum, quality, revisions), and the two positives are qualified: value is cheap only on cash-flow metrics while earnings multiples are the *highest* in the comp set, and low-vol rests on an unverified beta. The defining quantitative fact is **ROIC of 4.77% against a ~8–9% cost of capital** — AKAM has destroyed economic value on the edge-compute capex build for four consecutive years. That is precisely the profile where a cheap EV/EBITDA becomes a value trap: earnings are depressed by D&A, so the multiple looks low while the capital that generated it earns sub-WACC returns. Not a Strong Sell only because FCF conversion is genuinely good and the group-wide momentum weakness (−14% to −28% across all four peers) means part of the drawdown is factor/beta, not idiosyncratic.

*Multiple sensitivity:* if the true price is ~$93.56 rather than $108.82, P/E ≈30.5, EV/EBITDA ≈14.5, P/FCF ≈19.7 — value factor improves to a clear **Positive** and rank 1 of 4, but the quality and revision conclusions are unchanged and remain the binding constraints.

### 4. Key Quant Risk Flags

1. **Data integrity (highest priority)** — vol, beta, alpha, Sharpe, Sortino and max drawdown from this feed are unusable. Beta estimates of 0.66 / 1.28 / 1.52 span a 2.3× range across sources; any risk model built on this series is mis-specified.
2. **Momentum reversal / trend persistence** — negative at 3, 6 and 12 months with the worst reading in the comp set. However, all four peers are down 14–28%, so a large share is sector factor exposure, not stock-specific deterioration. Shorting on this alone is crowded-factor risk.
3. **Value trap risk** — P/E 35.45 while EV/EBITDA is 16.2; the gap is D&A intensity from network capex. Persistent capex intensity erodes FCF yield and invalidates the cheap-EV/EBITDA case.
4. **Capital-allocation / ROIC decay** — four straight years of declining ROIC and ROE (12.0%→9.1%), F-score failing on ROA improvement, leverage, gross margin and asset turnover. No inflection in the data.
5. **Estimate dispersion** — FY28 EPS range 5.18–13.13; FY29–FY30 covered by 4 analysts only. Long-range "growth" of EPS doubling by 2030 is not an investable signal.
6. **Liquidity** — no concern: $15.7B market cap, ~147M diluted shares.
7. **Sample-size caveat** — sector ranks are computed against a 4-name hand-selected comp set (FFIV, NET, CSCO + AKAM). The tool's "sector peers" list returned mega-caps (AAPL, NVDA, MSFT) that are not economic comparables, so true sector-quintile placement cannot be established from this data.
