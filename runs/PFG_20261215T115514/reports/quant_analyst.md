# Quant Analyst

- Symbol: PFG
- Elapsed: 24.5s

---
## PFG — Quantitative Factor Report
**Principal Financial Group | Financial Services / Asset Management + Insurance | Price $94.12 | Mkt cap ~$20.0–21.2B**

> **Peer-set caveat:** the `get_sector_peers` feed returned only Vanguard/Fidelity index funds and ETFs (VTI, VOO, VFINX…) — not usable as comparables. I built a 5-name cross-section from genuine business comparables: **PFG, AMP, BEN, TROW, MET**. All ranks below are within this n=5 group, so "sector rank" = 1 (best) to 5 (worst) on a very small panel — treat as indicative, not statistically robust.

### 1. Factor Scores Table

| Factor | Score | Sector Rank | Signal |
|--------|-------|-------------|--------|
| **Value** | Composite **weak** — low on FCF, expensive on earnings | **4 / 5** | **Negative** |
| **Momentum** | 12-1 = **−4.18%** (3Y +25.6%) | **4 / 5** | **Negative** |
| **Quality** | ROE 9.56%, GP/A 0.021, accruals −0.0098 | **4–5 / 5** | **Negative** (metric-mismatched) |
| **Low Vol** | Vol 27.6%, β 0.662–0.665, MDD −23.8% | **3–4 / 5** | **Neutral** |
| **Earnings Revision** | **+8.15%** (n = 1 analyst) | **3 / 5** | **Mild positive, not significant** |

**Underlying data:**
| Metric | PFG | AMP | BEN | TROW | MET |
|---|---|---|---|---|---|
| P/E | **17.93** | 12.76 | 15.46 | 10.26 | 18.34 |
| P/FCF | **4.79** | 5.47 | 19.23 | 14.36 | 3.23 |
| P/B | **1.71** | n/a | n/a | n/a | n/a |
| ROE % | **9.56** | 54.41 | 7.33 | 17.32 | 11.68 |
| GP/Assets | **0.021** | 0.050 | 0.187 | 0.320 | 0.038 |
| Accruals | **−0.0098** | −0.0249 | +0.0062 | +0.0233 | −0.0198 |
| 12-1 Mom % | **−4.18** | −7.77 | +8.46 | −0.54 | +4.05 |
| Vol % | **27.58** | 24.64 | 31.24 | 24.54 | 24.38 |
| Beta | **0.662** | 0.619 | 1.287 | 0.782 | 0.654 |
| Max DD % | **−23.77** | −18.44 | −16.12 | −21.03 | −14.50 |
| EPS revision % | **+8.15** | +19.28 | +14.21 | +6.74 | +7.26 |

**Value detail:** P/E 17.93 is 4th of 5 — PFG is the second-most expensive on earnings in the group. However it is 2nd cheapest on P/FCF (4.79) and carries the highest indicated dividend yield (3.52%). **EV/EBITDA of −4.97 and EV of −$8.29B are economic artifacts** of insurance float/separate-account accounting and must be discarded as a value input.

**Quality detail:** F-Score **5/9 "Moderate"** (fails ROA improvement, leverage reduction, gross margin improvement, asset-turnover improvement). ROIC has been unstable: **8.66% (2025) vs 12.13% (2024), 4.86% (2023), 41.63% (2022)** — the 2022 figure is inflated by a compressed equity base and is not meaningful. ROE path 46.16% → 5.56% → 13.70% → **9.56%** shows a deteriorating trend. Accruals are consistently negative (−0.0097 to −0.0104 over three years) — genuinely clean cash conversion is the one unambiguous quality positive. **Note:** GP/Assets structurally understates quality for a balance-sheet-heavy insurer; this metric penalizes PFG unfairly but the peer group suffers the same distortion, so the ranking is directionally valid.

### 2. Price Statistics

