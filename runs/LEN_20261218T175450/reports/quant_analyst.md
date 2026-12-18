# Quant Analyst

- Symbol: LEN
- Elapsed: 30.2s

---
## LEN — Quantitative Factor Report
*Lennar Corp. | Consumer Cyclical – Residential Construction | Price $63.96 | Mkt cap ~$15.3B*
*Note on as-of dating: latest reported annual period is FY2026 (11/30/26); latest analyst action 10/22/26. Peer set = DHI, PHM, NVR, TOL, KBH (n=5, small-sample).*

### 1. Factor Scores

| Factor | Score (0–100) | Sector Rank (of 6) | Signal |
|---|---|---|---|
| Value | 22 | 5 | Negative — cheap on book only |
| Momentum | 45 | 4 | Neutral — but deteriorating fast |
| Quality | 10 | 6 | Strong Negative |
| Low Vol | 28 | 5 | Negative |
| Earnings Revision | 15 | 6 | Strong Negative |

**Value — the key divergence.** LEN is simultaneously the *cheapest* and *most expensive* name in the group:
- P/B **0.71x** — tied with KBH for lowest in peer set (DHI 1.58, PHM 1.75, TOL 1.43, NVR 3.93)
- P/E **18.43** — highest in peer set (KBH 6.47, PHM 10.26, TOL 10.90, NVR 11.34, DHI 12.97)
- EV/EBITDA **16.41** — highest, ~2x the peer median (~7.95)
- P/FCF **543.8** — not economically meaningful (FCF near zero; see caveats)
- Dividend yield **3.13%** — highest in group (KBH 2.51, DHI 1.41)

Multiple-based cheapness is an artifact of a collapsed earnings denominator, not price. The book-value discount is the only genuine value support, and book value is itself at risk from land impairments. This is the textbook value-trap signature: P/B low while P/E and EV/EBITDA expand.

**Momentum.** 12-1 momentum **+3.27%** (peers: TOL +7.66, DHI +5.57, PHM +5.48, KBH −3.77, NVR −9.76). Positive and mid-pack — but **stale by construction**. Trailing 12-month return is **−29.9%** vs +3.3% 12-1, implying roughly **−30% realized in the last 21 trading days** (price $84.45 on 10/22 → $63.96). The crash sits entirely in the excluded window; the momentum score will roll sharply negative over the next month. Treat as a *pending* negative, not a neutral.

**Quality — worst in group on every primary measure.**
| Metric | LEN | Peer range |
|---|---|---|
| ROE | 3.86% | 10.99–34.67% |
| Gross profit/assets | 13.62% | 17.11–40.47% |
| Accruals ratio | 1.84% | −1.74% to 7.85% (2nd best) |

ROIC trajectory is the most damaging data point: **17.08% (FY23) → 14.94% (FY24) → 9.67% (FY25) → 4.71% (FY26)**. ROIC at 4.7% is plausibly below WACC — capital destruction at the margin. ROE fell 14.75% → 3.86% in three years. Piotroski F-score **5/9** (moderate), with the failures concentrated exactly where it hurts: no ROA improvement, **accruals quality = 0**, no gross-margin improvement, no asset-turnover improvement.

**Earnings Revision — flagging a data artifact.** The tool reports **+32.38%** (upgrade), but this compares FY**2029** consensus ($6.13) against a prior snapshot of $4.63 that matches the *current FY2028* figure — a period-mismatch, not a real upgrade. FY2029 has only **2 analysts** (range $2.40–$9.86), statistically unusable. The true revision signal is unambiguously negative:
- 10 price targets in the last 12 months, **9 of them cuts**; median target $137 (12/25) → $73 (10/26), a ~47% reduction
- Morgan Stanley *initiated Underweight* 10/1/26; UBS downgraded to Neutral 1/6/26
- FY2027 consensus EPS $3.50 vs FY2026 actual $3.47 — the Street models **zero recovery** through 2027

I override the tool output: **revisions are strongly negative.**

### 2. Price Statistics (504d, vs SPY, rf = 0%)

