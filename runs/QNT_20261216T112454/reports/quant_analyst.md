# Quant Analyst

- Symbol: QNT
- Elapsed: 46.7s

---
## QNT — Quantinuum Inc. (Technology / Computer Hardware)
**Quant Factor Report | Data as of 2026-12-15, close $54.40 | Market cap $14.32bn**

> ⚠️ **Material data caveat up front:** QNT IPO'd **2026-06-04**. There are only **~137 trading days** of price history, so every "252-day" statistic below is really a ~6.5-month sample. A true 12-1 momentum figure **does not exist** for this name. All scores are **low-confidence**.

### 1. Factor Scores Table

| Factor | Score (0–100) | Sector Rank | Signal |
|---|---|---|---|
| **Value** | 8 | Bottom quintile* | Negative |
| **Momentum** | 22 | Bottom quintile | Negative (window-stale — see flag #3) |
| **Quality** | 12 | Bottom decile | Negative |
| **Low Vol** | 5 | Bottom decile | **Strong Negative** |
| **Earnings Revision** | 25 | Bottom quintile | Negative |

\*Sector rank is measured against the tool's "Technology" universe, which is dominated by profitable mega-caps (AAPL, MSFT, NVDA). That is a **structurally unfair comparison** for a pre-revenue spinout. The economically correct comp group is quantum computing: **IONQ, RGTI, QBTS, IBM** — ranks relative to *that* group are noted per factor.

**Value detail (2 of 3 inputs are uncomputable — negative denominators):**
- P/E **−25.3**, EV/EBITDA **−1.95**, P/FCF **−7.68** — all meaningless with negative earnings/EBITDA/FCF.
- Reported P/B **1.07 is a share-count artifact.** The tool used 33.2M diluted Class A shares (pre-IPO count) → market cap $1.81bn vs the profile's **$14.32bn**. True share count ≈ **263M**. On stale 12/31/25 equity, corrected P/B = **8.5x** (54.40 / $6.41) vs IONQ 2.2x, QBTS 3.3x. Pro-forma for IPO proceeds (~$760M equity raised in 2025 already), P/B is likely **2.5–3.5x** — in-line-to-rich, not cheap.
- **Revenue multiples are the binding constraint:** P/S **463x** trailing (30.93M), **424x** on 2026E (31.99M), **~197x** EV/2027E sales ($13.57bn EV / 68.97M).

**Quality detail:** ROE **−4.24%**, ROA **−3.88%**, ROIC **−31.22%**; gross profit/assets **0.0104** (Novy-Marx quality threshold is ~0.30 — that is 1/30th of the bar); Piotroski **F=4/9 (Weak)**; accruals ratio 0.048 (neutral, just under the 0.05 flag). Offsetting: gross margin **62.2%** (up from 53.0%), revenue **+34.6%** in 2025. But 2026E consensus revenue is **+3.4%** — a hard deceleration.

**Earnings revision detail:** 2027E EPS revised **−8.33%** (−1.44 → −1.56). Price targets have been cut sequentially from the IPO cohort ($100/98/95/90) to **$62 → $60 → $55 → $50** (Oct–Nov). Median *recent* (4 latest) target **$57.50 = +5.7% upside**; median of all 10 **$87.50** but stale. Dispersion (50 to 100) is enormous.

### 2. Price Statistics

| Metric | Value | Note |
|---|---|---|
| Annualised volatility | **111.76%** | vs IONQ 96.78%, SPY ~15% |
| Beta vs SPY | **2.24** (OLS 2.25) | R² **0.122** — 88% idiosyncratic |
| Beta vs IONQ (theme factor) | **0.82** | R² **0.484** — this is the real driver |
| Alpha vs SPY (ann.) | **+73.9%** | ~t = 8.2 (SE ≈ 9.0%) but see flag #6 |
| Alpha vs IONQ (ann.) | **+124.6%** | 6-month sample; unreliable |
| **Sharpe (arithmetic basis)** | **0.351** | tool output |
| **Sharpe (geometric, true)** | **−0.16** | see below — the sign flips |
| Sortino (arithmetic) | **0.808** | same basis caveat |
| Max drawdown | **−66.65%** | $83.17 (Jul 6) → $27.74 (Nov 20) |
| Return since IPO | **−9.9%** | $60.38 → $54.40 |
| Drawdown from peak | **−34.6%** | |
| Recovery off Nov low | **+96.1%** in ~17 sessions | |

**The Sharpe/Sortino numbers are inflated by annualisation method, not by performance.** The tool annualises the *arithmetic mean* daily return (+39.2%), while the actual compounded return is **−17.6%**. The 57-point gap is exactly variance drag: σ_daily = 7.04%, so σ²/2 × 252 = **62 pts** of drag. On a geometric basis (what an investor actually earns) QNT's Sharpe is **negative**. I do not regard "Sharpe 0.351, Sortino 0.808" as a supportive datapoint.

### 3. Composite Quant Signal

**Raw model output: STRONG SELL** (composite ≈ 14/100). Every one of five factors is bottom-quintile, volatility is 7x the market, all three valuation multiples are uncomputable, and the estimate revision direction is down.

**Confidence-adjusted: SELL.** I stop short of Strong Sell for two honest reasons: (a) the model is being applied to a 137-day, pre-revenue, negative-earnings name where the value factor's inputs are literally undefined — a mechanical Strong Sell on *any* pre-revenue IPO carries no information; (b) short-term momentum has inflected violently (+53.7% in the last 21 sessions, Nov 13 → Dec 15), which is the one signal that is not uniformly negative.

### 4. Key Quant Risk Flags

1. **Sample size invalidates the statistics.** 137 trading days. Vol/beta/Sharpe/alpha all have very wide confidence intervals; the "12-1 momentum" reading is mathematically impossible and is a since-inception-plus-skip proxy. Treat all of the above as directional only.
2. **Market-cap / share-count break (most serious).** Profile: $14.32bn. Valuation tool: $1.81bn (33.2M shares). Derived multiples are off by ~8x. **P/B 1.07 is wrong**; corrected ~8.5x on reported equity, likely ~2.5–3.5x pro-forma. Post-IPO balance sheet is not yet in the dataset — this is the biggest gap in the analysis.
3. **Momentum window contamination → high reversal risk both ways.** The −36.05% "momentum" reading captures only the July–October collapse ($83 → $28) and *excludes* the subsequent doubling. A 1-month re-measure is **+53.7%**. This name is in a violent, news-driven repricing regime; momentum signals here are unstable.
4. **Factor crowding / thematic beta — this is a theme trade, not a stock.** Correlations: IONQ 0.69, RGTI 0.67, QBTS 0.63 vs IBM **0.12** and SPY 0.35. Roughly half the variance is the quantum-computing factor. Diversification benefit within a quantum sleeve is close to zero; pairwise 0.89 among IONQ/RGTI/QBTS.
5. **Alpha is a benchmark artifact.** +73.9% "alpha vs SPY" assumes SPY is the right factor model. Against its natural factor (IONQ), beta is 0.82 and R² is 0.48 — QNT is far more a levered theme play than an independent alpha generator.
6. **Liquidity is adequate but fragile.** Median daily volume ~1.5–2.0M shares (~$80–110M notional), but ranges from 696k (Aug 26) to 29.6M (debut). Days-to-exit for a meaningful position is elevated and event-sensitive.
7. **Accounting reconciliation gap.** Cash flow "net income" −$192.6M vs income statement net income **−$71.5M** — unreconciled ~$121M difference. Operating income is −$530M, implying ~$460M of non-operating gains. Burn: operating CF **−$160.3M**, FCF **−$235.4M** (2025), vs $768M cash pre-IPO (~3.2yr runway before IPO proceeds). Earnings quality is low; do not anchor on the reported net loss.
8. **Dilution.** Equity issuance of ~$760M in 2025; total shares on the $14.32bn market cap (~263M) vs 33.2M Class A count in the financials implies a structural recapitalisation. Any per-share metric derived from the old share count is unusable.

**Bottom line:** on measurable factor evidence QNT ranks poorly on every axis — but the honest read is that **a standard factor model has near-zero information content for a six-month-old, 463x-sales, pre-revenue quantum IPO.** The quantitative case for owning it rests entirely on thematic momentum and target-price gap-closure after a 67% drawdown, not on factor support. Price the position as a binary/venture-style bet sized to its 112% volatility, not as a factor holding.
