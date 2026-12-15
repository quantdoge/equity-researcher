# Quant Analyst

- Symbol: DDOG
- Elapsed: 42.3s

---
## DDOG — Quantitative Factor Report
**Price used: $115.66** (close 2026-02-20). ⚠️ Note: `calculate_valuation_ratios` returned a **stale price of $176.00**; all multiples below are re-based to the live close (factor of 0.6572).

---

### 1. Factor Scores

| Factor | Score | Sector Rank (of 5 SaaS comps) | Signal |
|---|---|---|---|
| **Value** | GAAP P/E 385.6x · P/B 11.3x · EV/EBITDA 206.9x · P/FCF 42.0x | **4 / 5** | **Negative** |
| **Momentum** | 12-1: **−14.25%** · 6-mo: **−37.2%** | **3 / 5** | **Negative** |
| **Quality** | ROE 2.89% · **ROIC −0.84%** · GP/Assets 0.412 · Accruals −0.142 · F-Score 6/9 | **2 / 5** | Mixed (rel. good, abs. weak) |
| **Low Vol** | Vol 68–75% · Beta 1.44–1.45 · MaxDD ~−46.6% | **5 / 5** | **Strongly Negative** |
| **Earnings Revision** | +15.09% | n/a (see flag) | **Positive, but unreliable** |

**Peer set (high-growth software, hand-selected — the tool's "sector" list is broad-cap tech, not SaaS):**

| Metric | **DDOG** | SNOW | NET | MDB | CRM |
|---|---|---|---|---|---|
| P/FCF | 42.0x | 83.8x | 416.6x | 41.8x | **10.9x** |
| ROE % | 2.89 | −69.2 | −7.0 | −2.4 | **12.6** |
| GP/Assets | 0.412 | 0.344 | 0.268 | **0.470** | 0.287 |
| Accruals | −0.142 | **−0.280** | −0.117 | −0.153 | −0.067 |
| 12-1 Mom % | −14.25 | −18.37 | **+7.49** | −13.07 | −17.48 |

---

### 2. Price Statistics (504-day window vs SPY)

| Metric | Value |
|---|---|
| **Alpha (annualised)** | **+26.16%** — ⚠️ **t ≈ 0.58, NOT significant** |
| Beta | 1.448 (R² **0.0906**) |
| Sharpe | **0.544** |
| Sortino | **0.851** (Sortino/Sharpe 1.56 → positive skew, upside vol > downside) |
| Annualised return | 36.61% |
| Annualised vol | 67.31% (252-d: 74.97%) |
| Max drawdown | **−48.6%** (504-d) / −46.6% from 199.72 peak (2025-11-10) to 106.73 (2026-02-05) |

**The alpha is a statistical artefact.** R² of 0.09 means 91% of DDOG's variance is idiosyncratic; SE(alpha) ≈ 45% annualised, so the +26% point estimate is indistinguishable from zero. Do not pitch this as an alpha story.

**Trend decomposition:** +23% earnings gap 2025-11-06 (155→191 on 21M shares) has **fully round-tripped**; stock is −42% from that peak and −19.5% since 2025-01-02. YTD 2026: −13.5%. Recent 3-month annualised momentum is severely negative.

---

### 3. Composite Quant Signal: **SELL / Underweight**

Four of five factors are negative. The binding constraints:
- **Momentum is negative and accelerating** — the single most reliable short-horizon factor, and DDOG ranks near the bottom on 6-month.
- **Low-vol is bottom quintile** — 68–75% vol with beta 1.45 means no defensive merit; risk-adjusted return quality (Sharpe 0.54) is poor.
- **No value floor** — even the "cheap" P/FCF of 42x offers no downside protection at 67% vol.
- **ROIC is negative (−0.84%)** — GAAP economics are still value-destructive; the FCF story is entirely SBC-adjusted.

**The bull offset (why not Strong Sell):** GP/Assets of 0.412 is genuinely top-tier, accruals of −0.142 indicate high earnings quality, revenue growth is +33.5% (2026E) / +22.5% (2027E), and forward adjusted P/E of **42.1x (2026E) / 36.8x (2027E)** is a meaningful de-rating from the reported 385x GAAP multiple. Upgrade to Neutral if 6-month momentum turns positive and near-year revisions confirm.

---

### 4. Key Quant Risk Flags

1. **⚠️ Revision signal is likely an artifact.** The +15.09% compares the FY2030 estimate ($4.88, 5 analysts) to a prior value of $4.24 — which is the **FY2029** estimate. This is a period roll-forward mismatch, not a true revision. **Do not trade on it.** FY2028 dispersion is also extreme (low 1.56 / high 6.05), indicating very low estimate confidence.
2. **Momentum reversal risk is realized, not potential.** The Nov-2025 earnings pop has fully retraced. Negative momentum in high-beta names tends to persist 3–6 months.
3. **GAAP vs adjusted EPS mismatch.** Reported P/E of 586.67x is on GAAP EPS (~$0.30); consensus $2.02 (2025) is adjusted. Any screen using the reported P/E will mis-rank DDOG by ~2 orders of magnitude. Flagging for the composite model.
4. **Factor crowding:** DDOG is a consensus high-growth SaaS holding alongside SNOW/MDB/NET — all down double digits on 12-1. This is a *crowded, de-rating* factor bucket, not a differentiated position.
5. **Small sample size on cross-sectional ranks** (5 names, hand-selected) — treat sector ranks as directional, not statistically robust. Not investment-grade ranking evidence without a full SaaS universe z-score.
6. **Data staleness:** the valuation-ratio feed returned a price 52% above the live close. All multiples re-based; recommend re-verification before publication.

**Bottom line:** DDOG screens as a high-quality *business* trapped in a low-quality *stock*. Growth and accrual quality are real; momentum, volatility, and capital returns are not. **Underweight. No position until momentum stabilizes.**
