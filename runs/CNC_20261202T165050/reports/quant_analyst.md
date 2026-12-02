# Quant Analyst

- Symbol: CNC
- Elapsed: 72.6s

---
# CNC — Centene Corp. | Quantitative Factor Report
Price $64.54 · Mkt cap $31.95B · Healthcare / Managed Care · Data as of latest available (FY25 = period ended 2025-12-31)

## 1. Factor Scores

| Factor | Score (0–100) | Sector Rank (of 5 managed-care peers) | Signal |
|---|---|---|---|
| Value | 55 | 3 / 5 | Mixed — cheapest on cash flow, uninvestable on earnings |
| Momentum | 60 | 3 / 5 | Positive but **event-driven / fragile** |
| Quality | 32 | 4 / 5 | Negative — FY25 loss year, negative ROIC |
| Low Vol | 20 | 5 / 5 | Strong negative — highest vol of group |
| Earnings Revision | 65 | n/m (peers not measured) | Upgrade, but low-confidence input |

**Underlying values**

| Metric | CNC | CI | ELV | UNH | CVS | CNC rank |
|---|---|---|---|---|---|---|
| P/E | n/m (−4.74) | 12.17 | 15.15 | 27.04 | 59.68 | 5 |
| EV/EBITDA | n/m (−5.75) | 8.13 | 11.20 | 16.30 | 17.73 | 5 |
| P/FCF | **7.33** | 8.55 | 26.59 | 20.25 | 13.51 | **1** |
| P/B | 1.58 (BVPS $40.84) | n/a | n/a | n/a | n/a | 1* |
| ROE % | **−33.27** | 14.23 | 12.86 | 11.85 | 2.35 | 5 |
| Gross profit/assets | 0.311 | 0.165 | 0.419 | 0.268 | 0.218 | 2 |
| Accruals ratio | −0.153 | −0.023 | +0.011 | −0.025 | −0.035 | 1* |
| 12-1 momentum % | +2.79 | +5.93 | +3.21 | +2.05 | −2.17 | 3 |
| Ann. vol % | **48.0** | 27.6 | 34.1 | 31.6 | 33.5 | 5 |
| Beta vs SPY | 0.345 | 0.087 | 0.040 | 0.257 | −0.056 | 5 |
| Max DD % | 29.3 | 15.3 | 16.4 | 23.8 | 27.0 | 5 |

*Best-in-group rank on a metric that is **mechanically flattered**: the FY25 write-down inflated GP/assets and drove accruals deeply negative. Not evidence of quality. Every peer screens "quality signal: low" on this tool, so the factor has little discriminating power in this sector.

**Quality detail:** Piotroski F-Score **5** (moderate), with 4 of 9 components failing — negative ROA (F1), ROA deterioration (F3), higher leverage (F5), negative equity change (F6). ROIC path: +2.89% (FY22) → +6.54% → +6.91% (FY24) → **−19.93% (FY25)**. FY25: revenue $194.8B (+19.4% y/y) but operating income −$7.62B, EBITDA −$5.14B, EPS −$13.62, while operating cash flow stayed **+$5.09B** — confirming a large non-cash charge. Note: reported line items do not foot (GP $23.8B − SG&A $13.3B − D&A $1.3B = +$9.3B vs. reported EBIT −$6.4B), implying ~$15–17B of charges (impairment / premium deficiency reserve) not itemized in the retrieved data.

**Earnings revision detail:** 2030E EPS $10.445 vs. $8.768 three months prior = **+19.1%**. Implied consensus recovery path: FY27E $5.57 → FY28E $6.66 → FY29E $8.77 → FY30E $10.45. Forward P/E: **11.6x FY27E**, **9.7x FY28E**. Credibility caveat: the revised period is FY2030 with only **4 analysts** (vs. 12 on FY2027) — a long-dated estimate is a weak proxy for near-term revision momentum.

## 2. Price Statistics (252-day window, benchmark SPY)

| Statistic | Value |
|---|---|
| Alpha (annualised) | **+58.38%** |
| Beta | **0.346** (R² = **0.0133**) |
| Alpha t-stat (est.) | ≈ **1.2** — **not significant** |
| Ann. volatility | 48.0% |
| Sharpe | **1.351** |
| Sortino | **2.003** |
| Ann. return | 65.26% |
| Max drawdown | 29.3% (tool); realized path −56.9% ($58.59 Mar-25 → $25.21 Jul-25) |

