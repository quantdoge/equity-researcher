# Quant Analyst

- Symbol: TER
- Elapsed: 60.8s

---
## Teradyne (TER) — Quantitative Factor Report
**Price basis: $220.35 (close 2026-12-24)** | Mkt cap $34.4B | EV $35.2B | Semicap equipment (n=1 of 5 peer set)

**⚠️ First, a data-integrity flag that changes the read.** The valuation tools return `period_end = 2025-12-31` financials (P/E 63.5, EV/EBITDA 45.6, P/FCF 78.1), but the company has already reported three FY2026 quarters. TTM fundamentals are ~60% higher than that stale base. I rebuilt the multiples on TTM (Q4'25 + Q1–Q3'26). Also, `calculate_momentum_score` returned the same answer for both the 252d and 126d lookbacks, implying its history is truncated — I recomputed momentum term-structure from raw closes.

### 1. Factor Scores

| Factor | Raw Score (as computed) | Rebuilt / Verified | Sector Rank* | Signal |
|---|---|---|---|---|
| **Value** | P/E 63.5, EV/EBITDA 45.6, P/FCF 78.1, P/B 12.6 | **TTM P/E 25.3x, EV/EBITDA 19.7x**; Fwd P/E 23.2x (FY26E $9.49), 17.9x (FY27E $12.28); EV/EBITDA 14.4x on FY27E | **2 / 5** | **Neutral–Positive (not expensive)** |
| **Momentum** | −37.77% (252d), −38.56% (126d) | **12-1: +28.7%** (165.67→213.22); **6-1: ≈ −53%**; **3-1: −37.7%**; −51% from Oct-2 peak 448.75 | **4–5 / 5** | **Negative** |
| **Quality** | ROE 19.8%, GP/Assets 44.5%, accruals −2.89%, "high" | **TTM ROE ≈ 49%** (NI $1,373M / equity $2,795M), **GP/Assets ≈ 71%**, gross margin 59%, accruals negative 4 yrs running; ROIC 20.7% (FY25), F-Score 5 | **1–2 / 5** | **Strong Positive** |
| **Low Vol** | Vol 88.67%, β 3.31, Max DD 57.66% | β 3.10 (504d), R² 0.34 | **5 / 5** | **Strong Negative** |
| **Earnings Revision** | +15.9% (FY2030E $26.12 vs $22.54, **only 3 analysts**) | FY26E $9.49 (11 est., range 9.45–9.59 — extremely tight); FY27E $12.28; **but published PTs cut from $550 (Jun) → $440 (Oct) → $284 (Jefferies, Nov)** | n/a | **Mixed — headline +15.9% is not reliable** |

\*Rank within hand-built semicap peer set of 5 (TER, AMAT, KLAC, LRCX, ONTO). This is **not** a full-universe percentile screen — treat ranks as directional only.

**Cross-sectional value detail (TTM basis):** TER 19.7x EV/EBITDA vs AMAT 19.0x, LRCX 25.8x, KLAC 30.4x, ONTO 34.4x. On P/E: TER 25.3x vs AMAT 23.6x, LRCX 31.1x, KLAC 37.9x, ONTO 60.7x. TER is the **2nd cheapest** in the group — the exact opposite of what the 63.5x raw P/E implies.

### 2. Price Statistics

| Metric | 1-Year (252d) | 2-Year (504d) |
|---|---|---|
| Annualised return | +9.48% | **+89.34%** |
| Annualised volatility | **88.67%** | 77.84% |
| Beta vs SPY | 3.32 | 3.10 (profile β 1.78, 5-yr monthly) |
| R² | 0.396 | 0.339 |
| **Alpha (annualised)** | **−62.07%** | **+42.98%** |
| Sharpe (rf=0) | **0.107** | 1.148 |
| Sortino (rf=0) | **0.158** | 1.694 |
| Max drawdown | **−57.66%** | — |

