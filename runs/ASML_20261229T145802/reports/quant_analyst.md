# Quant Analyst

- Symbol: ASML
- Elapsed: 42.1s

---
## ASML — Quantitative Factor Report
*Data as of 2026-02-20. Annual financials FY2025 (period end 2025-12-31).*

### 1. Factor Scores Table

| Factor | Score / Raw Value | Sector Rank | Signal |
|---|---|---|---|
| **Value** | P/E 55.97 · P/B 27.43 · EV/EBITDA 42.55 · P/FCF 48.53 · FCF yield 2.06% · Div yield 0.67% | **5 / 5** (most expensive) | **Strong Negative** |
| **Momentum** | 12-1 month return **−21.55%** | **3 / 5** | **Negative (but conflicting)** |
| **Quality** | ROE 49.0% · ROIC 47.1% · GP/Assets 0.341 · Accruals **−0.060** · Piotroski **9/9** | **2 / 5** | **Strong Positive** |
| **Low Vol** | Vol 52.45% · Beta 2.07 · Max DD 37.15% · Sharpe 0.297 | **5 / 5**¹ | **Strong Negative** |
| **Earnings Revision** | Consensus EPS 24.79 (FY25) → 42.62 (FY26, +71.9%) → 58.84 (FY27, +38.1%) → 76.85 (FY28, +30.6%); PT median $2,150 vs px $1,383 (+55%) | **2 / 5**² | **Positive** |

*Peer set (semis, from sector query): NVDA, AVGO, TSM, MU. AAPL/MSFT/ANT excluded as non-semiconductor.*

**Peer comparison detail:**

| | P/E | EV/EBITDA | P/FCF | ROE | GP/A | Accruals | 12-1 Mom |
|---|---|---|---|---|---|---|---|
| **ASML** | 55.97 | 42.55 | 48.53 | 49.0% | 0.341 | −0.060 | −21.6% |
| NVDA | 28.89 | 23.65 | 35.89 | 76.3% | 0.742 | +0.084 | −31.4% |
| AVGO | 43.27 | 31.17 | 43.44 | 40.4% | 0.359 | −0.009 | −9.2% |
| MU | 9.84 | 7.33 | 14.18 | 61.4% | 0.549 | −0.024 | −32.0% |
| TSM | *n/a³* | *n/a³* | *n/a³* | 31.5% | 0.288 | −0.073 | −15.9% |

**Valuation on forward estimates (using px $1,383.13):** FY26 32.5x · FY27 23.5x · FY28 18.0x. The multiple is extreme on trailing/current-year but compresses to ~18x on FY28 consensus — i.e. **the entire valuation case rests on 30–70% EPS delivery through 2028.**

### 2. Price Statistics (252 trading days, benchmark SPY)

| Metric | Value |
|---|---|
| Annualised return | **16.58%** |
| Annualised volatility | **52.38%** |
| **Sharpe ratio** | **0.317** |
| **Sortino ratio** | **0.516** |
| Downside deviation (implied) | ~32.1% |
| **Alpha (annualised)** | **−21.59%** |
| **Beta (vs SPY)** | **2.078** |
| R² | **0.439** |
| Max drawdown | **−37.15%** |

**Interpretation.** Risk-adjusted returns are poor: Sharpe 0.32 and Sortino 0.52 are well below what a 52%-vol name should command. Beta of 2.08 means a 1% SPY move implies ~2.1% on ASML — this is a leveraged expression of the tape, not a diversifier. The regression implies SPY returned ~18.4% over the window (2.078 × 18.4% = 38.2% beta-adjusted expectation vs 16.6% actual), hence **−21.6% alpha: ASML destroyed ~22 points of return relative to the risk it carried.** R² of only 0.439 means **56% of ASML's variance is idiosyncratic** — the market explains less than half its risk, so position sizing cannot rely on index-level hedges.

Sortino (0.516) > Sharpe (0.317) by a wide margin, indicating downside deviation (~32%) is materially below total vol (~52%) — returns are positively skewed, with upside volatility dominating. That is the one genuinely favourable risk statistic.

### 3. Composite Quant Signal: **NEUTRAL** (with a quality-driven constructive tilt)

Two top-quartile factors (Quality, Revisions) vs three bottom-quartile factors (Value, Low Vol, Momentum), plus negative alpha and beta > 2. The scorecard nets to **Neutral**. The quality block is exceptional — 9/9 Piotroski, top-rank ROIC of 47%, negative accruals (−0.060, i.e. earnings fully cash-backed) — but the market already pays 56x earnings and 48x free cash flow for it, and the stock has failed to convert that into risk-adjusted return over the last twelve months.