| Metric | 1Y (252d) | 2Y (504d) |
|---|---|---|
| Annualised return | 18.12% | 17.48% |
| Annualised volatility | 27.82% | 25.56% |
| **Sharpe** | **0.651** | **0.684** |
| **Sortino** | **0.795** | **0.869** |
| Alpha (annualised, vs SPY) | **+8.97%** | **+10.91%** |
| Beta | 0.665 | 0.736 |
| R² vs SPY | **0.157** | **0.167** |
| Max drawdown | **−23.77%** | — |
| 3Y momentum | +25.62% | — |

**Critical significance caveat:** with R² of only 0.157, residual volatility is ~25.5% annualised, so the standard error on the 1Y alpha is ≈25% → **alpha t-stat ≈ 0.35**. On 2Y basis, SE ≈16.5% → **t ≈ 0.66**. Neither is remotely significant. **The +9–11% alpha is statistically indistinguishable from zero** — it cannot be attributed to skill/factor loading with this sample. Beta is also unstable across windows (0.662 / 0.665 / 0.736 / 0.882 in the profile's 5Y figure), so market-sensitivity estimates are unreliable.

### 3. Composite Quant Signal: **NEUTRAL** (weak lean to Sell on momentum+quality)

Four of five factors sit in the bottom half of the peer set. The two apparent positives are both fragile: the revision upgrade rests on **one analyst** covering a 2029 estimate, and the FCF/alpha positives fail either economic-meaning or statistical-significance tests. Nothing here justifies a factor-driven Buy.

### 4. Key Quant Risk Flags

1. **Momentum reversal risk (high).** 3Y momentum +25.6% but 12-1 is −4.18%. The long-run trend is positive while the recent leg has broken down — the classic setup for continued mean-reversion. PFG ranks 4/5 on 12-1.
2. **Estimate-revision signal is not significant.** The +8.15% upgrade is measured on a **2029 forward period with num_analysts = 1** — a single analyst's view, not a consensus. Conflicting evidence: the **price-target revision trend is downward** (Evercore $112→$111, Wells $112→$109, UBS $120→$112, JPM $107→$106, Barclays $92→$86 across Oct 2026). Consensus target ~$110 (mean) / $111.50 (median) vs $94.12 spot, but those notes are stale and the direction of travel is negative. **PT cuts contradicting EPS upgrades is a classic distribution-phase pattern.**
3. **Factor crowding / peer co-movement.** Correlation with **MET = 0.754**, AMP 0.593, BEN 0.505, TROW 0.500. PFG is largely an insurance-beta proxy — it will not diversify an insurance/financials sleeve, and drawdowns will cluster.
4. **Low R² (0.157) = high idiosyncratic risk.** Only 16% of PFG's variance is market-explained; 84% is stock-specific and unhedgeable via index shorts. Any beta-hedged position carries large residual risk.
5. **Worst drawdown in the peer set (−23.77%)** despite a below-peer beta — downside capture is worse than the beta implies. Volatility (27.6%) is ~3pp above peer median. This is a *quality* failure of the low-vol factor, not a pass.
6. **Metric-validity and data-integrity flags.** (a) EV/EBITDA = −4.97 and negative EV are meaningless for an insurer — exclude from any model; (b) market cap reported two ways ($19.99B profile vs $21.24B computed); (c) Sharpe discrepancy across tools (0.469 vs 0.651) reflects differing return-annualisation conventions — I report the return-matched pair (0.651/0.795); (d) no peer P/B available, so the book-value leg of the value factor is unranked.
7. **Earnings-quality trend negative.** ROE 13.70% → 9.56% and ROIC 12.13% → 8.66% YoY, with F-Score stuck at 5/9. Cash conversion is fine (negative accruals), but the return-on-capital glide path is down.

**Bottom line:** a low-beta, cash-generative, 3.5%-yielding insurer trading at a premium multiple to peers with negative 12-1 momentum, mid-pack revisions on a one-analyst sample, and an insignificant alpha. Quant composite = **Neutral**; the factor stack does not support a Buy, and the momentum/PT-cut evidence argues for underweight within a financials book rather than a short.
