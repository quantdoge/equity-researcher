# Quant Analyst

- Symbol: ASTS
- Elapsed: 48.7s

---
# ASTS — Quantitative Factor Workup
**Price $26.24 (18-Dec-2026) · Mkt cap $6.72B (256.0M dil. sh.) · EV $6.62B · Sector: Communication Services / Telecom Services**

Data-integrity note up front: profile lists mkt cap $10.74B (implies ~409M fully diluted shares incl. converts/warrants) vs $6.72B on 256M diluted shares. I use the $6.72B/$9.35 BVPS basis consistently below.

## 1. Factor Scores Table

Scale: −2 (worst decile) to +2 (best decile). Sector ranks are vs the 12 largest Communication Services names (VZ, TMUS, T, CMCSA, GOOGL, META, NFLX, DIS, SPOT, DASH, AMX, LYV).

| Factor | Raw Data | Score | Sector Rank | Signal |
|---|---|---|---|---|
| **Value** | P/E −19.6, EV/EBITDA −17.9, P/FCF −5.91, P/B 2.81 | **−1.5** | Bottom (12/12) | Strongly unattractive — all earnings multiples negative; P/B 2.8x on $9.35 BVPS is the only usable anchor, and book is mostly cash + capitalized satellite capex |
| **Momentum** | 12‑1m −57.4%; 6m −42.5%; 3m −31.2%; 1m −27.8% | **−2.0** | Bottom (12/12) | Deep negative, decelerating at every horizon — no trend confirmation anywhere on the curve |
| **Quality** | ROIC −6.2%, ROE −14.3%, ROA −6.8%, GP/Assets 0.76%, accruals −5.4%, F‑Score 5/9 | **−1.0** | Bottom (12/12) | Negative profitability, but *genuinely improving*: ROIC −28.8%→−6.2% (2y), CFO −$126M→−$71.5M, GM 53.4%, negative accruals (earnings *understate* cash) |
| **Low Vol** | Vol 104.6%, beta 3.36–3.37, max DD −82.7% | **−2.0** | Bottom (12/12) | Worst-in-class by a wide margin; ~3.4x market beta, 5–7x sector vol |
| **Earnings Revision** | 2030E EPS $3.65 vs $1.85 prior (+97.8%) | **0 (unrated)** | n/a | ⚠️ **Not investable signal**: 1 analyst, 4 years forward, range $2.63–$5.04. Near-term consensus is *deepening losses* (FY26 −$2.35, FY27 −$1.42) |

**Cross-sectional composite:** bottom quintile on Value + Momentum + Quality + Low‑Vol simultaneously — the mirror image of the "top-quintile on all three" configuration I look for. This is a sub‑bottom‑decile quant profile.

## 2. Price Statistics

| Metric | 252-day | 126-day |
|---|---|---|
| Annualised return | −106.6%* | −153.0%* |
| Annualised volatility | 104.6% / 106.0% | 93.5% |
| Beta vs SPY | 3.37 (R² 0.298) | — |
| Alpha (annualised) | **−141.9%*** | — |
| Sharpe (rf=0) | −1.005 | −1.636 |
| Sortino (rf=0) | −1.777 | −2.775 |
| Max drawdown | **−82.7%** | — |

\* **These two numbers are statistically unreliable and I would not put them in a memo without a caveat.** A geometric/lognormal annualisation of a series that fell ~80% inside the window produces returns below −100%, which is impossible for a long-only position; the OLS alpha inherits the same distortion. Directionally the conclusion holds (severely negative risk-adjusted performance, negative alpha); the magnitudes should not be quoted. R² of 0.298 means ~70% of ASTS variance is idiosyncratic — beta is a weak descriptor, and "market-neutral" hedges against SPY will not neutralize this risk.

**Drawdown anatomy:** peak close $122.09 (29‑Jan‑26) → low $22.98 close / $21.74 intraday (15‑Dec‑26) = **−80% from high; +21% off the low** (three-session bounce $22.98→$26.24, +14%). The entire 2025-Q4 melt‑up ($56→$122 in eight weeks) has fully round-tripped.

