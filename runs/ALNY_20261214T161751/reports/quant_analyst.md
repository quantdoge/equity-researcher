# Quant Analyst

- Symbol: ALNY
- Elapsed: 48.1s

---
# ALNY — Quantitative Factor Analysis

**Alnylam Pharmaceuticals** | Healthcare / Biotechnology | Price $171.11 | Mkt cap $22.9B | EV $21.3B
Peer set (n=5, biotech): ALNY, VRTX, BMRN, SRPT, IONS. *Note: cross-sectional ranks are against this 5-name set, not the full sector — sample is small, so treat quintile ranks as indicative.*

---

## 1. Factor Scores Table

| Factor | Score (−2…+2) | Key Raw Inputs | Peer Rank (of 5) | Signal |
|---|---|---|---|---|
| **Value** | **−1.0** | P/E **72.9**, EV/EBITDA **33.7**, P/FCF **49.2**, P/B **29.0** | 3/5* | **Negative — expensive** |
| **Momentum** | **−1.5** | 12‑1m return **−37.6%** (1y total return −64.3%) | **4/5** | **Strong Negative** |
| **Quality** | **+1.0** (raw +1.5, haircut) | ROE 39.8%†, GP/Assets 0.61, Accruals −0.042, ROIC 24.3%, F‑Score 7/9 | **1/5** | **Positive** |
| **Low Vol** | **−1.0** | Ann. vol **60.1%**, Beta 0.675, Max DD **57.6%** | n/a | **Negative** |
| **Earnings Revision** | **+0.5** | FY2030 EPS est. +23.3% (13.88 vs 11.26, 90d) | n/a | **Positive, low confidence** |

*\*On a like-for-like basis ALNY is the single most expensive *profitable* name in the peer set (highest P/E, P/FCF and P/B); it only ranks 3/5 because SRPT and IONS are loss-making (negative multiples, not "cheap").*
*†ROE is mechanically inflated — see risk flag #3.*

**Value detail (peer comparison, profitable names):** BMRN 38.1x P/E / 22.0x EV‑EBITDA / 18.7x P/FCF; VRTX 34.7 / 30.3 / 42.9; **ALNY 72.9 / 33.7 / 49.2**. ALNY trades at a ~50% P/E premium to the next most expensive profitable peer with no FCF-yield cushion.

**Quality detail:** ALNY leads the peer set on all three inputs — ROE (39.8% vs VRTX 21.2%, BMRN 5.7%, SRPT −62.6%, IONS −77.9%), gross-profit/assets (0.61 vs 0.40 VRTX, 0.33 BMRN), and accruals are negative (−0.042 = earnings backed by cash, high quality). ROIC turned positive for the first time in the series: +24.3% (2025) vs −13.0% (2024), −26.0% (2023), −67.6% (2022) — genuine profitability inflection. Piotroski F‑Score 7/9 (moderate-strong; misses on no-dilution and gross-margin improvement).

**Momentum detail:** VRTX −3.5%, BMRN −13.9%, SRPT −30.1%, **ALNY −37.6%**, IONS −50.0%. ALNY is bottom-quartile, in a sustained downtrend — price ~$171 vs ~$456 as recently as late‑2025.

**Revision detail:** Forward estimate rose 23.3% over 3 months — but the "forward period" quoted is **FY2030, covered by only 6 analysts**, and the annual estimate series is lumpy (FY25 $2.46 → FY26 $20.26 → FY27 $8.56), suggesting one-off items. Confidence is materially lower than the headline implies.

---

## 2. Price Statistics (252-day / 1-year window vs SPY)

| Metric | Value | Read |
|---|---|---|
| Annualised return | **−64.34%** | Severe |
| Annualised volatility | **60.1%** | ~99th percentile vs large caps |
| Beta (1y regression) | **0.679** | Low market sensitivity |
| Beta (long-run, FMP) | 0.269 | Large discrepancy → unstable beta |
| **Alpha (annualised)** | **−68.99%** | Deeply negative (unreliable — see R²) |
| **R‑squared** | **0.034** | Only 3.4% of returns market-explained |
| **Sharpe** | **−1.055** | Poor risk-adjusted return |
| **Sortino** | **−1.035** | Negative (downside barely > total vol) |
| **Max drawdown** | **−57.63%** | Catastrophic peak-to-trough |