| Metric | 504-day | 252-day |
|---|---|---|
| Annualised alpha | **−37.72%** | — |
| Beta | 0.574 | 0.583 |
| R² | **0.044** | — |
| Annualised return | −29.87% | — |
| Annualised vol | 39.70% | 41.58% |
| Sharpe | −0.752 | −1.012 |
| Sortino | **−1.282** | — |
| Max drawdown | **−53.88%** | −32.91% |

**Critical statistical caveat: the alpha is not significant.** R² of 0.044 means the market explains under 5% of LEN's variance — 95% is idiosyncratic. With residual vol ~38.8% over 2 years, the standard error on annualised alpha is ≈27%, so −37.7% is only ~1.4 standard errors from zero. Do not present "−37.7% alpha" as a proven skill/failure estimate; it is a point estimate with enormous uncertainty. Also note **beta is unstable across methodologies**: 0.57 (2yr daily, here) vs **1.38** (5yr, company profile). The daily beta is depressed by the crash being non-market-driven.

Sortino (−1.282) is far worse than Sharpe (−0.752), meaning downside deviation dominates — losses are large and clustered, not symmetric. That is the signature of an event-driven de-rating rather than ordinary beta exposure.

### 3. Composite Quant Signal: **SELL** (composite 22/100)

Weights: Quality 25%, Revision 25%, Value 20%, Momentum 20%, Low Vol 10% → 0.25(10) + 0.25(15) + 0.20(22) + 0.20(45) + 0.10(28) = **22.5**.

LEN is a bottom-quintile name on four of five factors. The single offsetting factor — P/B at 0.71x — is the weakest possible form of value support when ROIC has fallen to 4.7% and book value faces impairment risk on land inventory. Not a *Strong Sell* only because: the 3.13% dividend yield is real and covered by positive net income, beta is genuinely low (0.57), and a −54% drawdown already discounts substantial deterioration. But there is no factor confirmation to buy the dip.

### 4. Key Quant Risk Flags

1. **Value trap (highest conviction).** P/B 0.71 with ROIC 4.7% and ROE 3.86%. Cheap assets + collapsing returns = earnings base still finding a floor. FY2026 net income $832M vs $3.93B two years prior (−79%).
2. **Pending momentum reversal.** The +3.27% 12-1 reading is propped up by the exclusion window. The ~−30% crash of the last month will enter the calculation and flip this factor negative — expect mechanical selling pressure from momentum-based strategies.
3. **Earnings-revision artifact risk.** Systems reading the raw +32.4% upgrade score will misclassify LEN as an upward-revision name. The underlying analyst flow (9 of 10 targets cut, an Underweight initiation) is the opposite.
4. **Factor crowding in homebuilders.** Peers cluster tightly on low-beta (0.49–0.96) and elevated vol (32–43%); LEN is not idiosyncratically cheap within the group. Sector-wide land/impairment risk means the P/B discount is partly a sector-wide discount.
5. **Drawdown asymmetry.** Sortino/Sharpe ratio of 1.70 indicates heavily left-skewed returns; −53.9% peak-to-trough in 2 years. Position sizing should assume fat left tails.

**Data caveats (honest gaps):**
- **P/FCF 543.8 is unusable** — FY2026 free cash flow is near zero on this dataset; P/FCF should be treated as N/A (TOL's is also null).
- **FY2026 operating cash flow reported as 0.0**, which makes the 1.84% accruals ratio internally inconsistent (accruals formula requires OCF). Quality conclusions rest primarily on ROE/ROIC/GP-assets, which are intact.
- **FY2025 gross margin (9.9%) appears anomalous** vs 15.0% (FY26) and 15.5% (FY24) — likely a cost-of-revenue classification artifact; F-score's gross-margin-improvement point may be spurious.
- **Earnings revision: n=2 analysts for FY2029.** No statistically valid revision series available for the near periods — I substituted the price-target trajectory.
- **Peer sample n=5.** Sector ranks are ordinal out of six names, not quintiles of a broad cross-section; a true quintile rank requires a wider homebuilder universe (e.g., GRBK, MTH, TMHC, CCS, BZH).
- Alpha/beta R² = 0.044 renders both estimates statistically fragile — flag if they are cited as precise.
