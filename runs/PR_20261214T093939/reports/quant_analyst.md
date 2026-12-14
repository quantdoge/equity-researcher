# Quant Analyst

- Symbol: PR
- Elapsed: 23.8s

---
# Quantitative Factor Analysis — Permian Resources Corp. (PR)

**Sector:** Energy · Oil & Gas E&P (Delaware Basin) · Price $19.32 · Mkt cap ~$14.1–16.2B · Div yield 3.31%

Peer reference set (largest Energy names; COP is the closest pure-play E&P comp): COP, XOM, CVX.

---

## 1. Factor Scores Table

| Factor | Score (0–100) | Sector Rank (of 4) | Signal |
|--------|---------------|--------------------|--------|
| **Value** | **85** | **1 / 4 (cheapest)** | **Strong positive** |
| Momentum (12-1) | 15 | 4 / 4 (worst) | Negative |
| Quality | 35 | 3 / 4 | Weak |
| Low Vol | 20 | 4 / 4 (highest vol) | Negative |
| Earnings Revision | 50 | n/a (flat) | Neutral |

**Factor detail:**

- **Value (strong):** P/E 15.1 vs COP 20.2 / XOM 22.8 / CVX 29.9; EV/EBITDA **4.77** vs 6.99 / 10.16 / 9.80; P/B 1.22; P/FCF 25.3 (the one soft spot — 3rd of 4, vs COP 22.2, CVX 22.2). Cheapest on 2 of 3 primary multiples → **top-quintile value**.
- **Momentum (weak):** 12-1 return **-3.76%**; 6-month (126d) **-0.31%**. Only name in the peer group negative over 12 months (COP +2.1%, CVX +2.2%, XOM +3.4%). Price has drifted from the $24–26 zone where recent targets were set down to $19.32.
- **Quality (weak):** Piotroski F-Score **5/9** (moderate); ROE 8.1% (3rd of 4); gross-profit/assets **0.093 — lowest of the four** (Novy-Marx proxy); ROIC **declining** (12.8% → 8.3% → 11.8% → **9.7%** 2022→2025). One bright spot: **accruals ratio -0.149** = strongest earnings-cash quality in the set. Offsets failure flags on dilution (F7=0), gross-margin trend (F8=0), asset turnover (F9=0).
- **Low Vol (negative):** annualised vol **37.1%** vs COP 31.6% — highest of the group; max drawdown 25.8%.
- **Earnings Revision (neutral/flat):** forward revision score 0.0%. **Coverage is very thin** — 1 analyst on FY29/FY30, 3–4 on revenue. Implied EPS trajectory actually *slopes down* post-2027: FY27 $2.59 → FY28 $2.26 → FY29/30 $2.34. Not a reliable revision signal.

---

## 2. Price Statistics

| Metric | Value |
|--------|-------|
| Annualised return (252d) | +7.71% |
| Annualised volatility | 37.06% |
| Alpha (annualised, vs SPY) | +13.33% |
| Beta (vs SPY) | **-0.31** |
| R² (regression) | **0.0188** |
| Sharpe ratio | 0.207 (vol-based approx 0.297) |
| Sortino ratio | 0.273 |
| Max drawdown | -25.75% |

**Statistical caveat (material):** the alpha/beta regression has **R² = 1.9%** — SPY explains essentially none of PR's variance, so the +13.3% "alpha" and -0.31 beta are **not statistically meaningful**. The negative beta is also implausible for an E&P (and COP came back at -0.68 vs SPY), pointing to a benchmark/return-alignment quirk in the feed. The **company profile beta of 0.484** (long-window) is a more defensible market-sensitivity estimate. Treat Sharpe 0.21/Sortino 0.27 as a genuine read (low, risk-adjusted returns are mediocre), but do **not** rely on the regression alpha.

---

## 3. Composite Quant Signal: **NEUTRAL (value-tilted)**

Weighted composite (Value 30%, Quality 25%, Momentum 20%, Revision 15%, Low-Vol 10%) ≈ **47/100**.

The setup is textbook **"cheap but decelerating"**: top-quintile value (EV/EBITDA 4.77) is offset by negative momentum, below-peer quality (lowest gross-profit/assets, declining ROIC) and elevated volatility. That profile is a **value-trap signature** as much as a value opportunity — the discount is partly *earned* by weaker returns on capital and higher leverage/cyclicality. Cross-sectional rigour does **not** support a Buy on factors alone; momentum stabilization (turning positive over 3–6 months) would be the trigger to upgrade.

**Supporting (non-factor) datapoint:** the 8 most recent price targets average **~$29.1** (range $27–34), implying **~+50% upside** from $19.32 — but those were set at $21.8–26.0 and are now stale; the price's fall *below* the target-setting base is itself a caution flag, not confirmation.

---

## 4. Key Quant Risk Flags

1. **Momentum reversal / negative trend** — sole negative 12-1 name in peer group (-3.76%); short- and long-window agree. Highest-weight near-term risk.
2. **Value-trap risk** — cheapness (EV/EBITDA 4.77) co-occurs with the *lowest* gross-profit/assets and a declining ROIC (12.8%→9.7%). Low multiple is not obviously a mispricing.
3. **Factor crowding (indirect)** — Energy E&P is a commodity-beta trade; PR's -0.31 vs SPY and high 37% vol mean it is a **directional oil-price bet**, not a diversifier. Sector-wide value crowding would amplify drawdowns.
4. **Thin analyst coverage / revision signal unreliable** — 1 analyst on out-years; "flat" revision score is an artifact of low sample, not stability. FY27→FY28 EPS implies *downward* drift.
5. **Vol/liquidity** — 37% annualised vol and 25.8% peak-to-trough drawdown; position sizing should reflect low-Sharpe (0.21) / low-Sortino (0.27) profile.
6. **Benchmark regression invalid** — R² 1.9% and negative beta; alpha/beta statistics are unusable as stated (flagged, not used in the composite).

*Data gaps: peer set is dominated by integrated majors (only COP is a clean pure-play E&P comp), so "sector rank" is directionally indicative rather than a true same-industry quintile. Revision momentum unusable given n≈1 coverage.*
