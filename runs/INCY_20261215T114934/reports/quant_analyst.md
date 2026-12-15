# Quant Analyst

- Symbol: INCY
- Elapsed: 24.4s

---
All data collected (2 rounds). Computing cross-sectional ranks against a 5-name biotechnology cohort (INCY, BIIB, REGN, VRTX, MRNA). Note: `get_sector_peers` returned mega-cap pharma (LLY, JNJ, ABBV…) — poor comparables for a $25B biotech — so I scored a purpose-built biotech peer set instead.

---

# INCY — Quantitative Factor Report

**Incyte Corporation** · Healthcare / Biotechnology · Price $123.46 · Mkt Cap $25.2B · 2,844 FTE

## 1. Factor Scores Table

| Factor | Score | Sector Rank* | Signal |
|--------|-------|-------------|--------|
| **Value** | P/E 19.3 · EV/EBITDA 12.1 · P/FCF 18.3 | **1 / 5** (Top quintile) | **Strongly attractive** |
| **Momentum** (12-1) | −5.49% | **5 / 5** (Bottom) | **Weak / negative** |
| **Quality** | ROE 24.9% · GP/Assets 0.685 · Accruals −0.018 | **1 / 5** (Top quintile) | **High** |
| **Low Vol** | Vol 32.8% · Beta 0.26 · MaxDD 16.4% | **2 / 5** (Top) | **Favorable** |
| **Earnings Revision** | +40.3% (fwd EPS $3.12 → $4.38) | **1 / 5** (no peers scored) | **Upgrade (bullish)** |

\*Peer cohort = INCY, BIIB, REGN, VRTX, MRNA (n=5). **Small sample — ranks are directional, not statistically robust.**

### Value detail — INCY cheapest in cohort on every metric
| | P/E | EV/EBITDA | P/FCF |
|---|---|---|---|
| **INCY** | **19.3** | **12.1** | **18.3** |
| BIIB | 34.2 | 18.2 | 21.5 |
| REGN | 24.9 | 18.3 | 27.5 |
| VRTX | 34.6 | 30.2 | 42.8 |
| MRNA | n.m. (−31) | n.m. | n.m. |

INCY trades at a ~35–40% discount to the profitable biotech cohort on EV/EBITDA while being the **only** name simultaneously top-ranked on value AND quality.

### Quality detail
| | ROE | GP/Assets | Accruals |
|---|---|---|---|
| **INCY** | **24.9%** | **0.685** | −0.018 |
| VRTX | 21.2% | 0.404 | +0.013 |
| REGN | 14.4% | 0.302 | −0.012 |
| BIIB | 7.1% | 0.254 | −0.031 |
| MRNA | −32.6% | 0.087 | −0.077 |

Highest GP/Assets (Novy-Marx quality) and highest ROE, with clean (negative) accruals → high earnings quality, low manipulation risk.

## 2. Price Statistics (252-day window)

| Metric | Value | Interpretation |
|--------|-------|----------------|
| Annualised return | **+44.66%** | Strong trailing absolute return |
| Annualised volatility | 32.98% | High (biotech-typical) |
| **Alpha (vs SPY, annualised)** | **+34.96%** | Huge — but see caveat |
| **Beta (vs SPY)** | **0.257** | Very low market sensitivity |
| **R² (vs SPY)** | **0.0165** | Only 1.6% of variance = market; 98% idiosyncratic |
| **Sharpe ratio** | **1.354** | Good |
| **Sortino ratio** | **2.776** | Excellent (2× Sharpe → downside well-contained) |
| Max drawdown | −16.4% | Shallow (contained vs peers; REGN −23%, MRNA −34%) |

**Critical caveat on alpha:** +34.96% alpha with R² = 0.017 means returns are essentially uncorrelated to SPY — the alpha is the stock's standalone excess return, **not** a reliably estimable market-relative skill premium. Treat as "stock outperformed" not "0.26-beta market-beating machine." Also note the profile's 5-yr beta is 0.777 vs the 252-day regression beta of 0.257 — beta is unstable across windows; the low recent beta reflects idiosyncratic drift, not structural low-sensitivity. Both windows agree the name is low/moderate market-beta, but precision is poor.

**Sharpe vs Sortino divergence** (1.35 vs 2.78) is the standout positive: strong downside-risk control. Sortino > 2 with sub-17% max drawdown is a genuinely favorable risk-adjusted profile.

## 3. Composite Quant Signal: **BUY** (leaning Strong Buy on fundamentals)

Rare **value + quality + low-vol trifecta** (top rank on three of five factors) plus a sharp upward EPS revision (+40%). The lone detractor is 12-1 momentum (−5.5%, worst in cohort). This is the classic *"cheap, high-quality, improving estimates, but out of favor"* profile — quantitatively attractive, but the negative momentum means it is a contrarian entry, not a confirmed movers-into-strength setup. Net: **Buy**, capped just short of Strong Buy by momentum.

## 4. Key Quant Risk Flags

1. **Momentum reversal / falling-knife risk** — worst 12-1 momentum in cohort; buying before momentum inflects risks dead money or further drawdown. Watch for a positive 1-3M turn as confirmation.
2. **Alpha overstatement risk** — R² of 1.65% and unstable beta (0.26 vs 0.78 5-yr) mean the headline alpha/Sharpe are single-window artifacts; do **not** extrapolate.
3. **Earnings-revision horizon mismatch** — the +40% revision compares a **2030** forward-period estimate; long-dated consensus is thin and volatile, so the signal is directional, not a near-term catalyst.
4. **Factor crowding / cohort construction** — peer set n=5 and megacap-pharma-biased sector mapping; ranks lack statistical power. Confirm with full biotech screen (e.g., XBI constituents) before sizing.
5. **Concentration risk** — JAKAFI franchise dependence is the classic biotech single-asset risk; 32.8% vol with near-zero market beta means idiosyncratic (drug/pipeline/litigation) risk dominates — no diversification benefit from market.

**Sample-size disclosure:** All cross-sectional ranks rest on a 4-comparable cohort — statistically insufficient for robust z-scores. Single-factor raw scores (INCY's own value/quality/vol/momentum/revision) are computed on full history and reliable; the *relative rankings* are indicative only.
