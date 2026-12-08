# Quant Analyst

- Symbol: COIN
- Elapsed: 56.1s

---
# COIN (Coinbase Global) — Quantitative Factor Report

**Sector:** Financial Services / Financial–Data & Stock Exchanges · **Price used in multiples:** $98.55 · **Mkt cap:** ~$28.3B · **Beta (5y, vendor):** 3.41

**⚠️ Data-integrity flag (read first):** the price-history feed ends **2026-02-20 at $171.35**, while the valuation/stats engines use a current price of **$98.55**. The two are not reconcilable by rounding — it implies a further **~42% decline** after the last bar I could retrieve. All factor/price statistics below are therefore computed on the *stats-engine* vintage (terminal ≈$98.55); the OHLC path is used only for reference levels. Second flag: `get_sector_peers` returned **ETFs/index funds (VTI, VFIAX, VFTSX…)**, not operating comparables, so I built a manual comp set of exchange/brokerage peers: **HOOD, CME, ICE, NDAQ, MSCI**. That is **n=6** — ranks are indicative, not robust quintiles.

---

## 1. Factor Scores Table

| Factor | Score | Sector Rank (of 6, 1=best) | Signal |
|---|---|---|---|
| **Value** | P/E 22.15 · EV/EBITDA 13.49 · P/FCF 11.67 · P/B 1.91 | **1 / 6** | **Attractive** — cheapest on every multiple (comp medians: P/E 33.7, EV/EBITDA 23.6, P/FCF 32.6) |
| **Momentum (12-1)** | **−29.34%** | **6 / 6** | **Strongly negative** — only negative name in set ex-HOOD; peer median **+8.2%** |
| **Quality** | ROE 8.52% · GP/Assets 0.1806 · Accruals −0.0393 | **3 / 6** | **Neutral** — best-in-class gross profitability (2/6) & clean accruals (2/6), but ROE 5/6 |
| **Low Vol** | Vol **72.0%** · Beta 2.27 · Max DD **−57.8%** | **6 / 6** | **Strongly negative** — ~4–5× the vol of CME/ICE/NDAQ |
| **Earnings Revision** | **−81.2%** (see caveat) | **6 / 6** | **Downgrade** (period-mismatch artifact — flagged) |

**Estimate-revision caveat:** the −81.21% print compares the **2030** consensus ($1.25, only 5 analysts) against what is actually the **2029** number ($6.65, 10 analysts). The *headline* revision is a period-matching artifact, **but the underlying curve is genuinely deteriorating and highly dispersed**: FY26 EPS **−$0.39** (loss), FY27 +$2.42, FY28 +$4.81, FY29 +$6.65, then FY30 collapsing to **+$1.25**. Analyst count falls from 28 (FY27 rev) to 5 by FY30 — thin coverage, wide ranges (FY28 EPS $2.84–$6.42). Direction of travel: down and unstable.

**Supporting fundamentals:** ROIC path 2022 −30.3% → 2023 −1.7% → 2024 **+15.5%** → 2025 **+6.4%**; ROE 25.1% → **8.5%**. Piotroski **F-Score 5/9 (moderate)** — fails on ROA improvement, gross-margin improvement, asset turnover, and equity issuance (dilution).

## 2. Price Statistics (trailing 252d)

| Metric | Value |
|---|---|
| Annualised return | **−69.16%** |
| Annualised vol | **71.1%** (72.0% in vol engine) |
| Beta vs SPY | **2.278** (vendor 5y: 3.41) |
| Alpha (annualised, OLS) | **−76.05%** |
| R² vs SPY | **0.261** — 74% idiosyncratic |
| Sharpe (rf=0) | **−0.973** (vol engine prints −0.78; windows differ — use −0.97) |
| Sortino (rf=0) | **−1.784** |
| Max drawdown | **−57.84%** |
| Reference levels | Close high $419.78 (2025-07-18); intraday low $139.36 (2026-02-12); last feed close $171.35 |

**Significance:** with n=252, SE(β) ≈ 0.35 → **t ≈ 6.5**; residual vol ≈ 61% → SE(α) ≈ 3.9% → **t ≈ −20**. The negative alpha is *statistically* unambiguous, not noise. Caveat: one 252-day window is a **single regime** for a 72%-vol name — this is a crypto-cycle beta, not a stationary parameter.

**Correlations (252d):** MSTR **0.82**, HOOD **0.76**, SPY **0.51**. High R² to SPY (0.26) but higher R² to the crypto-proxy complex — COIN trades as a **levered crypto-beta instrument**, and is 0.82-correlated with the single most crowded crypto-proxy trade.

## 3. Composite Quant Signal: **SELL**

- **Value is the only supportive pillar** — top-quartile on all three multiples in its comp set.
- **Everything forward-looking is negative**: worst momentum, worst volatility, negative revisions, negative alpha, negative Sharpe/Sortino, deteriorating ROIC, F-Score 5.
- The cheapness is a **classic value-trap signature**: a 22× P/E on earnings that consensus expects to go to a *loss* in FY26 (P/E is meaningless on a trailing base that's about to invert). Cheap-on-trailing-multiples plus collapsing forward estimates plus worst-in-class momentum is not a buy setup — it's the textbook factor combination the data says to fade.
- Strong enough to be Sell rather than Strong Sell only because valuation *is* genuinely at the low end of the peer group and accruals are clean (earnings are cash-backed: OCF $2.43B vs NI $1.26B).

## 4. Key Quant Risk Flags

1. **Momentum reversal/broken-trend risk — HIGH.** −29% 12-1 momentum, −57.8% drawdown, price below every reference high. No momentum-floor support.
2. **Factor crowding — HIGH.** 0.82 correlation to MSTR, 0.76 to HOOD. Long COIN is functionally a crowded crypto-proxy position; a crypto drawdown de-grosses the whole complex simultaneously.
3. **Idiosyncratic / regime risk — HIGH.** 74% of variance unexplained by SPY; 72% annualised vol implies roughly ±4.5% daily standard deviation — position sizing, not conviction, is the binding constraint.
4. **Estimate-quality risk — MEDIUM/HIGH.** FY26 loss expected; FY30 coverage of just 5 analysts with an EPS range of $1.02–$1.59; the −81% revision print is at minimum a data artifact and at worst a real de-rating.
5. **Dilution — MEDIUM.** F-Score component F7 = 0 (share count rising); 287M diluted shares.
6. **Liquidity — NOT a flag.** $26B+ cap, 8–30M shares/day; institutional-size entries/exits are feasible.
7. **Data-vintage risk — MATERIAL TO THE CALL.** The $171.35 → $98.55 price gap between feeds is unresolved. If the lower print is current, the drawdown estimate (−57.8%) likely **understates** the true peak-to-trough decline (~−77% from the $419.78 close). Re-verify the live price before any position sizing.
