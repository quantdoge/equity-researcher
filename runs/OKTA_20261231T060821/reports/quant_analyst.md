# Quant Analyst

- Symbol: OKTA
- Elapsed: 47.8s

---
## OKTA — Quantitative Factor & Risk Report

**⚠️ Data-integrity flag before any numbers.** Two price series are in play and they disagree materially:
- `get_price_history` OHLCV terminates **2026-02-27 at $72.50**
- The quote feed, valuation tool, and every risk statistic imply **$254.05** (mkt cap $45.5B, 179.3M dil. sh), and sell-side PTs printed Sep–Dec 2026 at $177–$245 with spot $197–$225 at the time

I treat the **$254.05 basis as primary** (it is internally consistent with the valuation tool, the risk engine, and the PT history). I show the $72.50 cross-check because it *inverts* the value conclusion. Every price-derived number below carries this caveat.

### 1. Factor Scores

| Factor | Score | Raw Inputs | Peer Rank (PANW/CRWD/ZS) | Signal |
|---|---|---|---|---|
| **Value** | −0.5 | P/E 193.9x · EV/EBITDA 122.3x · P/FCF 52.1x · P/B 6.51x · Fwd P/E (FY27) 63.7x | **1 of 4 — cheapest** (PANW 1307x/286.8x/97.1x; CRWD neg/1470x/208x; ZS neg/252.7x/57.2x) | Expensive absolute, cheapest relative |
| **Momentum** | +0.5 | 12‑1 return **+7.81%** | **2 of 4** (ZS +24.5%, PANW +6.9%, CRWD −6.6%) | Mildly positive |
| **Quality** | 0.0 | ROE 3.36% · ROIC 2.01% · GP/A 0.233 · Accruals **−0.067** · F‑Score **8/9** | 3 of 4 on GP/A (CRWD .324, ZS .327, PANW .167); 1 of 4 on ROE; 4 of 4 on accruals | Improving, not yet good |
| **Low Vol** | −1.5 | Vol 79.7% (252d) / 64.2% (504d) · β 1.455 (252d) / 1.414 (504d) · MaxDD 27.3% / 37.8% | **4 of 4 — worst** (PANW 59.4%/1.24, CRWD 64.3%/1.15, ZS 76.2%/1.29) | Negative |
| **Earnings Revision** | +0.8 | FY2031 EPS est 5.87 vs 5.27 = **+11.4%** (3 mo) | 3 of 3 in magnitude (ZS +50.5%, CRWD +13.8%; PANW −100% is a **bad-data artifact** — current est = 0.0) | Upgrade, **low confidence** |

**Quality detail:** Piotroski 8/9 (only fail: share count not reduced). Accruals −6.7% of assets = cash earnings exceed reported earnings — genuinely high earnings quality. ROIC path: −10.4% → −7.2% → −1.0% → **+2.0%**, a clean four-year inflection. But GP/A (0.233) is a third below CRWD/ZS, and the factor engine labels overall quality **"low"** on the back of 3.4% ROE.

**Fundamental trajectory (GAAP):** revenue 1,858 → 2,263 → 2,610 → 2,919M = **+21.8% → +15.3% → +11.8%**, decelerating. EBITDA margin 12.2%, FCF ~$875M (**30% of revenue**). Consensus models ~11% growth fading to ~6–8% by FY2030.

### 2. Price Statistics

| Metric | 252d | 504d |
|---|---|---|
| Alpha vs SPY (ann.) | — | **+71.4%** |
| Beta vs SPY | 1.455 | 1.414 |
| R² | — | **0.102** |
| Annualised return | — | +84.6% |
| Volatility | 79.7% | 64.2–64.8% |
| Sharpe | 2.33 | **1.31** |
| Sortino | — | **2.26** |
| Max drawdown | 27.3% | 37.8% |

**Alpha is not statistically significant.** With R² = 0.102, residual vol ≈ 60.8% annualised; over 2.0 years, SE(alpha) ≈ 43%. **t ≈ 1.66, p ≈ 0.10.** You cannot reject zero alpha. 90% of OKTA's variance is idiosyncratic — this is a stock-specific, not a market-beta, bet. Note also the 5y-monthly beta in the profile is **0.702**, roughly half the daily beta: beta is regime- and window-dependent.

Sortino/Sharpe = 1.73, i.e. downside deviation (45.3%) is only modestly below total vol — returns are not skewed favourably; the high Sharpe is a function of a very large realised return, not of smoothness.

**Liquidity:** fine. ~$45B cap, ~3M shares/day median, no capacity constraint.

### 3. Composite Quant Signal

**NEUTRAL** (composite score **−0.14**, range −2 to +2; sits on the Neutral/Sell boundary)

- **Positive:** upward EPS revisions, top-of-peer-group relative valuation, negative accruals + F-score 8, ROIC inflection, positive 12‑1 momentum, strong 2y risk-adjusted returns.
- **Negative:** high-vol/high-beta (worst in comp group), 90% idiosyncratic variance, alpha statistically indistinguishable from zero, decelerating growth against a 64x forward multiple, and price now **~10% above the median sell-side PT ($230)** — the tape has outrun the analysts.

If forced to a directional skew: **Sell on valuation, Hold on momentum.** At $254 the stock discounts ~11% growth persisting for a decade with margin expansion; the revision trend is real but priced.

### 4. Key Quant Risk Flags

1. **🚨 Unresolved price-series conflict.** If the $72.50 series is the true current price, value flips to **cheap** (P/E 55x trailing, 18x FY27, P/FCF 14.9x, FCF yield 6.7%) and 12‑1 momentum of +7.8% would need re-derivation. **Resolve this before sizing any position.** All valuation conclusions are conditional on the $254.05 basis.
2. **Momentum-reversal / event risk — severe.** Earnings-gap history: **+23%** (Feb-2024), **−18%** (Aug-2024), **+24%** (Mar-2025), **−15%** (May-2025), **−20%** (Feb-2026). Single prints dominate returns; 79.7% realised vol is not a typo.
3. **Factor crowding.** Correlations: **CRWD 0.79, PANW 0.75, ZS 0.70** vs SPY only 0.31. OKTA is a levered expression of the identity-security factor with almost no diversification benefit against those names — position sizing must be netted against existing security-software exposure.
4. **Small-sample / thin-coverage warnings.** The +11.4% revision rests on **3–4 analysts** for a FY2031 estimate — low power. Piotroski/quality scores use n=4 annual periods. Alpha uses n≈504 daily obs with R²=0.10. PANW's −100% revision print is a data error (est = 0.0), not a downgrade.
5. **Multiple-compression exposure.** EV/EBITDA 122x and P/FCF 52x leave no room for a growth deceleration below the 11% consensus path; a de-rate to peer-median FCF yield is a >50% downside scenario.
6. **Governance/structural:** no dividend, dilution flag on F-score (F7 = 0), share count up 5.9% y/y (169.6M → 179.3M diluted).