**Reading this:** alpha flips from +43%/yr to −62%/yr depending on window — the alpha estimate is **statistically unstable** and should not be quoted as a point estimate. R² of 0.34–0.40 means **60–66% of TER's variance is idiosyncratic**; the high beta is a real daily-frequency fact but a poor risk model (low explanatory power ⇒ wide confidence interval; β could plausibly sit anywhere in 2.0–4.5). Sharpe 0.107 with Sortino 0.158 shows downside deviation is almost as large as total deviation — the return stream is not being earned by taking skewed risk, it is being lost to it.

### 3. Composite Quant Signal: **NEUTRAL**

Conflicting legs, and they are genuinely orthogonal rather than offsetting noise:
- **Quality is top-tier and improving** (TTM ROE ~49%, GP/Assets ~71%, negative accruals) — this is a real, verifiable edge.
- **Valuation on current earnings is no longer stretched** (23x FY26E, 18x FY27E, in line with AMAT).
- **Momentum and volatility are bottom-quintile and deteriorating** (−51% in 3 months, 88.7% vol, β ~3.1).
- **Revision evidence is contradictory**: consensus levels are tight and the FY30 mark was raised, but sell-side targets have been slashed $550→$284.

The framework rule — *if the story is compelling but the trend and revisions disagree, the numbers win* — keeps this out of Buy territory. Fundamentals justify owning it; the tape says do not add until momentum stabilises. **Neutral / hold, with a negative short-term tilt.**

### 4. Key Quant Risk Flags

1. **Stale-basis factor distortion (highest severity).** Any screen run on the vendor's `period_end 2025-12-31` data ranks TER as a 63x P/E growth stock. On TTM it is 25x. If other models in this book use the raw feed, TER is systematically mis-ranked as expensive. **Every multiple in this report should be quoted on TTM.**
2. **Momentum reversal already in progress — not a risk, a realised event.** Peak close 448.75 (2026-10-02) → 220.35 = **−50.9%**. 3-1 momentum −37.7%, 6-1 ≈ −53%. Expect continued de-risking flows; do not use 12-1 (+28.7%) as the anchor, it is fully stale.
3. **Extreme, largely idiosyncratic volatility.** 88.7% annualised vol, β 3.1–3.3, R² 0.34. A 1% SPY move implies ~3.1% TER. Position sizing must be cut to ~⅓ of a market-beta-equivalent name for equal risk contribution. Max DD 57.66% is not a tail scenario, it has now happened twice in 24 months (Jan–Apr 2025 −53%, Oct–Nov 2026 −55%).
4. **Factor crowding / AI-capex proxy unwinding.** TER trades as a levered bet on semiconductor test capex; the 2026 run to $450 and the subsequent 51% unwind is a classic crowded-momentum factor drawdown. Correlation with SOX/semicap peers is effectively 1 — diversification benefit is near zero.
5. **Revision signal is statistically hollow.** The +15.9% "upgrade" is measured on **FY2030 estimates with 3 contributing analysts** — 5 years of forecast horizon. This should carry ~zero weight. The usable revision evidence (targets: Susquehanna $550, Cantor $550, UBS $500, Goldman $440, Baird $420, Evercore $420, Morgan Stanley $397, Jefferies $284) shows a **$284–$550 spread (94% of price)** — extreme analyst disagreement, itself a negative signal.
6. **F-Score 5 of 9 ("Moderate").** Four of nine components fail: ROA improvement, leverage reduction, equity issuance, gross-margin improvement. The balance-sheet trajectory is not reinforcing the earnings trajectory.
7. **Liquidity: NOT a flag.** ADV ≈ 3.3M shares ≈ $730M/day; earnings-day volume 11M. No capacity constraint at institutional position sizes.
8. **Unreconstructable metrics — flagged as gaps, not estimated:** P/FCF (78.1x) is stale-basis and I could not rebuild TTM FCF without capex detail; P/B 12.6 uses stale 2025 year-end book value. Peer *quality* ranks (ROE, GP/Assets for AMAT/KLAC/LRCX/ONTO) were not retrieved, so the Quality rank of 1–2/5 rests on TER's own absolute metrics plus a small-n comparison — **treat Quality rank as low-confidence; the absolute quality metrics are high-confidence.**