### 4. Key Quant Risk Flags

1. **Momentum measurement conflict (highest priority).** The 12-1 factor is −21.55%, yet realised price action is **+103.1% from 2025-09-02 ($720.14) to 2026-02-20 ($1,462.57)**, with the excluded last month also **+11.0%** (Jan 20 $1,317.98 → Feb 20 $1,462.57). The negative 12-1 reading is capturing a *stale* drawdown (roughly Feb–Sep 2025), not current trend. Treat the momentum factor as **low-confidence / non-stationary here** — it is a bounce off a −57% drawdown, and the classic reversal risk cuts both ways.
2. **Sector-wide momentum collapse, not stock-specific.** All five semis print negative 12-1 momentum (AVGO −9.2%, TSM −15.9%, ASML −21.6%, NVDA −31.4%, MU −32.0%). This is a **crowded factor unwinding**, not idiosyncratic weakness — ASML is only mid-pack within a uniformly de-rating group.
3. **Factor crowding / correlation cluster.** ASML–TSM **0.781**, –MU 0.683, –AVGO 0.605, –NVDA 0.552, –SPY 0.659. Exposure is a **single AI-capex/lithography bet**, highly substitutable with TSM. A sector-neutral hedge will not protect you; the 0.78 correlation to TSM should be treated as the real risk unit.
4. **Beta instability.** Beta 2.078 (regression) vs 2.067 (vol model) is internally consistent, but with R² 0.44 that beta is estimated on a noisy fit — a 37.15% peak-to-trough drawdown in a single year is the empirical proof that the leverage is asymmetric against you.
5. **Valuation compression dependency.** 5/5 most expensive on every multiple. At 48.5× FCF, any downward revision to the FY28 EPS path (76.85, range 47.16–90.55 — **±29% dispersion around the mean**) removes the entire de-rating argument. Multiple compression risk is the dominant term in expected return.

### Data Quality Caveats (statistical validity)

- **Earnings-revision tool output is invalid as a revision measure.** `calculate_earnings_revision_score` compared the **FY2030** consensus ($103.98, 13 analysts) against the **FY2029** consensus ($92.07, 21 analysts) — *different forward periods*, so the reported +12.94% is simply implied FY30-over-FY29 growth, **not** a same-period revision. I substituted the consensus EPS path and price-target trend. The revision signal should be treated as **directional only**; the true 3-month revision is not recoverable from this feed.
- **Price target drift.** 10 targets: median **$2,150**, range $1,700–$2,858, implying +55% upside. The 2026 trend is decisively upward (Bernstein 1,971→2,623; Wells Fargo 1,750→2,200→2,500; RBC 1,625→1,700→2,000→2,100; Argus 1,700→2,100), but the **two most recent prints were cuts** (JPMorgan 2,400→2,350; BofA 2,915→2,858). Momentum in revisions is fading at the margin.
- **Price inconsistency across feeds.** `calculate_valuation_ratios` uses px $1,383.13 while the price history ends at $1,462.57 (−5.4% gap). Multiples were computed on the lower figure; if $1,462.57 is correct, P/E is ~58.9x and forward FY26 P/E ~34.3x. Treat multiples as ±5% approximate.
- **TSM value factor is corrupted** (P/E 1.04, EV/EBITDA −0.10, P/FCF 1.81) — a TWD/USD normalisation failure. TSM is excluded from the value rank and from its factor score entirely. Value rank is therefore computed on 4 valid names.
- **Low-Vol peer rank is inferred, not measured** — peer betas/volatilities were not retrieved. The 5/5 rank rests on ASML's 52.45% vol and 2.07 beta being the highest in a mega-cap semis cohort, which is a reasonable but unverified inference.
- **Sample size:** 252 trading days = 1 observation of a 1-year window. Given a 37% max drawdown and a 103% recovery *inside that same window*, the Sharpe and alpha estimates are **regime-contaminated** and have wide standard errors (roughly ±0.4 on Sharpe at n=252). Do not extrapolate these to a 3–5 year expected return.

**Bottom line:** statistically elite business, statistically poor price behaviour, statistically expensive multiple. The factors disagree — quality and revisions say yes, value, volatility and alpha say no — which is the textbook definition of Neutral.
