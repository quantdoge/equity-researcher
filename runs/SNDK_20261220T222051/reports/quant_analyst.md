# Quant Analyst

- Symbol: SNDK
- Elapsed: 48.1s

---
## SNDK — Quantitative Factor & Risk Report
**As of 2026-12-18 · Price $92.32 · Mkt cap $114.5B (1.24B dil. sh.) · EV $110.1B**

Sandisk (NAND flash) spun out of Western Digital Feb-2025. Fiscal FY26 (ended 2026-07-03) was a record upcycle year: revenue $20.25B (+175% y/y), net income $11.43B, gross margin 71.5%, diluted EPS $9.22 — versus a **$1.64B loss** in FY25 and $672M loss in FY24.

### 1. Factor Scores
| Factor | Score (0–100) | Sector Rank* | Signal |
|---|---|---|---|
| Value | 72 | 1 of 3 | Positive headline — but see peak-cycle distortion |
| Momentum (12-1) | 88 | 1 of 3 | Strongly positive |
| Momentum (1M/3M) | 18 | 3 of 3 | **Negative — violent reversal** |
| Quality | 92 | 1 of 3 | Strong (ROE 72.7%, GP/A 0.64, F-Score 7) |
| Low Vol | 5 | 3 of 3 | Strong Sell (vol 115%, β 3.7, DD 75%) |
| Earnings Revision | 30 | n/a | Downgrade (−21.5%) — low confidence |

*Peer set = MU, SKHY. Value: P/E 10.0 vs MU 10.9; EV/EBITDA 8.3 vs 8.1; **P/FCF 10.0 vs 15.6**. Quality: ROE 72.7% vs 61.4% vs 35.6%; GP/A 0.643 vs 0.549 vs 0.333 (accruals slightly worse: −0.011 vs −0.024). Low-vol: SNDK 115.4% vol / β 3.73 / DD 74.8% is **worst** of the three (MU 94.2/3.33/51.0; SKHY 104.4/3.28/47.9).

### 2. Price Statistics (vs SPY)
| Metric | 126d | 252d | Full history (~504d) |
|---|---|---|---|
| Alpha (ann.) | **−68.5%** | +23.7% | **+202.0%** |
| Beta | 3.61 | 3.75 | 3.90 |
| R² | 0.334 | 0.302 | 0.260 |
| Ann. return | −71.4% | +73.7% | — |
| Ann. vol | 113.8% | 116.4% | 115.4% |
| Sharpe | −0.63 | +0.63 | 0.69 |
| Sortino | −1.05 | +1.08 | — |
| Max drawdown | — | **−74.8%** | −75.0% |

**Alpha sign is not robust** — it swings +202% → +24% → −68% across windows. With R² of only 0.26–0.33, ~70% of variance is idiosyncratic, so beta-adjusted alpha carries little statistical weight. Positive Sortino/Sharpe ratio spread (1.08 vs 0.63) indicates upward vol far exceeds downside vol — squeeze-prone.

### 3. Return Path (computed from raw OHLCV)
- Peak $294.30 (2026-06-22) → trough $73.61 (2026-11-25) = **−75.0%**
- Current $92.32 = −68.6% from peak, +25.4% off the low, ~26% below the 50-day MA
- 12-1 momentum (Nov-25 → Nov-26) = **+199.8%**; 3M = **−58.8%**; 1M = −4.9%; since IPO = +1,952%
- Correlations: MU 0.84, SKHY 0.82, SPY 0.55

### 4. Composite Quant Signal: **NEUTRAL (high-risk)** — no position preferred
High-quality, optically cheap, sector-leading 12-1 momentum **overridden by** an in-progress trend reversal, extreme beta/vol, and earnings that sit at a cyclical peak. Risk-adjusted attraction is poor: post-crash Sharpe is −0.63 and simultaneous top-quintile value+quality is driven by peak-cycle denominators.

**Normalized-earnings reality check:** trailing P/E of 10.0x rests on record EPS of $9.22. Four-year average diluted EPS is **~$1.80** (FY23 −$1.85, FY24 −$0.58, FY25 −$1.42, FY26 +$9.22). On normalized EPS the stock trades at **~51x**; on mid-cycle EBITDA (~$4B) EV/EBITDA is ~28x. The value signal is a classic cyclical-peak artifact.

### 5. Key Quant Risk Flags
1. **Momentum reversal risk (severe)** — 12-1 +200% vs 3M −59%; −75% drawdown from the June peak; price below 50- and 200-day MAs. Trend-following and reversal signals are in direct conflict.
2. **Factor crowding** — 0.84 correlation with MU and 0.82 with SKHY; the memory complex is a single crowded factor trade, offering no diversification inside a NAND/DRAM sleeve.
3. **Beta 3.6–3.9 with low R²** — extreme market sensitivity plus large unexplained variance; position sizing must be a fraction of a standard single-name weight.
4. **Earnings-quality is cyclical, not durable** — ROIC 76.8% (FY26) vs −12.2%, −3.9%, −16.3% in the prior three years. Piotroski F-Score 7/9 is respectable but **F5 (leverage) and F7 (dilution) both fail** — diluted shares rose 1.16B → 1.24B (+6.9%).
5. **Data-integrity caveats (material):** the momentum tool returned −55.38%, which reproduces exactly Price(11/17/26)/Price(8/17/26) — its 252-day lookback clamped to a truncated feed; peer MU/SKHY momentum readings likely share the defect and should not be used for ranking. `analyst-estimates` is unavailable on plan, and the revision score referenced a **2030-07-03** forward period (−21.5% on $35.41 → $27.81), so revision momentum is low-confidence. Analyst price targets (mean ~$243 split-adjusted) are all pre-crash, dated ≤2026-10-30 when the stock was $143.86 — stale and unusable as a current anchor.
6. **Sample-size limitation** — only ~470 trading days since the Feb-2025 spin-off; the 504-day statistics are effectively full-history and contain no complete downcycle. Multi-year factor conclusions are not statistically reliable.
7. **Liquidity is NOT a concern** — ~100M shares/day (~$9B+ notional); no crowding-out or exit-liquidity risk.

**Bottom line for the model:** SNDK ranks #1 of its memory peer group on both quality and 12-1 momentum and #3 of 3 on low-volatility. The composite lands at Neutral because the strongest, most persistent statistical signals (low-vol, trend stability, revision direction) are all negative, and the seemingly cheap multiple is a function of record peak earnings rather than a valuation discount.
