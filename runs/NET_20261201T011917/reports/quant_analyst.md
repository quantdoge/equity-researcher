# Quant Analyst

- Symbol: NET
- Elapsed: 49.5s

---
All data gathered. Here is the quantitative assessment.

---

# NET (Cloudflare, Inc.) — Quantitative Factor Report
**Sector:** Technology / Software–Infrastructure · **Price:** $331.48 · **Mkt Cap:** $115.6–118.8B · **Report date:** post-2026-11-06

**Peer comp set used for ranks (7 names, high-growth infra/security software):** NET, PLTR, PANW, CRWD, DDOG, ZS, SNOW. *Small-n caveat: a 7-name cross-section yields coarse rank resolution; treat "sector rank" as indicative, not statistically robust.*

## 1. Factor Scores Table

| Factor | Score | Sector Rank | Signal |
|--------|-------|-------------|--------|
| **Value** | 5 / 100 | **7 of 7** (0th pct) | Strongly negative |
| **Momentum (12-1)** | 30 / 100 | 6 of 7 | Weak / bifurcated |
| **Quality** | 30 / 100 | 6 of 7 | Negative |
| **Low Vol** | 40 / 100 | 4 of 6 (beta: 5 of 6) | Negative |
| **Earnings Revision** | 60 / 100 | n/a | Positive, but tool reading invalid — see §5 |

**Value — worst in comp set.** P/FCF 443.6x (peer range 49–206x; next worst PLTR 206x). EV/EBITDA 1,087x (peers 215–1,268x, median ~252x). P/B 79.2x on BVPS of $4.19. P/E −1,144x (GAAP-negative). FCF yield 0.23%. Forward multiples remain extreme: **245x FY26E non-GAAP EPS ($1.352), 179x FY27E ($1.848), 133x FY28E ($2.484)**; ~139x FY26E EV/EBITDA.

**Momentum — the critical divergence.** Trailing 12-1 momentum **+0.64%** (last place among positives; ZS +35.9%, CRWD +31.6%). But decomposed: 6-month (ex-last-21d) **−19.6%**, 3-month (ex-last-21d) **−13.5%**, while the **last ~21 trading days alone contributed roughly +60%** (126-day cumulative ≈ +30.7% vs the −19.6% through day −21). November price targets were posted at $245–274 versus $331.48 now. This is a sharp vertical reversal off a broken 6-month downtrend — the opposite of durable, broad-based momentum.

**Quality — weak on every accounting measure.** ROE −7.01%, ROA −1.69%, ROIC −4.16% (improving across 4 years: −9.1% → −8.4% → −6.2% → −4.2%, a genuine positive trend). Gross profit/assets 0.268 vs peers 0.167–0.414 (6th of 7). **Piotroski F-Score 4/9 (Weak)** — fails positive ROA, leverage, dilution, gross-margin improvement and asset-turnover improvement. One offset: accruals ratio **−0.117**, i.e., cash earnings exceed accounting earnings (positive quality for a loss-maker); F2 positive operating cash flow passes.

**Low Vol — high-beta, high-vol.** 71.2% annualized vol (vs PANW 57.1, CRWD 62.0, PLTR 63.8, DDOG 73.6, ZS 76.0). Beta 1.64–1.73 (2.01 on the 126-day window). Max drawdown 32.3% (252d) / 36.8% (504d) vs CRWD 25.1% and PANW 26.3%. No defensive characteristics whatsoever.

## 2. Price Statistics

| Metric | 504d (2yr) | 126d (~6mo) |
|---|---|---|
| Annualized return | 58.61% | 70.88% |
| Annualized volatility | 61.84% (62.28% in SR calc) | 67.92% |
| Beta vs SPY | 1.734 | 2.009 |
| Alpha (annualized) | **+34.74%** | +96.06% |
| R² vs SPY | **0.152** | 0.253 |
| Sharpe (rf = 0%) | 0.941 | 1.044 |
| Sortino (rf = 0%) | 1.334 | 2.013 |
| Max drawdown | 36.76% | 32.26% |

**Statistical significance — none of the headline alpha/Sharpe figures survive testing.** Low R² (0.15) means ~85% of NET's variance is unexplained by the market, so beta is the only well-estimated parameter (β = 1.73, SE ≈ 0.18, t ≈ 9.5). Annualized alpha of 34.7% on a 504-day window carries a standard error of roughly 40% annualized → **t ≈ 0.85, not distinguishable from zero**. The 126-day alpha (+96%, t ≈ 1.2) is likewise noise. Sharpe of 0.94 has SE ≈ 0.85 over 2 years (t ≈ 1.1). Separately, the 0% risk-free assumption inflates both ratios: at a ~4.5% rf, 504d Sharpe falls to ≈0.87 and 126d to ≈0.98. **The 126-day Sortino of 2.01 is almost entirely an artifact of the single +60% one-month move.**

