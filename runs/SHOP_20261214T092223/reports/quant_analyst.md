# Quant Analyst

- Symbol: SHOP
- Elapsed: 31.3s

---
# SHOP (Shopify Inc.) — Quantitative Factor Report
**Price $161.28 | Mkt cap ~$207–210B | Sector: Technology / Software–Application | Data as of latest available period (FY2025 statements)**

---

## 1. Factor Scores Table

| Factor | Score / Raw Inputs | Sector Rank (of 5 software comps*) | Signal |
|---|---|---|---|
| **Value** | P/E **171.6x**, EV/EBITDA **106.2x**, P/FCF **104.9x**, P/B **15.6x** | **4/5** (~20th pct) | **Strong Negative** — priced for perfection |
| **Momentum (12-1)** | **+3.46%** trailing-12m ex-last-month | **2/5** (60th pct) | Mild Positive (weak in absolute terms) |
| **Quality** | ROE **9.14%**, GP/Assets **0.366**, Accruals **−0.0528**, F-Score **6/9**, ROIC 10.75% | **4/5** (near-tie with CRM) | Neutral–Negative (tool verdict: "low") |
| **Low Volatility** | Ann. vol **61.5%**, beta **1.556** (252d) / **1.923** (504d), max DD **31.0%** (1y) / **46.7%** (2y) | **4/5** | Negative — high-beta, high-vol |
| **Earnings Revision** | FY2030 EPS **$4.93** vs $4.29 three months prior = **+14.99%** | n/a (only 10 analysts) | **Positive**, but low confidence — see caveat |

\*Peer set: MSFT, PLTR, CRM, HUBS (Software–Application). Raw peer values: Value — CRM 21x/12.5x/10.9x, MSFT 24.5x/16.1x/48.9x, HUBS 194x/36.1x/12.6x, PLTR 285x/270x/220x. Momentum — MSFT +5.3%, PLTR +1.3%, CRM −15.2%, HUBS −12.1%. Quality — PLTR is the only peer flagged "high" (ROE 21.7%, GPA 0.41); MSFT ROE 30.2% but GPA 0.297; HUBS GPA 0.68 but ROE 2.2%.

**Quality detail:** the strength is gross profitability (GP/assets 0.366, top-2 in group) and negative accruals (clean accounting). The weakness is the 9.1% ROE — capital-light balance sheet plus a large equity/cash base suppresses returns. ROIC trajectory is encouraging: **−13.9% (2023) → +8.5% (2024) → +10.75% (2025)**. F-Score 6/9 loses points on ROA improvement, share dilution, and gross-margin trend.

**Revision caveat (important):** the +15% revision is measured on the **FY2030** consensus — a 5-year-out estimate with only 10 analysts covering EPS (vs 40 for revenue near-term). This is a long-duration signal, not the 12-month revision momentum that has documented predictive power. Treat it as a directional sentiment indicator, not a tradeable factor.

---

## 2. Price Statistics

| Metric | 252-day | 504-day |
|---|---|---|
| Annualised return | 33.2% (implied) | **42.51%** |
| Annualised volatility | **61.48%** | **59.06–59.32%** |
| Beta vs SPY | **1.556** | **1.923** |
| Alpha (annualised, OLS) | — | **+18.98%** |
| R-squared vs SPY | — | **0.213** |
| Sharpe (rf=0) | 0.706–0.717 | **0.717** |
| Sortino (rf=0) | — | **1.142** |
| Max drawdown | **−30.97%** | **−46.71%** |

**Statistical read — do not over-interpret alpha.** With R² of just 0.213, ~79% of SHOP's variance is idiosyncratic. Residual vol ≈ 52.6%, giving a standard error on the annualised alpha of roughly **37pp** → **t-stat ≈ 0.5**. The +19% alpha is **not statistically significant**; the honest point estimate is "large positive but indistinguishable from zero." Sharpe of 0.72 over two years carries a standard error of roughly ±0.7 — likewise not significant.

**Beta is unstable and horizon-dependent:** 1.56 (1y daily), 1.92 (2y daily), 2.68 (provider's multi-year monthly). Any risk model using a single beta is fragile — I'd use ~1.9 as the central estimate and stress-test up to 2.5.

**Drawdown profile:** −46.7% peak-to-trough within 2 years (twice the market's typical), with the April 2025 trough at $69.84 vs the September 2025 high of ~$157 — a textbook high-beta momentum name with violent reversals.

---

## 3. Composite Quant Signal: **NEUTRAL** (lean Sell on factors, offset by revisions/momentum)

**Blend:** Value −1.2 | Quality −0.4 | Momentum +0.5 | Low Vol −0.9 | Revisions +0.5 (horizon-discounted from +1.0) → equal-weight composite ≈ **−0.30** (slightly negative, within noise).

The setup is a classic growth-premium profile: **top-quintile expensive, bottom-quintile low-vol, mid-pack momentum, poor quality on an ROE basis** — and the one genuinely bullish factor (revisions) sits five years out on thin analyst coverage. There is no factor-based case for a Buy here. Conversely, the 19pp alpha and 1.14 Sortino say the trend has been rewarded, which argues against an outright Sell. **Neutral / not a factor-add.**

**Corroboration:** consensus targets cluster around $165 (Bernstein 165, Piper 172, UBS 160 Neutral, JPM 200 Overweight, Cantor 150) → median **~$165 = +2.3%** upside vs spot. Roughly flat expected return, consistent with a Neutral call.

---

## 4. Key Quant Risk Flags

1. **Valuation tail risk (highest severity).** 171.6x P/E, 106x EV/EBITDA, 105x P/FCF. EV/EBITDA is ~6.6x MSFT and ~8.5x CRM. Any deceleration in the implied ~24% revenue CAGR (FY27 $19.0B → FY30 $36.3B) is mechanically de-rating — no margin of safety, and no dividend to cushion.
2. **Momentum reversal risk.** 12-1 momentum is only +3.5% — decelerating relative to the +33% 1-year return. Price is roughly flat since September 2025 despite the August 2025 earnings gap (+22% single day). Weak absolute momentum in a high-beta name is a common pre-reversal signature.
3. **Beta / factor crowding.** ~2.0 beta and 59% vol means a market drawdown of 10% implies roughly a 20% SHOP drawdown; historical max DD is −46.7%. SHOP sits in the crowded "long-duration growth" factor bucket — a rates or risk-appetite shock hits value and low-vol factors simultaneously.
4. **Low R² (0.21).** Factor models explain almost none of SHOP's returns. This is 79% stock-specific risk — position sizing should be governed by idiosyncratic vol, not market beta.
5. **Earnings quality.** Accruals are negative (good, −0.053) but the *weakest* of the peer group, and F-Score at 6/9 with a dilution flag (F7 = 0) and no gross-margin improvement (F8 = 0) means earnings quality is adequate, not clean.
6. **Sample-size gaps.** (a) Revision signal rests on **10 analysts for FY2030** — statistically thin. (b) Alpha/beta, Sharpe and Sortino are computed on 2 years of daily data; with 59% vol the parameter estimates are wide (alpha not significant at t≈0.5). (c) Sector ranks are from a **5-name** hand-built software comp set — not a full-sector cross-section, so percentiles are illustrative rather than precise. Peer SME coverage (mid-cap application software) was unavailable in this feed; no direct SaaS-basket multiples were verified.
