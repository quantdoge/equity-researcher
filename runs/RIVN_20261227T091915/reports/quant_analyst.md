# Quant Analyst

- Symbol: RIVN
- Elapsed: 39.7s

---
# RIVN — Quantitative Factor Report
**Rivian Automotive | Consumer Cyclical / Auto Manufacturers | Price $13.15 (ratio date), last close $12.18 (2026-11-13) | Mkt cap ~$15.6–19.2B**

---

## 1. Factor Scores Table

| Factor | Score | Sector Rank | Signal |
|--------|-------|-------------|--------|
| **Value** | P/E −4.28, EV/EBITDA −5.74, P/FCF −6.27, P/B 3.40 | 3rd of 4 measurable (cheaper than TSLA, ~2.4× GM/F book) | **Negative — factor undefined.** All earnings-based multiples are negative; the factor cannot be computed, only penalized. |
| **Momentum (12-1)** | **−23.11%** | **4th of 4** (TSLA +6.2%, GM −0.4%, RIVN −23.1%) | **Negative / worst in peer set** |
| **Quality** | ROE −79.4%, ROA −24.5%, ROIC −36.6%, GP/Assets 0.0097 | **4th of 4** (TSLA 0.124, F 0.079, GM 0.071) | **Negative — bottom of peer set** |
| **Low Vol** | Ann. vol **62.0%**, beta **1.64**, max DD **48.7%** | **4th of 4** (GM 36.4%/0.94, TSLA 51.8%/2.00) | **Negative — highest vol and drawdown in group** |
| **Earnings Revision** | +210% (FY30 $0.53 vs FY29 −$0.48) | n/a | **Neutral — reported "upgrade" is a data artifact (see below)** |

### Earnings Revision — the headline number is not what it appears
The scanner flagged a **+210% upgrade**. It is **not a revision**: it compares the **FY2030** consensus ($0.53) against the **FY2029** consensus (−$0.48) — two different forecast years, not the same period over time. The full curve shows *steady progression*, not revision momentum:

| FY | 2025A | 2026E | 2027E | 2028E | 2029E | 2030E |
|---|---|---|---|---|---|---|
| EPS | **−3.07** | −2.12 | −1.89 | −1.35 | −0.48 | **+0.53** |
| Analysts | 9 | 12 | 12 | 11 | **4** | **4** |

The loss-to-profit crossover rests on **4 analysts** and sits 4+ years out. Worse, **FY2025 actual EPS of −3.07 missed the −2.69 consensus by 14%**. Independent check via price targets: raises Jun–Aug 2026 ($14→$17–22) were followed by **cuts on 2026-10-30 to $16/$18** — i.e. revision direction has rolled over. **Treat revision momentum as genuinely Neutral-to-negative, not bullish.**

---

## 2. Price Statistics

| Metric | Value | Read |
|---|---|---|
| **Alpha (ann., vs SPY)** | **−29.51%** | **Not statistically significant** — see below |
| **Beta** | **1.645** | High market sensitivity (profile beta 1.61 corroborates) |
| **R²** | **0.198** | **80% of variance is idiosyncratic** — beta hedges will not protect |
| **Sharpe** | **0.104** | ~Zero risk-adjusted return |
| **Sortino** | **0.149** | Sortino/Sharpe = 1.43 — almost no downside protection |
| **Ann. return / vol** | 6.50% / 62.32% | +6.5% return for 62% vol |
| **Max drawdown** | **−48.71%** | Worst in auto peer set |
| Annualised vol (alt calc) | 62.03% | Consistent across both estimators |

**⚠ Statistical significance — the most important line in this report:**
- Alpha SE ≈ 55.8% annualised (residual vol 0.558, n=252). **t-stat ≈ −0.53.** The −29.5% alpha is **indistinguishable from zero** at any conventional confidence level.
- Sharpe SE ≈ 1.0 over a 1-year window. Sharpe 0.104 is **0.1 standard errors** from zero.
- **Translation: one year of data cannot reject "no skill and no destruction."** The factor *levels* (vol, quality, momentum) are estimable and damning; the *return-based* statistics are noise. I would not underwrite a thesis on the alpha number alone.

