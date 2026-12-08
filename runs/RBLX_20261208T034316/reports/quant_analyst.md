# Quant Analyst

- Symbol: RBLX
- Elapsed: 28.9s

---
# RBLX — Quantitative Factor & Risk Analysis
**Roblox Corporation | Technology / Electronic Gaming & Multimedia | Price $64.50–68.07 (spot 68.07), Mkt cap ≈ $43.4B | Data through 2026-02-25**

## 1. Factor Scores Table

| Factor | Score | Sector Rank | Signal |
|--------|-------|-------------|--------|
| **Value** | P/FCF 32.8x; P/B 119.4x; P/E −41.9 (n.m.); EV/EBITDA −53.9 (n.m.) | **2 / 4** (gaming peers) | Weak / mixed — cheapest on cash flow, uninvestable on earnings & book |
| **Momentum (12‑1)** | **+29.23%** | **1 / 4** | **Positive — strongest in peer set** |
| **Quality** | ROIC −56.6%, ROE −284%, GP/Assets 0.400, accruals −0.299 | **3 / 4** | Low (tool: "low"); F‑Score 7/9 is the lone bright spot |
| **Low Volatility** | Vol 74.7% ann., beta 1.47 (SPY), max DD 47.3% | **4 / 4** (worst) | Strongly negative |
| **Earnings Revision** | +108.2% (EPS $0.04 vs −$0.49 prior) — *FY2030 period* | **1 / 4** | Upgrade, but **low confidence** (see caveat) |

**Peer set used:** RBLX, TTWO, EA, U. The `get_sector_peers` feed returns mega-cap semis (AAPL/MSFT/NVDA), which is not a valid gaming comparable set; I substituted the direct comps manually. **n = 4 — ranks are indicative only, not statistically robust.**

**Peer cross-section:**
| | P/FCF | ROE % | GP/Assets | Accruals | 12‑1 Mom | Vol % | Beta |
|---|---|---|---|---|---|---|---|
| **RBLX** | **32.8** | −284.0 | 0.400 | −0.299 | **+29.2%** | 74.7 | **1.47** |
| TTWO | 92.5 | −8.5 | 0.406 | −0.098 | −7.8% | 37.1 | 0.33 |
| EA | n.m. | 13.1 | 0.453 | −0.127 | +1.8% | 4.5* | 0.03* |
| U | 52.6 | −11.5 | 0.201 | −0.121 | +18.4% | 58.6 | 1.01 |

\*EA is under an announced take-private; price is pinned near deal terms, so its 4.5% vol / 0.03 beta are artifacts — exclude EA from vol and valuation ranking.

## 2. Price Statistics (252d unless noted)

| Metric | Value | Read |
|---|---|---|
| Alpha (504d, vs SPY) | **−31.7% ann.** | Negative, but **t ≈ −0.63 → NOT significant** |
| Beta (504d OLS) | **1.568** | High market sensitivity; profile beta 1.40 |
| R² (504d) | 0.105 | Only ~10% of variance explained — factor model fits poorly |
| Annualised return | +38.6% | Strong trailing return |
| Annualised vol | 75.5% | Extreme |
| **Sharpe** | **0.512** | Mediocre; SE ≈ 0.71 over 1yr → **not statistically distinguishable from zero** |
| **Sortino** | **0.608** | Marginal; downside vol nearly matches total vol |
| Max drawdown | **−47.3%** | Severe (roughly a −47% peak-to-trough in one year) |
| Correlations | SPY 0.318 · TTWO 0.384 · U 0.292 · EA 0.021 | Low market co-movement — genuine idiosyncratic risk |

*Note: the volatility tool reports Sharpe 0.312 vs 0.512 from the Sharpe/Sortino tool (different return conventions). Either way the conclusion is unchanged — risk-adjusted return is weak. The alpha estimate carries a ~50pp standard error: 71.4% residual vol ÷ √2 yrs. Do not trade on it.*

## 3. Composite Quant Signal: **NEUTRAL** (risk-adjusted tilt: Sell)

Momentum and revision direction are the only bullish inputs, and both are contaminated: momentum is a high-beta, high-vol "junk rally" profile (worst quality, worst vol, negative alpha), and the revision score is computed off a **FY2030** estimate — 13 analysts, ±$0.004 EPS band, five years out. That is not tradeable revision momentum. Against it: no earnings, no book value (BVPS $0.54), −56.6% ROIC, and a 47% drawdown.

**Positive:** F‑Score 7/9 (improving ROA, lower leverage, rising gross margin & asset turnover, positive operating CF). Accruals ratio −0.299 is the best in the peer set — GAAP losses are SBC/deferred-revenue driven, not accrual inflation; OCF of $1.80B vs net income of −$1.07B confirms real cash generation.

## 4. Key Quant Risk Flags

1. **Momentum reversal / crowding risk — HIGH.** +29% 12‑1 with 75% vol and no fundamental anchor is precisely the setup for violent giveback. Feb tape already shows it: 60.57→73.45 (+21% in 2 sessions) then →62.00 (−16%) inside two weeks.
2. **Valuation unscoreable.** Negative P/E and EV/EBITDA mean the value factor cannot be computed; only P/FCF (32.8x) is live. P/B of 119x reflects near-zero equity, not a premium multiple — do not read it as a bubble signal, but do read it as "no asset floor."
3. **Sell-side upside exhausted.** Median of 10 recent targets ≈ $53.5 vs spot $68.07; only BofA ($80) and D.A. Davidson ($70) sit above the tape. Consistent PT raises but price has outrun consensus.
4. **Low-vol factor is a hard fail** — 74.7% vol, beta 1.47, 47.3% max DD. Unsuitable for low-vol or risk-parity sleeves; position sizing must be materially sub-benchmark.
5. **Dilution.** F‑Score component F7 failed (share count rising, 689.6M diluted) — FCF-per-share growth lags FCF growth.
6. **Liquidity — not a flag.** ~13M shares/day (~$850M notional); no constraint.

**Statistical caveat:** single-name, 4-stock peer set, one 252–504d window, alpha t-stat < 1. All ranks and ratios here are descriptive, not significant. Any allocation decision should weight the qualitative platform/booking growth thesis, which this quantitative screen cannot adjudicate.
