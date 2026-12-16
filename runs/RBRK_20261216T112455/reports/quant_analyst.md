# Quant Analyst

- Symbol: RBRK
- Elapsed: 41.5s

---
# RBRK — Rubrik, Inc. | Quantitative Factor Report
**Price $106.78 · Mkt Cap $22.34B · EV $20.43B · Technology / Software–Infrastructure · IPO 2024-04-25**

> **Peer set note:** the platform's default Technology sector list is mega-cap hardware/semis (AAPL, MSFT, NVDA, AVGO, TSM) — not investable comparables for a $22B data-security software company. I built a purpose-built peer group: **CRWD, PANW, ZS, S, TENB (n=6 incl. RBRK)**. With n=6 each rank step ≈ 17 percentile points, so treat ranks as directional, not quintile-precise.

## 1. Factor Scores — RBRK

| Factor | Raw / Input | Peer Rank (n=6) | Score /10 | Signal |
|---|---|---|---|---|
| **Value** | P/E −59.99 · EV/EBITDA −75.09 · P/FCF 82.83 · P/B n/a (BVPS −$2.64) · EV/Sales 15.5x | 4–5 of 6 on P/FCF; **5 of 6** on EV/EBITDA | **2.0** | **Bearish** |
| **Momentum (12-1)** | +13.20% | **2 of 6** (TENB 19.8, RBRK 13.2, ZS 12.4, S 10.4, CRWD 4.7, PANW −5.2) | **6.5** | **Bullish** |
| **Quality** | ROE 67.1%* · GP/Assets 0.381 · Accruals −0.228 · F-Score 6/9 · ROIC −56.5% · FCF margin 19.2% | **3 of 6** (best gross margin 80.1%; worst FCF margin but 1) | **5.0** | **Neutral** |
| **Low Vol** | Vol 73.4% · Beta 1.525 · MDD 26.8% | **6 of 6 — worst** on both vol and beta | **1.5** | **Strong Bearish** |
| **Earnings Revision** | Tool: +28.23% to $2.10 — **INVALID, see flag #2** · PT median $123 (+15.2% vs spot) | Target drift positive, 19/19 Buy-rated | **6.0** | **Mildly Bullish** |

\*ROE 67% is an artifact — book equity is **negative** ($−2.64/sh) after cumulative losses. Do not use.

**Composite (M 25 / Q 25 / V 20 / LV 15 / Rev 15): 4.40 / 10**

## 2. Price Statistics (252 trading days)

| Metric | Value | Read |
|---|---|---|
| Annualised return | **127.28%** | Exceptional — but see decomposition |
| 12-1 momentum | 13.20% | Only 13% ex-last-month |
| Implied last-21d return | **+12.43%** | (1.2728 / 1.1320 − 1) — gains are *recent* |
| Annualised vol | **73.42%** (Sharpe tool: 74.27%) | 1st percentile worst in peer group |
| Beta vs SPY | **1.525 / 1.533** | Highest in peer group |
| **Alpha (annualised)** | **+100.95%** | **t ≈ 1.45 → NOT significant** |
| R² | **0.1177** | **88% idiosyncratic** — beta is a poor risk descriptor |
| Sharpe | **1.714** (vol-tool variant: 1.465) | t ≈ 1.09 → NOT significant |
| Sortino | **2.732** | Return-heavy; no downside SE available |
| Max drawdown | 26.8% | Implausibly shallow for 73% vol — trending window |

**Alpha significance math:** residual vol = 74.27 × √(1−0.1177) = 69.8%. SE(α) ≈ 69.8pp for a 1-year window → t = 100.95/69.8 = **1.45, p≈0.15.** SE(Sharpe) ≈ 1.57 → **t = 1.09.** Neither clears a 5% hurdle.

## 3. Composite Quant Signal: **NEUTRAL** (4.40/10)

**The numbers do not support the story — but they don't refute it either.** Momentum and quality are genuinely good; valuation and volatility factors are the worst in the peer group and they cancel the rest. This is a **high-growth, high-beta, high-multiple name with no statistical edge at current prices.** Nothing here is statistically significant.

Business fundamentals *are* inflecting hard, and this is real, not narrative: revenue **$1,316.2M, +48.5% YoY**; gross margin **62.1% → 70.0% → 80.1%**; operating margin **−48.8% → −127.9% → −26.2%**; FCF **−$16.9M → +$31.3M → +$253.3M**. Rule-of-40 = **67.7**. That is a legitimate quant signal, and it's the reason this isn't a Sell.

## 4. Key Quant Risk Flags

1. **Fully-loaded FCF is NEGATIVE — the single most important caveat.** FY26 FCF of $253.3M is struck after adding back **$329.4M of SBC (25.0% of revenue)**. Treat SBC as a real cost and FCF = **−$76.1M**. The headline **82.8x P/FCF is SBC-inflated; on a fully-loaded basis the multiple is undefined (negative).** Correspondingly, the "high quality" accruals reading (−0.228) is largely an SBC add-back artifact, not cash-quality evidence.
2. **The earnings-revision score is a data artifact — disregard it.** The tool compared the FY**2031** estimate ($2.10, **2 analysts**) against the FY**2030** estimate ($1.6377, **1 analyst**) — different fiscal years and different analyst counts, not a 3-month revision. The +28.2% is simply the implied FY30→FY31 growth in one analyst's long-dated model. My 6.0 revision score rests instead on price-target drift (median **$123**, +15.2%), which is a weak but genuine proxy.
3. **Momentum reversal risk: HIGH.** Split the 127% 12-month return: **13.2% over months 2–12, +12.4% in the last 21 days alone.** Nearly half the trailing-year gain is a one-month surge. Fresh but fragile — a classic short-term reversal setup, and 73% vol means a 20–25% drawdown is a routine event, not a tail event.
4. **Sample size fails.** IPO 2024-04-25 → **~1.7 years of history maximum.** Every 252-day statistic here is a single window; alpha, Sharpe and Sortino are all statistically indistinguishable from zero. Do not size a position on them.
5. **Worst-in-class volatility profile.** Vol 73.4% and beta 1.53 are both last of six; Sharpe **1.714 ranks 5 of 6** (PANW 2.43, TENB 2.02, S 1.93, CRWD 1.84, **RBRK 1.71**, ZS 1.18). Beta-hedging is ineffective at R² 0.12.
6. **Dilution / factor crowding.** Weighted diluted shares **154.3M → 196.5M (+27.3%)**; Piotroski F7 (no new shares) = **0**. F-Score 6/9 is moderate, held back by negative ROA, dilution, and flattening asset turnover. Correlations with CRWD **0.763**, PANW **0.733**, ZS **0.693** — this is a crowded security-software factor trade, and the whole cohort de-rates together.
7. **Valuation offers no cushion.** EV/Sales 15.5x TTM, 80.7x EV/FCF, negative P/E and EV/EBITDA, negative book value. P/FCF of 82.8x sits *at* the peer median ($82.2x) — fair vs. peers, expensive in absolute terms.

**Bottom line:** Quality 5.0 and Momentum 6.5 are offset by Value 2.0 and Low-Vol 1.5 → **Neutral**. The fundamental inflection (FCF turn, 80% gross margin, 48% growth) is the bull case, but the SBC-adjusted cash flow, 73% volatility, and sub-1.5 t-stats mean there is **no statistical basis for a directional call at $106.78**. A momentum/quality tilt is defensible for a growth sleeve with explicit drawdown tolerance; it is not a value or low-vol holding.
