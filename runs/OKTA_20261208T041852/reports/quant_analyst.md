# Quant Analyst

- Symbol: OKTA
- Elapsed: 88.4s

---
## OKTA — Quantitative Factor Report
**Price $208.74 (2026-12-07) · Mkt cap $37.4B (diluted) · EV $35.3B (net cash ~$2.1B) · FY ends Jan-31**

⚠️ **Data integrity note first.** Two supplied factor tools produced outputs that are *arithmetically impossible* against the raw price series, so I recomputed from primary data:
- `calculate_momentum_score` returned **−2.44%** (252d) and **−20.24%** (126d). The 126d figure implies a price of ~$262 six months ago; OKTA's maximum close in the entire sample is $232.17. **Tool is broken.**
- `calculate_earnings_revision_score` returned "+11.39% upgrade" by comparing the **FY2031** EPS estimate ($5.87, **n=4 analysts**) against **$5.27 — which is the FY2030 estimate**, a *different* fiscal year. This is the slope of the growth curve, not a revision. **Not a valid signal.**

---

### 1. Factor Scores

| Factor | Score (0–100, my est.) | Sector Rank | Signal |
|---|---|---|---|
| **Value** | 12 / 100 | Bottom quintile absolute; **1 of 4** in security-software peers | **Strongly negative** |
| **Momentum** | 88 / 100 | Top quintile (recomputed) | **Strongly positive** |
| **Quality** | 48 / 100 | Mid-pack | **Neutral** |
| **Low Vol** | 5 / 100 | Bottom decile | **Strongly negative** |
| **Earnings Revision** | 25 / 100 | Unmeasurable (n=4, wrong period) | **Not usable** |

**Value** — P/E 159.3x, P/B 5.35x, EV/EBITDA 99.4x, P/FCF 42.8x, FCF yield 2.34%, no dividend. Extreme in absolute terms. *But the cross-sectional twist matters:* vs. security-software comps OKTA is the cheapest name.

| | P/E | P/B | EV/EBITDA | P/FCF |
|---|---|---|---|---|
| **OKTA** | 159.3 | **5.35** | **99.4** | **42.8** |
| CRWD | n/m | 55.04 | 1324.1 | 187.8 |
| PANW | 1137.9 | 12.65 | 249.6 | 84.5 |
| ZS | n/m | 16.88 | 226.5 | 51.5 |
| *Peer median* | — | 16.88 | 249.6 | 84.5 |

OKTA trades at a ~68% P/B discount, ~60% EV/EBITDA discount and ~49% P/FCF discount to peer median. **n = 4 — indicative only, not statistically robust.** (The `get_sector_peers` set returned is AAPL/MSFT/NVDA/AVGO — mega-cap semis and hardware, *not* valid comparables for a $35B identity-software vendor. "Sector rank" against that set is meaningless; I substituted the correct peer group.)

**Momentum (recomputed from raw closes)** — 12-1 month momentum = **+99.3%** ($85.90 → $171.16, skipping the last 21 days). Total 12-month return +143%; 6-month +78.6%; 3-month +24.5%; last month +22.0%. Momentum is *accelerating*, not decaying — the strongest reading in the screen.

**Quality** — Contradictory, hence mid. Strengths: **Piotroski F-Score 8/9**; gross margin 77.4% and rising (74.3% → 76.3% → 77.4%); accruals ratio **−6.68%** (earnings fully cash-backed, four straight negative years); GP/assets 23.3% (Novy-Marx solid). Weaknesses: **ROIC 2.01%** — far below any reasonable cost of capital (~9–10%), i.e. still economically value-destroying despite sharp improvement (−7.18% → −1.01% → +2.01%); ROE just 3.36%. F-Score component F7 (no dilution) **fails** — share count 163.6M → 179.3M over three years (+9.6%).

---

### 2. Price Statistics

| Metric | 252d | 126d |
|---|---|---|
| Alpha (annualised, vs SPY) | **+151.8%** | +123.7% |
| Beta | 1.495 | 1.828 |
| R² | **0.092** | 0.149 |
| Sharpe | 1.98 | 1.39 |
| Sortino | 3.71 | 2.50 |
| Annualised vol | 79.6% | 80.0% |
| Max drawdown | **−33.1%** (tool: −27.3%) | — |

