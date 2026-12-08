# Quant Analyst

- Symbol: BE
- Elapsed: 50.3s

---
## BE — Bloom Energy Corp. | Quantitative Factor Report
**Price $195.27** (2026-12-07) · Industrials / Electrical Equipment & Parts · Mkt cap ~$46.9B (240.4M dil. sh.) · No dividend
*Peer cohort for ranks (n=5, power/electrification): BE, GEV, ETN, VRT, PLUG. Small sample — ranks are ordinal, not statistically robust.*

### 1. Factor Scores

| Factor | Score (raw) | Sector Rank | Signal |
|---|---|---|---|
| **Value** | P/E −527.8 · P/B 59.2 · EV/EBITDA 2,368x · P/FCF 821x · FCF yield 0.12% | **5 / 5 (worst)** | **Strong negative** |
| **Momentum** | 12-1: **−20.5%** (tool); peer median ≈ −18.8% | 3 / 5 | Negative absolute, mid-pack relative |
| **Quality** | ROE −11.2% · ROIC 1.9% · GP/Assets 13.4% · Accruals −0.046 · Piotroski **4/9** | 4 / 5 | Negative (but improving fast) |
| **Low Vol** | Ann. vol **117.5%** · β 4.30 · Max DD −58.8% · Sharpe (1y) 0.75 | **5 / 5 (worst)** | **Strong negative** |
| **Earnings Revision** | 2030E EPS $13.54 vs $11.01 3 mo. prior = **+23.0%** | n/a (8 analysts) | Positive — **low confidence** |

**Value is degenerate, not merely bad.** EV/EBITDA of 2,368x is computed on EBITDA of just $20.5M; P/E is negative. These multiples carry almost no ranking information — the company is at a J-curve inflection, so treat Value as "uninformative-negative" rather than a clean sell signal. Genuinely informative: P/B 59x on book value of $3.30/share.

**Quality is the interesting one.** Gross margin has climbed 12.4% (2022) → 14.8% → 27.5% → **29.0%** (2025); revenue $1.20B → $2.02B (+37% yoy in 2025); operating income swung to **+$72.8M** from +$22.9M; ROIC −18.7% → **+1.9%**. Yet GAAP net income is **−$88.4M**, because of $139.4M stock-based comp (6.9% of revenue) and $53.9M interest. Negative accruals (−0.046) confirm cash earnings exceed GAAP earnings — earnings quality on an accrual basis is *good*, on a dilution basis is *poor*. Piotroski 4/9, with F5 (leverage), F7 (dilution) and F3 (ROA trend) failing.

**Revision signal caveat:** the +23% revision is on a **2030** estimate held by only 8 analysts — near-zero near-term predictive power. The nearer-dated and better-covered 2026E/2027E consensus is intact, but sell-side price targets have been *cut* through Oct–Nov (Jefferies $289→$242, JPMorgan $314→$292, Roth $260→$230, BTIG) even as a minority raised. Recent PT set: median **$267**, mean **$271** (+39% vs spot), with a clear downward drift in the trend.

### 2. Price Statistics (504 trading days, vs SPY)

| Metric | Value |
|---|---|
| Beta vs SPY | **4.28** (252d: 4.30; vendor profile: 3.62) |
| Alpha (annualised) | **+148.5%** |
| R² vs SPY | **0.28** (⇒ corr ≈ 0.53; 72% idiosyncratic) |
| Annualised return | +214.1% |
| Annualised volatility | **112.7%** |
| Sharpe (0% rf) | **1.89** (252d: 0.75) |
| Sortino | **3.32** |
| Max drawdown | **−58.8%** |

Drawdown anatomy: peak close **$345.85** (2026-06-22) → trough **$142.45** (2026-11-20) = −58.8%, matching the reported figure exactly. Current price is **−43.5% from the high** but **+37.1% off the low**. Path: YTD 2026 **+124.7%** (from $86.89), 1-year **+63.9%**, 3-month **−29.6%**, 1-month **+12.7%**. Extended run since 2024-11 low of $9.94 = **~19.6x**.

**The alpha is not quality alpha.** With β=4.28 and R²=0.28, the +148% alpha is the mechanical residual of a 4x-beta, 113%-vol instrument in a rising market — the standard error on that estimate is enormous. The 504-day Sharpe of 1.89 is entirely a function of the 2025–H1'26 melt-up; the **1-year Sharpe of 0.75** is the more current read on realized risk-adjusted performance. Sortino 3.32 vs Sharpe 1.89 says upside vol dominates — characteristic of a squeeze/crowded-long profile, and it cuts both ways.

### 3. Composite Quant Signal: **SELL**
Four of five factors are in the bottom quintile of the cohort; only a low-confidence, far-dated revision signal is positive. The quant model cannot underwrite this: worst-in-class value, worst-in-class volatility/beta, bottom-quintile quality, negative absolute momentum. Fair-value anchor is unhelpful (EV/EBITDA, P/E unusable), leaving the price entirely dependent on the 2026E→2030E revenue path ($4.48B → $16.68B) being delivered. Forward P/E of 61x on 2026E and 36x on 2027E is the only defensible valuation leg, and it demands near-perfect execution.

I would not translate this into an outright short on the quant alone — momentum has turned up off the November low (+37% in 12 sessions) and the PT median implies +39% upside — but on factor evidence this is a **Sell / avoid**, not a Buy.

### 4. Key Quant Risk Flags
- **Beta fragility (severe):** β 4.28 means a 10% SPY drawdown implies ~43% BE downside. Any position must be sized on *beta-adjusted* exposure, not notional. 113% annualised vol ⇒ ~1.6% daily σ.
- **Crowding / momentum-reversal realized, not hypothetical:** +3,379% off the 2024 low, then −58.8% peak-to-trough in five months. This is the textbook crowded-long unwind, and it has already begun. A 20%+ single-day gap set exists in the record (e.g., 2025-11-21 −3.5% on 37.7M shares, 2026-07-28 and 2026-11-05 on 2–3x normal volume).
- **Valuation sensitivity:** P/B 59x, EV/EBITDA 2,368x. Multiple compression from these levels is convex to the downside; there is no book-value floor.
- **Dilution drag:** share count 185.9M (2022) → 240.4M (2025), **+29% in three years (~8.8%/yr)**; SBC $139.4M. Note the market-cap gap — vendor profile implies ~295M shares ($57.7B) vs $46.9B on 240.4M diluted, consistent with convertible/comp overhang not in the diluted count.
- **Earnings-quality split:** GAAP −$88M vs operating income +$73M. Profitability exists only ex-SBC and ex-interest. Watch the $53.9M interest burden against thin operating margin (3.6%).
- **Estimate sample thinness:** 8–9 analysts on 2029/2030 periods. The headline revision momentum rests on a 4-year-out consensus; no statistical weight should be placed on it.
- **Liquidity is NOT a flag:** ~14.8M shares/day last session, ~$2.9B notional; recent 60-day range 8–44M shares. Deep enough for institutional sizing.
- **Data caveat:** the momentum tool returned −20.5% for BE. My independent recomputation from the raw daily file over the same 12-1 construction (2026-11-05 $167.52 vs 2025-12-05 $119.18) implies roughly **+41%**. The discrepancy is unresolved, so I have discounted the momentum factor weight in the composite and leaned on price volatility and the drawdown series (which reconcile exactly) as the reliable momentum-adjacent evidence. Peer momentum prints (−17.9% to −32.1%) were directionally consistent with cohort-wide de-rating, so absolute negative momentum may be the tool's intended output — but I flag it as low-confidence.
