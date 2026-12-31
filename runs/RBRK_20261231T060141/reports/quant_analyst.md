# Quant Analyst

- Symbol: RBRK
- Elapsed: 44.8s

---
# RBRK (Rubrik, Inc.) — Quantitative Factor Report
**Sector:** Technology / Software–Infrastructure · **Price:** $164.62 (2026-12-30) · **Mkt cap:** $32.34B · **EV:** $31.80B (net cash ~$0.55B) · **IPO:** 2024-04-25

## ⚠️ Data-integrity flag (read first)
The factor/risk tools and the price feed disagree on the as-of date. The profile price ($164.62) and the extended OHLCV series (through 2026-12-30) are current; the **momentum, vol, Sharpe and alpha tools appear to be computed on a series ending ~2026-02-20** (their implied prices reconcile to that date, not to today). I report tool outputs as-is *and* recomputed values from the verified OHLCV series. Treat tool momentum/Sharpe/alpha as **stale**.

## 1. Factor Scores

| Factor | Score (0–100) | Rank (of 4 infra-software comps) | Signal |
|---|---|---|---|
| **Value** | 18 | 3/4 | **Negative** — EV/Sales 24.2x TTM, 18.3x FY27E; P/FCF 127.7x (FCF yld 0.78%); EV/FCF 125x. P/E and EV/EBITDA negative/meaningless (EBITDA −$272M). Cheaper than CRWD (208x P/FCF) only |
| **Momentum** | 62 | 1/4 | **Positive, high reversal risk** — 12-1 momentum **+29.3%** (recomputed: $78.01→$100.85); 1-yr +115.2%; since IPO +345%. Tool reports −10.7% (stale). Last 21 days alone **+63.2%** |
| **Quality** | 48 | 2/4 | **Mixed** — GM 80.1% (vs 70.0% FY25, 62.1% FY24); GP/assets 0.381; accruals −0.228; FCF margin 19.2%; Piotroski **6/9**. But ROA −12.6%, ROIC −56.5%, ROE +67% is a **negative-equity artifact** (BVPS −$2.64) |
| **Low Vol** | 8 | 4/4 | **Negative** — annualised vol **74.7%**, beta **1.51** vs SPY (profile 5y beta 1.17, short sample). Highest-vol name in comp set |
| **Earnings Revision** | 78 | 1/4 (no peer data) | **Positive** — +28.2% upgrade, but on **FY2031** with only **2 analysts** (statistically thin). Better-supported: FY27E $0.713 (16 ests), FY28E $0.873 (15 ests) → EPS inflection |

**Peer cross-section (value/quality/momentum):** CRWD (P/FCF 208, GP/A .324, mom −6.6%), SNOW (92, .345, −11.7%), DDOG (74, .412, −24.6%). RBRK is mid-pack on value and quality, top on momentum. All four score "low" quality on the tool except RBRK's artifact-driven "high".

## 2. Price Statistics

| Metric | Tool output | Recomputed / cross-check |
|---|---|---|
| Alpha (ann., vs SPY) | **+162.4%** | t-stat ≈ **2.3** (SE ≈ 70.5%) — marginal; **not robust** |
| Beta (252d) | **1.515** | R² = **0.1155** → 88% of variance idiosyncratic |
| R² | 0.1155 | Beta estimate is unstable |
| Sharpe (0% rf) | 2.49 | **1.54** on 1-yr (+115.2%/75% vol); **~1.0** since IPO (74.5% ann./75%) |
| Sortino (0% rf) | 3.94 | Not independently recomputed; scales to ~**2.4** on the 1.54 Sharpe basis |
| Max drawdown | 26.8% | **−56.1%** peak-to-trough ($99.74 Jun-
