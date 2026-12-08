# Quant Analyst

- Symbol: CLS
- Elapsed: 42.3s

---
## CLS — Celestica Inc. | Quantitative Factor & Risk Report
**Sector:** Technology — Hardware, Equipment & Parts (EMS/ODM) | **Price:** $188.73 | **Mkt Cap:** ~$21.9–23.8bn | **Country:** CA

**Peer set note:** The platform's "sector peers" are mega-cap platforms (AAPL, MSFT, NVDA) that are not economically comparable to a contract manufacturer. I substituted the true EMS/technology-hardware comp set — **FLEX, JBL, SANM** (n=3 peers, 4 including CLS). Ranks are quartiles of 4 and are therefore coarse.

---

### 1. Factor Scores

| Factor | Score (0–100) | Key Raw Inputs | Peer Rank | Signal |
|---|---|---|---|---|
| **Value** | **12** | P/E 25.9x (3/4); EV/EBITDA 18.4x (**4/4**); P/FCF 47.9x (**4/4** vs 15.4–25.0x); P/B 9.9x | **4 / 4** | **Sell** |
| **Momentum** | **18** | 12-1M **−34.9%** (3/4); 63-day **−32.2%** (accelerating) | **3 / 4** | **Strong Sell** |
| **Quality** | **78** | ROE 37.6% (2/4); GP/Assets 0.208 (**1/4**); ROIC 34.2%; accruals +0.024 (4/4); F-Score 7/9 | **2 / 4** | **Buy** |
| **Low Vol** | **22** | Vol 84.4% (3/4); beta 3.03 (3/4); max DD **60.1%** (worst) | **3 / 4** | **Strong Sell** |
| **Earnings Revision** | **62** | FY30E EPS +18.7% vs 3M prior (3/4); all 4 peers in upgrade | **3 / 4** | **Buy** (low confidence) |

**Caveats on the two sub-scores:**
- **Quality:** The tool's `quality_signal = "low"` label is **non-discriminating** — all four EMS names returned "low" despite CLS having the group's *highest* GP/Assets (0.208 vs 0.116–0.130). I rank on raw components, not the label. Quality is genuinely strong: gross margin has expanded 8.6% → 12.1% (FY21→FY25), ROIC 11.7% → 34.2%.
- **Earnings Revision:** The score is computed on **FY2030 estimates with only 4 analysts** (FY2029 base: 2 analysts). This is not a tradeable revision signal. It is *not* evidence of near-term estimate momentum.

---

### 2. Price Statistics

| Metric | 504-day (2y) | 252-day (1y) |
|---|---|---|
| Annualised return | **+44.8%** | — |
| Alpha vs SPY (annualised) | **+8.87%** | — |
| Beta vs SPY | **3.044** | 3.033 |
| R² | **0.295** | — |
| Sharpe | **0.571** | **−0.108** |
| Sortino | **0.815** | — |
| Annualised volatility | **78.5%** | 84.4% |
| Max drawdown | **−60.05%** | −60.05% |

**Statistical reliability (critical):**
- **Alpha is not significant.** Residual vol = 78.5% × √(1−0.295) ≈ 65.9%; SE(α) ≈ 65.9/√2 ≈ **46.6%** → **t ≈ 0.19**. The +8.9% alpha is statistically indistinguishable from zero. Only 29.5% of CLS variance is market-explained; ~70% is idiosyncratic.
- **Sharpe 0.571 has SE ≈ 0.71** over a 2-year window (t ≈ 0.81) — not significant.
- **Beta 3.04 IS significant** (SE ≈ ±0.19). This is the one robust statistic in the set.
- **Beta regime break:** published beta = **1.412**; realised beta = **3.03–3.04**. Market sensitivity has **more than doubled**. Any position sizing built on the published beta understates true risk by >2x.
- Sharpe differs by convention across tools (0.571 vs 0.679 approx.) — geometric vs arithmetic annualisation; treat as a 0.57–0.68 range.

---

### 3. Composite Quant Signal: **NEUTRAL** (composite 38/100)

Equal-weight and factor-weighted composites both land at **~38/100** — below the 50 midpoint, but not a Sell.

**Why not Sell:** Quality is top-quartile (ROIC 34%, GP/Assets #1 in group, F-Score 7), revisions are positive sector-wide, and on FY2027E EPS of $22.00 the stock trades at **8.6x** — only 16.5x on FY2026E of $11.44. Valuation is *not* stretched on forward numbers.

**Why not Buy:** Momentum is a falling knife (−34.9% 12-1, −32.2% in 63 days, −60% max DD), beta is 3.0, and the low-vol factor is decisively negative. Value is bottom-quartile on cash-flow multiples (P/FCF 47.9x).

**The pivotal issue:** The "cheap on forward EPS" case rests on consensus implying revenue of **$12.4bn (FY25) → $40.2bn (FY27) → $56.4bn (FY28)** — a ~66% CAGR extrapolation of AI/datacenter capex. The ~48% drawdown from the September 2026 peak (~$366) to $188.73 indicates the market has begun discounting exactly this. Analyst targets (median ~$430) are **stale** — set at $263–300 prices before the most recent leg down.

**Triggers:** Upgrade to Buy on 63-day momentum turning positive + realised vol < 55% + a base above the prior low. Downgrade to Sell on any cut to the FY2027 revenue line, or accruals continuing to rise.

---

### 4. Key Quant Risk Flags

1. **Momentum reversal / falling knife — HIGHEST.** No stabilisation signal. −60.1% max DD. Do not buy on weakness without volatility contraction.
2. **Beta regime break — HIGH.** 1.41 published vs 3.03 realised. Stress-test sizing at 3.0× SPY, not 1.4×.
3. **Earnings quality deteriorating — MEDIUM.** Accruals flipped to **+0.024** (from −0.0077 FY24, −0.014 FY23). Net income $832m vs OCF $660m — earnings outrunning cash for the first time in the sample. Still below the 0.05 warning threshold, but direction is wrong; F-Score withheld points on accruals and leverage (7/9).
4. **Estimate-extrapolation risk — HIGH.** FY27–28 consensus embeds a doubling of revenue. Thin analyst bases (7 analysts FY27–28; 4 on FY30). If capex normalises, E and multiple compress together.
5. **Factor crowding / systematic unwind — MEDIUM.** Entire EMS group down together: JBL −23.4%, SANM −33.8%, CLS −34.9%, FLEX −39.5%. This is a **group de-rating, not stock-specific** — CLS underperforms on beta, not on fundamentals. Note CLS–JBL ρ = 0.69 but CLS–NVDA only 0.46, so it is the *most idiosyncratic* name in the peer set — less crowded, but higher single-name risk.
6. **Liquidity — LOW concern.** $22bn+ market cap; adequate for institutional sizing.
7. **Sample-size caveat.** 2-year estimation window is too short for the alpha/Sharpe estimates to carry inference; peer group of 4 makes ranks coarse quartiles. Only the beta estimate is statistically robust.

**Bottom line:** A genuinely high-quality, high-growth business in a violent, sector-wide momentum drawdown. Factors conflict cleanly — Quality and Revisions say own it, Value, Momentum and Low-Vol say stand aside. **Neutral**, with an explicit prohibition on adding until momentum and volatility stabilise.