---

## 3. Supporting Fundamentals (direction of travel matters)

| Metric | FY2022 | FY2023 | FY2024 | FY2025 |
|---|---|---|---|---|
| Revenue ($B) | 1.66 | 4.43 | 4.97 | **5.39** (+8.4%) |
| Gross profit ($M) | −3,123 | −2,030 | −1,200 | **+144 (first positive)** |
| Gross margin | neg | neg | −24.1% | **+2.7%** |
| Operating CF ($M) | −5,052 | −4,866 | −1,716 | **−779** (−55% burn) |
| ROIC | −43.9% | −40.3% | −38.1% | **−36.6%** |
| Diluted shares (M) | 913 | 947 | 1,013 | **1,186 (+30% in 3y)** |
| **Piotroski F-Score** | — | — | — | **4/9 (Weak)** |

**The one genuinely improving series:** gross margin inflected positive, cash burn more than halved, and ROIC has improved every year. **The one genuinely deteriorating series:** share count +30% in three years (F-score F7 "no dilution" = 0). Accruals ratio of −0.193 looks "high quality" but is an artifact of large D&A against cash losses in a pre-profit manufacturer — do not read it as earnings quality.

---

## 4. Composite Quant Signal: **SELL**

| Signal | Direction | Weight |
|---|---|---|
| Momentum (worst in peer set) | ✗✗ | High — most robust factor |
| Quality (bottom of peer set) | ✗✗ | High |
| Low Vol (62% / −49% DD) | ✗✗ | High — dominant for risk-managed capital |
| Value (undefined, penalized) | ✗ | Low — multiple is meaningless pre-profit |
| Earnings Revision (artifact) | ~ | Medium — no confirmation |
| Fundamental inflection (GP+, burn −55%) | ✓ | Medium |

Not a **Strong Sell** because the operating trend is real and improving (first positive gross profit, burn halved, implied net cash ≈ $0.9B at the ratio date, consensus PT ~$17 vs $12.18 price). But no factor screen supports ownership: it fails momentum, quality, low-vol, and value simultaneously — the combination that defines the bottom quintile of an auto-sector factor model.

---

## 5. Key Quant Risk Flags

1. **Momentum reversal / active downtrend (high severity).** −45.7% from the 2025-12-19 high of $22.45 to $12.18. Broke the October low ($11.43 close / $11.38 intraday). Last four sessions: −13%. There is no momentum floor in evidence.
2. **Idiosyncratic risk, not market risk (high).** R² of 0.198 means an index hedge removes only ~20% of variance. Beta 1.645 understates true risk because it's poorly estimated.
3. **Factor crowding (low/moderate).** Correlations: TSLA 0.44, SPY 0.44, GM 0.41, F 0.37. Not crowded as a value or quality name — RIVN is a *sentiment* trade on EV adoption. Crowding shows up in the options/retail complex, not in institutional factor books.
4. **Revision data quality (high).** The +210% "upgrade" is a fiscal-year mismatch on 4 analysts. Do not pass this into a rankings model as bullish.
5. **Dilution overhang (moderate).** +30% share count in 3 years; F-score F7 = 0. Per-share value math erodes even if enterprise value inflects.
6. **Multiples unusable for cross-sectional ranking (methodology).** Negative P/E, EV/EBITDA and P/FCF cause most factor engines to either drop RIVN or assign it the worst rank. Either way it screens poorly, but the *reason* is pre-profit status rather than expensiveness.
7. **Liquidity is NOT a concern.** ~20–45M shares/day, ~$450M+ ADV, $19B cap. Explicitly clean on this dimension.
8. **Peer data caveat.** Toyota (TM) multiples returned are **yen-denominated and unusable** (P/E 0.07, BVPS 31,609). Ford's EV/EBITDA (−39.25) is also distorted by negative EBITDA. Sector rank for Value is therefore based on 4 of 6 auto manufacturers. Sample is small — treat peer ranks as indicative, not precise percentiles.
