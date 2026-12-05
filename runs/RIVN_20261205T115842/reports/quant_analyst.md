# Quant Analyst

- Symbol: RIVN
- Elapsed: 38.0s

---
## Rivian Automotive (RIVN) — Quantitative Factor Report

**As of:** last trade 2026-12-04, close **$12.31** | Sector: Consumer Cyclical / Auto Manufacturers | Mkt cap ~$18.0B (see data caveat #1) | IPO 2021-11-10

---

### 1. Factor Scores Table

| Factor | Score (0–100) | Sector Rank | Signal |
|---|---|---|---|
| Value | **30** | 3 of 3 (auto cohort) | Negative — multiples unusable (P/E −4.0, EV/EBITDA −5.9, P/FCF −5.9); P/B 3.18 on −79% ROE is *not* cheap |
| Momentum | **25** | 3 of 3 | Bearish — 12-1 = **−18.6%**; 6-mo −27.4%; YTD −36.6%; only offset is +19.2% rebound off the 11/20 low |
| Quality | **8** | 3 of 3 | Very weak — ROE −79.4%, ROIC −31.9%, GP/assets 0.97%, Piotroski **F-score 4** |
| Low Vol | **5** | 3 of 3 | Worst in cohort — 60.2% annualised vol, beta 1.78, max DD 48.7% |
| Earnings Revision | **40** | n/a (single name) | Neutral-to-negative *ex-artifact* — see caveat #2; the "+210% upgrade" is a period-roll false positive |
| **Composite** | **≈23** | — | **Sell** |

**Factor detail**

- **Value:** P/B 3.18 is the only usable multiple. EV ≈ $18.4B (using current share count) against EBITDA of **−$2.56B**. No FCF yield (−$2.49B FCF). Cheap only *relative to TSLA* (P/E 380, EV/EBITDA 120); expensive vs TM (EV/EBITDA 4.0).
- **Quality:** FY25 revenue $5.387B, gross profit **+$144M (2.7% margin)** — first positive GM, up from −$1.20B in FY24. But operating income −$3.585B, net income −$3.646B, SBC $741M. Trajectory is improving (gross margin, asset turnover, ROIC −43.9% → −31.9% over 3yrs), which is why it's not a zero.
- **Momentum:** Weakest of the three auto names (TM +15.7%, TSLA −0.6%, RIVN −18.6%). Tape is a clean downtrend from the Dec-2025 $22.45 close with high-volume distribution days.
- **Revision:** FY26 consensus EPS **−$2.10** (12 analysts), FY27 −$1.89, FY28 −$1.34, FY29 −$0.48, first positive FY30 +$0.53 — only **4 analysts** cover FY30 EBITDA breakeven. Consensus revenue growth is aggressive: FY26 +43%, FY27 +51%, FY28 +30%. Revisions to PT on 10/30/26 were **downward** (Cantor to $16, Needham to $18).

---

### 2. Price Statistics (252-day window vs SPY)

| Metric | Value |
|---|---|
| Annualised return | **−15.18%** |
| Annualised volatility | **61.03%** (60.19% alt calc) |
| Beta vs SPY | **1.791** (1.782 alt; profile beta 1.644) |
| Alpha (annualised) | **−29.13%** |
| R² vs SPY | **0.229** (≈77% idiosyncratic) |
| Sharpe | **−0.249** |
| Sortino | **−0.352** |
| Max drawdown (tool) | **−48.71%** |
| Observed peak→trough | $22.45 (12/19/25) → **$10.33** (11/20/26) = **−54.0%** |
| Correlation: SPY / TSLA / TM | **0.477 / 0.440 / 0.233** |
| Liquidity | ~30M sh/day ≈ **$360M ADV** — no liquidity constraint |

**Statistical significance caveat:** the −29.1% alpha is **not significant**. With R² = 0.229, residual vol ≈ 53.6% annualised, so SE(alpha) ≈ 53.6 over a 1-year window → **t ≈ −0.54**. One cannot reject zero alpha at any conventional level. The beta (1.78–1.79) *is* well estimated (t ≈ 8.6). Sortino worse than Sharpe confirms the loss distribution is fat-tailed to the downside — the negative tail is not symmetric noise.

**Analyst targets:** 12 recent PTs, mean **$17.0**, median **$16.5** → **+34% implied** upside from $12.31. But these are stale relative to price (posted $11.45–$17.85) and the three most recent were reiterations/lowerings.

---

### 3. Composite Quant Signal: **SELL**

Weighted composite (Value 20%, Momentum 25%, Quality 25%, Low Vol 10%, Revision 20%) = **22.8/100**.

The only factors preventing a Strong Sell are (a) a genuinely improving gross-margin/ROIC trajectory, (b) an accruals ratio of −0.193 that is *not* signaling earnings manipulation (it's a working-capital release and negative-NI artifact), and (c) a low 0.23 R² to the market, meaning the stock is a company-specific catalyst bet rather than a beta trade. On the four factors that are measurable and clean — momentum, quality, volatility, and absolute valuation — RIVN ranks **last in its cohort**.

---

### 4. Key Quant Risk Flags

1. **Momentum reversal / trend persistence:** 12-1 momentum negative and 6-month trend negative. Historically negative-momentum names in the bottom volatility-adjusted decile continue to underperform over 3–6 months. The +19% November rebound is a one-month bounce inside a −54% drawdown, not a trend change.
2. **Factor crowding (the opposite risk):** RIVN is *not* crowded on quant factors — it's a retail/event-driven name with 0.23 R². The crowding risk is concentrated in the *narrative trade*, not in a systematic factor. It will not be rescued by factor rotation.
3. **Binary event risk:** 2026-02-13 single-day move **+26.6%** ($14.00 → $17.73, 128M shares). Distributions are non-normal; Sharpe/Sortino understate gap risk. A 60% vol name with event clustering cannot be sized on vol alone — use gap-adjusted risk limits.
4. **Dilution:** Shares 947M → 1,013M → **1,186M diluted** (FY23→FY25), **+25% in two years**, and buybacks are zero. Per-share value accrual is being diluted away even as absolute EBITDA improves. F-score component F7 = 0.
5. **Estimate quality:** Only 4 analysts on the FY30 period where the "profitability" lives. The consensus positive FY30 EPS (+$0.53) rests on 4 estimates with a range of $0.41–$0.62 — a sample too small for factor inference.
6. **Data integrity flags** (do not model off these without a fix):
   - Market cap: profile $17.97B vs valuation tool $14.60B (diluted weighted-avg shares 1.186B vs implied 1.46B current). Share count is *rising*, so $18B / P/B ~3.9x is the better estimate.
   - Toyota peer P/E of **0.07** is a feed error and was excluded from relative-value work.
   - Sector peer list returned broad Consumer Cyclical (AMZN, HD, MCD…), not autos. Cross-sectional ranks use the Auto-Manufacturers cohort (TSLA, TM, RIVN), **n = 3 — too small for valid quintile ranks.** Treat all "sector rank" figures as directional only.

**What would change the call:** two consecutive quarters of upward FY27/FY28 EPS revisions *and* positive gross profit sustained above 5% margin would lift Quality and Revision into neutral territory and move the composite toward Neutral (35–40). Nothing in the current data set does that yet.
