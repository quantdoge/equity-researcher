# Quant Analyst

- Symbol: CBRS
- Elapsed: 56.5s

---
## CBRS — Quantitative Factor Report
**Cerebras Systems Inc.** | Technology / Semiconductors | Price **$99.56** (2026-11-30 close) | Mkt cap ~$21.4B (215.2M sh) | IPO **2026-05-14**

> **⚠️ Read the data-quality box first.** These scores are computed on ~138 trading sessions (IPO to date), not the nominal 252. The header "price" in the feed ($105.36) is stale — it equals the 10/28 intraday low; the last close is $99.56.

### 1. Factor Scores

| Factor | Score | Sector Rank | Signal |
|---|---|---|---|
| **Value** | **1.5 / 10** | **4th of 4** | Expensive |
| **Momentum** | **1.0 / 10** | **4th of 4** | Strongly negative |
| **Quality** | **2.0 / 10** | **4th of 4** | Low |
| **Low Vol** | **0.5 / 10** | **4th of 4** | Very high risk |
| **Earnings Revision** | **5.0 / 10** | n/a | Upgrade (low confidence) |

**Value** — P/E 257.0x vs NVDA 28.3x / AMD 170.2x / MU 9.8x. EV/EBITDA 78.2x vs 23.2 / 100.6 / 7.3 (sector median 23.2x → CBRS at 3.4x median). P/FCF **−57.7x** (FCF −$392.8M). FCF yield −1.7%. P/B not computable (book value −$2.69/sh). On forward numbers the entire case is 2028: 830x on 2026E EPS of $0.12, 51.6x on 2027E $1.93, **17.3x on 2028E $5.75**. There is no valuation support on any near-term metric.

**Momentum** — 12-1 return **−55.1%**; 3-month −30.9%. Sector is broadly negative (NVDA −13.3%, AMD −15.9%, MU −30.0%), so roughly 25–40 pts of the underperformance is idiosyncratic. Partial reversal underway: **+21.8% off the 11/5 low** of $81.71, and the last 5 sessions are up. Not yet a trend, but the acute selling pressure has abated.

**Quality** — Gross profit/assets **8.6%** vs NVDA 74.2% / MU 54.9% / AMD 22.3% (worst by a wide margin). Accruals ratio **+10.7%** (warning; >5% threshold) vs AMD −4.4% / MU −2.4%. Piotroski **F-score 5** (moderate; fails positive-OCF, accruals, and gross-margin-improvement tests). The critical point: **FY2025 "net income" of +$237.8M against operating income of −$145.3M** implies ~$390M of non-operating gains — that profit is not operating, and operating cash flow was **−$10.1M**. ROE (−41.1%) is arithmetically meaningless because total equity is negative.

**Low Vol** — 114.9% annualised vol (126d) / 119.2% (full window); beta **3.56**; max drawdown **−68.8%** (126d) / **−73.7%** (from IPO close $311.07 to $81.71). This is the minimum-scoring profile on the factor.

**Earnings Revision** — Tool output +197.9% (2028E $5.75 vs prior $1.93). **I do not believe this.** The "prior" $1.93 is exactly the current 2027E consensus, which reads as a forward-period mismatch, and only 4 analysts cover 2028E with a $5.14–$6.29 range. The more reliable revision signal contradicts it: **price targets have been cut hard** — Mizuho $310 (Jul) → $240 (Nov), Rosenblatt $300 (Jun) → $170 (Nov), Needham → $200. Mean of the four most recent PTs is **$203.75** (2.0x spot).

### 2. Price Statistics

| Metric | 126-day | Full window (~138 obs) |
|---|---|---|
| Alpha (annualised, vs SPY) | **−78.5%** | −114.9% |
| Beta vs SPY | **3.56** | 3.16 |
| R² vs SPY | 0.275 | 0.191 |
| Sharpe (rf = 0) | **−0.86** | −1.03 |
| Sortino | **−1.63** | −2.03 |
| Annualised vol | 114.9% | 119.2% |
| Max drawdown | −68.8% | −73.7% |

