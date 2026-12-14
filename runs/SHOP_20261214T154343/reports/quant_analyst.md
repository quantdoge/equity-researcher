# Quant Analyst

- Symbol: SHOP
- Elapsed: 50.8s

---
## SHOP (Shopify Inc.) — Quantitative Factor Report
**Price $166.15 (14-Dec-2026) | Mkt cap ~$216.8B | EV ~$211.2B | Sector: Technology / Software-Application**

---

### 1. Factor Scores Table

| Factor | Score (raw) | Sector Rank* | Signal |
|---|---|---|---|
| **Value** | P/E 176.8x · P/B 16.1x · EV/EBITDA 109.5x · P/FCF 108.0x | **4 of 4 (worst)** | **Strong Sell** |
| **Momentum (12-1)** | +0.83% | **1 of 4 (best)** | Neutral/Weak Buy |
| **Quality** | ROE 9.1% · GP/A 0.366 · Accruals −5.3% · Piotroski 6/9 · ROIC 10.75% | **2 of 4** | Neutral |
| **Low Vol** | Vol 61.4% · Beta 1.56 · MaxDD −31.0% | **3 of 4** | Sell |
| **Earnings Revision** | +14.99% (tool) → **invalid, see flag** | n/a | **Unreliable** |

\*Peer set = largest Software-Application comps with available data (CRM, HUBS, WDAY). Note the provider's "sector" list is dominated by mega-cap semis, so I substituted closer business-model comps.

**Peer cross-section (the decisive table):**

| | P/E | EV/EBITDA | P/FCF | ROE | GP/A | Accruals | 12-1 Mom | Vol |
|---|---|---|---|---|---|---|---|---|
| **SHOP** | **176.8** | **109.5** | **108.0** | 9.1 | 0.366 | −0.053 | **+0.8%** | **61.4** |
| CRM | 21.5 | 12.8 | 11.1 | 12.6 | 0.287 | −0.067 | −17.5% | 51.0 |
| WDAY | 64.3 | 37.2 | 16.0 | 8.9 | 0.400 | −0.124 | −5.1% | n/a |
| HUBS | 201.6 | 37.7 | 13.0 | 2.2 | 0.681 | −0.186 | −14.8% | 76.1 |

SHOP pays **7–9x the EV/EBITDA and P/FCF multiple of CRM** for lower ROE and worse accruals. It is the only name in the group whose entire valuation rests on out-year estimates.

**Forward multiple compression (consensus, 10–29 analysts):**
| FY2027 | FY2028 | FY2029 | FY2030 |
|---|---|---|---|
| EPS $2.375 → **70.0x** | $3.184 → **52.2x** | $4.290 → **38.7x** | $4.933 → **33.7x** |
| Rev $19.0B | $23.8B (+25%) | $29.7B (+25%) | $36.3B (+22%) |

Even on FY2029 — three years out — SHOP trades at ~39x. Revenue growth is genuinely ~25%, but the stock discounts that already.

**Quality detail:** ROIC 10.75% (2025) vs 8.48% (2024) vs −13.88% (2023) — improving but barely at/near cost of capital. ROE *fell* from 17.5% → 9.1% as the equity base grew. F-Score component failures: **no dilution (F7=0** — diluted shares 1.305B, persistent SBC), gross-margin improvement (F8=0), ROA improvement (F3=0). Accruals turned negative (−5.3% vs +2.9% in 2024), a genuine positive — cash earnings now exceed accounting earnings.

---

### 2. Price Statistics

| Metric | Provider value | Independent check on raw OHLC |
|---|---|---|
| Alpha (ann., vs SPY) | **+34.2%** | **Not statistically significant** (see below) |
| Beta (vs SPY) | **1.57** | Consistent |
| R² | **0.175** | 82.5% of variance is idiosyncratic |
| Sharpe | **0.874** | ≈ **0.05** on true trailing-12m |
| Sortino | **1.395** | ≈ 0.07 (same issue) |
| Annualised return | 54.23% | **+3.2%** (160.97 → 166.15) |
| Annualised vol | 61.4% | Credible |
| Max drawdown | −30.97% | **−43.4%** (168.45 → 95.40, Jan–May 2026) |

**Alpha is unusable as evidence of skill.** With residual vol ≈ 56% and one year of data, the standard error on annualised alpha is roughly ±56%, giving **t ≈ 0.6**. An R² of 0.175 means the regression explains almost nothing; this alpha is noise, not signal. Do not cite it in the memo.

