# Quant Analyst

- Symbol: PCG
- Elapsed: 30.7s

---
# PCG (PG&E Corporation) — Quantitative Factor & Risk Report
**Price $14.43 | Sector: Utilities / Regulated Electric | Est. market cap ~$31.8–38.7bn (source discrepancy, see flags) | EV ~$92.4bn**

---

## 1. Factor Scores Table

Peer set used for ranking (n=7, large-cap US regulated/diversified electric): PCG, SO, DUK, AEP, XEL, EXC, ETR.

| Factor | Score | Sector Rank | Signal |
|---|---|---|---|
| **Value** | P/E 12.23x, P/B 0.97x, EV/EBITDA 8.85x | **1 / 7** | **Strong positive** — cheapest in peer set on every clean multiple |
| **Momentum (12-1)** | **−4.68%** | **7 / 7** | **Negative** — only peer with negative 12-1 return |
| **Quality** | ROE 8.24%, GP/Assets 0.0345, Accruals −4.25%, ROIC 5.19% | **7 / 7** | **Negative** — lowest ROE and lowest GP/Assets in set; accruals rank 2/7 (offsetting) |
| **Low Volatility** | Vol 37.59% ann., beta 0.199, max DD −35.68% | **7 / 7** | **Strong negative** — volatility ~2x peer median (19.2%) |
| **Earnings Revision** | +9.77% (2030 EPS $2.327 vs $2.120 prior) | 1 / 7 | Positive but **LOW CONFIDENCE — n=2 analysts, 5-yr-out horizon** |

### Cross-sectional detail (raw, for audit)

| Metric | PCG | SO | DUK | AEP | XEL | EXC | ETR | PCG rank |
|---|---|---|---|---|---|---|---|---|
| P/E | **12.23** | 23.57 | 20.07 | 18.44 | 22.51 | 15.79 | 25.69 | **1** |
| EV/EBITDA | **8.85** | 12.20 | 12.06 | 12.39 | 12.88 | 10.28 | 12.74 | **1** |
| ROE % | 8.24 | 11.17 | 9.37 | 11.11 | 8.55 | 9.61 | 10.29 | 7 |
| GP/Assets | 0.0345 | 0.0566 | 0.0843 | 0.0591 | 0.0851 | 0.0581 | 0.0539 | 7 |
| Accruals ratio | −0.0425 | −0.0351 | −0.0377 | −0.0287 | −0.0254 | −0.0299 | −0.0470 | 2 |
| Ann. vol % | **37.59** | 17.69 | 17.28 | 19.21 | 20.20 | 19.52 | 21.86 | 7 |
| Beta (vs SPY) | 0.199 | −0.120 | −0.197 | 0.107 | 0.118 | −0.113 | 0.265 | mid |
| 12-1 momentum % | **−4.68** | 5.43 | 7.29 | 4.37 | 7.76 | 4.85 | 3.75 | 7 |

**Value is genuinely differentiated:** PCG trades at a 43% P/E discount to the peer median (20.07x) and a 30% EV/EBITDA discount (12.20x). P/B of 0.97 is sub-book. Note P/FCF (−10.35) is not a usable signal — 5 of 7 peers also report negative P/FCF due to capex supercycle; EV/EBITDA is the correct lens here.

**Quality is not:** ROIC has improved (3.50% → 4.82% → 5.02% → **5.19%** over 2022–2025) but remains below any reasonable regulated-utility cost of capital (~7–8%); ROE of 8.24% sits below typical authorized ROE. Piotroski **F-Score 6/9 (Moderate)** — loses points on dilution (F7), flat gross margin (F8), flat asset turnover (F9). The negative accruals ratio (−4.25%) is high-quality *earnings* (OCF $8.72bn vs NI $2.70bn), so reported earnings are clean — this is the one bright spot.

**Earnings revision — treat with scepticism:** the +9.77% revision is measured on the **FY2030** consensus, supported by only **2 analysts** (vs 12 on FY2025). The near-term curve is smooth and unremarkable (FY25 $1.50 → FY26 $1.65 → FY27 $1.80). Meanwhile sell-side price targets moved *down* broadly through the period (Goldman $23→$20, Barclays $23→$18→$17, Truist and Mizuho downgraded to Hold/Neutral, UBS downgraded). This is a **long-horizon upgrade signal contradicted by near-term downgrade flow** — I weight it at roughly half face value.

---

## 2. Price Statistics (252-day window, vs SPY)

| Statistic | Value | Assessment |
|---|---|---|
| Annualised return | **−22.01%** | Severe underperformance |
| Annualised volatility | **38.20%** | ~2x utility peer median; equity-like risk in a bond-like sector |
| **Sharpe ratio** | **−0.576** | Negative absolute and relative risk-adjusted return |
| **Sortino ratio** | **−0.589** | Sortino < Sharpe → downside deviation exceeds total vol; losses are *downside-concentrated*, not symmetric |
| **Alpha (annualised)** | **−22.38%** | Large negative, but see reliability caveat |
| **Beta** | **0.20** | Very low market sensitivity |
| R-squared | **0.0076** | **Market factor explains 0.8% of variance — alpha estimate is statistically unreliable** |
| Max drawdown | **−35.68%** | ~2.4x the worst peer drawdown (DUK −13.68%) |

**Critical statistical caveat:** with R² = 0.0076 and n ≈ 252, the standard error on the −22.4% alpha is enormous — the 95% confidence interval easily spans ±60pp. The alpha is *directionally* meaningful but the point estimate should not be quoted as a precise figure. Practically, this regression says PCG's returns are **essentially decoupled from the market**; ~99% of return variance is idiosyncratic (regulatory/wildfire/litigation binary events), not factor-driven. Beta of 0.20 confirms PCG does not function as a utility proxy — it behaves like a distressed single-name credit substitute.

