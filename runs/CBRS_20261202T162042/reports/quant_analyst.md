# Quant Analyst

- Symbol: CBRS
- Elapsed: 76.9s

---
## CBRS — Cerebras Systems | Quantitative Factor Report

**Price $119.03 · Mkt cap $26.9B · Technology / Semiconductors · IPO 2026-05-14**

> **Up front: the sample is 140 trading days.** CBRS listed 2026-05-14; there is no price data before that. Every "252-day" statistic below is a ~6.6-month estimate wearing an annualized label. Treat all risk ratios as indicative only.

### 1. Factor Scores

| Factor | Score | Sector Rank | Signal |
|---|---|---|---|
| **Value** | P/E 290x, EV/EBITDA 88.7x, P/FCF −65.2x, P/B n/a (neg. book) | **4 of 4** | **Very Bearish** |
| **Momentum (12-1)** | −47.3% (tool) / **−65% actual** since-inception | **4 of 4** | **Very Bearish** |
| **Quality** | ROE −41.1%, GP/Assets 8.6%, accruals 0.107 | **4 of 4** | **Very Bearish** |
| **Low Vol** | Vol 117.5%, β 3.02–3.47, max DD −73.7% | **4 of 4** | **Very Bearish** |
| **Earnings Revision** | +197.9% reported — **invalid, see §5** | n/a | **Not scorable** |

*Peer set = NVDA, AMD, AVGO (largest semiconductor comps). n=4, so "rank" is a quartile position, not a true quintile.*

**Value detail.** 290x trailing P/E sits on FY25 EPS of $0.41 — itself an artifact (see §5). Forward: 992x on FY26E $0.12, 62x on FY27E $1.93, 20.7x on FY28E $5.75. EV/Sales 26.0x FY26E → 3.3x FY28E. Cheap only if you fully capitalize a forecast that requires revenue to grow **14.6x in three years**.

**Peer cross-section:**

| | P/E | EV/EBITDA | P/FCF | P/B | 12-1 Mom. | Vol | β |
|---|---|---|---|---|---|---|---|
| **CBRS** | **290.3** | **88.7** | **−65.2** | **n/a** | **−47.3%** | **117.5%** | **3.02** |
| NVDA | 31.0 | 25.4 | 38.6 | 23.7 | −0.8% | 56.7% | 2.46 |
| AMD | 173.5 | 102.6 | 111.7 | 11.9 | +5.9% | 79.8% | 3.37 |
| AVGO | 70.9 | 48.7 | 61.0 | 20.2 | −7.3% | — | — |

CBRS is the only name with negative FCF and negative book value, and the highest vol in the group.

### 2. Price Statistics

| Metric | Value (252d request) | Value (140d = full history) |
|---|---|---|
| Total return since IPO | — | **−61.7%** ($311.07 → $119.03) |
| Annualized return | −106.4% ⚠️ artifact | −15.2% ⚠️ inconsistent |
| **My recomputation (geometric)** | **−82.3%** annualized | |
| Beta vs SPY | 3.02 | 3.47 |
| Alpha (annualized) | −106.7% | −55.9% |
| R² vs SPY | 0.182 | 0.246 |
| Sharpe | −0.91 | −0.13 (**recomputed: ≈ −0.70**) |
| Sortino | −1.86 | −0.28 (**recomputed: ≈ −1.44**) |
| Annualized vol | 117.5% | 114.8% |
| Max drawdown (close-to-close) | **−73.7%** ($311.07 → $81.71, 2026-11-05) | |
| Recovery off low | **+45.6%** in 19 sessions | |

**On the risk ratios:** the two windows disagree by 7x on Sharpe (−0.91 vs −0.13). That is a diagnostic of estimator instability, not a finding. A 140-day sample has a Sharpe standard error of roughly ±0.85, so the entire distribution of plausible values spans "bad" to "fine." **Neither number is statistically distinguishable from zero.** Alpha is worse: with R² 0.18–0.25, ~78% of CBRS variance is idiosyncratic, so the alpha standard error swamps the point estimate. Reported alpha is largely a naive annualization of a six-month decline.

