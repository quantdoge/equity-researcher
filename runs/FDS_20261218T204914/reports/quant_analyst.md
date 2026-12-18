# Quant Analyst

- Symbol: FDS
- Elapsed: 42.2s

---
## FDS — Quantitative Factor Report

**Snapshot:** $300.75 (2026-10-15 close) · Mkt cap $10.8–11.2bn · Sector: Financial Services / Financial Data & Exchanges. Peer set (hand-built — the sector endpoint returned ETFs/mutual funds, unusable): **MSCI, MORN, SPGI, MCO, VRSK**.

### 1. Factor Scores

| Factor | Score | Raw Data | Sector Rank (of 6) | Signal |
|---|---|---|---|---|
| **Value** | **+1.5** | P/E 21.1 (peer med 31.8) · EV/EBITDA 13.7 (21.3) · P/FCF 15.9 (25.8) · P/B 5.6 · Div 1.49% | **1 / 6** | **Strong positive** — 34–39% discount to peers on every multiple |
| **Momentum** | **+0.4** | 12-1 = **−0.9%** · 6m +31.9% · 3m +20.6% · 1m +8.9% · 3.7% below 52wk closing high | **2 / 6** | **Mixed** — near-zero 12-1, strong short-horizon recovery |
| **Quality** | **+0.3** | ROIC 19.75% (4yr range 18.2–20.1%) · ROE 26.7% · GP/A 0.303 (peer med 0.347) · Accruals **−6.97%** · F-Score 5/9 | **3 / 6** | **Neutral-positive** — clean cash, but decelerating |
| **Low Vol** | **−1.5** | Ann. vol 47.6% (1y) / 44.0% (2y) — highest in peer group · Max DD 57.5% (2y) | **6 / 6** | **Strong negative** |
| **Earnings Revision** | **+0.5** | **9 of 10** recent price targets raised (Barclays 210→216, RBC 240→304, MS 230→353, DB 280→301, WF 210→290) | **1 / 6** | **Positive breadth, but see caveat** |

**⚠ Revision score is a data artifact.** The tool compared FY2031 EPS ($30.15) to FY2030 ($26.14) — that is a *five-year-forward growth rate*, not a 3-month revision. It is not usable as a revision signal. The only genuine revision evidence is the price-target tape (9/10 up), which is strongly positive — **but** consensus median target is **$299.5 vs $300.75 spot**: revisions have been fully absorbed by price. Two targets sit *below* spot (WF $250, GS/UBS $237). Upside to mean target ($285) is **negative**.

### 2. Price Statistics

| Metric | 504d (2y) | 252d (1y) | 126d (6m) |
|---|---|---|---|
| Annualised return | **−13.85%** | n/a | **+45.34%** |
| Annualised vol | 44.0% | 47.6% | 43.2% |
| **Sharpe** | **−0.312** | **+1.339** | **+1.049** |
| **Sortino** | **−0.447** | n/a | **+1.751** |
| Beta vs SPY | 0.113 | −0.005 | — |
| Alpha (ann.) | −16.22% | +63.76% | — |
| R² vs SPY | **0.0014** | **0.000** | — |
| Max drawdown | **−57.47%** | −22.89% | — |

**Alpha and beta are statistically meaningless here — do not use them.** With R² of 0.001 (2y) and 0.000 (1y), the regression explains none of FDS's variance. Standard error on annualised alpha ≈ 31 pts (2y) and ≈ 48 pts (1y), giving t-stats of **−0.52** and **+1.34** — neither significant, and the point estimates have *opposite signs* across adjacent windows. Beta's SE is roughly ±2.0, so "beta ≈ 0.1" is indistinguishable from 1.0. **The correct read: FDS has no measurable market sensitivity because idiosyncratic risk dominates completely (99.9% of variance).**

Hand-computed path from raw prices: peak **$480.56** (2024-11-14) → trough **$186.79** (2026-02-17) = **−61.1%**, now **+61.0%** off the low. Two discrete event repricings drove this: −21% over four sessions (Sep 15–19, 2025, on 2.6M shares) and −12% (Feb 3–5, 2026) — these are **guidance/earnings gap events, not gradual de-rating**, which is why realised vol is triple the peer median.

### 3. Composite Quant Signal: **NEUTRAL (value-tilted)**

| Factor | Score (−2…+2) | Weight | Contribution |
|---|---|---|---|
| Value | +1.5 | 25% | +0.375 |
| Quality | +0.3 | 25% | +0.075 |
| Momentum | +0.4 | 20% | +0.080 |
| Low Vol | −1.5 | 10% | −0.150 |
| Revision | +0.5 | 20% | +0.100 |
| **Composite** | | | **+0.48** |

FDS is a **statistically cheap stock with a genuine fundamental problem**. The value case is real and the widest in its peer group — 13.7x EV/EBITDA for a 19.8% ROIC, 1.5x cash-conversion business is not a screen error. But the de-rating was *earned*: revenue grew +6.7% in FY26 while operating income **fell 6.5%** (margin 32.2% → 28.3%, −390bp) and diluted EPS declined **$15.55 → $14.57**. Negative operating leverage on a 20x multiple is the classic value trap signature. Gross margin has eroded four straight years (54.1% → 50.6%) as SGA jumped $476M → $553M. Piotroski 5/9 with zeros on ROA improvement, gross-margin improvement, and leverage reduction confirms deterioration.

Verdict: **Neutral.** I do not have statistical grounds to upgrade this. The cheapness is offset by negative earnings momentum and a 44–48% volatility profile; Sharpe over the only window long enough to matter (−0.31 over 2y) is negative.

### 4. Key Quant Risk Flags

1. **Momentum reversal / vol regime risk (high).** +61% off the February trough with 12-1 momentum still **−0.9%** means the rally is *unconfirmed* at the academic horizon. A stock with 47% realised vol and no market beta diversification belongs at roughly **one-third** the position size implied by a normal-beta name on an equal-risk-contribution basis.
2. **Event-gap risk dominates all factor exposure.** Two single-day repricings of −21% and −12% in 14 months. Any risk model calibrated on beta will *massively* underestimate FDS tail risk — VaR built on the 0.11 beta is wrong by an order of magnitude.
3. **Negative operating leverage is the core thesis-breaker.** Revenue +6.7% / EBIT −6.5% / EPS −6.3%. If Q4 margins don't inflect, the "cheap" multiple is a value trap, not a discount.
4. **Factor crowding — low.** Idiosyncratic variance 99.9%; FDS is not a crowded quant long or short. This is a genuine diversifier, which cuts both ways.
5. **Liquidity adequate** — ~600k–900k shares/day, ~$180–270M notional. No capacity constraint for institutional size.
6. **Revision data integrity (high).** The EPS revision tool returned a 5-year-forward spread; analyst coverage is thin (8 analysts on 2031, 5 on revenue). Treat any consensus-derived metric here with suspicion.
7. **Sample-size flags:** vol/Sharpe/Sortino rest on 126d–504d windows — 504 days is 2 years, far too short for a stable vol estimate, and the 1y vs 2y Sharpe swing (−0.31 → +1.34) proves it. F-Score and ROIC rest on 4 annual observations. **Nothing here reaches conventional significance.**
8. **Data gaps:** no return-correlation matrix computed (budget); sector-peer endpoint returned ETFs/funds so ranks are against a hand-selected 5-name comparable set, not the full industry — ranks are indicative, not population percentiles.
