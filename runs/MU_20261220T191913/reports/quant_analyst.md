# Quant Analyst

- Symbol: MU
- Elapsed: 33.8s

---
# Micron Technology (MU) — Quantitative Factor Report

**Price $806.37 · Market cap ~$912B · BVPS $121.07 · P/B 6.66 · 1.143B diluted shares**
Peer set: NVDA, AVGO, TSM, AMD, SKHY (semiconductors). *TSM and SKHY valuation inputs are currency-corrupted (P/E 1.07 and 0.02 — ADR/KRW statements vs USD price) and are excluded from value ranking only.*

## 1. Factor Scores

| Factor | Score | Sector Rank | Signal |
|--------|-------|-------------|--------|
| Value | 85 / 100 | **1 of 4** valid | Strong — cheapest in group on every leg |
| Momentum | 25 / 100 | 3 of 6 | Negative — 12-1 return −29.35% |
| Quality | 92 / 100 | 2 of 6 | Strong — only name strong on all 3 legs |
| Low Vol | 8 / 100 | 5 of 5 | **Very weak — worst in peer set** |
| Earnings Revision | 30 / 100 (proxy) | n/a | Deteriorating — see caveat |

**Value** — P/E 10.85, EV/EBITDA 8.12, P/FCF 15.63 vs NVDA 28.8/23.6/35.8, AVGO 42.0/30.3/42.2, AMD 193.5/114.5/124.6. MU is cheapest on all three multiples by a wide margin. *Critical caveat: the denominator is peak-cycle EPS (see ROIC below), so this is the textbook memory "cheap for a reason" signature.*

**Momentum** — 12-1 return −29.35%, mid-pack of a uniformly negative group (SKHY −36.7, NVDA −33.2, TSM −17.6, AVGO −3.8, AMD −2.9). No positive-momentum name to rotate into; the whole complex is de-rating.

**Quality** — ROE 61.4%, ROIC **69.2%**, GP/assets **0.5488**, accruals **−0.024** (negative accruals = clean earnings). Piotroski **F-Score 8/9 (Strong)**, failing only F7 (share count increased — dilution). NVDA edges MU on ROE (76.3%) and GP/A (0.742) but fails accruals badly (+0.0839); MU is the only peer scoring well on all three quality legs.

**Low Vol** — 94.2% annualised vol and beta 3.33: worst vol and worst beta in the peer set (NVDA 59.5/2.54, AMD 82.1/3.31, AVGO 52.8/1.95, TSM 49.9/2.31). Max drawdown 51.0%. This factor is a hard negative.

**Earnings Revision — PROXY ONLY, NOT A VALID MEASURE.** The revision tool returned a null result (forward period 2031-09-03, EPS estimate 0.0 vs 191.84 prior → −100%), and the analyst-estimates endpoint is unavailable on this subscription. Treat that −100% as a data artifact, not a signal. Qualitative substitute from price targets: consensus median $1,100 (+36% implied) but the **trajectory is downward** — D.A. Davidson $3,000 → $2,100 in Oct; December brought cuts from RBC ($1,000), Stifel ($1,000), Mizuho ($1,100), Morgan Stanley ($1,000), plus **two downgrades** (Wells Fargo to Equal Weight on "peaking gross margin expectations"; Bernstein to Market Perform). Levels stay above spot, direction is negative.

## 2. Price Statistics

| Metric | 252-day | 504-day |
|---|---|---|
| Alpha (ann., vs SPY) | — | **+121.5%** |
| Beta vs SPY | 3.325 | 3.195 |
| R² | — | 0.331 |
| Sharpe | 1.444 | — |
| Sortino | 2.440 | — |
| Ann. return | 137.2% | — |
| Ann. vol | 95.0% | — |
| Max drawdown | 51.0% | — |

Sharpe 1.44 with 95% vol is a high-return/high-risk profile, not a smooth compounder. Sortino 2.44 (above Sharpe) means downside deviation is contained relative to total vol — but a 51% drawdown makes that cold comfort. **Beta discrepancy noted:** company profile reports 2.459 vs 3.20–3.33 computed; use the computed figure.

**Statistical significance — flag:** R² of 0.331 means two-thirds of MU's variance is idiosyncratic (DRAM/HBM pricing, not the market), so the 121% alpha is estimated with very wide error bars on only ~24 monthly observations. The t-stat is on the order of 1.5–2.2 depending on annualisation convention — **marginal at best, and not reliable for a 3.3-beta cyclical over a 2-year window.** Do not capitalise this alpha.

## 3. Composite Quant Signal: **NEUTRAL** (composite 55.8)

Weights: Value 25 / Momentum 25 / Quality 25 / Revision 15 / Low-Vol 10.

Quality (92) and value (85) are genuinely best-in-class, but **both are largely the same cyclical fact viewed twice**: FY26 ROIC of 69.2% versus 14.1% (FY25), 2.2% (FY24) and −9.9% (FY23) shows earnings are at an extreme cycle peak. Cheap multiples on peak earnings are a mean-reversion signal, not a value signal. Momentum (−29%) and the deterioration in analyst posture argue the market is already discounting the roll-over, and worst-in-class risk characteristics remove the risk-adjusted case for owning it into that transition.

## 4. Key Quant Risk Flags

1. **Peak-cycle earnings illusion (highest severity).** P/E 10.85 and EV/EBITDA 8.12 rest on ROIC of 69.2% — 5× the prior year and a sign-flip from FY23. If EPS normalises toward the FY24–25 run-rate, the "cheap" multiple re-rates to expensive on normalized earnings. Normalized-EV/EBITDA is the metric to underwrite, not trailing.
2. **Momentum reversal risk — active, not hypothetical.** −29.35% 12-1, and the tape has broken further: ~$1,097 in early Oct → $806 now. Price is in a confirmed downtrend below the level of most December target revisions. Negative momentum plus peak margins is the classic memory fade setup.
3. **Low-vol factor is disqualifying for risk-budgeted mandates.** 94% vol, beta 3.33, 51% drawdown. A 10% position behaves like 33% market exposure.
4. **Revision momentum decaying.** Targets cut from $2,100–3,000 to $1,000–1,150 and two sell-side downgrades in December, both citing margin peaking. Consensus remains above spot, but consensus lags price.
5. **Factor crowding.** MU is a consensus AI/HBM memory proxy; its 67% idiosyncratic variance is correlated with the same AI-capex narrative as NVDA — diversification benefit within a semis sleeve is minimal.
6. **Dilution.** Piotroski F7 = 0; share count rose. Only quality blemish, but persistent.
7. **Data integrity.** TSM/SKHY value scores unusable (currency); earnings-revision factor unavailable (tool returned a 2031 forward period with a zero estimate, and the estimates endpoint is blocked). Revision score is a price-target proxy and carries materially lower confidence than the other four factors.

**Bottom line:** 2 of 5 factors strongly positive, 2 strongly negative, 1 unmeasurable. That is a Neutral, and the tie breaks toward caution because the positive factors (value, quality) are both cycle-peak artifacts while the negative ones (momentum, vol) are contemporaneous and observable. A confirmed turn in DRAM contract pricing would invalidate the fade thesis; absent that, no quant case for adding.
