# Quant Analyst

- Symbol: PANW
- Elapsed: 40.3s

---
## PANW — Quantitative Factor Scorecard

**Data note:** Feeds disagree on the live price. The valuation feed carries **$403.96** (mkt cap $308.6bn on 764m diluted shares); the OHLC series' last close (25-Nov-2026) is **$356.14** (profile mkt cap $331.7bn implies ~821m shares — inconsistent). I anchor price-based stats on the tool outputs as reported and use **$356** for target-implied upside. FY ends 31-Jul; latest period is FY2026.

### 1. Factor Scores Table

| Factor | Score | Sector Rank | Signal |
|---|---|---|---|
| Value | 25/100 | 3 of 5 | Bearish — P/E 1010x, EV/EBITDA 221x, P/FCF 75x, P/B 11.2x |
| Momentum | 45/100 | 3 of 5 | Neutral — 12-1M +4.7%, 6-1M **−2.4%** (negative short-horizon) |
| Quality | 30/100 | 4 of 5 | Bearish — ROE 1.1%, ROIC 2.3%, GP/assets 0.167, F-score 5/9 |
| Low Vol | 20/100 | 4 of 5 (est.) | Bearish — 47.6% 2y vol, β 1.21, max DD −36.0% |
| Earnings Revision | 40/100 | 3 of 5 | Mixed — EPS curve flat, but 16 price-target raises vs 1 downgrade |

Comp-set: PANW, CRWD, FTNT, NET, MSFT (Software–Infrastructure). Ranks are cross-sectional within these five names only — **n = 5 is too small for statistical significance**; treat ranks as ordinal colour, not percentiles.

**Value detail:** cheaper than CRWD (P/FCF 180x, negative EPS) and NET (444x), expensive vs FTNT (59.7x P/E, 49.6x P/FCF) and MSFT (27.1x, 54.2x). PANW's 75x P/FCF is mid-pack *within a richly valued group* — absolute valuation is the binding constraint, not relative.

**Quality detail:** the FY2026 step-down is severe — ROE 49.9% (FY24) → 14.5% (FY25) → **1.12%**, ROIC 10.5% → 15.2% → **2.3%**, GP/assets 0.167 (lowest in comp set vs FTNT 0.527, MSFT 0.297, CRWD 0.324). This is an acquisition-inflated asset base plus non-cash charges, not cash deterioration: operating CF rose to **$4.55bn** vs net income **$307m**. Accruals ratio **−0.0876** (negative = cash earnings exceed accruals, genuinely favourable, and improving from −0.034 in FY24). Piotroski 5/9 = Moderate; the misses are ROA trend, no-dilution (F7), gross-margin trend (F8), asset-turnover trend (F9) — all consistent with M&A dilution of returns.

**Revision detail (rectified):** the revision tool returned **−100%** by comparing the FY2031 consensus (which is stored as $0.00, a null artifact) against FY2030 ($5.64). That reading is **invalid and discarded**. Clean curve: FY2028 $4.91 → FY2029 $5.71 (+16.3%) → FY2030 $5.64 (−1.2%). Analyst breadth 20 → 12 → 5 as the horizon lengthens. Price targets are the more informative signal: 16 upward revisions Sep–Nov 2026 (DB $350→430, Wells $475→525, Rosenblatt →460), one downgrade (Bernstein, 17-Sep, PT $351). Mean target **$418.25**, median **$418** = **+17% vs $356** but **+3.5% vs the $404 feed price**.

### 2. Price Statistics

| Metric | 2Y (504d) | 1Y (252d) |
|---|---|---|
| Alpha (ann., vs SPY) | **+41.36%** | — |
| Beta | **1.216** | 1.213 |
| R² vs SPY | **0.126** | — |
| Annualised return | 59.11% | — |
| Annualised vol | 47.58% | 57.14% |
| Sharpe (rf=0) | **1.234** | 2.63 |
| Sortino (rf=0) | **1.926** | — |
| Max drawdown | **−36.0%** | −26.3% |

**Alpha is not statistically significant.** With R² = 0.126, residual vol = 47.58% × √(1−0.126) = **44.4%**; daily alpha = 41.36/252 = 0.164% vs SE = 2.80%/√504 = 0.125% → **t ≈ 1.3**. Below the 1.96 threshold. Verdict: the headline 41% alpha is a high-variance point estimate from 12.6% market-explained variance — **87% of PANW's risk is idiosyncratic**, so treat the alpha as unproven skill/luck-laden beta-plus-noise, not a durable signal. Sortino/Sharpe >1 with rf=0 means the *real* risk-free-adjusted ratios are roughly 1.5–1.7 lower.

### 3. Composite Quant Signal: **NEUTRAL (weak / −)**

Weighted (Value 20%, Momentum 25%, Quality 25%, Low-Vol 10%, Revision 20%) = **34/100**. Four of five factors below the 50 midline. The only positive is non-significant alpha and a favourable accruals/cash-conversion picture. Recent tape confirms the deterioration: peak $419.91 (6-Oct) → $309.29 (17-Nov) = **−26.3%**, then +15% rebound to $356 on 17–19 Nov volume (17.2m and 19.2m vs ~5.5m average — event-driven, likely the print/acquisition news).

### 4. Key Quant Risk Flags

1. **Momentum reversal risk — ACTIVE.** 12-1M +4.67% masks 6-1M **−2.37%** and a −26% drawdown from the October high. The sign flip between horizons is a classic deceleration pattern; PANW now lags CRWD (+31.6%) by ~27pts and sits mid-pack ahead of only FTNT (−9.8%).
2. **High idiosyncratic / factor-residual risk.** R² 12.6%, 47.6% vol, β 1.21. Not hedgeable with index shorts; position sizing must be vol-scaled.
3. **Valuation has no margin of safety.** 75x P/FCF and 221x EV/EBITDA leave zero cushion; if the FY2029→FY2030 EPS curve stays flat, the P/FCF compresses mechanically. Only ~17 analyst-covered EPS periods and 5 analysts at FY2030 — thin coverage, wide dispersion (FY2029 range $4.35–$7.26, i.e. ±25%).
4. **Earnings-quality optics.** GAAP ROE 1.1% with a $4.2bn NI-to-OCF gap implies very heavy SBC/amortisation. Accruals are clean now, but the F-score's dilution and margin-trend failures mean cash-EPS quality depends on SBC being treated as non-economic.
5. **Not factor-crowded** (low value + low quality scores = under-owned on those legs) **but crowded on growth/price momentum**, the leg currently reversing. Liquidity is not a constraint ($5.5m avg daily volume, mega-cap).
6. **Data-integrity flags:** (a) −100% revision score is an artifact, discarded; (b) $404 vs $356 price conflict flips target upside from +3.5% to +17%; (c) peer ranks from n=5.

**Bottom line:** statistically defensible evidence supports a **Neutral with negative skew** — the only genuine positives are cash conversion and analyst target direction, both of which are offset by extreme multiples, deteriorating returns on capital, and a rolling momentum reversal. The 41% alpha is a t≈1.3 result and should not be treated as a buy case.
