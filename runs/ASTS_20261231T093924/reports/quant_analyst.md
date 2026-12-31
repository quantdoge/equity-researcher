# Quant Analyst

- Symbol: ASTS
- Elapsed: 46.3s

---
# ASTS — Quantitative Factor Report
**AST SpaceMobile, Inc. | Communication Services / Telecom Services | Price $25.19 (2026-12-30)**

## 1. Factor Scores

| Factor | Score | Sector Rank | Signal |
|--------|-------|-------------|--------|
| **Value** | 3 / 100 | **12 of 12** | **Strong Sell** — all earnings multiples negative (P/E −18.8, EV/EBITDA −17.2, P/FCF −5.67); no denominator is usable |
| **Momentum** | 2 / 100 | **12 of 12** | **Strong Sell** — 12-1 = −52.3%; 12m = −66.3%; 3m = −57.2%; below every MA |
| **Quality** | 20 / 100 | 11 of 12 | **Sell** — ROE −14.3%, GP/assets 0.76% (vs VZ 15.6%, TMUS 19.2%), F-Score 5/9 |
| **Low Vol** | 1 / 100 | **12 of 12** | **Strong Sell** — 107.4% ann. vol, β 3.50, max DD −82.7% |
| **Earnings Revision** | **N/A — invalid** | — | **Not usable.** Tool reports +125.3% "upgrade" but compares the **2030** EPS ($3.23) against the **2029** EPS ($1.43) — different forward periods — with **n=1 analyst**. Period-mismatch artifact, not a revision signal. |

**Peer factor detail (cross-section):**

| | ASTS | VZ | T | TMUS |
|---|---|---|---|---|
| P/E | −18.8 | 12.62 | 7.96 | 17.29 |
| EV/EBITDA | −17.2 | 7.95 | 5.68 | 9.80 |
| P/FCF | −5.67 | 11.02 | 8.94 | 12.32 |
| P/B | 2.69 | 2.05 | 1.35 | 3.21 |
| Ann. vol | 107.4% | 25.7% | 29.7% | 37.7% |
| Div yield | nil | 5.52% | 4.58% | 2.61% |

ASTS is the only name in the group with no positive earnings, cash flow, or dividend. P/B of 2.69x sits mid-pack — but book is **eroding at ~$1.14B/yr** against ~$2.39B of equity, so P/B offers no floor.

## 2. Price Statistics

| Metric | 252d | 126d |
|---|---|---|
| Beta vs SPY | **3.50** | 3.43 |
| Alpha (annualised) | **−162.4%** | −139.7% |
| R² | 0.298 | 0.427 |
| Sharpe | **−1.166** | −2.284 |
| Sortino | **−2.087** | −3.971 |
| Annualised vol | 107.4% | 95.5% |
| Max drawdown | **−82.7%** | — |

- **Return path:** 2025 **+235.6%** → 2026 YTD **−65.3%**. Peak close $133.09 (2026-05-28) → $25.19 = **−81.1%**. 52w range $22.50–$133.86; price is +11.9% off the low but −81.2% off the high.
- **Sortino/Sharpe = 1.79** → downside deviation is only ~0.56× total vol. Losses are not more volatile than gains; the whole distribution is fat-tailed in both directions.
- **β 3.50 with R² 0.30** → ~70% of variance is idiosyncratic. This is a binary event bet wearing a beta.
- *Caveat:* the tool's "annualised return −123.45%" is an arithmetic extrapolation of a 107%-vol series, not an achievable return. Actual 12-month holding-period return was **−66.3%**. The Sharpe/Sortino *ratios* are usable; the annualised return input is not.
- **Correlation:** SPY +0.543; **VZ −0.123, TMUS −0.087, T −0.111**. ASTS is *negatively* correlated with its own sector peers — it provides no telecom exposure and no sector hedge.

## 3. Composite Quant Signal: **STRONG SELL**

Bottom-percentile on four of five factors. No valuation support (negative denominators), no quality (ROE −14.3%, GP/assets 0.76%), no momentum (worst-in-sector), worst-in-class volatility.

**Intellectual honesty flag:** the factor framework is *structurally non-diagnostic* for a pre-commercial company. FY25 revenue was $70.9M against $1.14B of FCF burn; consensus has first profit in 2029 on **one** analyst. Value and quality factors cannot price a 2029–2030 terminal state. The correct read is not "cheap/fair/expensive" — it is **"not investable on quantitative grounds; this is a venture-style binary bet."** Quant says avoid; quant cannot say *what it is worth*.

## 4. Key Quant Risk Flags

1. **Dilution is the dominant factor.** Shares 154.5M (FY24) → 256.0M (FY25) = **+65.7% in one year**; Piotroski F7 (no dilution) = **0**. Cumulative 3-yr FCF −$1.70B. Equity issuance is the business model's funding source — any per-share model must assume continued dilution.
2. **Downtrend persistence, no reversal cushion.** −66% (12m), −57% (3m), −12% (1m). Every horizon is negative; there is no short-term-reversal offset to the negative 12-1 signal.
3. **Sector misclassification risk.** Correlations with VZ/T/TMUS are negative. Any risk system treating ASTS as "Telecom Services" is mis-modelling both its exposure and its diversification benefit.
4. **Estimate-revision signal is void, and the real revision direction is negative.** Valid evidence sits in price targets, not EPS: **$93 (Aug) → $92 → $65 → $54 → $45 → $43 → $30 → $30 (Nov)**. Median PT $51.0, mean $55.6, two most recent both $30 (+19% vs spot). That is a collapsing revision cycle.
5. **Liquidity is NOT a flag** — ADV ~$380M (≈5.9% of the $6.45B cap traded daily). But that turnover is speculative flow, with heavy distribution on declines (54.9M shares on 2026-05-29; 54.3M on 2026-10-09).
6. **Factor crowding:** none in the traditional sense — ASTS is not in value, quality, low-vol or momentum baskets. Crowding risk is thematic ("direct-to-cell satellite") and therefore invisible to factor risk models.
7. **Data-quality caveats (material):**
   - Market cap is inconsistent: profile $10.66B (implies 423M shares) vs $6.45B from 256.0M diluted shares × $25.19. **Use $6.45B.**
   - Peer betas returned are negative (VZ −0.20, TMUS −0.10, T −0.18) — economically implausible, indicating a benchmark-alignment artifact. Do not use those.
   - Earnings-revision factor invalid (see §1).
   - Accruals ratio −0.0539 is "good" but mechanical: on a company with $1.07B capex and negative net income, the sign is driven by depreciation, not earnings management. FY23/FY22 accruals were +0.170/+0.285 (warning).

**Bottom line:** 0 of 5 factors constructive. Composite **Strong Sell**, with the explicit caveat that the negative signal is driven by a structurally pre-revenue business model rather than by a measurable overvaluation — and that the single genuinely bullish input (a +125% EPS revision) is a data artifact that should be discarded, not traded.
