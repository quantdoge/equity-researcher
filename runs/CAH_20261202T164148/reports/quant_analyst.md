# Quant Analyst

- Symbol: CAH
- Elapsed: 50.6s

---
# CAH (Cardinal Health) — Quantitative Factor Report

**Sector:** Healthcare / Medical Distribution · **Price:** $264.61 · **Mkt Cap:** ~$61.2B · **Beta (reported):** 0.52

> **Peer-set note:** The `get_sector_peers` feed returns mega-cap pharma (LLY, JNJ, ABBV…), which are *not* valid comparables for a drug distributor. I built cross-sectional ranks against CAH's true distribution peer set: **MCK, COR, HSIC** (n=4 — small sample; ranks are directional, not statistically robust).

## 1. Factor Scores Table

| Factor | Score | Sector Rank (of 4) | Signal |
|--------|-------|--------------------|--------|
| **Value** | 45/100 | 3rd | Neutral — cheapest on **P/FCF 13.85** (1st), but richest on **P/E 36.6** and **EV/EBITDA 19.5** (4th) |
| **Momentum** | 60/100 | 2nd | Positive — 12-1 return **+9.11%**, trails only MCK (+14.5%) |
| **Quality** | 55/100 | 2nd | Mixed — **ROIC 36.2%** strong, best accruals (**−0.060**), but ROE −62.9% from negative book equity |
| **Low Vol** | 85/100 | 1st | Strong — lowest vol (**25.1%**), near-zero beta, best Sharpe in group |
| **Earnings Revision** | 75/100 | n/a (only CAH pulled) | **Upgrade** — fwd EPS +12.48% vs 3mo prior |

**Peer factor detail:**
| | P/E | EV/EBITDA | P/FCF | ROIC | Vol | Beta | Sharpe | Mom (12-1) |
|---|---|---|---|---|---|---|---|---|
| **CAH** | 36.6 | 19.5 | **13.9** | 36.2% | **25.1%** | −0.05 | **0.99** | +9.1% |
| MCK | 27.4 | 18.9 | 24.2 | — | 28.6% | −0.22 | 0.63 | **+14.5%** |
| COR | **19.7** | **12.6** | 17.7 | — | 32.3% | −0.01 | 0.05 | +5.2% |
| HSIC | 25.6 | 13.7 | 17.8 | — | 25.3% | 0.52 | 0.33 | −7.8% |

## 2. Price Statistics (252-day window, vs SPY)

| Metric | Value |
|--------|-------|
| Annualised return | **31.26%** |
| Annualised volatility | 25.21% |
| **Alpha (annualised)** | **+25.63%** |
| **Beta** | **−0.055** |
| **R²** | **0.0012** |
| **Sharpe** | **1.24** (vol-tool variant: 0.99) |
| **Sortino** | **1.90** |
| **Max drawdown** | **−20.42%** |

**Critical caveat:** R² of 0.0012 means the market explains ~0.1% of CAH's variance. The +25.6% "alpha" is **not a risk-adjusted skill estimate** — it is simply the raw return, because beta is effectively zero. The alpha is statistically indistinguishable from noise; do not treat it as a repeatable edge.

## 3. Composite Quant Signal: **BUY**

- **Positives:** Top-ranked low-vol profile (lowest vol, near-zero beta, best Sharpe/Sortino), positive momentum (+9.1%), and a genuine upward EPS revision (+12.5%). Cheapest FCF yield in the peer group.
- **Negatives:** Rich on earnings multiples (P/E 36.6, EV/EBITDA 19.5 — worst in group), quality flagged "low" by the model, and momentum lagging the sector leader MCK.
- **Verdict:** A defensive, low-beta compounder with improving estimates — a **Buy**, not Strong Buy, because valuation on earnings is stretched and the quality signal is distorted rather than clean.

## 4. Key Quant Risk Flags

1. **Alpha is not real alpha.** R² = 0.0012 → the +25.6% alpha is raw return, not market-adjusted skill. Beta −0.055 makes the regression degenerate; ignore the alpha figure for sizing decisions.
2. **Negative book equity (−$11.49/sh).** ROE (−62.9%) and P/B are meaningless; leverage is buyback-driven. Use ROIC (36.2%) and FCF, not ROE.
3. **Valuation crowding on earnings.** P/E 36.6 and EV/EBITDA 19.5 are the richest in the distributor peer set — a de-rating risk if growth slows. The cheap P/FCF is the only valuation support.
4. **Revision signal is far-dated.** The +12.48% revision references the **FY2031** consensus (5+ years out) — low reliability for near-term earnings; treat as weak confirmation only.
5. **Momentum reversal / relative lag.** +9.1% trails MCK (+14.5%); if distributor momentum rotates, CAH is the laggard.
6. **Sample-size limitation.** Cross-sectional ranks rest on n=4 peers — not statistically significant. Directional only.

*Data gaps: peer ROIC/accruals and peer earnings-revision scores not pulled (budget); peer P/B unavailable (negative equity).*
