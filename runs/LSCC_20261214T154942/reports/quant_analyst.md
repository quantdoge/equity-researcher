# Quant Analyst

- Symbol: LSCC
- Elapsed: 61.6s

---
## ⚠️ Data Integrity Flags (read before the numbers)

Two of the five factor outputs are **materially wrong** and I will not pass them through unquestioned:

1. **Momentum factor is broken.** The engine returns −1.13% (252d) and −10.87% (126d). Reconciling against the verified OHLC series (2025-01-02 → 2026-12-14, last close **$161.07**, matching the $161.1 used in all ratio calcs), LSCC's 12-month return is **+105%** and 12-1 momentum is **+79%**. The engine's implied start price (~$124) corresponds to Aug/Nov-2026, i.e. a ~65-session window, not 252. **I recompute momentum directly.**
2. **Earnings-revision factor is a period mismatch, not a revision.** Engine reports +24.27% "upgrade." That is exactly 9.42/7.58 − 1 — the **FY2031** EPS estimate divided by the **FY2030** estimate. It compares two different forward years, not one estimate over time. Invalid as a revision signal.

Everything else *is* internally consistent: 40.12% max drawdown ties to the Jun-2026 (154.6) → Oct-2026 (92.97) peak-to-trough (−39.9%); the 103.78% annualized return ties to 78.41 (Dec-2025) → 161.07 (+105%). Those I trust.

---

## 1. Factor Scores

| Factor | Score | Sector Rank | Signal |
|---|---|---|---|
| **Value** | Bottom decile: P/E 7,224×; EV/EBITDA 397×; P/FCF 168×; P/B 31.2×; FCF yield 0.60% | **5 of 5** | **Strong Sell** |
| **Momentum** | 12-1 **+79%**; 12m +105%; 6m +8%; 1m +31%; +78% off 30-Oct low *(engine: −1.1%, rejected)* | **1 of 5** (best) | **Strong Buy** |
| **Quality** | ROIC 1.9% (vs 29.5% FY23); ROE 0.43%; GP/assets 0.404 (good); accruals −0.195 (excellent); F-Score 6/9 | **3 of 5** | **Neutral** |
| **Low Vol** | Vol 75.8%; beta 3.04; beta t≈13 (significant); MDD 40.1% | **3 of 5** | **Sell** (absolutely), Neutral (relatively) |
| **Earnings Revision** | *Engine +24.3% invalid.* Genuine signal: 10 straight PT raises, no cuts; consensus PT $173.5 (+7.7%); 3 latest (Baird $195, Stifel $175, Rosenblatt $200) avg $190 (+18%) | **1 of 5** | **Buy** (via PTs, not EPS factor) |

**Peer cross-section (n=4 semis).** Value: P/E NVDA 26 / AVGO 39 / AMD 163 / MU 11 / **LSCC 7,224**; EV/EBITDA NVDA 21 / AVGO 28 / AMD 97 / MU 8 / **LSCC 397** — worst on every multiple. Quality: ROE NVDA 76% / MU 61% / AVGO 40% / AMD 7% / **LSCC 0.4%** — worst. Low vol: NVDA 57.6% (β 2.47), AVGO 52.3% (β 1.97), AMD 80.6% (β 3.34), MU 93.7% (β 3.45), **LSCC 75.8% (β 3.04)** — mid-pack, better than AMD/MU.

**Caveat on valuation:** the 7,224× P/E is a trough-earnings artifact, not a 7,000× business. FY25 net income collapsed to **$3.1M** from $259M (FY23) on revenue of $523M (vs $737M FY23). On consensus forward EPS: **64× FY26 ($2.51), 37× FY27 ($4.39), 27× FY28 ($5.89), 20× FY29 ($7.58)**. Still expensive, but the honest number is 64× forward, not 7,224×.

---

## 2. Price Statistics (252 trading days)

| Metric | Value |
|---|---|
| Annualized return | **+103.8%** |
| Annualized volatility | **76.5%** |
| Beta vs SPY | **3.05** (SE ≈ 0.23 → t ≈ 13, highly significant) |
| Alpha vs SPY (annualized) | **+78.6%** |
| R² | **0.435** |
| Sharpe | **1.36** |
| Sortino | **2.25** |
| Max drawdown | **−40.1%** |

**The alpha is not statistically significant.** With R²=0.435 and σ_daily=4.8%, residual σ=3.63%/day; SE(alpha_annualized) = 252 × (0.0363/√252) ≈ **57.6%**. So alpha = **78.6% ± 57.6%, t ≈ 1.4**. Reject at conventional levels. Roughly two-thirds of the return is just levered market beta — a 3.05 beta stock in a rising tape produces "alpha" almost mechanically. Beta, by contrast, is rock solid.

Sortino/Sharpe of 2.25/1.36 look healthy, but the denominator is 76% volatility: the Sharpe is 1.36 *because* the numerator was a +105% year, not because the path was smooth. That path included a −40% drawdown and a 92.97 → 161.07 (+73%) six-week recovery. **Sharpe materially overstates the risk-adjusted attractiveness here** — it is a high-beta directional trade that worked, not a low-vol compounder.

---

## 3. Composite Quant Signal: **NEUTRAL** (4.4/10)

| Value | Quality | Momentum | Low Vol | Revisions |
|---|---|---|---|---|
| 0/10 | 4/10 | 8/10 | 3/10 | 7/10 |

**Strong momentum and genuine analyst enthusiasm, financed by the most expensive valuation in the peer group.** Value and quality are bottom-quintile; momentum and revisions are top-quintile. These offset rather than compound — so no edge at current price. The forward estimate ladder ($2.51 → $9.42 over five years, ~39% EPS CAGR, revenue nearly doubling from $523M to $998M by FY26) is already fully discounted at 64× forward earnings. This is a **momentum vehicle, not a value or quality holding**.

---

## 4. Key Quant Risk Flags

1. **Valuation has zero margin for error.** 64× forward P/E / 168× P/FCF / 31× book. Consensus requires ~91% revenue growth by FY26 to earn that. Any guide-down de-rates violently.
2. **Beta 3.05 + 76% vol + −40% MDD.** Statistically the most important number here: a 3× levered market position. Position size at ~1/3 of a beta-1 name for equal risk contribution.
3. **Momentum reversal risk — live.** +73% in six weeks off the 30-Oct low. Classic short-term reversal setup within a positive 12-1 trend. The 40% drawdown six months ago proves how fast this unwinds.
4. **Factor crowding / no diversification.** Correlations: AMD 0.72, MU 0.67, AVGO 0.62, SPY 0.66. Highest semis-correlation in the set — adds no portfolio diversification.
5. **Earnings-quality bifurcation (positive, but watch).** Accruals −0.195 and OCF $175M vs net income $3.1M → ~$172M non-cash gap (SBC + D&A). GAAP earnings vastly understate cash generation, which supports the bull case — but SG&A rose 31% YoY while revenue grew 2.7%, and operating margin fell to 2.9% from 28.8% in FY23. Cost structure is not yet right-sized.
6. **Methodology risk (flagged above).** Momentum and revision factors require recomputation before use in any composite model. Do not publish the engine's −1.13% or +24.27%.
7. **Small sample caveats.** Peer cross-section is n=4 (sector tool returns mega-caps only; LSCC at $22.9B is far smaller — comparability limited). FY2031 estimates have just **4 analysts** vs 10 for near years; long-dated consensus is low-confidence.
8. **Liquidity is *not* a concern:** ~$340M daily traded value.