**Window-integrity break (important):** the provider's −30.97% max drawdown matches *exactly* the 12-Oct-2026 peak (179.22) to 20-Nov-2026 trough (123.72) — a ~6-month window, not the 252 days requested. The 54.23% "annualised return" cannot be reproduced from the price series on any 252-day window ending today. Treat SHOP's risk stats as stale/window-inconsistent and rely on the raw series: **2026 YTD +3.2%, peak-to-trough −43.4%, realised vol ~60%.**

**Momentum term structure — this is the most actionable signal in the file:**
| Window | Return |
|---|---|
| 12-1 (252d ex-last-21) | **+0.83%** |
| 6-month (126d) | **−13.91%** |
| 3-month (63d) | **−12.56%** |

Flat 12-1 momentum is *entirely* an artefact of the Aug–Oct 2026 rally (123 → 179) fully unwinding in Nov. Both shorter windows are sharply negative. **Momentum has rolled over.** The "positive" momentum signal is a lagging read.

**Correlations (252d):** SHOP–SPY 0.416 | SHOP–CRM 0.387 | SHOP–HUBS 0.390 | SHOP–WDAY 0.417. SHOP is only ~0.39 correlated to its software peers, which means **it offers little peer-substitution value and its 0.39 coefficient against peers that mutually correlate 0.68–0.74 is anomalous** — as are the peer betas (CRM 0.383, HUBS 0.278 against a 51–76% vol series). Peer-relative factor ranks above should be read with that caveat.

---

### 3. Composite Quant Signal: **NEUTRAL** (market-weight)

Score ≈ 2.2 / 5. The framework's core test — top-quintile on value, momentum *and* quality simultaneously — fails decisively. SHOP is bottom-quartile on value and low-vol, middle on quality, and its apparent momentum leadership exists only in a 12-1 window that is masking a −12.6% three-month slide.

**What the bulls have:** relative momentum leadership (+0.8% vs peers down 5–18%), improving accruals, ROIC inflecting positive, ~25% revenue growth, and a median analyst target of **$185 (+11.4%)** with a mixed-but-net-positive PT revision pattern through Oct 2026.

**What breaks the thesis:** 109x EV/EBITDA pricing a ~25% grower, and a demonstrated 43% drawdown capacity when growth expectations wobble.

---

### 4. Key Quant Risk Flags

1. **Data-integrity failure in the revision score — DO NOT USE.** The +14.99% "upgrade" compares the **FY2030** EPS estimate ($4.933) against the **FY2029** estimate ($4.290). Those are different fiscal periods, so the figure is just embedded 2-year growth, not a revision. A genuine same-period revision series is unavailable. **Earnings-revision momentum is unmeasured for SHOP** — a material gap given the framework weights it heavily.
2. **Momentum reversal risk — HIGH.** 12-1 flat but 3m −12.6% and 6m −13.9%. Classic distribution pattern; the trailing-year "strength" is a stale read that will decay through the next two quarters.
3. **Valuation/crowding risk — HIGH.** 108x P/FCF and 52x FY2028 EPS leave no room for error. The −43.4% Jan–May 2026 drawdown is direct evidence of how the market repriced this name on a modest growth scare.
4. **Volatility/beta — HIGH.** 61–62% annualised vol, beta 1.57, 82.5% idiosyncratic. Position sizing must reflect a stock that can lose a third of its value in a quarter (it did, twice, in 2026).
5. **Dilution — MODERATE.** Piotroski F7 = 0; diluted share count 1.305B and rising on heavy SBC. ROE compression to 9.1% is partly a denominator effect.
6. **Small-sample / window inconsistency — MODERATE.** All risk statistics (alpha, beta, Sharpe, Sortino, max DD) appear computed over inconsistent windows and one year is too short for a 1.57-beta name. Peer betas of 0.28–0.38 are implausible and undermine the low-vol cross-sectional ranking.
7. **No dividend** (yield n/a) — cash return is not a support mechanism at this multiple.

---

**Bottom line for the memo:** the qualitative story is strong, but on the numbers SHOP is an expensive, high-beta stock whose momentum has already turned and whose only genuinely improving fundamental is accruals quality. Factor composite does not support an overweight. **Neutral / market-weight**, with the recommendation to re-run the revision analysis once a valid same-period estimate history is available — that is the single input most likely to move this rating.
