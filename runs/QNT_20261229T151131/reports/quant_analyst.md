# Quant Analyst

- Symbol: QNT
- Elapsed: 44.7s

---
## QNT (Quantinuum Inc. Class A) — Quantitative Factor Report

**Critical context first:** QNT IPO'd **2026-06-04** at $60.00. There are only **145 trading days** of price history (through 2026-12-29), not the 252 the tools assume. Every "annualised" statistic below is computed on a **truncated ~7-month window** and is therefore not a 12-month figure. Treat all of it as provisional.

---

### 1. Factor Scores Table

Peer group = the four listed pure-play quantum names (QNT, IONQ, RGTI, QBTS). Rank 1 = best of 4. *The FMP "Technology" sector list returns AAPL/MSFT/NVDA — mega-caps with no economic resemblance to a pre-revenue quantum hardware firm. I substituted the quantum peer set; a true sector quintile rank is not computable.*

| Factor | Score | Peer Rank | Signal |
|---|---|---|---|
| **Value** | 8 / 100 | 4 of 4 | **Strong Negative** |
| **Momentum** | 22 / 100 | 1 of 4 | Negative |
| **Quality** | 25 / 100 | 2 of 4 | Negative |
| **Low Vol** | 15 / 100 | 4 of 4 (vol) / 1 of 4 (beta) | Negative |
| **Earnings Revision** | 20 / 100 | n/a | Negative |

**Value (8/100).** No earnings, so P/E (−28.2), EV/EBITDA (−2.33) and P/FCF are uninterpretable. The only usable metric is book and sales:
- **EV/Sales ≈ 445x** on FY25 revenue of $30.9M (430x on FY26E $32.0M; 199x on FY27E $69.0M)
- **P/FCF ≈ −67x** (FCF −$235M) — worst of the four (IONQ −31.7x, QBTS −39.8x, RGTI −45.1x)
- **P/B ≈ 9.3x** on pre-IPO book equity of $1.69B; **~4.8x pro forma** for the ~$1.6B net IPO proceeds. Peer P/B (derived as P/E × ROE): IONQ 2.5x, QBTS 3.5x, RGTI 6.4x.

⚠️ **The valuation feed reports P/B of 1.19x and a $2.01B market cap. Both are wrong.** It divides equity by 33.2M diluted shares (the Class A-only weighted average from the income statement). Total shares are **~265M** (28M IPO shares + Class B held by Honeywell et al.); market cap is **$16.1B**, confirmed independently at $15.76–15.77B as of 2026-12-28. **Do not use the 1.19x figure** — it makes the stock look cheap when it is the most expensive name in the group.

**Momentum (22/100).** −28.4% on the tool's 12-1 calculation. Best of the four (IONQ −32.9%, RGTI −43.5%, QBTS −52.5%) but negative in absolute terms — and because the window starts at the IPO price, this is *since-IPO drift*, not 12-1 momentum. Not comparable to peers' full-year figures.

**Quality (25/100).** Mixed but net negative:
- ROE **−4.24%** — best in group (IONQ −13.4%, RGTI −39.6%, QBTS −41.7%)
- Gross margin **62.2%**, up from 53.0% — genuine improvement
- Gross profit/assets 0.0104 (2nd of 4)
- **Accruals ratio +0.0481 — the only positive accruals in the group** (IONQ −0.035, RGTI −0.237, QBTS −0.309). Positive accruals = earnings running ahead of cash = low earnings quality. Red flag.
- **ROIC −31.2%**, deteriorating from −15.2% in FY24
- **Piotroski F-Score 4/9 (Weak)** — fails positive ROA, positive operating CF, accruals quality, leverage, and asset turnover

**Low Vol (15/100).** Volatility **111.6%** — highest of the four (IONQ 100.3%, RGTI 104.0%, QBTS 107.7%). Beta 2.32 is the lowest in the group (3.33 / 3.51 / 3.65), so it is the least market-sensitive quantum name, but 111% vol disqualifies it on any low-vol screen.

**Earnings Revision (20/100).** FY2027 consensus EPS widened to **−$1.56 from −$1.44 (−8.3%)** — an outright downgrade. Sell-side targets have been cut hard: Bernstein $95, Jefferies $90→$85, BofA →$50, Cantor →$55, Needham →$60, Morgan Stanley upgraded to Overweight at $62. **Median of the five most recent targets (Oct–Nov 2026) = $60 vs price $60.63 — implied upside ≈ 0%.** Consensus sees no alpha from here.

---

### 2. Price Statistics