**Beta divergence flag:** profile lists a 5-year beta of 1.079 vs. a realised 252-day beta of 0.346. The regression beta is a regime artifact — 98.7% of CNC's variance is idiosyncratic, so beta is not a usable risk input here.

## 3. Return Path — the single most important observation

12-month total return is **+65.26%**, but 12-1 momentum is only **+2.79%**. Backing out the residual implies roughly **+61 percentage points of the year's return was earned in the final ~21 trading sessions**. The OHLCV path corroborates a single-name, event-dominated tape:
- **2025-07-02:** gapped from $56.65 to $33.78 in one session (−40%) on 93.6M shares — a medical-cost/guidance shock.
- Trough **$25.21** (2025-07-24), −57% from March.
- **$44.88** by 2026-02-27 (+78% off the low), then to the $64.54 reference price (+156% off the low).

This is not trend persistence; it is a re-rating off a collapse. Momentum, Sharpe and Sortino are all measured off that recovery leg and are therefore **path-dependent and non-robust**.

## 4. Composite Quant Signal: **NEUTRAL** (value/revision tilt, low conviction)

Justification: cheap on cash (7.3x P/FCF, ~13.6% FCF yield, 1.6x book) with a credible multi-year EPS recovery curve and a positive revision print — but quality is genuinely broken (negative ROIC, F-score 5, un-itemized multi-billion charges), the volatility/drawdown profile is the worst in its peer group, momentum is one month old, and the headline alpha is statistically indistinguishable from zero. Cheapness here is compensation for unresolved medical-cost and reserve risk, not a free lunch. A quantitative long would require FY26/FY27 estimate revisions to hold *and* realised volatility to compress; neither is yet in the data.

## 5. Key Quant Risk Flags

1. **Momentum reversal risk — severe.** ~61pp of the trailing year's gain arrived in the last month. Short-horizon momentum (1–3m) is at maximum extension while 12-1 momentum is flat; this is the classic reversal setup, not a trend entry.
2. **Quality trap / earnings-quality distortion.** −$6.67B net income alongside +$5.09B operating cash flow is only reconcilable via non-cash charges of roughly $15–17B that the retrieved statements do not break out. Accruals ratio of −0.153 and GP/assets of 0.311 are *artifacts* of that write-down, not quality signals.
3. **Inference risk on alpha.** R² = 0.013 and t ≈ 1.2 on a 1-year sample — the +58% alpha is noise. Sharpe (1.35) and Sortino (2.00) are computed on the same single recovery leg and should not be extrapolated.
4. **Volatility / concentration risk.** 48% realised vol vs. 27.6–34.1% for peers; 29.3% max drawdown in-window and a −57% realised drawdown in the calendar year. A single-day −40% gap is in the recent sample.
5. **Factor crowding — low; single-name event risk — high.** Beta 0.35 and negative-correlation history vs. SPY mean no market-factor crowding, but the entire managed-care group shows betas of −0.06 to 0.26, i.e. sector-wide idiosyncratic regime. Diversification benefit is illusory if the risk factor is "US Medicaid/ACA cost trend."
6. **Liquidity — not a flag.** ~4–15M shares/day at $40–65 ≈ $250–600M notional; exit capacity is adequate.

**Data-integrity caveats (explicit gaps):**
- Peer set for sector ranks is **4 names** (CI, CVS, ELV, UNH) — quintile ranks are coarse and non-parametric; treat rank precision as ±1.
- The profile reference price ($64.54) sits **43.8% above** the last close in the OHLCV pull ($44.88, 2026-02-27); the return/risk series therefore includes a further leg up not visible in the price history. Direction of conclusions is unaffected; exact magnitudes are not auditable.
- Enterprise value ($29.5B) is **below** market cap ($31.9B), implying ~$2.4B net cash — unusual for a managed-care balance sheet and likely a cash-plus-investment-securities definition; EV/EBITDA should not be relied on.
- Peer earnings-revision scores and peer P/B were not retrieved (budget); those ranks are marked n/m rather than estimated.
- FY2025 consensus for FY2026 EPS was not available from the estimate feed (series begins FY2027), so the nearest forward multiple is FY27E, 15 months out.
