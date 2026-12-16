# Quant Analyst

- Symbol: CRCL
- Elapsed: 40.8s

---
I have sufficient data. Note: CRCL's raw price series I pulled ends 2026-02-13 ($60.04), while the most recent analyst price targets are dated Dec-2026 and the valuation tool's current price is **$40.77** — so the live price is ~$40.77 and there is a data gap in my raw series from Feb-2026 to present. The factor tools computed on the full series; I rely on them.

---

# CRCL (Circle Internet Group) — Quantitative Factor Report

**Sector:** Financial Services / Financial–Capital Markets (fintech / stablecoin infrastructure) · **IPO:** 2025-06-04 · **Current price ≈ $40.77** · **Mkt cap ≈ $6.5–10.5B** (share-count dependent) · **Public history < 2 years**

## 1. Factor Scores

| Factor | Score | Sector Rank | Signal |
|--------|-------|-------------|--------|
| **Value** | Neutral (3/5) | ~Q3 (unreliable) | Neutral |
| **Momentum** | Very weak (1/5) | Bottom quintile | **Bearish** |
| **Quality** | Low (2/5) | Bottom quintile | **Bearish** |
| **Low Vol** | Very poor (1/5) | Bottom quintile | **Bearish** |
| **Earnings Revision** | Unreliable (flagged) | n/a | Neutral (artifact) |

**Value** — P/B **1.94**, P/FCF **12.2**, but P/E **−92.7** and EV/EBITDA **−198.9** are *not meaningful* (negative earnings/EBITDA). The apparently cheap P/FCF is low-quality: operating CF ($542M) vastly exceeds net income (−$69.5M) because of stablecoin-reserve float, not distributable earnings. Book value ($20.99/sh) is the only clean anchor — hence Neutral, not Bullish.

**Momentum** — 12-1 return **−43.5%** (252d lookback, excl. last 21d). Bottom-decile. Peak close $263.45 (2025-06-23) → ~$40.77 now = **−84.5% from peak**.

**Quality** — Piotroski **F-Score 4 (Weak)**. ROIC **−2.71%** (vs +27.4% in 2024, +67.7% in 2023 — sharp deterioration). ROE **−2.09%**. Gross profit/assets **0.003** (Novy-Marx quality ≈ zero). Gross margin collapsed **29.4% (2023) → 23.6% (2024) → 8.7% (2025)** as cost of revenue (reserve/partner distributions) outgrew revenue. Accruals ratio −0.008 (acceptable). F-score deductions: negative ROA, dilution, no margin/asset-turn improvement.

**Low Vol** — Annualized vol **89.3%**, beta vs SPY **2.27**, max drawdown **69.3%** (trailing 252d). Among the highest-risk profiles in the universe — the *opposite* of a low-vol holding.

**Earnings Revision** — Tool reports **+57.6%** (2028E $2.11 vs "prior" $1.34). ⚠️ **This is a period-mismatch artifact**: the "prior" $1.34 is exactly the *2027* consensus, so the tool compared 2028E against 2027E, not a 3-month revision of the same period. Do **not** trade on it. Underlying analyst trend is *downward*: recent PT cuts from Baird ($60), Compass Point ($83), H.C. Wainwright ($100), Morgan Stanley ($34); consensus 2026E EPS $1.24, 2027E $1.34.

## 2. Price Statistics (252-day window)

| Metric | Value |
|--------|-------|
| Alpha (annualized) | **−100.1%** ⚠️ linear extrapolation artifact |
| Beta (vs SPY) | **2.27** |
| R² | **0.176** (82% idiosyncratic) |
| Sharpe ratio | **−1.27** |
| Sortino ratio | **−2.08** |
| Annualized volatility | **89.3%** |
| Max drawdown (252d) | **−69.3%** |
| Max drawdown (all-time, from Jun-2025 peak) | **≈ −84.5%** |
| Annualized return | −113.8% ⚠️ linear-scaled, not geometric — not a forward estimate |

*Caveat:* Sharpe/Sortino are valid ratios over the 252d window, but "annualized return/alpha" are linear extrapolations of a sub-2-year, post-IPO series and are **not** meaningful forward figures. Company-profile beta (0.23) is stale/wrong — the computed 252d beta is **2.27**.

## 3. Composite Quant Signal: **SELL** (tilt toward Strong Sell)

Four of five factors are bearish (momentum, quality, low-vol, and the revision signal is a non-event). The only non-bearish input is book-based valuation (P/B <2, P/FCF 12) — insufficient to offset a −43.5% momentum, F-score 4, collapsing margins, and 89% vol. On a pure factor stack this sits in the bottom quintile of the universe.

## 4. Key Quant Risk Flags

- **Extreme volatility / beta risk:** 89% annualized vol, beta 2.27 — position sizing must be a fraction of a normal-weight name.
- **Momentum-reversal / crash already realized:** −84.5% from the June-2025 peak; trend remains down (−43.5% 12-1). No base/reversal signal yet.
- **Revision signal is a data artifact** — the +57.6% "upgrade" is a 2028E-vs-2027E mismatch; do not act on it.
- **Low R² (0.176):** ~82% of return variance is idiosyncratic — beta is a **poor hedge**; market-neutral framing won't protect you.
- **Short sample / annualization artifacts:** <2yr public history; "annualized return/alpha" figures are linear extrapolations and should be ignored as forecasts.
- **Business-model concentration:** revenue levered to stablecoin reserve interest income (rate-sensitive) and partner distribution costs; gross margin in structural decline (29%→9%).
- **Dilution:** weighted diluted shares 54M (2024) → 159M (2025); F-score flags dilution. Watch lock-up/insider supply.
- **Liquidity:** adequate (~8–15M sh/day ≈ $300–600M notional) — not a liquidity-constrained name.

**Data gaps:** Sector-peer tool returned ETFs/funds (VTI, VOO, etc.) due to GICS "Asset Management" misclassification — **no valid cross-sectional peer ranking available**; quintile ranks above are qualitative. True comps would be COIN/HOOD/PYPL, not fetched. Raw price series truncated at 2026-02-13; live price ($40.77) sourced from valuation tool.
