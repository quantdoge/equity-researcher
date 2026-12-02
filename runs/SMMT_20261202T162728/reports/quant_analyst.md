# Quant Analyst

- Symbol: SMMT
- Elapsed: 64.4s

---
## SMMT — Quantitative Factor Report (Summit Therapeutics)

**Data caveats up front (material):** (1) Price feed's last bar is **2025-12-31, $17.49**; company profile quote is **$26.42** (implied mkt cap $21.13B, ~800M shares). Multiples below use the profile price. (2) The profile description (ridinilazole/CDI) is **stale** relative to the current pipeline. (3) `rank_universe_by_factor` returned only **25 symbols** (mega-caps/ETFs) — SMMT is not in it, so **true cross-sectional/sector percentile ranks cannot be computed**. Ranks below are absolute 0–100 scores I assign, labelled as such.

---

### 1. Factor Scores Table

| Factor | Score (0–100) | Sector Rank | Signal |
|---|---|---|---|
| Value | **1** | N/A (N/M) | **Strong negative** — P/E −18.2, EV/EBITDA −17.5, P/FCF −60.7, ROE −163.9%. Degenerate for pre-revenue biotech |
| Momentum | **55** | N/A | **Neutral / fading positive** — 12‑1 = **+24.12%**, but 6m **−17.8%**, 3m **−15.3%**, −52% from Apr‑25 peak |
| Quality | **5** | N/A | **Strong negative** — ROIC −161.0%, ROA −143.7%, GP/assets 0.00, **F‑Score 2/9 (Weak)** |
| Low Vol | **2** | N/A | **Strong negative** — vol **134.3%**, β **2.07**, max DD **62.3%** |
| Earnings Revision | **65** (low confidence) | N/A | **Positive** — but tool's +1,795.9% is an **artifact** (see below) |

**Earnings-revision artifact (must flag):** the tool compared the **FY2030** consensus ($1.44167) against the **FY2029** consensus ($0.076043) — different periods, not a 3-month revision. The genuine consensus path is a steep J‑curve:

| FY | 2025 | 2026 | 2027 | 2028 | 2029 | 2030 |
|---|---|---|---|---|---|---|
| EPS est | −1.11 | −1.07 | −1.03 | −0.68 | +0.08 | +1.44 |
| Revenue est | $42.8M | $2.2M | $41.1M | $515M | $1,689M | $3,838M |
| Analysts | 7 | 8 | 8 | 7 | 2 | 4 |

Direction of travel is up (profits modelled from ~2029), but the +2029/+2030 cells are thin (2–4 analysts) with implausibly tight low/high spreads — **low information content**. FY2025 actual EPS **−1.44** vs **−1.11** estimate = ~29% bottom-line miss.

---

### 2. Price Statistics

| Metric | Value | Note |
|---|---|---|
| Alpha (ann., vs SPY) | **+107.4%** | **NOT significant**, t ≈ 0.8 (p ≈ 0.4) |
| Beta (vs SPY) | **2.069** | R² = **0.0609** → only 6% of variance explained; unreliable |
| Beta (profile, 5y monthly) | **−1.243** | Conflicts with regression — treat β as unstable |
| Volatility (252d) | **134.3%** | 504d: 109.9% |
| Volatility (504d) | 109.9% |  |
| Sharpe (1y) | **0.994** | 0% rf |
| Sharpe (2y) | **0.588** | Ann. return 64.6% |
| Sortino (2y) | **1.122** | Sortino > Sharpe → positive return skew; tail risk is two-sided |
| Max drawdown | **62.28%** | Observed 2025 peak→trough: $36.70 → $16.19 = **−55.9%** |
| Liquidity | ~$35–100M/day | Adequate; event days 12–48M shares |

**Alpha interpretation:** with residual vol of ~130% and R² of 6%, the standard error on annualised alpha (~1.3× the point estimate) swamps it. The +107% "alpha" is **not statistically distinguishable from zero** on a 1-year window — it is a single-stock idiosyncratic return, not a risk-adjusted skill signal.

---

### 3. Composite Quant Signal: **NEUTRAL (speculative; not a factor trade)**

Applying standard factor weights mechanically would yield **Sell** (worst-decile value, quality, and vol). I override to **Neutral** for one reason: **the factor framework has near-zero explanatory power on a pre-revenue, single-asset clinical-stage biotech.** Value, quality and low-vol are structurally undefined (negative denominators, zero revenue, zero gross profit). The only genuinely informative quant outputs here are momentum decay and the analyst-target drift.

**Analyst drift (the one strong positive):** 10 recent targets, median **$30**, mean $28.99, range **$11.90–$41.00** (CV ~35%). Ratings skew 8 Buy/Outperform vs 2 Neutral. Upward target revisions: Jefferies $15→$30, Barclays $18→$20, Wolfe upgraded to Outperform at $37. Median implies **+13.5%** vs $26.42.

**Valuation anchor (the quant case against):** EV ≈ **$20.9B** (mkt cap $21.13B less $0.20B net cash) against **$3.84B of 2030E revenue** = **5.4x 2030E sales / 13.0x 2030E EBITDA**. Discounting 2030E EBITDA ($1.61B) at 10% gives a PV of ~**$1.0B vs a $20.9B EV** — i.e. essentially **100% of enterprise value rests on post-2030 terminal growth**. Zero margin of safety in consensus numbers.

---

### 4. Key Quant Risk Flags

1. **Momentum reversal risk — HIGH.** 12‑1 (+24.1%) is positive, but 3m and 6m returns are both negative and the stock is −52% from its Apr‑25 peak. Classic decaying-momentum signature; screen-based momentum buyers are on stale signals.
2. **Volatility/tail risk — HIGH.** 134% annualised vol, β 2.07, and repeated single-day gaps (‑26% on 2025‑05‑30, ‑25% on 2025‑09‑08). Position sizing at 1/10 of a normal-weight name is implied by vol alone.
3. **Dilution / cash runway.** Cash $713.4M, no debt, current ratio 9.9x — but FY25 FCF burn **−$323.6M** → **~2.2 years runway**. Shares 713.9M → 747.7M YoY (+4.7%), and **$732.4M of stock-based comp = 68% of the $1,080M net loss**. Further equity issuance is close to a base case, not a risk.
4. **Earnings-quality distortion.** Accruals ratio **−1.007** and F‑Score F4 "pass" are **artifacts** of SBC add-back to operating cash flow; accruals logic inverts for SBC-heavy loss-makers. Do not read this as clean accounting.
5. **Factor crowding / correlation.** R² vs SPY of 0.06 means near-zero factor commonality — this cannot be hedged with index shorts or diversified within a factor sleeve. **No cross-sectional z-scores available** (universe tool returned 25 mega-caps only); sector peers returned are $200B+ pharma, economically non-comparable.
6. **Estimate reliability.** 2029/2030 consensus rests on 2–4 analysts with implausibly narrow dispersion; FY2025 already missed by ~29%. Revision signal is directionally positive but **statistically fragile**.

**Bottom line:** every classic factor says avoid; the only support is analyst target drift, which is a catalyst bet rather than a factor edge. **Neutral — event-driven only, sized for 134% vol.**
