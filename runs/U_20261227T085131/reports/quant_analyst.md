# Quant Analyst

- Symbol: U
- Elapsed: 41.0s

---
# Unity Software (U) — Quantitative Factor Report

## ⚠️ Data Integrity Warning (read first)

Two price feeds in this dataset **materially disagree**, and it drives the headline stats:

| Source | Last price | Implied mkt cap | Verdict |
|---|---|---|---|
| Company profile / valuation ratios | **$53.49** | $22.5B (420.9M sh) | Consistent internally |
| Raw daily OHLCV panel (to 2026-02-20) | **$18.25** | ~$7.7B | Consistent with event-dated volume spikes |

The raw panel contains two unambiguous, high-volume gaps: **−21.0% on 2026-01-30** (86.9M sh) and **−26.3% on 2026-02-11** (104.9M sh — the FY25 10-K filing date, i.e. the Q4 print). It also shows a peak of **$50.66 (2025-12-10)** vs $18.25 last = **−64.0%**. The $53.49 snapshot sits *above* every close in that panel, which is not reconcilable with the −6.2% 63-day momentum the same toolchain reports. **The Sharpe/alpha/momentum figures below are therefore computed on a series I cannot validate; I report them, but I do not rank on them.** Treat them as provisional pending a re-run.

## 1. Factor Scores

Scores are 0–100 (100 = best). Sector rank is against a hand-built application-software/gaming cohort (U, RBLX, TTWO, CRM) because *the sector-peer tool returned mega-caps (AAPL, MSFT, NVDA…) — not valid comparables for a $8–22B loss-making engine.*

| Factor | Score | Sector Rank | Signal |
|---|---|---|---|
| **Value** | 12 | 3 of 4 (bottom quartile) | **Bearish.** P/E −55.7 (n.m.), EV/EBITDA **254.5x** on $89.8M EBITDA, P/B 6.45, P/FCF 55.7. At the $18.25 panel price P/B→2.2x and P/FCF→19x, which would move it to 2 of 4 — the single biggest swing factor in this whole report. |
| **Momentum** | 22 | n/a (peers not run) | **Bearish on the raw panel.** 252d +14.5% / 126d +17.1% / 63d **−6.2%** per tool; raw panel gives 12M **−35.6%** and 3M **−56.5%** with price below all MAs. Revision-of-trend is violent and negative. |
| **Quality** | 38 | 3 of 4 | **Weak level, improving trend.** ROE −11.5%, ROIC −8.2%, ROA −5.9%; GP/assets 0.201 (lowest in cohort vs TTWO 0.406, RBLX 0.400, CRM 0.287). But accruals −0.121 (genuinely good) and Piotroski **F=7**. |
| **Low Vol** | 5 | 4 of 4 (worst) | **Bearish.** 59.4% annualized vol, max DD −64.0% (panel) — highest-volatility decile; three >20% single-day moves in 15 sessions. |
| **Earnings Revision** | 60 (low confidence) | n/a | **Reported "upgrade" is not usable** — see below. |

**Why the revision score is void:** the tool compares 2030 consensus EPS of $0.48 vs $0.23 "prior." That prior value is simply **FY2029's current estimate** ($0.23). It is not a 3-month-ago figure for the same period. The consensus ladder is also internally impossible: FY26 −$0.20 → FY27 +$2.06 → FY28 **+$2.98** → FY29 **+$0.23** → FY30 +$0.48, with EBITDA rising monotonically throughout. Only **13 analysts** cover FY29–30. I assign this factor **zero inferential weight**; the only defensible read is the near-year: **FY2026 consensus EPS −$0.20**, i.e. still loss-making.

## 2. Price Statistics

| Metric | Reported | My assessment |
|---|---|---|
| Alpha (ann., vs SPY, 252d) | **+137.0%** | **Statistically meaningless.** R² = **0.082** — 92% of variance is idiosyncratic. With an alpha SE this large, t-stat ≈ 1.5 at best. Do not quote this. |
| Beta | **1.01** (R²=0.08) | Consistent with corr(U,SPY)=0.285 × (59.4%/σ_SPY) ≈ 1.0. Profile lists **1.956** (longer window). Use **~1.0–1.5**, but note beta is a poor risk descriptor here (R² so low). |
| Sharpe | 2.52 | Rests on +145.6% ann. return that the panel contradicts (−35.6%). **Unusable.** |
| Sortino | 4.69 | Same caveat. Downside deviation is structurally understated given three −20%+ gap days. |
| Ann. volatility | 59.4% | Likely **understated** (realized panel suggests 70%+). |
| Max drawdown | −19.97% (tool) / **−64.0%** (panel) | The 19.97% figure cannot survive the Dec-2025→Feb-2026 collapse. **Use −64%.** |

Correlation structure is reassuringly *low*: U vs RBLX 0.31, TTWO 0.29, ADSK 0.29, CRM 0.21, EA 0.13, SPY 0.29. Little factor-crowding risk from index or software-beta exposure — but that cuts both ways: it is a **pure idiosyncratic bet**, so diversification benefit ≠ downside protection.

## 3. Composite Quant Signal

### **SELL** (composite ≈ 27/100)

No factor axis supports the stock: Value is bottom-quartile, Low-Vol is the worst in cohort, Quality is bottom-half on profitability, and momentum on the raw panel is in freefall (−56% over three months, −64% from peak). The only genuine positives are **accruals quality (−0.121), a Piotroski F-score of 7, and FCF inflecting $179M → $286M → $404M** — real, but insufficient to offset a 254x EV/EBITDA and a broken price trend. I am not calling Strong Sell for one reason: the improving-cash-flow signal is measurable and the value picture depends entirely on which price is true (at $18.25, P/FCF of 19x on rising FCF is defensible).

## 4. Key Quant Risk Flags

1. **🔴 Price-feed inconsistency (highest severity).** $53.49 vs $18.25 close. Every ratio-based metric (valuation, Sharpe, alpha, momentum) inherits this. **Re-run before this reaches the memo.**
2. **🔴 Momentum reversal risk already realized.** Two −20%+ gap days in two weeks; the 63d/126d/252d momentum signals now contradict each other in sign — classic post-breakdown volatility clustering, not a base.
3. **🔴 Estimate data unreliable.** Non-monotonic EPS ladder, 13 analysts on out-years, and a mis-specified revision calculation. Discard the "upgrade" signal.
4. **🟠 Dilution.** Shares 380.5M (2023) → 395.9M → 420.9M = **+10.6% over two years**, with SBC of $385M still running at ~21% of revenue. Piotroski flags it (F7 = 0). Per-share value creation lags the FCF improvement.
5. **🟠 Volatility/liquidity asymmetry.** 59%+ vol, R² 0.08 vs SPY, and draws of 41% (2025) and 64% (2025–26) already on record. Position sizing, not conviction, is the binding constraint.
6. **🟡 Peer-ranking uncertainty.** Sector rank is against a 4-name hand-built cohort (the provided peer list was mega-caps). Small sample — ranks are indicative, not statistically robust.

**Sample-size caveats:** 252 trading days (1 observation of a 12-month window) supports no inference about alpha; R²=0.08 makes alpha/beta unstable to the window chosen; revision scores have n=13 on the relevant years. Nothing in the risk-adjusted performance block meets a reasonable significance bar.
