# Quant Analyst

- Symbol: SKYD
- Elapsed: 21.4s

---
# SKYD (Skydance Corp.) — Quantitative Factor & Risk Report

**Sector:** Communication Services / Entertainment · **Price:** $8.13 (profile) · **Mkt cap:** ~$41.0B · **Employees:** 17,600
**Data note:** Profile price ($8.13) diverges sharply from the last OHLC in my pull ($14.31 on 2025-08-29). The ~43% gap implies either a sharp post-August decline or a feed timing inconsistency — treat price-level-dependent ratios with caution. All factor/risk metrics below are computed on the system's most recent 252-day window.

---

## 1. Factor Scores Table

| Factor | Score (raw) | Sector Rank* | Signal |
|--------|-------------|--------------|--------|
| **Value** | P/E −15.3 (neg. earnings); EV/EBITDA 49.3; P/FCF 27.7 | 3 of 3 ent. peers (bottom) | **Negative** — expensive on EBITDA, no earnings support |
| **Momentum** | −32.3% (12-1 mo) | 3 of 3 (worst) | **Strongly Negative** |
| **Quality** | ROE −4.6%; GP/Assets 0.089; accruals −0.025; F-score 5/9 | 3 of 3 (bottom) | **Low** |
| **Low Vol** | 56.3% ann. vol; β 0.86; max DD −46.8% | 3 of 3 (highest vol) | **Negative** (fails low-vol screen) |
| **Earnings Revision** | +16.6% (2030 EPS 0.664 vs 0.569) | Top-half / positive | **Positive but LOW reliability** ⚠ |

\*Peer set = Entertainment comps (NFLX, DIS) for which I pulled matched factor data. Broad sector (GOOGL, META, VZ, TMUS, T, SPOT) not individually scored — see gap note.

**Peer benchmark detail:**
| Metric | SKYD | NFLX | DIS |
|--------|------|------|-----|
| P/E | −15.3 | 24.6 | 24.0 |
| EV/EBITDA | 49.3 | 9.2 | 12.8 |
| P/FCF | 27.7 | 28.6 | 22.4 |
| ROE | −4.6% | 41.3% | 8.3% |
| GP/Assets | 0.089 | 0.394 | 0.189 |
| 12-1 Momentum | −32.3% | −16.8% | +25.7% |
| Ann. Vol | 56.3% | 34.4% | 25.7% |

SKYD screens at the bottom of its Entertainment peer group on every factor except accruals quality (negative accruals are actually a modest positive) and the thin revision signal.

---

## 2. Price Statistics (252-day window vs SPY)

| Metric | Value |
|--------|-------|
| Alpha (annualized) | **−11.99%** |
| Beta (vs SPY) | 0.86 |
| R² | **0.066** (very low) |
| Annualized return | −7.33% |
| Annualized volatility | 56.3–56.9% |
| Sharpe ratio | **−0.13** |
| Sortino ratio | **−0.17** |
| Max drawdown | **−46.8%** |

**Interpretation:** Negative alpha with a sub-market beta. The R² of just 0.066 means ~93% of SKYD's return variance is idiosyncratic (merger-integration, event-driven) — beta and alpha are **statistically fragile** at this sample size; alpha is not distinguishable from noise. The huge max drawdown (−47%) and 56% vol confirm this is a high-risk, event-driven name, not a stable compounder. (Note: the low-vol tool printed a +0.046 Sharpe vs the −0.129 from the Sharpe/Sortino tool; I use the latter, which reconciles to the −7.33% annualized return.)

---

## 3. Composite Quant Signal: **SELL**

Four of five factors are negative (Value, Momentum, Quality, Low-Vol all bottom-of-peer-group). The single positive — earnings revision — rests on a **far-dated 2030 estimate covered by only 5 analysts**, and the nearer 2027 consensus is wildly dispersed (EPS −$0.15 to +$0.67), so it is not a tradeable signal. Negative momentum (−32%), negative alpha, −47% drawdown, and a −0.13 Sharpe dominate. A structurally loss-making, high-vol, high-multiple media roll-up does not clear a systematic screen. **Sell** (not Strong Sell only because of the modest positive revision and low 0.86 beta).

---

## 4. Key Quant Risk Flags

- **Idiosyncratic / event risk (HIGH):** R² = 0.066 → returns driven by deal/merger news, not market factor. Beta-based hedging will not protect you.
- **Momentum reversal risk:** Already −32% over 12-1; oversold bounces are possible, but the trend is decisively negative.
- **Earnings-quality / profitability risk:** Negative ROE, ROIC −0.34% (down from +4.93% in 2024), P/E undefined. F-score 5/9 (moderate) but profit-signal component is failing.
- **Valuation risk:** EV/EBITDA 49x vs 9–13x peers — priced for a turnaround not yet in the numbers.
- **Volatility/liquidity:** 56% annualized vol, 47% drawdown; intraday volume is lumpy (spikes to 130M+ shares on event days).
- **Thin, dispersed coverage:** 5 analysts on the 2030 estimate; 2027 EPS range spans −$0.15 to $0.67 → revision metric is low-confidence.
- **Data integrity:** price discrepancy ($8.13 vs $14.31) — verify before trading on levels.

**Sample-size caveat:** 252 daily observations gives a beta standard error of roughly ±0.09–0.10; combined with R² = 0.066, the alpha/beta estimates here are not statistically significant. Treat them as descriptive, not predictive.