- **Alpha is not statistically significant.** With R² = 0.09, residual vol ≈ 76%; SE(alpha) ≈ 76% on a one-year window → **t ≈ 2.0, 95% CI roughly [0%, +305%]**. The point estimate of +152% is an extrapolation artifact of a single extraordinary year, not a durable edge. Treat as "large raw outperformance, weakly attributable to skill."
- **Beta is unstable:** 1.50 (252d) vs 1.83 (126d) vs 0.70 (5-yr reported in profile). SE(β) ≈ 0.32, so 1.50 ± 0.32 overlaps the 126d estimate. Directionally high-beta, but the low R² means most of OKTA's risk (91%) is idiosyncratic.
- **Max drawdown −33.1%** on closes: $94.07 (2026-01-13) → $62.93 (2026-04-10), despite a +143% full-year return. The tool's −27.3% appears to use intraday $68.77 vs a $94.65 high (2026-01-07), excluding the January highs. **Note the Feb–Apr 2026 −33% collapse then a 3.3x rally off the low — this is a violently trending, high-dispersion name.**
- Sharpe 1.98 / Sortino 3.71 → Sortino/Sharpe ratio 1.88 confirms materially positive return skew (fat right tail). Strong risk-adjusted performance *within the sample*, but Sharpe is computed at a 0% risk-free rate and on the same single bull window — both figures are inflated by construction.

---

### 3. Composite Quant Signal: **NEUTRAL (momentum-tilted)**

Factor signs are in open conflict: 1 strong positive (momentum, top quintile) against 2 strong negatives (value bottom quintile absolute, low-vol bottom decile) and 1 mediocre (quality mid, ROIC below WACC). Equal-weighting the four scorable factors gives a score near the middle of the distribution; I do **not** get a clean "top quintile on value + momentum + quality" configuration that would justify a Buy.

What would flip it: sustainable ROIC above ~10% (currently 2.01%, trending right but not there), or a P/FCF compression into the low 30s without momentum breaking. What would break it: any momentum reversal — the +99% 12-1 reading is precisely the setup where mean-reversion risk is highest.

---

### 4. Key Quant Risk Flags

1. **Momentum reversal / crowding risk — HIGH.** +99% 12-1 momentum with the last 21 days contributing +22% means the entire signal is riding a fresh, vertical leg (+$208.74 vs $171.16 three weeks ago). Late-stage momentum (last-month contribution >20% of total) has the worst forward risk/reward of any momentum sub-state. Combined with 80% vol, a 25–35% drawdown can happen in weeks — as it did in Feb–Apr 2026.
2. **Valuation has no downside cushion.** 99x EV/EBITDA and 42.8x FCF mean any deceleration in the ~11.8% revenue growth (FY26 $2.919B vs $2.610B) is re-priced violently. Growth durability, not multiple, is the only support.
3. **Factor crowding / short-interest squeeze contamination.** Nov 3 2026 volume 33.8M (vs ~2.5M average) and the −27% single-day gap on 2026-11-05 followed by a +38% two-week recovery signals event-driven positioning, not smooth institutional accumulation. Momentum readings built on such gaps are fragile.
4. **Vol/liquidity mismatch.** 79.6% annualised vol at 1.49–1.83 beta means position sizing must be ~5x smaller than a market-beta-equivalent for identical risk budget. 5 of the last 90 sessions traded >5M shares; there are genuine gap-risk sessions.
5. **Quality gap not captured by accruals.** Accruals ratio (−6.68%) and OCF/revenue (30.3%) look excellent, but both are flattered by heavy stock-based compensation, which the accruals metric does not adjust for. True owner earnings are materially below the $875M FCF implied by P/FCF. F-Score's failed dilution component (+9.6% shares over 3 years) corroborates dilution.
6. **Statistical caveats.** Alpha/beta/Sharpe/Sortino all rest on **one 252-day window (n≈252, one regime)** with R² ≈ 0.09; alpha t ≈ 2.0 is not significant at 5%. The earnings-revision factor is **unusable** (wrong fiscal period compared, n=4). Peer-value ranks rest on **n=4**. Sector-relative ranks from the tool are invalid for this name. Do not present the +152% alpha or the +11.4% revision as evidence in the memo.

**Bottom line:** the numbers support "powerful, accelerating price momentum on genuinely improving cash generation — purchased at an absolute multiple with zero margin of safety, with 80% volatility and an unusable revision signal." That is a trade, not a factor-supported investment. Recommend Neutral with explicit sizing discipline.

**Gaps:** no reliable estimate-revision history (only a single snapshot per fiscal year); no small/mid-cap security-software peer multiples beyond 3 hand-picked names; cross-sectional factor z-scores across the full universe not computed.
