# Quant Analyst

- Symbol: TSLA
- Elapsed: 44.7s

---
## TSLA — Quantitative Factor Report

**Price $368.12 · Mkt cap ~$1.30T · Consumer Cyclical / Auto Manufacturers**
*(Note: `calculate_valuation_ratios` implies $1.30T at 3.528B diluted shares; profile shows $1.46T — minor inconsistency, immaterial to ratios.)*

### 1. Factor Scores

| Factor | Raw Metrics | Score (0–100) | Sector Rank | Signal |
|---|---|---|---|---|
| **Value** | P/E 340.9x · EV/EBITDA 107.4x · P/B 15.7x · P/FCF 208.8x | **2** | **5 / 5 (worst)** | **Strong Sell** |
| **Momentum** | 12‑1m **+0.96%** · 6m **−3.34%** | **40** | **4 / 4** | Neutral (deteriorating) |
| **Quality** | ROE 4.58% · ROIC 4.77% · GP/Assets 0.124 · Accruals −7.95% · F‑Score 5/9 | **38** | **3 / 4** | Neutral‑weak |
| **Low Vol** | Vol 51.6% · β 2.21 · MaxDD −33.0% | **5** | **4 / 4 (worst)** | **Strong Sell** |
| **Earnings Revision** | ⚠️ **Signal invalid** — see below | **45** | n/a (n small) | Neutral |

**⚠️ Revision signal is a data artifact.** The tool reported "+44.6% upgrade" by comparing the **FY2030** estimate ($7.54) against a "prior" value of **$5.21 — which is actually the FY2029 estimate**, not a 3‑months‑ago FY2030 number. There is no genuine revision evidence in that output. What the estimate *curve* actually shows is a **flat near term**: FY2025E $1.656 → FY2026E $1.666 (**+0.6%**) → FY2027E $2.021 → FY2028E $2.808.

The only real revision evidence is **price targets** (10 notes): median **$427.50** vs $368.12 (**+16.1%**), but the ratings direction is *bear-to-neutral*, not bullish — Baird **downgraded to Neutral** (Dec), HSBC upgraded to Hold, CLSA upgraded to Hold from Underperform, Barclays to Overweight, BNP to Neutral. Net: mild positive drift, weak conviction.

### 2. Price Statistics (252d daily, vs SPY)

| Metric | Value |
|---|---|
| Annualised return | **−0.06%** |
| Alpha (annualised, OLS) | **−17.83%** |
| Beta | **2.221** (R² 0.484) |
| Annualised volatility | **51.63%** |
| **Sharpe** | **−0.001** |
| **Sortino** | **−0.002** |
| Max drawdown | **−33.0%** |

A **−17.8% alpha with β 2.22** is the headline: TSLA delivered roughly **2.2x the market's risk for zero return**, destroying risk-adjusted value. R² of only 0.48 means ~52% of variance is idiosyncratic — this is a stock-specific bet, not a market proxy. Note β **2.22** (1y daily) vs profile β **1.71** (5y) — sensitivity has *risen*, consistent with narrative/sentiment-driven trading.

### 3. Valuation Bridge — What You're Paying For

| Basis | EPS | Implied P/E |
|---|---|---|
| FY2025 actual (NI $3.794B / 3.528B sh) | ~$1.08 | **340.9x** |
| FY2026E | $1.666 | **221x** |
| FY2027E | $2.021 | **182x** |
| FY2028E | $2.808 | **131x** |
| FY2030E | $7.541 | **48.8x** |

Earnings yield **0.29%** vs ~4%+ risk-free — deeply negative real yield. **Even on 2030 consensus, you pay ~49x.** The market is pricing a business that does not yet exist in the financials.

### 4. Quality Is Deteriorating, Not Stable

ROIC has collapsed **26.4% (2022) → 12.2% (2023) → 8.1% (2024) → 4.77% (2025)**; ROE **27.4% → 4.58%**. Net income fell **$15.0B → $3.79B** in two years. Piotroski F‑Score **5/9** with failures on **ROA improvement, leverage (rising), share dilution, and asset turnover**. The one genuine bright spot: **accruals −7.95%** (cash earnings well above accounting earnings, improving from −6.4%), which is why Quality scores 38 rather than near-zero.

### 5. Composite Quant Signal: **SELL**

Equal-weighted composite **≈26/100**. Value (2) and Low‑Vol (5) are bottom-decile; Momentum and Quality are below-median. Nothing in the factor stack is in the top quintile — the "top-quintile value + momentum + quality" setup is the exact *inverse* of TSLA's profile.

**Why not Strong Sell:** negative accruals (high earnings quality), $14.7B operating cash flow, and mildly positive target-price drift provide partial offsets.

### 6. Key Quant Risk Flags

1. **Momentum reversal risk — high.** 12‑1m momentum is only **+0.96%** while the 6m trend is **−3.34%**. Near-zero long-term momentum with a negative intermediate trend is the classic **momentum-reversal short setup** — the stock is rolling over from a flat base, not consolidating in an uptrend.
2. **Factor crowding / narrative premium.** At 340x trailing and 107x EV/EBITDA, TSLA's price is not explained by any of the five factors — it is a **sentiment/optionality asset**. That makes factor-based downside protection useless: there is no valuation floor to catch a de-rating.
3. **Extreme volatility + beta.** 51.6% vol, β 2.22, −33% max DD in a *flat-return* year. Position sizing at equal risk weight would demand ~40% of a market-weight allocation.
4. **Small peer sample.** Sector rank is against only **4 mega-cap Consumer Cyclical names** (AMZN, HD, MCD, TM) — **not statistically robust**. Additionally, **TM's valuation data is corrupt** (P/E 0.07, P/B 0.01, EV $30.96T) and was excluded from value ranking; only TM's momentum/vol/quality were used.
5. **Estimate data quality.** Consensus FY2025E ($1.656) sits ~54% above the FY2025 *actual* implied EPS (~$1.08), suggesting the estimate feed is **stale or unreconciled**. Treat all revision conclusions as low-confidence.
6. **Liquidity: not a concern.** ~$1.3T cap, deeply liquid — no execution risk.

**Bottom line:** On every factor that can be measured, TSLA is expensive, decelerating, low-quality relative to its own history, and high-beta. The single thing supporting the price — long-dated 2030 optionality — is precisely the thing factor models cannot validate. **Quant stance: Sell; avoid on a risk-adjusted basis until either ROIC inflects upward or the multiple compresses toward the 2030-implied 49x.**