| Metric | Value | Note |
|---|---|---|
| Alpha (annualised, vs SPY) | **+63.0%** | t ≈ 7.3, but see caveat |
| Beta (vs SPY) | **2.34** | t ≈ 4.8; profile reports 2.08 |
| R² | **0.137** | Market explains only 14% of variance |
| Annualised vol | **111.6%** | 145-day window |
| Sharpe (arithmetic) | **0.532** | 0% rf |
| Sortino (arithmetic) | **1.219** | 0% rf |
| **Realised return since IPO** | **+0.41%** | $60.38 → $60.63 |
| **Geometric Sharpe** | **≈ 0.01** | Realised |
| Max drawdown | **−66.65%** | $83.17 (7/06) → $27.74 (11/20) |
| Recovery off low | **+118%** | $27.74 → $60.63 |
| Corr. vs SPY | **0.367** | Lowest in group (peers 0.55–0.57) |
| Corr. vs IONQ / RGTI / QBTS | 0.695 / 0.686 / 0.651 | Effectively one factor bet |

⚠️ **The alpha and Sharpe figures are statistical artifacts and should not be used as evidence of outperformance.** The regression alpha is arithmetic-mean based. With 112% volatility and strong positive skew, arithmetic annualisation inflates the mean enormously: the arithmetic mean return is +59.4%/yr, while the actual buy-and-hold return over the window is **+0.41%**. The arithmetic-minus-geometric gap (½σ² ≈ 62%) almost exactly accounts for the entire "alpha." On a realised, geometric basis QNT has delivered **roughly zero return** while the market rose — i.e., **realised alpha is flat to negative**, not +63%. The high t-stat measures the precision of an arithmetic mean, not economic outperformance. **I would not credit this alpha.**

---

### 3. Composite Quant Signal

# SELL

All five factors score negative. The stock is the most expensive name in its peer group on every cash-flow and book metric, has the highest volatility, deteriorating ROIC, positive accruals, negative and worsening estimate revisions, and a sell-side consensus target sitting at the current price. Momentum is the only relative bright spot and it is still −28% in absolute terms.

Not a **Strong Sell** because: net cash of $752M with no debt (rising to ~$2.35B pro forma post-IPO, ~8–10 years of runway at the current $235M burn), revenue growing +34.6% with gross margin expanding 920bp, ROE the best in the peer group, and the lowest beta and lowest market correlation among the quantum names. The balance sheet removes near-term financing risk, which is the usual killer for this cohort.

---

### 4. Key Quant Risk Flags

1. **Sample size — the dominant caveat.** 145 trading days. Alpha, beta, Sharpe, Sortino and momentum are all estimated on roughly half the intended window. Beta (t≈4.8) is the only estimate I'd defend; alpha is not reliable.
2. **Arithmetic-vs-geometric distortion.** Reported Sharpe 0.53 / Sortino 1.22 vs realised Sharpe ≈ 0.01. Any model consuming the reported ratios will systematically overrate high-vol, positively-skewed names like this one.
3. **Momentum reversal / whipsaw risk.** −66.6% drawdown followed by +118% off the low inside six months. Realised vol 111% means a ±20% monthly move is one standard deviation. Position sizing, not conviction, is the binding constraint here.
4. **Factor crowding — QNT is not a diversifier.** 0.65–0.70 correlation with IONQ/RGTI/QBTS. It is a single quantum-theme expression; sizing it alongside other quantum names adds almost no independent risk budget. Its 0.37 correlation to SPY is its one genuine diversification property.
5. **Liquidity deteriorating.** ADV fell from 29.6M shares on day one to ~1.1–1.5M recently (~$90M/day). The 12.2M-share spike on 2026-12-03 is consistent with a lock-up/expiry event; further supply overhang is plausible.
6. **Data-integrity failures in the feed — verify before publishing.** (a) Market cap $2.01B and P/B 1.19x are wrong by ~8x (share-count error). (b) FY25 net income is −$71.5M in the income statement but −$192.6M in the cash flow statement. (c) Operating income −$530M vs net income −$71.5M implies a **+$458M non-operating gain** that is unexplained and, if it is a one-off mark, flatters both ROE and the F-score's ROA-improvement point.
7. **Valuation has no fundamental floor.** 445x EV/Sales, 199x on FY27E. There is no earnings- or cash-based support; the price is a pure duration bet on a 2029+ quantum commercialisation timeline.
8. **No capital return.** No dividend, no buyback, FCF −$235M and widening (from −$135M). Cash burn grows faster than revenue.

**Bottom line:** Every factor I can compute points the same way, and the two most flattering numbers in the dataset (P/B 1.19x and +63% alpha) are both artifacts — one from a share-count error, one from arithmetic annualisation under 112% volatility. Corrected, QNT is the most expensive, most volatile, lowest-quality name in its peer group with flat-to-negative realised alpha and zero implied upside to consensus. **Sell.**