The 3.4% R² is the critical statistic: ALNY's price action is ~97% idiosyncratic. The −69% "alpha" is therefore a noisy estimate of company-specific repricing, **not** a reliable measure of manager skill/capability — but the negative Sharpe/Sortino and 58% drawdown are robust and unambiguous.

---

## 3. Composite Quant Signal

Aggregate of factor scores: (−1.0 −1.5 +1.0 −1.0 +0.5) / 5 = **−0.4**

### **NEUTRAL — negative tilt** (borderline Sell)

This is a textbook **"improving fundamentals, broken stock"** divergence:
- **Bears (weight):** bottom-quartile momentum (−37.6%), deeply negative Sharpe/Sortino/alpha, 60% vol, 58% drawdown, and the richest valuation among profitable biotech peers (72.9x P/E, 49.2x P/FCF). No valuation or momentum support.
- **Bulls (offset):** best-in-peer-set quality (ROIC +24.3%, negative accruals, GP/assets 0.61, F‑Score 7/9), positive long-dated estimate revisions, and sell-side targets of $225–$350 vs the $171 spot (30–100% implied upside).

Quality and revision keep this out of outright Sell, but price, value and volatility factors are uniformly negative — the numbers do not yet confirm a bottom. **Signal would move to Sell on any further momentum deterioration (e.g., 3-month return < −15%) or a negative near-term (FY26/27) revision flip.**

---

## 4. Key Quant Risk Flags

1. **Falling-knife momentum risk (high):** −37.6% 12‑1m, −64% 1y, −58% max drawdown, no sign of mean reversion. Bottom-quartile of peer group. Catching this before momentum stabilizes is a bet against the strongest empirical factor in the model.
2. **Idiosyncratic / low-R² risk (high):** R² = 0.034 means the stock is not a market-exposure instrument; alpha/beta estimates are statistically fragile. Beta instability (0.269 long-run vs 0.679 trailing) makes hedging/sizing unreliable.
3. **ROE inflation — quality score overstated (high):** ROE 39.8% sits on **book value of only $5.86/share (P/B 28.99)** — a near-zero equity base. Prior three years' ROE reads −415%, +200%, +715% are pure accounting artifacts. The quality factor's ROE input should be heavily discounted; the durable signals are GP/assets and accruals, not ROE.
4. **Valuation / factor-crowding risk (medium-high):** richest multiples among profitable peers with zero FCF cushion (49x P/FCF, no dividend). If the growth narrative cracks further, this is crowded "expensive quality" positioning with amplified downside.
5. **Revision-signal reliability (medium):** the +23.3% "upgrade" is anchored on FY2030 with **6 analysts** and lumpy estimates — thin and long-dated. It also **conflicts with observed price-target cuts** (JPMorgan→$254, UBS→$329, BMO→$290, Wells Fargo→$287, Freedom→$350, all cut in Oct‑2026). Real-time revision direction may actually be negative.
6. **Volatility / event risk (medium-high):** 60% annualised vol implies outsized position sizing risk; ~1M average daily volume is adequate but binary clinical/regulatory events can gap the stock (see the Aug‑2025 +15% single-day jump and the Oct‑2025 −7% gap).

---

**Data gaps (honest):** full-universe cross-sectional z-scores were not computable — the ranking tool's default universe is the top‑25 mega-caps (ALNY absent) and it rejected a sector string. Peer ranks above use a hand-built 5-name biotech set (small n). Low-vol and revision factors could not be peer-ranked (single-name computation only). All factor/price statistics are from 252-day windows (~250 obs — adequate for volatility, but insufficient for statistical significance on alpha given R² = 0.034).