**Correlation:** CBRS–NVDA 0.48, –AMD 0.50, –AVGO 0.42, –SPY 0.49. CBRS is *no more correlated with semis than with the index* — it trades as an idiosyncratic story, not a sector proxy. It will not hedge a semi book, and it will not be carried by one.

### 3. Composite Quant Signal: **SELL**

Mechanically, four of five factors rank worst-in-class → **Strong Sell**. I stop at Sell for two reasons: (a) the earnings-revision factor is unscoreable, so the composite rests on four inputs; (b) those four inputs are not independent — value, momentum, low-vol and quality are all being driven by the *same* single event, a post-IPO de-rating. The effective sample is one observation, not four. A Strong Sell conviction is not earnable from that.

### 4. Key Quant Risk Flags

1. **Sample size — the binding constraint.** 140 days, one drawdown, zero regimes. Nothing here is statistically significant. Do not let the decimal places imply otherwise.
2. **Momentum reversal / base-building.** −73.7% peak-to-trough with a +45.6% snapback off the low and +23.5% in the last month. The 12-1 signal is structurally broken for a recent IPO (no 12-month history exists) and is currently short-term *positive* while the long signal is deeply negative. High whipsaw risk.
3. **Factor crowding — inverted.** This is not a crowded long; it is a crowded *avoid*. Any positive surprise (a hyperscaler contract, an index inclusion) triggers violent short-covering given β ~3.
4. **Negative equity (total equity −$578.7M).** Liabilities $2.90B vs assets $2.33B. P/B and ROE are structurally meaningless; ROIC of 45.9% reported for FY25 is a divide-by-negative-capital artifact and should be discarded.
5. **Solvency/runway.** Cash $1.108B, debt $262M (net cash ~$440M). FY25 FCF −$392.8M including $382.7M capex. Runway ≈ 2.5–3 years at current burn before financing; capex is likely to rise.
6. **Liquidity.** Adequate but thin vs. peers — 6.6M avg shares/day (~$790M) on a $26.9B cap, with volume spikes to 37M on news. Expect gap risk.
7. **Coverage thinness.** 4 EPS analysts, 8–9 revenue analysts. FY27 EPS range $1.00–$2.83 (183% spread). Consensus dispersion this wide means "the estimate" is not a reliable anchor.

### 5. Data Integrity Caveats (material to the scores above)

- **Earnings Revision is a tool artifact, not a signal.** The +197.9% "upgrade" compares the FY**2028** estimate ($5.749) against the FY**2027** estimate ($1.93) — two different fiscal years, not a revision of one forward period. It is measuring forecast growth, not estimate momentum. **I assign this factor no score.** No genuine revision history is available for an IPO this recent.
- **FY25 net income of +$237.8M is not operating profit.** Operating income was **−$145.3M**; the $383M gap is non-operating. Reported EBITDA of $279.3M is likewise ~$390M above operating-derived EBITDA of −$110.7M. **EV/EBITDA of 88.7x is built on an inflated denominator**; on true operating EBITDA the multiple is negative. P/E of 290x is flattered for the same reason.
- **Share count is static at 215,228,541 for FY22–FY25**, which is implausible for a company that was private throughout. The Piotroski F-score's "no dilution" point (F7=1) rests on this and should be distrusted. F-score of 5 is still directionally fair: it fails on operating cash flow, accrual quality, gross margin, and asset turnover.
- **Accruals ratio 0.107** (>0.05 threshold) — net income less operating cash flow is −$248M against average assets. Earnings quality is poor; the positive net income is not cash-backed.

**Bottom line:** CBRS screens worst-in-sector on every scoreable factor, with β ~3, negative book value, negative FCF, and a 290x trailing multiple resting on a one-off gain. The quantitative case is bearish and unambiguous — but it is a *young* case, built on 140 days of data and a single de-rating event, so position sizing should reflect estimation risk rather than conviction.