**Correlation structure (1-yr daily):**
- PCG vs SPY: **0.087** (near-zero market linkage)
- PCG vs peers: XEL 0.442, AEP 0.359, DUK 0.354, SO 0.348 — **peers correlate 0.73–0.88 with each other**
- **Implication:** PCG is a structural diversifier *and* an outlier. It carries almost none of the sector's common factor, so it cannot be hedged by shorting peers (hedge ratio too weak) and it will not participate in a utility-sector re-rating.

---

## 3. Composite Quant Signal

**WEIGHTING:** Value 25% | Momentum 25% | Quality 20% | Low Vol 15% | Revisions 15%

| Factor | Percentile within peers | Weighted contribution |
|---|---|---|
| Value | 100 (rank 1/7) | 25.0 |
| Momentum | 0 (rank 7/7) | 0.0 |
| Quality | 29 (composite) | 5.8 |
| Low Volatility | 0 (rank 7/7) | 0.0 |
| Earnings Revision | 60 (haircut from 85 for n=2 / 2030 horizon) | 9.0 |
| **Composite** | | **39.8 / 100** |

### ➡️ COMPOSITE QUANT SIGNAL: **NEUTRAL** (negative tilt)

Deep value is real and is the *only* factor working. But four of five factors rank last in the peer set, risk-adjusted performance is negative on both Sharpe and Sortino, and the single positive non-value signal is built on a 2-analyst estimate five years out. This is a value trap profile until momentum inflects — the classic pattern of a cheap stock that stays cheap because the discount is compensation for a genuine tail risk, not a mispricing.

**What would change the call:** 12-1 momentum turning positive (the single most informative trigger here), or realized vol compressing toward the 20–22% peer band, which would signal the idiosyncratic risk premium is decaying. Departure from Neutral to Buy requires momentum ≥ +3% with vol < 25%.

---

## 4. Key Quant Risk Flags

1. **⚠️ MOMENTUM REVERSAL / CONFIRMATION RISK (highest conviction flag).** PCG is −4.68% on 12-1 while every peer is +3.75% to +7.76%. The value spread has widened *for a year* without mean-reverting. Persisting negative momentum in a deep-value name is the textbook value-trap signature; base rates favour continued underperformance over 3–6 months.

2. **⚠️ VOLATILITY REGIME MISMATCH — 38% vs 17–22% peers.** This is a 2-sigma outlier for a regulated utility. Max DD −35.68% vs peer worst −18.53%. Any vol-targeted or risk-parity sizing will force PCG to a fraction of its fundamental weight, creating structural, non-fundamental selling pressure.

3. **⚠️ NEAR-ZERO MARKET BETA / LOW R² = BINARY-OUTCOME RISK.** Beta 0.20, correlation to SPY 0.087. Returns are ~99% idiosyncratic — i.e., driven by discrete regulatory/litigation events. This is not diversifiable-in-the-normal-sense risk; it is jump risk. No factor-based model can price it, and standard mean-variance optimization will *understate* PCG's true risk because variance metrics under-sample tail events.

4. **⚠️ ESTIMATE-REVISION SIGNAL IS STATISTICALLY UNUSABLE AS STATED.** +9.77% computed on the FY2030 consensus with **n=2 analysts** — below any reasonable significance threshold. Directionally corroborated by FY2027–2028 upward drift, but directly contradicted by the *near-term* downgrade/price-target-cut flow (Goldman $23→$20, Barclays $23→$17, Truist→Hold, Mizuho→Neutral, UBS→downgrade on wildfire reform risk). Near-term revision momentum — the part that actually predicts — is **negative**, not positive.

5. **⚠️ NEGATIVE FREE CASH FLOW / CAPITAL STRUCTURE LEVERAGE.** P/FCF −10.35. EV $92.4bn vs market cap ~$31.8bn implies ~$60bn of net debt/other claims — EV/market cap ~2.9x. This is a levered regulated balance sheet where equity is the thin residual tranche; small changes in allowed ROE or wildfire liabilities swing equity value violently (which is exactly what the 38% vol and −35.7% drawdown are telling you). Note the reported market cap discrepancy ($38.7bn profile vs $31.8bn derived from 2.202bn diluted shares × $14.43) — a ~$7bn gap I could not reconcile; treat market-cap-based ratios as approximate.

6. **LOW LIQUIDITY/LIQUIDITY-CONCENTRATION — not applicable.** Large-cap ($31bn+), ample liquidity. This flag is absent, which is worth stating: the drawdown was not a liquidity artifact.

7. **FACTOR CROWDING — low.** PCG is *under*-owned by factor models (it fails 4 of 5 screens), so there is no crowding risk on the long side. The corollary risk is that quant-driven flows will keep it structurally underweight regardless of fundamentals.

8. **⚠️ DATA LIMITATIONS.** (a) Value factor's P/FCF component is unusable for this entire peer group — composite value score rests on P/E, P/B, EV/EBITDA only. (b) The peer set is n=7, so "1/7" ranks are coarse (each step ≈14pp of percentile) and sector ranks should be read as ordinal, not continuous. (c) Alpha's R² of 0.0076 renders the alpha point estimate ±60pp at 95% confidence. (d) Analyst rating distribution could not be retrieved (price-target feed returns null ratings); downgrade direction was inferred from headline text only.

---

**Bottom line:** Genuine deep-value positioning (cheapest multiples in a 7-name large-cap utility set, sub-book P/B, clean cash-backed earnings) that is completely unconfirmed by price action, quality, or risk-adjusted performance. Composite 39.8/100 → **NEUTRAL, negative tilt.** Probability-weighted, this is a value trap until momentum or volatility stabilizes; the quant evidence does not support initiating a long on valuation alone.
