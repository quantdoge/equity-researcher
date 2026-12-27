# Quant Analyst

- Symbol: TSEM
- Elapsed: 41.4s

---
## TSEM (Tower Semiconductor) — Quantitative Factor Report

**Data note (important):** the feed's data vintage runs through ~Dec 2026+ (last price target 2026-12-07 at $133.15, matching the $133.07 quote), while my raw price pull ends 2026-02-20. All tool-computed stats below are as-of the internal vintage; I cross-checked them against the raw series and flagged every inconsistency rather than smoothing it over.

### 1. Factor Scores

| Factor | Raw Score / Value | Sector Rank (of 6 semis*) | Signal |
|---|---|---|---|
| **Value** | P/E 68.6 · EV/EBITDA 25.8 · P/B 5.2 · P/FCF **−368** (negative FCF) · Fwd P/E 32.7x (FY26E), 18.6x (FY27E) | **3rd of 4 usable** (MU 1, INTC 2, TSEM 3, ASML 4, AMD 5) | **Negative** — 2nd most expensive profitable name; only forward-year growth rescues it |
| **Momentum** | 12‑1: **−39.8%** · 126d −35.8% · 63d −20.1% | **5th of 6** (ASML −18.6, TSM −18.0, AMD −20.8, MU −35.1, **TSEM −39.8**, INTC −46.1) | **Strong negative**, monotonic across all horizon lengths |
| **Quality** | ROE 7.6% · ROIC 6.3% · GP/A 0.110 · Accruals −0.053 (good) · F‑Score 6/9 | **4th of 6** (MU, ASML, TSM are 2–8x higher on ROE/GP/A) | **Negative** — ROIC down from 20.6% (’23) → 6.8% (’24) → 6.3% (’25) |
| **Low Vol** | Vol 95.9% · Beta 3.44 (vs SPY) · MaxDD **63.5%** | **6th of 6 — worst** (MU 94/3.32, INTC 91/3.28, AMD 83/3.36, ASML 52/2.08, TSM 50/2.32) | **Strong negative** |
| **Earnings Revision** | +48.4% (FY29E $16.24 vs $10.94 prior) — **n=1 analyst** | 1st of 3 usable (AMD +33%, TSM +1.6%; MU feed broken at −100%) | **Positive but statistically weak** |

*Peer set: TSM, MU, AMD, INTC, ASML. **TSM's value feed is corrupt** (P/E 1.05, EV/EBITDA −0.09) and is excluded from the value rank.

**Revision momentum detail:** consensus EPS path is genuinely steep — FY25A $1.94 → FY26E $4.07 (+110%) → FY27E $7.15 (+76%) → FY28E $10.94 (+53%). Analyst *counts* are thin at the back end (1–3 analysts), so the +48% "upgrade" print is not investable evidence on its own. Meanwhile price targets have been **cut, not raised**, recently: Mizuho $300 (Sep‑26) → $235 (Dec‑26); Wedbush $190 (Nov‑26). Street mean target (~$235–250) still sits well above spot.

### 2. Price Statistics

| Metric | 252-day | 126-day |
|---|---|---|
| Alpha (ann., vs SPY) | **−50.0%** | **−97.2%** |
| Beta | 3.46 (R² 0.37) | 3.53 (R² 0.45) |
| Annualised vol | 95.9% | 97.5% |
| Sharpe | 0.227 | **−1.002** |
| Sortino | 0.405 | **−1.701** |
| Max drawdown | 63.5% | 56.5% |

**These price-stat tools are internally inconsistent — do not take the levels at face value.** Three failures:
1. The 252-day Sharpe tool implies a **+21.8% annualised return** while 12‑1 momentum is **−39.8%**; reconciling both requires a ~+100% one-month rally, which the raw series does not show.
2. The 126-day "annualised return" of **−95.7%** cannot be squared with −35.8% over 126 trading days (≈−59% annualised).
3. **Beta ≈ 3.4 is not economically plausible** for TSEM (profile beta 1.03) *or* for peers — MU 3.32, INTC 3.28, AMD 3.36. This is a systematic feed artifact, not a real covariance structure. Treat betas as **cross-sectionally comparable, absolutely unusable**; scale by ~0.3–0.5 for a realistic read (TSEM true beta ≈ 1.0–1.6, high end of the group).

Preferred risk read: the **126-day Sharpe −1.00 / Sortino −1.70** is the only window directionally consistent with the price series (raw: $277 peak ~May‑26 → $133 now, ≈ −52% drawdown). Risk-adjusted performance is **poor and negative**; the 252-day positive Sharpe is a compounding/compression artifact.

### 3. Composite Quant Signal: **SELL** (moderate conviction, not Strong Sell)

Factor z-sum is clearly negative: negative on momentum (−39.8%, deteriorating at every horizon), negative on low-vol (worst in class, 63.5% DD), negative on quality (ROIC 6.3% — likely **below WACC**, i.e. destroying capital on a growing capex base: FCF ≈ −$36M on $395M OCF), and negative on value (68.6x trailing earnings, 25.8x EV/EBITDA, negative FCF yield). The single offsetting leg — sharply rising forward EPS — rests on 1–7 analysts and years 3–4 out, and is contradicted by falling price targets. Ranking TSEM on value + momentum + quality simultaneously puts it in the **bottom tercile of its cohort** — the opposite of the rare "top-quintile on all three" setup that warrants a Buy.

**Supporting fundamentals:** FY25 revenue $1.57B (+9%), EBITDA $547M, net income $220M, EPS $1.94; accruals −5.3% (high earnings quality, cash-backed); F-Score 6 (moderate; fails on ROA trend, gross margin trend, and dilution — share count 112.0M → 113.6M).

### 4. Key Quant Risk Flags

- **Momentum reversal / downtrend persistence:** negative at 63d, 126d and 12‑1 with no positive cross-over — the classic pattern of a broken momentum name, where medium-term factor models keep selling into strength.
- **Drawdown & vol regime:** 63.5% max DD, ~96% vol, worst low-vol score in cohort. Position sizing must be ~0.4x a normal semi weighting to hold risk constant.
- **Factor crowding:** the entire peer group shows negative 252-day momentum (TSM −18%, ASML −19%, AMD −21%, MU −35%, INTC −46%) — this is a **sector-wide de-rating, not TSEM idiosyncrasy**. A TSEM short is implicitly a crowded sector short with high correlation to the same driver.
- **Valuation fragility:** at 68.6x trailing / 32.7x FY26E, the multiple discounts ~110% EPS growth. Any FY26 guidance shortfall compresses both E and the multiple; the 10-year EPS CAGR implied (FY25 $1.94 → FY29 $16.24, ~70% CAGR) is an outlier assumption on 1 analyst.
- **Liquidity:** adequate — ~$150–500M notional/day at $133 (1.4–5.7M shares), market cap $15.1B. Not a constraint at institutional sizes below ~$100M.
- **Statistical caveats:** far-dated estimate revisions use **n=1 analyst** (not significant); peer value multiples for TSM are corrupt; all beta/alpha/Sharpe *levels* are feed-distorted — only cross-sectional ranks and signs should be relied upon.

**Bottom line:** every factor leg except revision momentum points the same way — **Sell**, with the caveat that the sector-wide drawdown and steep forward EPS path make this a "short into a crowded de-rating" rather than a differentiated short. A quant-triggered upgrade requires 63-day momentum to turn positive and ROIC to recover above ~10%.
