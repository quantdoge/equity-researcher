# Quant Analyst

- Symbol: TOL
- Elapsed: 54.0s

---
## TOL — Toll Brothers, Inc. | Quantitative Factor Report
**Sector:** Consumer Cyclical / Residential Construction · **Mkt cap:** $12.6B · **Last quote:** $136.71

> ⚠️ **Data-vintage note before the numbers:** the daily price feed returned stops at **2026-02-20 ($161.10)** while the profile/quote and the Oct-2026 analyst notes imply a **current price of ~$136.71–141**. The factor engines are running on the longer/newer series; the discrepancy (~15%) means levels are reliable but exact window endpoints are not. Flagged in risks.

### 1. Factor Scores

| Factor | Score | Sector Rank (5 homebuilders) | Signal |
|---|---|---|---|
| **Value** | 62 / 100 | **3 / 5** (mid) | Neutral-positive — P/E 11.45x, EV/EBITDA 9.36x, P/FCF 12.64x, P/B 1.50x, div 0.75%. Cheaper than DHI (14.3x/11.3x) and NVR (12.5x/8.8x); dearer than LEN (9.6x/7.5x) and PHM (11.1x/8.3x) |
| **Momentum** (12-1) | 58 / 100 | **1 / 5** | Positive — +7.12% 12-1, best in peer set (DHI +5.6%, PHM +5.9%, LEN +6.8%, NVR −0.9%) |
| **Quality** | 55 / 100 | **3 / 5** | Neutral — ROE 13.1%, ROIC 12.1%, GP/assets 0.171, accruals 0.0014, Piotroski **6/9**. Below PHM (17.1% ROE) and NVR (34.7%) |
| **Low Vol** | 25 / 100 | **5 / 5** (worst) | Negative — 37.2% vol and **beta 0.97 vs SPY**, highest in the group (NVR 31.5%/0.43, PHM 35.1%/0.62, DHI 36.7%/0.61, LEN 40.6%/0.69) |
| **Earnings Revision** | 30 / 100 | n/a | **Negative, low confidence** — tool prints −14.2%, but see caveat |

**Earnings revision detail (important):** the revision tool compared the **FY2029** consensus (12.95, only **2 analysts**) against **FY2028** (15.09, 9 analysts) — a *cross-period* comparison, not a same-period revision. It is not a clean signal. What the estimate ladder actually shows:

| FY | EPS est | Analysts | Δ | Revenue |
|---|---|---|---|---|
| FY2024 | 13.62 | 5 | — | $10.66B |
| FY2025 | 13.83 | 8 | +1.6% | $10.81B |
| **FY2026** | **12.68** | **14** | **−8.3%** | $10.79B |
| FY2027 | 13.35 | 15 | +5.3% | $10.75B |
| FY2028 | 15.09 | 9 | +13.0% | $11.44B |

Directionally the true revision trend is **down**: FY26 EPS trimmed ~8% YoY, and sell-side targets have been cut sequentially (Evercore $191→$184, Citi $179→$168, KBW $170→$164). Median target ≈ **$165–168 vs $136.71 (+20%)** — ratings supportive, targets drifting lower.

### 2. Price Statistics

| Metric | 504-day | 252-day |
|---|---|---|
| Alpha (annualised, vs SPY) | **+6.14%** | **−17.14%** |
| Beta vs SPY | 0.944 | 0.976 |
| R² | 0.143 | 0.179 |
| Annualised return | +17.21% | +6.39% |
| Annualised vol | 34.75–34.85% | 37.21–37.54% |
| Sharpe (rf = 0) | 0.494–0.578 | 0.17 |
| Sortino | **0.955** | 0.343 |
| Max drawdown | **−25.13%** | −20.61% |

**Read:** Sortino ≈ 1.9× Sharpe means downside vol is mild relative to total vol — returns are lumpy on the upside but cuts are shallow-ish. However the **alpha sign flips from +6.1% (2yr) to −17.1% (1yr)**: the excess return was earned in 2024–early 2025 and has been given back recently. R² of ~0.15–0.18 says only ~15–18% of TOL's variance is market-driven — this is a **stock-specific, high-idiosyncratic-risk name**, not a beta play despite the ~0.95 beta.

**Peer correlations (252d):** PHM 0.92, DHI 0.88, LEN 0.81, SPY 0.42. Homebuilder factor exposure dominates.

### 3. Composite Quant Signal: **NEUTRAL** (composite ≈ 51/100)
Weights: Value 25% / Quality 25% / Momentum 25% / Revision 15% / Low-Vol 10%.

TOL screens as a **cheap-ish, mid-quality, best-in-group momentum homebuilder that has lost its alpha and is deteriorating on fundamentals.** It fails the "rare top-quintile on value + momentum + quality" test — it is top-quintile on none within its true peer group. The offsetting bullish inputs are the 20% gap to consensus targets and the FY27/28 estimate recovery; the bearish inputs are falling ROIC and the negative one-year alpha.

**ROIC decay is the single most important number here:** 19.2% (FY24) → 15.4% (FY25) → **12.1% (FY26)**. Piotroski confirms it: F3 (ROA improvement) = 0, F8 (gross margin improvement) = 0, F4 (accruals) = 0. Quality is not static — it is eroding ~350bp/yr.

### 4. Key Quant Risk Flags
1. **Momentum reversal risk (high).** 12-1 momentum of +7.1% is the group's best but the 1-year alpha is −17.1% and 1-yr Sharpe is 0.17. The positive momentum is a **stale tail** from the 2024 leg; the price path has already rolled over. Crowded long.
2. **Factor crowding / no diversification.** 0.88–0.92 correlation with DHI, LEN, PHM. Any long TOL is ~90% a long homebuilder-rates factor. Peer-relative ranking is the only meaningful signal, and TOL ranks 1st on momentum but 5th on low-vol and 3rd on both value and quality — no dominant edge.
3. **Highest beta + highest vol in peer group.** Beta 0.97 vs SPY and 37% annualised vol with 20–25% max drawdown is the *opposite* of a defensive holding. The low-vol factor score of 25/100 is a genuine negative, not a rounding artifact.
4. **Estimate-revision signal is contaminated.** n = 2 analysts on the FY2029 line and a cross-period comparison. Do **not** treat the −14.2% print as reliable; the clean read (FY26 −8.3% YoY) is still negative but the magnitude is unverified. FY2026 EPS dispersion is unusually tight (12.53–12.78, 14 analysts) — consensus is locked in for this year, so the *next* revision cycle will be about FY27, where only 15 analysts with a 11.67–13.89 range implies real disagreement.
5. **Data integrity gaps.** (a) Price feed ends at $161.10 vs $136.71 latest quote — a ~15% level break; treat all price-window statistics as directionally, not precisely, dated. (b) The accruals tool reports **FY2026 operating cash flow = $0** and an accruals ratio of 0.0785 with a "warning" flag, while the quality tool reports 0.0014 — two different answers for the same concept. The clean low-accruals signal is therefore unconfirmed. (c) Two Sharpe methodologies disagree (0.494 vs 0.578 on the same 504-day window).
6. **Sample size.** 252–504 daily observations are adequate for beta/vol (SE on beta ≈ 0.20 → 0.94 ± 0.20 of noise); the peer group is only 5 names, so "sector rank" here is a rank among 5, not a percentile — treat 3/5 as "indistinguishable from median," which is exactly where TOL sits on value and quality.

**Bottom line:** Valuation and analyst targets argue for upside; quality decay, one-year alpha loss, and the worst-in-group volatility profile argue against paying for it. Not a quant buy — **Neutral, with a negative revision/quality tilt.**
