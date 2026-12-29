# Quant Analyst

- Symbol: ASTS
- Elapsed: 83.8s

---
## ASTS — AST SpaceMobile, Inc. | Quantitative Factor Review

**Data anchor:** last close $27.72 (2026-12-29); profile price $27.75; market cap $11.74B. Sector: Communication Services / Telecom Services. All stats are trailing 252 trading days ending 2026-12-29, verified against raw daily OHLCV.

### 1. Factor Scores

| Factor | Score (0–100) | Sector Rank | Signal |
|---|---|---|---|
| Value | 5 | 4 of 4 | Strongly negative — not investable on value |
| Momentum | 8 | 4 of 4 | Strongly negative (12-1: −51.1%) |
| Quality | 12 | 4 of 4 | Negative (pre-profit, sub-scale, dilutive) |
| Low Vol | 3 | 4 of 4 | Strongly negative (107% vol, β 3.49) |
| Earnings Revision | 70 | 1 of 4 | Positive, but low information content |

**Value — 5/100 (4/4).** P/E −20.69, EV/EBITDA −18.92, P/FCF −6.24, ROE −14.29%. Every multiple is negative, so the factor is undefined rather than cheap. On *current* share count (~423M implied) rather than FY25 weighted-average (256M), P/FCF is closer to **−10.3x** — the tool's −6.24x understates cash burn per share.

**Momentum — 8/100 (4/4).** 12-1 month momentum **−51.1%** (verified: $55.00 on 2025-11-24 → $26.85 on 2026-11-27). Peers: TMUS +1.3%, VZ −0.2%, T −8.0%. Trailing 12-month total return ≈ **−66.8%** ($83.47 → $27.72); YTD 2026 **−61.8%**; 3-month **−53.3%**. Only offset: +20.7% off the 52-week closing low of $22.98.

**Quality — 12/100 (4/4).** ROE −14.29%, ROA −6.82%, ROIC −6.21% (genuine improvement from −28.8% in 2024), gross profit/assets 0.76% (Novy-Marx quality essentially nil). Accruals ratio **−0.0539** is the one clean positive (cash-burn, not accrual-driven; FY23–24 were +0.17/+0.28 warnings). Piotroski F-score **5/9**: fails on positive ROA, positive operating CF, lower leverage, and no-dilution.

**Low Vol — 3/100 (4/4).** Annualized vol **107.4%**, beta **3.47–3.49**, max drawdown **−82.7%**, Sharpe **−0.87**. Peers: vol 26–38%, drawdowns 18–31%. This is the single most extreme adverse factor in the stack.

**Earnings Revision — 70/100 (1/4).** Consensus EPS for forward period **FY2030** revised from $1.43 → $3.23 (**+125.3%**). Directionally constructive, but this is a five-year-out estimate for a company that booked its first $70.9M of revenue in FY25 — it is a model output, not an analyst forecast with near-term information content. I weight this far below the raw +125% suggests. *`get_analyst_estimates` is unavailable on this subscription, so I could not inspect the quarterly revision path.*

### 2. Price Statistics

| Metric | Value |
|---|---|
| Beta vs SPY | **3.49** |
| Annualised alpha vs SPY | **−155.2%** |
| R² vs SPY | **0.295** |
| Annualised volatility | **106.4–107.4%** |
| Sharpe ratio | **−0.873** |
| Sortino ratio | **−1.569** |
| Max drawdown | **−82.73%** (close peak $133.09, 2026-05-28 → $22.98, 2026-12-15) |

**Alpha is not usable as a signal here.** With R² of only 0.295, ~70% of ASTS's variance is idiosyncratic; a −155% "alpha" is the arithmetic residue of high beta multiplied against a −67% total return, not evidence of skill-destroying management in the factor sense. Sortino at −1.57 (worse than Sharpe −0.87) confirms downside deviation dominates upside — losses are large *and* clustered.

⚠️ **Data reconciliation flag:** the pipeline's annualised return (−92.89%) does not equal the trailing 252-trading-day return I computed from raw OHLCV (≈ −67%, Sharpe ≈ −0.63). The −92.89% figure is reproduced only by annualising the peak-to-current span (May-2026 peak → today). Treat −0.87 Sharpe as the conservative bound and −0.63 as the full-year figure; both are firmly negative.

### 3. Composite Quant Signal: **SELL (Underweight)**

Weighted composite ≈ **20/100** (Value 20%, Momentum 25%, Quality 25%, Low Vol 10%, Revision 20%). The stock is bottom-ranked on four of five factors with no valuation floor and no momentum floor. It avoids "Strong Sell" for three reasons: (a) ROIC is improving sharply (−28.8% → −6.2%), (b) the positive revision trend, though long-dated, is not deteriorating, and (c) the mean-reversion setup is live — after −83%, sell-side targets sit above spot (median **$43**, range $30–48 across five Nov-2026 notes, ≈+41% to median).

**Fundamental context the factors cannot see:** FY25 revenue $70.9M vs $4.4M FY24; gross profit $37.9M; operating loss $287.7M; **FCF −$1.136B** on $1.065B capex. Weighted-average shares went 81.8M (2023) → 154.5M (2024) → 256M (2025) → ~423M now: **share count is compounding at a rate that offsets operating progress.** This is why the Piotroski no-dilution component scores 0.

### 4. Key Quant Risk Flags

1. **Momentum reversal risk — two-sided and elevated.** −51% 12-1 momentum with price +20.7% off the low creates genuine squeeze potential. Shorting a 107%-vol name after an 83% drawdown carries unlimited-variance risk. Size accordingly or express via options.
2. **Factor crowding — not a risk; the opposite.** ASTS is crowded on *no* institutional factor. Any re-rating must come from idiosyncratic catalysts, so no factor tailwind exists to cushion bad news.
3. **Dilution/financing risk (highest-conviction flag).** $1.14B annual FCF burn against an $11.7B cap implies recurring equity dependence; the historical share-count curve is the forecast. Each raise mechanically caps per-share value independent of operating success.
4. **Liquidity — acceptable.** ~15M ADTV ≈ $420M/day; not a constraint for most mandates. Volatility, not liquidity, is the execution problem.
5. **Peer-set invalidity.** Sector rank 4/4 is honest but weak evidence: the comparable is mega-cap telcos (VZ, T, TMUS) with 16–19% ROE and 26–38% vol. Ranking a pre-profit satellite operator against them guarantees bottom-quintile on every metric. **Do not treat "bottom quintile" as independent confirmation across four factors — it is largely one fact (pre-profit, high-beta) measured four ways.**
6. **Estimate quality.** FY2030 revision (+125%) and the FY25 net-income discrepancy between the income statement (−$341.9M) and cash-flow statement (−$461.0M) both warrant filing-level verification before either is used as an input.

**Bottom line:** the numbers do not support the story at current price. Composite beta ~3.5 with negative alpha, no valuation support, and a capital structure that structurally dilutes per-share economics. The case for owning ASTS is a binary catalyst bet, not a factor bet — and should be sized as such.
