# Quant Analyst

- Symbol: ALNY
- Elapsed: 41.2s

---
# ALNY — Quantitative Factor Report
**Alnylam Pharmaceuticals, Inc.** | Healthcare / Biotechnology | Price snapshot $172 | Market cap ≈ $23.2B | Diluted shares 134.7M | EV ≈ $21.5B

> ⚠️ **Data-integrity flag first:** Two price sources disagree. The OHLCV feed ends 2025‑12‑31 at **$397.65** (peak close $491 on 2025‑10‑20), which would imply a ~$53B cap. The valuation block (mkt cap $23.2B ÷ 134.7M shares = **$172**) and every return/risk tool (max DD −57.6%, trailing return −61.5%, momentum −31%, Sharpe −1.0) are mutually consistent with a **~60% crash from the Oct‑2025 peak to ~$172.** I treat the return/risk statistics as the operative picture (a post-peak drawdown) and flag OHLCV as stale/pre-crash. Treat all figures with data-reliability caveats below.

## 1. Factor Scores

| Factor | Score (0–100) | Sector Rank (est.) | Signal |
|--------|--------------|--------------------|--------|
| **Value** | 12 | Bottom decile | **Negative** — P/E 73.8, P/B 29.4, EV/EBITDA 34.1, P/FCF 49.8. Rich on every metric. |
| **Momentum** | 8 | Bottom decile | **Negative** — 12‑1M return **−31.2%**; price −~60% from Oct‑2025 peak. |
| **Quality** | 85 | Top quartile | **Positive** — ROE 39.8%, ROIC 24.3% (from −13%), GP/Assets 0.61, accruals −0.042 (cash‑backed), Piotroski **7**. |
| **Low Vol** | 18 | Bottom quartile | **Negative** — 60.3% annualized vol, max DD 57.6%; but beta only 0.67 (partial offset). |
| **Earnings Revision** | 65 | Upper‑mid | **Positive but low-reliability** — forward EPS +23.3% (11.26→13.88). *Caveat: revision is for FY2030, very long-dated.* |

**Quality details:** F‑Score 7/9 (lost points on share dilution and slight gross‑margin compression). Fundamentals inflecting hard — revenue 2024→2025 **+65%** ($2.25B→$3.71B), first positive net income **$314M** (vs −$278M), diluted EPS **$2.33** (vs −$2.18), operating income **+$502M** (vs −$177M). This is a genuine profitability inflection.

## 2. Price Statistics (252‑day window)

| Metric | vs SPY | vs XBI |
|--------|--------|--------|
| Alpha (annualized) | **−70.9%** | **−79.8%** |
| Beta | 0.673 | 0.551 |
| R² | **0.035** | **0.089** |
| Correlation | 0.186 | 0.296 |

- **Return:** annualized **−61.6%**; max drawdown **−57.6%**
- **Volatility:** **60.3%** annualized (vs SPY ~15%) — extreme
- **Sharpe (252d): −1.02** | **Sortino (252d): −0.98**
- **Sharpe (126d): −0.70** | **Sortino (126d): −0.72** (slightly less bad — post-crash base forming?)
- Correlations: ALNY↔SPY 0.19, ALNY↔XBI 0.30, ALNY↔IBB 0.37 — highly **idiosyncratic**, low benchmark co‑movement.
- **R² of 0.035–0.089 means alpha/beta estimates are near noiseless** — the regression explains <9% of variance, so the −70% alpha is a single‑event crash artifact, **not** a statistically robust skill/valuation signal. Small effective sample; interpret beta with caution.

## 3. Composite Quant Signal

### **NEUTRAL** (high‑conviction factor *mismatch*)
The factors are sharply bifurcated, which is exactly what a composite flags as "no clean edge":

- **Bearish sleeve:** Value (12), Momentum (8), Low‑Vol (18) — three of five factors in the bottom quintile. Pure multi‑factor, equal‑weight composite tilts **Sell**.
- **Bullish sleeve:** Quality (85) + positive earnings revisions + genuine profitability inflection and F‑Score 7.

A strong‑quality / strong‑revision profile colliding with a bottom‑decile momentum and drawdown is the classic **"quality at a crash"** setup — attractive only if momentum stabilizes. On a momentum‑weighted screen this is an avoid; on a quality‑plus‑revision screen it is a watch‑list candidate. Net: **Neutral, pending price stabilization.**

## 4. Key Quant Risk Flags

1. **Momentum reversal / falling‑knife risk (HIGH):** −31% 12‑1M momentum with −57.6% drawdown; no confirmed base. Do not add until trend turns.
2. **Idiosyncratic event risk (HIGH):** R² 0.035 vs SPY, 60% vol — a single catalyst (trial/regulatory/competitive) drove the crash; factor models under‑describe this name. Binary risk dominates.
3. **Value trap (MEDIUM):** 73.8× P/E and 34× EV/EBITDA leave zero margin of safety despite quality; a growth‑deceleration scare re‑rates further.
4. **Revision signal is fragile (MEDIUM):** the +23% EPS upgrade is for **FY2030**, not near‑term — far from actionable consensus. Verify with near‑term FY26/FY27 estimates before trusting the upgrade.
5. **Factor crowding (LOW‑MEDIUM):** post‑crash, quality‑biotech longs may be crowded in names like this; but low XBI correlation (0.30) caps systemic crowding.
6. **Liquidity:** adequate (~$1.0M ADV) — not a micro‑cap constraint.

**Bottom line:** Statistically rigorous verdict is **Neutral** — exceptional quality and upward (if distant) revisions against decimated momentum and negative risk‑adjusted returns (Sharpe −1.0, Sortino −0.98, alpha −71%). Not a quant buy until momentum inflects; not a structurally sound sell given the quality floor and F‑Score 7. **Re‑run momentum and near‑term revisions as primary trip‑wires.**

*Note: sector rank column is estimated qualitatively — direct cross‑sectional peer factor z‑scores (biotech comps) were not available in this run; big‑pharma "peers" returned are not true comparables for a pure biotech.*