**Sector correlation (252d):** SPY 0.54 · GOOGL 0.30 · TMUS −0.12 · VZ −0.14. ASTS has **essentially zero or negative correlation to its own sector** — it is not a telecom factor exposure at all, it is a standalone high-beta speculative asset. Sector-relative factor ranks therefore carry low information content; treat them as descriptive only.

## 3. Composite Quant Signal: **SELL**

Every measurable factor is negative, and the only offsets are unmeasurable binary catalysts (satellite launches, carrier commitments) that do not appear in any factor. The score is **Sell rather than Strong Sell** for three reasons: (a) quality is inflecting (ROIC +22.6pp in 2y, CFO improving, GM now 53.4%), (b) accruals quality is genuinely good (negative accruals = losses are accounting-heavy, cash-light), and (c) the stock is already −80% with a violent positive reversal underway — the risk/reward of initiating a fresh short at 105% vol and 3.4 beta is poor.

**Fundamental overlay:** FY27E revenue $533M implies 12.4x EV/Sales on out-year numbers; FY29E EBITDA $1.28B implies 5.2x — cheap *if* execution lands, and consensus is a −$540M EBITDA hole in FY26. This is a 2029–2030 execution bet priced as an option, not a factor bet.

**Analyst tape (heavily negative revision regime):** PT trajectory $93 (Aug) → $65/$54 (Oct) → $48/$45/$43/$30/$30 (Nov). Mean of last five ≈ **$39.2 (+49% vs spot)**, but the *direction* is a 50%+ cut in four months with two downgrades to Hold/Neutral. Target-price momentum is strongly negative — this is the classic pattern where the "upside to target" is a lagging, stale artifact.

## 4. Key Quant Risk Flags

1. **Momentum-reversal / squeeze risk (highest-conviction flag).** −57% 12‑1m momentum in a 105%-vol, high-retail name is exactly the setup for violent counter-trend squeezes (already +14% in three sessions). Negative momentum is a weak *short* here even though it is a clear *no-touch* on the long side.
2. **Factor crowding — inverse.** This is not a crowded factor long; the risk is the opposite: a heavily-shorted, single-thesis name where factor models give no guidance and positioning, not fundamentals, drives the tape.
3. **Vol/beta regime risk.** 3.37 beta with R² 0.30 means 252-day beta can shift by a full point quarter-to-quarter. Any portfolio-level vol target built on this beta will be wrong in either direction. Max DD −82.7% is the base case, not the tail.
4. **Estimate-revision signal is unusable (data-quality flag).** The +97.8% "upgrade" is a one-analyst 2030 EPS figure. Any model ingesting this tool output raw would generate a false bullish revision signal. Near-term revisions are unambiguously negative.
5. **Dilution.** Shares 154.5M → 256.0M (+66% y/y); Piotroski F7 fails. Per-share value math is a moving target and my P/B of 2.81x understates dilution if the 409M fully diluted count is correct.
6. **Liquidity: NOT a flag.** ~12M shares/day ≈ $300M+ traded — ample. But note the volume signature (multiple 20–40M-share days on ±15% moves) indicates event-driven, gap-prone trading, not continuous pricing.
7. **Sample-size caveats.** 252 observations is adequate for vol/beta/Sortino; it is *inadequate* for alpha (R²=0.30, returns outside any plausible distribution) and it spans a single bull-bust cycle — every statistic here is one-regime. Zero revenue history prior to 2024 makes value and quality factors structurally undefined; the negative multiples are an artifact of pre-profitability, not of expensiveness.

**Bottom line:** Quant says Sell / avoid. There is no factor-based case for ownership at any horizon; the only long case is a catalyst-driven 2029–2030 EBITDA option, which is outside the scope of this framework and should be underwritten as a venture-style position sized to a −80% drawdown.
