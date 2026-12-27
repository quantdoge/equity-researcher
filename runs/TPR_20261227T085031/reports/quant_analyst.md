# Quant Analyst

- Symbol: TPR
- Elapsed: 35.7s

---
# TPR — Tapestry, Inc. | Quantitative Factor Report
**As of 2026-11-10 · Price $135.14 (close; factor tools used $129.87, ~2 sessions stale) · Mkt cap ≈$25.5–27.3B · Consumer Cyclical / Luxury Goods**

Peer set for ranks: **TPR, RL, TJX, PVH, CPRI, DECK** (global branded apparel/accessories retail — the tool's raw "sector peers" list is dominated by AMZN/TSLA/HD and is not comparable).

## 1. Factor Scores Table

| Factor | Score (raw) | Sector Rank | Signal |
|---|---|---|---|
| **Value** | P/E 17.86 · EV/EBITDA 14.11 · P/FCF 15.06 · **P/B 39.47** | **2 / 6** on earnings & cash-flow multiples; **6 / 6** on book value | **Attractive (ex-P/B)** |
| **Momentum** | 12‑1: **+9.89%**; 6M: +12.54%; 1M: **+19.6%** | **5 / 6** (12‑1) | **Weak (absolute positive, relative laggard)** |
| **Quality** | ROE 220.7% · GP/Assets 0.931 · Accruals −6.74% | **1 / 6** (best on all three legs) | **Strong** |
| **Low Vol** | Vol 42.5% · β 0.679 (vs SPY); 41.5% / β 0.89 on 504d | **3 / 6** (mid; 4th-lowest vol, 2nd-lowest β) | **Neutral** |
| **Earnings Revision** | +12.86% "upgrade" — **methodologically unreliable** | n/a | **Neutral / low confidence** |

Supporting: Piotroski F‑Score **7/9** (Moderate). Loss points: F5 leverage ↑, F6 negative equity change (equity buybacks shrank book value). Dividend yield 1.33%.

**Value detail:** cheapest peers are DECK (P/E 10.9, EV/EBITDA 6.8) and CPRI/PVH on FCF. TPR sits 2nd–3rd cheapest of six on earnings and EV/EBITDA, but the 39.5x P/B (BVPS $3.29) disqualifies it on any book-value-based screen.

**Quality caveat:** ROE of 220.7% is an artifact of a collapsed equity base — FY25 ROE was 21.4%; FY26 net income jumped $183M → $1,528M (prior-year impairment/base effects) *and* buybacks shrank equity. Use GP/Assets (0.93) and accruals (−6.7%, negative = cash earnings exceed book) as the trustworthy quality legs. Those are genuinely top-decile.

## 2. Price Statistics

| Metric | 504d window | 252d window |
|---|---|---|
| Alpha (ann., vs SPY) | **+16.69%** | — |
| Beta (regression) | **0.897** | 0.679 |
| R² vs SPY | **0.0985** | — |
| Ann. return | +24.19% | — |
| Ann. volatility | 41.5% (vs SPY ~mid-teens implied) | 42.5% |
| **Sharpe** | **0.581** (alt. calc: 0.705) | **−0.002** |
| **Sortino** | **0.677** | — |
| Max drawdown | **−32.77%** (163.58 → 109.98, Aug 10 → Oct 23) | −32.77% |

Correlation (252d): RL 0.54, DECK 0.45, CPRI 0.42, PVH 0.38, **TJX 0.26, SPY 0.27**. Low market correlation drives the high alpha *and* the low R² — the alpha t‑stat is weak; treat +16.7% as directionally supportive, not statistical proof.

## 3. Composite Quant Signal: **BUY** (not Strong Buy)

Quality rank 1/6 + top-third value + 16.7% annualized alpha + F‑score 7 is a genuinely rare combination. It is capped below Strong Buy by (a) 12‑1 momentum ranking 5th of 6 in its peer group, and (b) an earnings-revision signal I cannot validate.

**Revision signal — reject as stated:** the tool compares the FY2029 consensus ($10.49, **5 analysts**) against FY2028 ($9.29). That is cross-fiscal-year growth, not a same-period revision, and the sparse FY29 panel makes it noise. The *actual* revision direction is negative: **four price-target cuts in Oct–Nov 2026** (UBS 232→200, Baird 165→150, Wells Fargo 160→150, Raymond James 165→140), offsetting August raises (UBS 230→232, Barclays 182→185, Bernstein 180→185, MS 164→159). Median target ≈$168–172, i.e. **+25–32% upside** to consensus, with a falling trend.

## 4. Key Quant Risk Flags

- **Momentum reversal risk (elevated):** +19.6% in ~3 weeks off the Oct 23 low (110 → 135). Sharp 12‑1 laggard turning into a fast mover — chase risk. The 252d Sharpe of −0.002 vs 504d 0.58 confirms the last year has been dead money with the gain front-loaded.
- **Event/gap risk:** −16.4% single-session gap on 2026‑08‑13 (152.62 → 127.46) on 8.5M shares — unresolved guidance/earnings shock; still −17% below the $163.58 high. Binary event exposure into next print.
- **Factor quality distortion:** P/B 39.5x, ROE 220% — any screen keyed on book value or raw ROE will misread this name. Beta also unstable: vendor 1.408 vs regression 0.897/0.679; **R² 0.0985** means SPY explains <10% of variance, so beta-hedged sizing is unreliable.
- **Estimate fragility:** 5 analysts on FY29 EPS; revenue dispersion $9.20B–$9.95B. Thin coverage → wide revision error bars.
- **Liquidity: adequate** (~2.5–5M shares/day, ~$25B cap) — not a constraint. Peer crowding low: correlation to SPY only 0.27.

*Sample/statistical caveats: 504d regression → ~250 observations, acceptable; but low R² and unstable beta mean the alpha estimate is fragile. Revision factor unusable as computed. Quality factor's ROE leg unusable as reported.*