**Beta uncertainty:** SE(β) ≈ 0.50, so 95% CI ≈ **[2.6, 4.6]** — high but unambiguously ≫1. **R² of 0.19–0.28 is the headline:** 72–81% of CBRS variance is idiosyncratic. Correlations: MU 0.67, AMD 0.56, NVDA 0.52, **SPY 0.52**, AVGO 0.47. Peer-to-peer correlations in semis run 0.46–0.78 (avg ~0.66); CBRS sits *below* its own peers' mutual correlation. It behaves as a standalone narrative instrument, not a leveraged semis index — low correlation here reflects idiosyncratic vol swamping market vol, **not** defensive diversification.

Reported "annualised return" of −123%/−99% is a mechanical annualisation of a 6.5-month loss and carries no forecasting information.

### 3. Composite Quant Signal: **STRONG SELL** (composite 2.0 / 10)

Four of five factor legs sit in the bottom quintile of the sector, and the fifth earns a pass only on a revision datapoint I judge unreliable. On a pure factor basis this is a bottom-decile stock.

**But state the caveat honestly:** value, quality and (partly) earnings-revision factors are *structurally mis-specified* for a 6-month-old, pre-profit, negative-book-value IPO. P/E, P/B, EV/EBITDA and ROE are mechanically punitive when earnings are ~zero and equity is negative — that's a measurement artifact, not independently discovered information. **The two legs that are well-specified for this cohort — momentum and low-vol — are both maximally bad.** That, not the value score, is what drives the signal.

### 4. Key Quant Risk Flags

- **Sample size (largest issue):** ~138 trading days. Every statistic here is low-power. Vol/beta/alpha standard errors are wide; do not treat ±10% on vol or ±0.5 on beta as precise.
- **Stale / invalid fundamentals:** FY2025 balance sheet is **pre-IPO** (total equity −$578.7M; liabilities $2.90B > assets $2.33B — almost certainly redeemable preferred, which converted at the May IPO). Post-IPO equity is positive, so current P/B and ROE are *not* what the stated period-end figures imply. Recommend re-pulling after the first post-IPO 10-Q.
- **Earnings-quality red flag:** FY2025 profitability is entirely non-operating (~$390M gain); OCF −$10.1M; FY2024's +$452M OCF was itself a +$443M working-capital swing that reversed. Two consecutive years of "good" cash/profit optics both fail on inspection.
- **Capex intensity / runway:** capex $382.7M = 75% of revenue; FCF −$392.8M. Cash $1.11B, net cash $440M → ~2.8 years at that burn, prior to IPO proceeds. Financing risk is real if the growth path slips.
- **Estimate fragility:** consensus is a hockey stick — revenue $510M (2025A) → $952M (2026E) → **$3.06B (2027E)** → $7.47B (2028E). The 2027 range is suspiciously tight ($3.00–3.16B) for a +221% jump on 8 analysts. Any slippage collapses the 2028E $5.75 EPS that carries the 17x multiple.
- **Factor crowding / liquidity:** low. ADV is healthy ($0.5–1.5B on heavy days), and no value/quality/momentum investor owns this at current scores — squeeze risk cuts both ways (11/13 saw 36.9M shares, 2.6x normal, +11%).
- **Momentum reversal risk:** the −30% 3-month leg is decelerating and the stock is +21.8% off its low. A short here is fighting an emerging turn; the reversal is the single strongest argument against pressing the sell.
- **Divergence to resolve:** sell-side mean PT $203.75 (~2.0x spot) vs quant Strong Sell. I weight the *direction* of revisions (targets cut 25–30% in three months) over the level. That gap is a fundamental-call problem, not a quant one — but it is the one piece of evidence that could overturn this signal.

**Bottom line:** Short/avoid on the numbers. The only defensible long case is 2028 hyperscaler-scale revenue, which no factor in this model can validate and which the sell-side has been steadily marking down.
