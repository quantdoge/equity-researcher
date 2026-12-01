# Quant Analyst

- Symbol: BE
- Elapsed: 69.7s

---
# Bloom Energy (BE) — Quantitative Factor & Risk Report
**Data snapshot: 2026-11-30 close $192.42 | Sector: Industrials / Electrical Equipment & Parts**

---

## 1. Factor Scores

| Factor | Score | Sector Rank | Signal |
|---|---|---|---|
| **Value** | −2.0 (z), bottom decile | **4 of 4** (worst) | Strong Sell |
| **Momentum** | +2.0 (z), top decile | **1 of 4** (best) | Strong Buy (flagged) |
| **Quality** | −1.0 (z) | **4 of 4** (worst) | Sell |
| **Low Vol** | −2.0 (z) | **4 of 4** (worst) | Strong Sell |
| **Earnings Revision** | +0.3 (z) | 2 of 4 | Mild Buy (low confidence) |

**Value — worst in group by orders of magnitude.** P/E −520.05 (GAAP TTM EPS −$0.37), P/B **58.3x** (BVPS $3.30), EV/EBITDA **2,334x** (EV $46.8B / FY25 EBITDA $20.1M), P/FCF **808.9x** (FCF yield 0.12%). No dividend. Peers: ETN 31.6x P/E & 22.4x EV/EBITDA; VRT 55.1x / 35.0x; GEV 43.9x / 55.8x. BE is not on the same valuation manifold — it trades on 2030 estimates, not current cash flows.

**Momentum — top decile, but the tool output is unreliable.** Tool returned +0.34% for 12-1; the raw price series contradicts this materially. Measured from the 2025-11-28 close ($109.24) to the T−21 close (2026-10-29, $222.30): **+103.5%** (range +100%/+136% depending on anchor date). I use the raw-series figure and flag the tool discrepancy. **However**: last-21-day return is **−13.4%**, and price is **−34.9%** from the 2026-10-06 close high ($295.78). The momentum is decelerating hard at the point of measurement.

**Quality — weakest ROE, improving mechanically.** ROE −11.15%, ROA −2.01%, ROIC 1.92% (vs 1.08%, −10.58%, −18.65% prior years — genuine trend improvement). Gross profit/assets 0.134 (Novy-Marx), accruals −0.046 (**good** — cash exceeds earnings). Piotroski F-Score **4/9 (Weak)**: positive operating CF (yes), negative ROA, leverage rising, dilution flagged. Revenue +37.3% ($1,474M→$2,024M) and gross margin 27.5%→29.0%, but GAAP net loss widened to −$88.4M on SG&A +41% and $53.9M interest.

**Earnings Revision — the tool's +22.98% is an artifact.** It compared FY2030 consensus EPS ($13.54) to FY2029 ($11.01), i.e. a *cross-period* growth rate, not a same-period revision. Not a valid revision signal. Genuine proxies: FY27 $5.30 → FY28 $8.51 (+60%) → FY29 $11.01 (+29%) → FY30 $13.54 (+23%) — a **decelerating** growth curve. 20 recent price targets: median **$262**, mean $274.55, spread $176–$351 (2.0x dispersion = high disagreement), implied +36% vs spot. Revision breadth over 3 months mildly positive (~8 raises / 5 cuts), but October saw four simultaneous PT cuts. Forward P/E: 36.3x FY27, 22.6x FY28, 17.5x FY29, 14.2x FY30; EV/FY30 EBITDA 10.0x.

---

## 2. Price Statistics

| Metric | 252-day | 126-day | Note |
|---|---|---|---|
| Alpha (ann., vs SPY) | **+39.61%** | **−16.23%** | **t ≈ 0.42 (n.s.)** / t ≈ −0.13 (n.s.) |
| Beta vs SPY | **4.274** (t≈10.1) | 4.346 | Profile 5y beta 3.62 |
| R² | 0.352 | 0.400 | 65% idiosyncratic |
| Annualised return | +86.85% | −4.67% | |
| Annualised vol | 116.4% | 115.5% | 7.3x SPY vol |
| Sharpe | 0.746 | −0.04 | |
| Sortino | 1.321 | −0.07 | |
| Max drawdown | **−58.8%** | — | Measured Oct 6→Nov 20 close-to-close: **−51.8%** |

**Critical caveat:** despite a +39.6% headline alpha, the t-statistic is **0.42** — statistically indistinguishable from zero. With 116% annualised volatility, one year of daily data gives an alpha standard error of ~94%. Beta (t≈10.1) is the only robust estimate here. The alpha estimate also **flips sign** between windows (+39.6% → −16.2%), which is the signature of noise, not skill. Sample size is far too small for statistical significance.

---

## 3. Composite Quant Signal: **NEUTRAL** (composite z ≈ −0.46)

Weights (V 25%, Q 20%, M 25%, LV 15%, Rev 15%): (−0.50) + (−0.20) + (+0.50) + (−0.30) + (+0.05) = **−0.46**.

Three of five factors sit in the bottom of the sector and are offset almost entirely by a single momentum leg — a leg that is already reversing. This is a **valuation- and quality-constrained momentum trade**, not a diversified factor buy. Sector-relative ranks use ETN/VRT/GEV as the scored comparable set (n=3); the wider 50-name Industrials universe was not fully scored, so percentile claims are directional.

---

## 4. Key Quant Risk Flags

1. **Momentum reversal risk — elevated and already underway.** −13.4% over 21 days, −34.9% from the October close high, −51.8% peak-to-trough. 126-day alpha has turned negative while 252-day alpha is positive: classic roll-over.
2. **Factor crowding / cluster risk.** Correlation with VRT 0.643, GEV 0.633, ETN 0.617, SPY 0.59. BE is +104% on 12-1 momentum while **VRT −12.1%, GEV −11.1%, ETN −10.9%** over the identical window. Extreme intra-cluster dispersion inside a highly correlated "AI-power" complex — a crowded single-name positioning pattern that historically mean-reverts.
3. **Beta 4.27** — a 10% SPY drawdown implies ~43% downside mechanically. Max DD 58.8% is not a tail event for this name; it is the base case in a risk-off tape.
4. **Valuation has no cash-flow floor.** 808x P/FCF and 2,334x EV/EBITDA mean no downside anchor from multiples. GAAP EPS is negative; the entire equity story rests on 2029–2030 estimates, where growth is already decelerating (+60%→+29%→+23%).
5. **Estimate dispersion** is extreme ($176–$351 PTs; FY28 EPS range $4.10–$12.32). Dispersion of this width reliably predicts realized volatility, not returns.
6. **Data-integrity flags:** (a) momentum tool output (+0.34%) is inconsistent with raw prices — I overrode it; (b) revision tool compared mismatched fiscal years — signal rejected; (c) market cap inconsistency: profile $56.9B vs. 240.4M diluted shares × $192.42 = $46.3B. Valuation ratios below are computed on the $46.3B figure.
7. **Liquidity: not a flag.** ~13–15M shares/day (~$2.5B notional) — institutional-grade liquidity.

**Bottom line:** the momentum leg is real but late, the value and quality legs are bottom-quartile, and the +39.6% alpha does not survive a significance test. Neutral, with negative skew.