## 3. Composite Quant Signal

Weights: Value 20% · Momentum 25% · Quality 25% · Low Vol 10% · Revision 20%.

`0.20(5) + 0.25(30) + 0.25(30) + 0.10(40) + 0.20(60) = ` **32 / 100**

### ❯ SELL (quant model)

Driven by worst-in-class valuation, negative-GAAP profitability, weak Piotroski, and high beta. The sole positive — recent upward estimate/PT revisions — is a 4-week-old surge that has already closed the gap to consensus target (median PT ~$337 vs $331.48 spot). This is a quality/valuation-driven Sell, not a timing call: the model sees no factor on which NET is cheap or statistically attractive.

## 4. Key Quant Risk Flags

1. **Momentum reversal risk (HIGH).** A +60% move in ~21 sessions after a −19.6% six-month decline. Short-term reversal is the single most robust anomaly in cross-sectional equity returns, and NET now sits above an already-elevated consensus target. The 12-1 factor gate deliberately excludes this window; the excluded window is the entire bull case.
2. **Factor crowding / co-movement (MODERATE).** Correlations with peers 0.48–0.58 (CRWD 0.58, SNOW 0.56, ZS 0.53, PANW 0.53, DDOG 0.52, PLTR 0.48). NET is not the crowded *leg* (the PANW–CRWD pair at 0.87 is), which limits idiosyncratic unwinding risk, but the name remains long-duration growth software — a single rate/duration shock compresses the multiple regardless of beta.
3. **Valuation-as-risk (HIGH).** 443x P/FCF and 245x forward non-GAAP EPS mean the discount rate, not the business, drives the price. Any deceleration from the embedded ~32–37% growth path (FY26E rev $2.965B → FY27E $3.914B; EPS +36.7%) de-rates the stock multiplicatively.
4. **Earnings-quality gap.** GAAP net loss alongside positive non-GAAP EPS ($0.914 FY25E) — the ~$318M non-GAAP net income estimate implies large stock-based-comp add-backs. Accruals are negative (favorable), but dilution is a confirmed weakness (F7 fails).
5. **Liquidity: NOT a concern.** ~$116B cap, no issue for position sizing; but implied vol ~71% makes options-based hedging expensive.

## 5. Data Gaps & Tool Integrity Issues

- **`calculate_earnings_revision_score` returned an invalid comparison.** It reported forward period **2030-12-31** EPS $4.68 vs "prior" $3.55 (+31.81%). The $3.55063 value is *exactly* the current FY2029 consensus in the estimates table — the tool compared two **different fiscal years**, i.e., it measured the FY29→FY30 growth rate, not a same-period revision over 3 months. The +31.81% "upgrade" is therefore **not a revision signal and must not be used as one**. I substituted price-target data: a wave of *raises* through Aug–Oct 2026 (Needham $280→380, Susquehanna $200→300, Oppenheimer $380→430, BTIG $382→413, Barclays $355→400, Bernstein $181→245) but a **mixed/tempering tape post-Q3** on 2026-11-06 (RBC cut to $350, Cantor cut to $310, Jefferies cut to $315; Piper raised to $337, Guggenheim raised to $190). PT dispersion is extreme: **$190 (Guggenheim) to $430 (Oppenheimer)** — a ~2.3x spread, signalling unusually low analyst conviction.
- **Thin analyst coverage on long-dated estimates:** FY28–FY30 EPS rests on only 5–8 analysts (vs 18–21 for FY26–FY27); FY28 low estimate is −$1.32 → wide uncertainty. Use FY26/FY27 as the reliable base.
- **Factor ranks are small-sample.** 6–7 name cross-section; a single peer re-rating moves ranks materially. Broad Technology-sector ranks (top-15 by cap) would place NET near the bottom on value and quality as well, but no full sector cross-section was computed.
- **`get_sector_peers` returned mega-caps (AAPL, NVDA, MSFT).** Those are not useful value comps for a 245x-forward-P/E name, so I substituted the direct high-growth infra/security set; MSFT/PANW/ORCL are the only true industry (Software–Infrastructure) matches in that list.
