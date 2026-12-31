# Quant Analyst

- Symbol: NET
- Elapsed: 35.3s

---
## Cloudflare (NET) — Quantitative Factor Report
*Price $417.01 | Mkt cap ~$145B (348.4M diluted sh) | Sector: Technology / Software–Infrastructure | FY ends Dec 31*

### 1. Factor Scores

Scores are 0–100 (50 = peer median). Ranks are against a **curated 5-name high-growth infra/software peer set** (CRWD, ZS, DDOG, PANW, MSFT) — the sector tool returned mostly mega-cap semis (AAPL, NVDA, TSM) that are not economic comparables. **n=6 including NET: ranks are coarse (effectively quintiles), not statistically robust.**

| Factor | Score | Sector Rank | Signal |
|---|---|---|---|
| Value | 5 | 6 / 6 | **Strong Sell** — EV/EBITDA 1,368x; P/FCF 558x; P/B 99.5x; P/E negative |
| Momentum | 90 | 1 / 6 | **Strong Buy** — 12-1 return **+68.6%** (recomputed; see caveat) |
| Quality | 25 | 5 / 6 | **Sell** — ROE −7.0%, ROIC −4.2%, F-Score 4/9 |
| Low Vol | 10 | 6 / 6 (inferred) | **Strong Sell** — 74.5% annualized vol, beta 1.60 |
| Earnings Revision | 70 | n/a | **Buy (low confidence)** — +29.1% but on FY2030, n=4 analysts |

**Value detail:** NET is the most expensive name in the peer set on both EV/EBITDA (1,368x vs. MSFT 16.9x, ZS 253x, PANW 287x, DDOG 364x, CRWD 1,470x) and P/FCF (558x vs. MSFT 51x, ZS 57x, DDOG 74x, PANW 97x, CRWD 208x). Negative GAAP EPS makes P/E (−1,438x) uninformative.

**Quality detail:** GP/assets 0.268 ranks 5/6 (DDOG 0.412, ZS 0.327, CRWD 0.324, MSFT 0.297, PANW 0.167). The one genuine positive is **accruals of −0.117** (rank 3/6) — negative accruals mean cash earnings exceed GAAP earnings, i.e. conservative accounting. Piotroski 4/9 (weak): fails on positive ROA, leverage, dilution, gross-margin trend, and asset turnover.

**Revision detail:** FY2030 consensus EPS moved 3.65 → 4.71 (+29.1%). **This is the weakest reading in the report** — 4 analysts, five years out, and the FY2028/FY2029 revenue path is internally inconsistent (+50.6% then +7.9%, on 7 and 2 analysts respectively). Treat as directional only.

### 2. Price Statistics (252 trading days)

| Metric | Value |
|---|---|
| Annualized return | **+120.6%** |
| Annualized volatility | 75.2% |
| Beta vs SPY | **1.61** (profile 1.645; low-vol tool 1.604 — consistent) |
| Alpha (annualized) | **+88.2%** — *t ≈ 1.26, NOT significant* |
| R² vs SPY | **0.132** — 87% of variance is idiosyncratic |
| Sharpe | **1.603** — *t ≈ 1.06, NOT significant* |
| Sortino | 2.277 |
| Max drawdown | **−32.3%** (Oct 9 $360.93 → Nov 5 $244.51, 2026) |
| Corr. vs SPY | 0.361 |

**Critical caveat on the alpha and Sharpe:** with one year of data and R² of only 0.13, the standard error on annualized alpha is ≈70% (residual vol 70.1% / √1yr) and on Sharpe ≈1.51. Neither is distinguishable from zero at any conventional confidence level. The headline +88% alpha is **not evidence of skill or mispricing** — it is one high-variance realization.

**Momentum reconciliation:** the momentum tool returned −5.45%, which is irreconcilable with the raw tape (199.62 → 417.01 over the same window, +108.9%, consistent with the Sharpe tool's 120.6%). Recomputing from OHLCV: 197.20 (12/01/25) → 332.50 (12/01/26) = **+68.6%**. I use the recomputed figure; the tool's output appears stale or mis-windowed. Recent path: +40.5% (1M), +20.1% (3M), +70.0% (6M) — momentum is accelerating, not decaying.

### 3. Valuation vs. Growth

| | FY25A | FY26E | FY27E | FY28E | FY29E | FY30E |
|---|---|---|---|---|---|---|
| Revenue ($M) | 2,168 | 2,994 | 4,211 | 6,344 | 6,842 | 9,408 |
| Growth | +29.8% | +38.1% | +40.7% | +50.6% | +7.9%* | +37.5% |
| EPS | −0.29 | 1.41 | 1.87 | 2.77 | 3.65 | 4.71 |
| P/E at $417 | n.m. | **295x** | **223x** | **151x** | 114x | **88x** |

*\*inconsistent — see caveat above.* Revenue growth is genuinely strong and stable (~30% historical, ~38–40% near-term consensus). But **NET still trades at 88x earnings five years out.** The entire valuation rests on the post-2030 terminal value.

**Gross margin compressed ~280bp in FY2025** (77.3% → 74.5%) — the single most important negative in the quality data, and the reason F8 scores zero. Watch whether this is mix (R2 storage, Workers) or pricing pressure.

### 4. Composite Quant Signal

# NEUTRAL

The factor stack is **bimodal, not mixed**: NET is bottom-decile on value, quality, and low-vol, and top-decile on momentum. There is no factor support underneath the price action. The composite is neutral because the one genuinely strong signal (momentum, +68.6%) is offset by the fact that it is the *only* strong signal, is being driven by multiple expansion rather than earnings delivery, and the risk-adjusted statistics that would validate it fail significance tests.

**Positioning implication:** a momentum/satellite trade, not a core holding. The 1.61 beta and 0.13 R² mean NET provides almost no diversification — it is a leveraged bet on its own narrative.

### 5. Key Quant Risk Flags

1. **Momentum reversal risk — HIGH.** +40.5% in the last month alone, and the stock now trades **above 8 of 10 published price targets** (mean $369, median $373 vs. spot $417; range $203 Guggenheim to $425 Baird). Targets were set Dec 15–17 when the stock was $311–349, so they are stale — but the stock has run 20–35% past the entire sell-side range. This is the classic setup for a momentum crash.
2. **Volatility/drawdown asymmetry — HIGH.** 75% annualized vol, and a −32.3% drawdown inside the last 12 months *while returning +120%*. Any position sizing must assume a 30%+ drawdown is routine, not tail.
3. **Factor crowding — MODERATE.** Correlations with CRWD (0.59), ZS (0.57), PANW (0.57), DDOG (0.52) are high; this is a crowded high-multiple software trade. A de-rating in the group takes NET with it, and beta 1.6 amplifies it.
4. **Valuation floor is absent.** At 558x P/FCF there is no cash-flow support. Downside is bounded only by sentiment, not by fundamentals.
5. **Statistical insufficiency.** One year of data, n=1 for alpha/Sharpe, n=4 analysts for the revision signal, n=6 for cross-sectional ranks. **Nothing in this report reaches conventional significance.** Do not over-weight the precision of these point estimates.
6. **Data integrity.** Momentum tool output contradicts the raw price series; market cap differs between feeds ($135.5B profile vs. $145.3B computed); FY2028/29 revenue estimates are internally inconsistent. Long-dated consensus (FY29–30) is too thin to rely on.

**What would change the call:** gross margin stabilizing back above 76%, or evidence of operating leverage (ROIC turning positive — it has improved every year: −9.1% → −8.4% → −6.2% → −4.2%), would move Quality off the floor and make the momentum durable rather than reflexive.
