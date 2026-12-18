# Quant Analyst

- Symbol: CMG
- Elapsed: 59.7s

---
## CMG — Chipotle Mexican Grill, Inc.
Consumer Cyclical / Restaurants · Market cap ≈ $48.4B · Price $36.02 · FY2025 (period end 2025-12-31)

### 1. Factor Scores Table

| Factor | Score (0–100) | Sector Rank (of 5 restaurant peers)* | Signal |
|---|---|---|---|
| **Value** | 45 | 3 / 5 | Neutral — P/E 31.6 vs peer median 30.1; EV/EBITDA 22.1 (3rd cheapest of 5); P/FCF 33.4 (4th of 5); P/B 17.1 (structurally high, asset-light) |
| **Momentum** | 25 | 4 / 5 | **Negative** — 12-1 momentum +0.47% vs MCD +7.6%, YUM +10.7%, SBUX +5.9%, CAVA −5.1% |
| **Quality** | 90 | **1 / 5** | **Strong positive** — ROE 54.3%, ROIC 24.5%, GP/assets 0.336, accruals −0.064, Piotroski 6/9 |
| **Low Vol** | 35 | 4 / 5 | Mixed / weak — realised vol 43.7% (2nd highest of 5) but regression beta only 0.32 vs SPY |
| **Earnings Revision** | 10 | **5 / 5** | **Negative** — −6.17% revision vs peers all positive (MCD +7.6%, YUM +16.7%, SBUX +11.2%) |

\*Peer set = MCD, YUM, SBUX, CAVA + CMG (Restaurants). **n = 5 — ranks are illustrative, not statistically robust.** Sector-level (Consumer Cyclical, ~200 names) percentile ranks were not computable; the raw-factor tool returns values, not cross-sectional z-scores.

**Quality detail (the standout):** ROIC has compounded upward four straight years — 19.02% (2022) → 21.90% (2023) → 23.38% (2024) → 24.48% (2025). ROE 54.3% and accruals ratio persistently negative (−0.061 to −0.069) mean cash earnings exceed book earnings every year. Peer ROEs are negative (MCD −478%, YUM −21.3%, SBUX −33.0%) purely from buyback-driven negative equity — CMG's is genuinely earned. Piotroski weakness is in leverage (F5=0) and share-count/equity change (F6=0), not profitability (all 4 profitability points scored).

### 2. Price Statistics (252-day window, 0% risk-free)

| Metric | Value |
|---|---|
| Alpha (annualised, vs SPY) | **+13.58%** |
| Beta (OLS vs SPY) | **0.32** (company-reported beta: 0.918) |
| R² vs SPY | **0.0153** |
| Annualised return | +19.69% |
| Annualised volatility | 43.71% |
| **Sharpe** | **0.452** (vol-tool variant: 0.399) |
| **Sortino** | **0.728** → implied downside dev. ≈ 27.1% |
| Max drawdown | **−28.56%** |

**Alpha is not statistically significant.** With R² = 0.015 and 43.7% vol, the standard error on annualised alpha is ≈ 43.7% × √(1/252) ≈ 16.8%. t-stat ≈ 13.58/16.8 ≈ **0.8** — indistinguishable from zero. Beta of 0.32 explains 1.5% of CMG's variance; effectively **the stock is idiosyncratic, not a market proxy**, so the "low beta" in the Low-Vol score is an artifact, not a risk-reduction property.

**Correlation matrix (252d):** CAVA 0.52, YUM 0.46, SBUX 0.37, MCD 0.32, SPY **0.12**. Low co-movement with both market and direct peers.

### 3. Composite Quant Signal: **NEUTRAL** (composite ≈ 49/100)
Weighting: Quality 30%, Value 25%, Momentum 25%, Low-Vol 10%, Revision 10%
→ 27.0 + 11.3 + 6.3 + 3.5 + 1.0 = **49.0**

Top-quintile quality and mid-pack value are offset by bottom-quintile momentum and the only negative estimate revision in the peer group. A quality-at-a-reasonable-price candidate — **not yet a Buy, because both price trend and estimate direction point the wrong way.** The trigger to upgrade: two consecutive quarters of positive revision momentum.

### 4. Key Quant Risk Flags

- **⚠️ Data integrity — return metrics do not reconcile.** Momentum (+0.47% 12-1) and annualised return (+19.69%, Sharpe 0.452) are inconsistent with a name that fell ~35–46% during 2025 and gapped down 18.2% in one session. Price history confirms close $39.76 (2025-10-29) → $32.53 (2025-10-30) on 110M shares (vs ~13M average). Treat headline Sharpe/return as **window-offset artifacts**; the drawdown and momentum figures are the more trustworthy ones. Reported beta (0.918) vs computed beta (0.318) is a second inconsistency.
- **⚠️ Earnings-revision signal is fragile.** The revision compares forward period **2030-12-31** (EPS 1.65, **only 4 analysts**) against prior 1.75851 — which is exactly the 2029 figure. This is a far-dated, thin-coverage, likely period-mismatched comparison, not a true 3-month same-period revision. **Directionally** it still matters that CMG is the sole downgrade among peers, but the −6.17% magnitude lacks statistical significance.
- **Momentum reversal risk — two-sided.** Down-trend is intact over 12 months, but the last month rallied +21% off the Nov 6 low ($30.56 → $37.00). That is short-term reversal pressure on a still-negative intermediate trend; the 4/5 momentum rank could flip fast.
- **High realised volatility / event risk.** 43.7% annualised vol, −28.6% max drawdown, and a demonstrated one-day −18% earnings-gap. Position sizing should reflect fat left-tail, not the low OLS beta.
- **Analyst target dispersion is wide.** $32 (Guggenheim) to $50 (BMO), clustered ~$41–43, vs ~$36 spot → ~+15% median implied upside, but ~$36 JPM target implies the downside case is live post-guidance-cut.
- **Liquidity: no flag.** $48B cap, 10–45M shares/day. Ample.

**Not verified (budget):** full 12-month price series for independent return recomputation, P/B for peers, and forward-quarter (2026/2027) consensus trend — my ranking of Value and Low-Vol therefore rests on raw multiples only.
