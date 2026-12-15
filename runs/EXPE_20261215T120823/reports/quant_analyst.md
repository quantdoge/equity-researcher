# Quant Analyst

- Symbol: EXPE
- Elapsed: 45.2s

---
## EXPE — Quantitative Factor & Risk Report
**Expedia Group, Inc.** | Consumer Cyclical / Travel Services | Price $240.74 (last close 2026‑11‑30: $248.70) | Mkt cap ≈ $31.8B (131.9M diluted) | EV ≈ $31.1B
Peer set (n=5, all Travel Services): EXPE, BKNG, ABNB, MAR, HLT. **Ranks below are within this 5‑name group — a small sample; treat percentile precision as indicative, not statistically robust.**

### 1. Factor Scores

| Factor | Raw Value | Score (0–100) | Sector Rank | Signal |
|---|---|---|---|---|
| **Value** | P/E 24.5x; EV/EBITDA **13.5x**; P/FCF **10.2x** (FCF yield 9.8%); P/B 12.5x; Div yield 0.8% | **85** | **1 of 5** on EV/EBITDA and P/FCF; 2 of 5 on P/E | **Strong Buy** — cheapest OTA/hotel name in group |
| **Momentum (12‑1)** | **−14.9%** | **20** | 4 of 5 (BKNG −18.0%, ABNB +0.8%, MAR +25.9%, HLT +18.7%) | **Sell** |
| **Quality** | ROE 50.8%; GP/Assets **0.543**; Accruals **−0.106** (excellent); ROIC 20.3%; Piotroski **5/9** | **70** | 2 of 5 on GP/A and accruals | **Buy** (ROE flattered — see flags) |
| **Low Vol** | Ann. vol **47.6%**; beta 0.92; max DD **−30.5%** | **10** | **5 of 5 — worst** (vol: MAR 25.4%, HLT 24.2%, BKNG 38.3%, ABNB 40.9%) | **Strong Sell** |
| **Earnings Revision** | +10.28% "upgrade" (forward EPS 37.17 vs 33.71) | **55** | n/a | **Neutral — signal not usable** (see flag #2) |

**ROIC trajectory (improving, genuine):** 2022 10.6% → 2023 11.0% → 2024 14.1% → 2025 **20.3%**.

### 2. Price Statistics (252 trading days, vs SPY)

| Metric | Value |
|---|---|
| Annualised return | 12.69% |
| Annualised volatility | **47.94%** (peer max) |
| **Alpha (annualised)** | **+6.17%** |
| Beta | 0.922 (low-vol calc: 0.917; company 5y beta: 1.422) |
| **R²** | **0.101** — market explains only 10% of variance |
| Sharpe (rf=0) | 0.265 |
| Sortino (rf=0) | 0.36 (implied downside dev ≈ 35.2%) |
| Max drawdown | **−30.48%** (peak ~$340 Aug‑2026 → $235 Nov‑2026; also −33% Feb‑2026, $278→$187) |
| Liquidity | ~1.8M shares/day ≈ $430M — **no liquidity constraint** |

**Alpha is statistically indistinguishable from zero.** With R²=0.101, residual vol = 47.94%×√0.899 ≈ 45.5% annualised; the monthly alpha of ~51bp against monthly residual vol of ~13.1% gives **t ≈ 0.14**. Report the +6.17% as an estimate, not evidence of skill/excess return. Beta 0.92 does *not* make this a defensive holding — 90% of its risk is idiosyncratic and unhedgeable with index shorts.

### 3. Composite Quant Signal: **NEUTRAL** (value/quality-tilted)
Equal-weight composite ≈ **48/100**. The stock is the cheapest name in its travel cohort on cash-flow multiples with genuinely improving returns on capital and pristine accruals — but it carries the group's worst drawdown, volatility, and beta, plus outright negative momentum. Value and quality say buy; price action and risk say avoid. This is a classic "cheap for a reason / falling knife" configuration: statistically, negative 12‑1 momentum persists over 1–3 month horizons, so the value signal has no near-term catalyst support. **Neutral with a limit-order bias below ~$225; do not chase.**

### 4. Key Quant Risk Flags

1. **Momentum reversal / downtrend intact.** −14.9% 12‑1, and the Nov‑2026 post‑earnings sequence ($315 → $272 → $248) shows distribution, not basing. Negative momentum is the strongest single negative in the model, and it is only 1 of 5 peers — sector-wide de‑rating (BKNG −18%) means this is OTA-thematic, not stock-specific, so a single-name bounce is unlikely without a sector catalyst.
2. **Earnings-revision signal is contaminated — do not trade it.** The tool compared the **2030E** ($37.17) to the **2029E** ($33.71); that +10.3% is largely forecast horizon decay, not a true revision. Separately, consensus 2026E EBITDA of **$4.87B vs $2.30B reported in 2025** implies a 112% jump that is not credible on reported figures (likely adjusted‑EBITDA convention mismatch). Consequently the implied 11.3x forward P/E on 2026E EPS of $21.24 is **not a real valuation datapoint**. Use the trailing 24.5x / 13.5x EV/EBITDA instead.
3. **Quality score is structurally flattered.** ROE 50.8% sits on only ~$2.55B of book equity (P/B 12.47x) after buybacks cut diluted shares from 161.8M (2022) to 131.9M. Peer ROEs are *negative* for the same reason (BKNG −97%, MAR −69%, HLT −27%), so ROE is unusable for cross-sectional ranking here — I weighted GP/Assets and accruals instead. Piotroski 5/9 is only Moderate: leverage rose (F5=0), ROA declined (F3=0), asset turnover fell (F9=0).
4. **Highest factor-crowding/volatility risk in the cohort.** Vol 47.6% is ~1.9x MAR/HLT; max DD −30.5%. Risk-adjusted quality is bottom-decile: Sharpe 0.245 vs BKNG −0.33, but ABNB 1.24, MAR 1.28, HLT 1.06. Sorting by Sortino, EXPE's 0.36 is the weakest defensible reading in the group. Any long needs a vol-scaled position (~½ the notional of a MAR position for equal risk).
5. **Data inconsistencies to resolve before action:** profile market cap $27.2B vs $31.8B computed from price × diluted shares; valuation-tool price $240.74 vs $248.70 last close (11/30); beta reported as 1.422 (profile) vs 0.92 (regression). Use the regression beta and the price × shares market cap.
6. **Sample-size caveat:** all "sector rank" figures rest on n=5. No claim of quintile significance is warranted.

**Supporting positives not to dismiss:** accruals of −0.106 are the second-best in the cohort (strong cash conversion; FCF yield 9.8% corroborates), ROIC up 10.6%→20.3% over four years, and net income rising $352M→$1.29B — the fundamental trajectory is real even though the price isn't paying for it yet.
