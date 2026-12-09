# Quant Analyst

- Symbol: SMMT
- Elapsed: 58.1s

---
## SMMT — Summit Therapeutics | Quantitative Factor Report

**Critical framing:** SMMT is pre-revenue (FY2025 revenue $0, net loss −$1.08B) clinical-stage biotech. Four of the five factors below are either undefined or produce mathematically true but economically meaningless scores. **This security is largely not factor-modelable.** I report raw values plus integrity flags.

### 1. Factor Scores Table

| Factor | Score | Sector Rank | Signal |
|---|---|---|---|
| **Value** | **N/A — not scorable.** P/E −17.74, EV/EBITDA −17.05, P/FCF −59.01, mkt cap $20.4B on $0 revenue | n/a | **Not scored.** Negative denominators are artifacts, not cheapness. Only real anchor: consensus FY2030 rev $3.84B / NI $1.08B ⇒ ~19× 2030 EPS, ~5.3× 2030 sales |
| **Momentum** | **−12.3%** (12-1, my recompute: 18.63→16.33, 2025-12-08→2026-11-06) | n/a | **Negative.** Tool reported **+29.9%** — does not reconcile (see flag 1) |
| **Quality** | ROE **−163.9%**, ROA −143.7%, ROIC −161.0%, GP/Assets **0.0**, Piotroski **F=2/9** (Weak), accruals −1.007 | Bottom decile | **Strong negative** (structurally, not diagnostically) |
| **Low Vol** | Ann. vol **135.9%**, beta 2.05 (SPY) / 1.59 (XBI), max DD **−62.3%** | Bottom decile | **Strong negative** |
| **Earnings Revision** | Tool: **+1795.9%** — **INVALID** (FY2030 vs FY2029, 4 vs 2 analysts). PT trend: Barclays $18→$20, Jefferies $17→$30 | n/a | **Unmeasurable.** Directionally positive on targets only |

### 2. Price Statistics

| Metric | Value | Note |
|---|---|---|
| Alpha vs SPY (ann.) | **+112.4%** | **R² = 0.059** — beta statistically meaningless |
| Beta vs SPY | 2.046 | Profile reports **−1.24** (conflicting source) |
| Alpha vs XBI (ann.) | **+77.7%** | R² = 0.147 — still 85%+ unexplained |
| Beta vs XBI | 1.587 | Best available market proxy |
| Sharpe / Sortino | **1.031 / 2.279** | **Both are artifacts** — see flag 3 |
| Ann. vol / ann. return | 135.9–138.3% / 142.5% (tool) | My 12-mo return: **+37.1%** |
| Max drawdown | **−62.3%** trailing 252d; **−72.9%** peak-to-trough ($36.70 Apr-2025 → $9.95 Nov-2026) | 52-wk high $29.05, low $9.95 |
| Correlations | XBI 0.38, IBB 0.33, SPY 0.24, MRK 0.05 | Idiosyncratic vol ≈ **125%** (vs XBI basis) |
| Liquidity | ADV ~5–8M sh (~$100–150M/day); 63M sh on 2026-11-30 | **Not a constraint** |

### 3. Composite Quant Signal: **NEUTRAL — Do Not Trade on Factor Model**

Mechanically the screen reads **SELL** (bottom-decile quality, bottom-decile volatility, negative 12-1 momentum, F-score 2). But the honest output is that **no factor model has explanatory power here**: R² of 0.06–0.15 means value/quality/vol ranks carry no information about this name's distribution. Signal is **Neutral / unmodelable**, and should be sized as a binary-outcome option, not a factor position.

### 4. Key Quant Risk Flags

1. **DATA INTEGRITY — momentum & return figures don't reconcile.** Tool momentum (+29.93%) and ann. return (+142.5%) cannot be reconstructed from the raw OHLC/adjusted series. My own close-to-close computes: 1M **+56.4%**, 3M +47.8%, 6M +81.0%, 12M **+37.1%**, 12-1 **−12.3%**, from Apr-2025 peak **−30.4%**. Use my figures; do not cite the tool's Sharpe/return in the memo.
2. **SINGLE-EVENT DEPENDENCE — the most important quant fact.** 2026-11-30 gapped **+92%** (10.63→20.41) on 63M shares, plus another +16% and +18% the following two days. Excluding just the 4-week catalyst window, trailing 12-mo return is **−12.3%**; the entire year's gain and >100% of it comes from that one readout. Sharpe 1.03 / Sortino 2.28 are therefore **not** estimates of expected risk-adjusted return — they are backward-looking descriptions of one binary draw.
3. **Momentum reversal risk is acute, in both directions.** Short-term momentum is violent (+56% in a month off a $9.95 low) while 12-1 is negative — a classic post-crash recovery pattern with no established trend. Any adverse data event has already been demonstrated to cost −50% to −73% (Apr-2025 −36%, May-2025 −36%, Nov-2026 −72% peak-to-trough).
4. **Estimate dispersion destroys the revision signal.** FY2028 EPS range **−$1.32 to +$0.29** (7 analysts); FY2026 revenue est. $2.2M vs FY2030 $3.84B. With dispersion this wide, "revision momentum" is noise; the +1795.9% tool output is a period-mismatch bug (FY2030 vs FY2029).
5. **Funding / dilution.** Cash $713M (net cash ~$204M), FY2025 operating burn $323M ⇒ ~2.2 yrs runway, but FY2026 est. net loss $779M implies an equity raise. Share count 620M (2023) → 714M (2024) → 748M (2025); Piotroski F7 (no dilution) = 0. Expect 3–5%+ annual dilution.
6. **Peer set invalid.** `get_sector_peers` returns mega-cap pharma (LLY, JNJ, ABBV, MRK, AMGN) — the sector-rank column is uninformative. Correlation to MRK is 0.05. Proper comps are clinical-stage oncology (XBI constituents), unavailable in this feed.
7. **Company profile text is stale** — describes CDI/ridinilazole, not the ivonescimab program that now drives the $20.4B valuation. Do not use it as investment context.

**Bottom line:** The only statistically defensible statement is that SMMT's return distribution is ~90% idiosyncratic, non-normal, positively skewed, and driven by discrete clinical readouts. Street PTs span **$11.90 to $41.00** (median ~$30, +17% vs $25.54) — a 3.4× range that is itself the cleanest quantitative evidence that this is a probability-weighted binary, not a factor trade.
