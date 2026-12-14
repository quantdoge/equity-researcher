# Quant Analyst

- Symbol: LSCC
- Elapsed: 41.7s

---
## LSCC — Quantitative Factor Report
*Lattice Semiconductor Corp. | Technology / Semiconductors | Price $149.03 (last tape $152.96, 2026-06-30) | Mkt cap $21.2B*

**Data-integrity note up front:** the factor engines return internally consistent ratios, but their *as-of window* does not match the raw price file. I recomputed from the daily tape and flag both below. Where they conflict, I show the raw-price arithmetic.

---

### 1. Factor Scores Table

| Factor | Score | Sector Rank (of 4 semis) | Signal |
|---|---|---|---|
| **Value** | **1 / 10** | **4 of 4 (worst)** | **Strong Sell** |
| **Momentum (12-1)** | 5 / 10 | 2 of 4 | Neutral / mixed |
| **Quality** | 3 / 10 | 3 of 3 measured | Sell |
| **Low Vol** | 3 / 10 | 1 of 2 measured | Neutral (high abs. risk) |
| **Earnings Revision** | 5 / 10 *(metric invalid — see below)* | n/a | Unreliable |

**Value — the single worst reading in the peer group.** P/E 6,683x, P/B 28.8x, EV/EBITDA 367x, P/FCF 155x (book value/share $5.17). Peers: AVGO 37.7x P/E / 27.2x EV-EBITDA; MU 10.2x / 7.6x. Even on *forward* consensus the multiple stays rich: 142x FY26E EPS ($1.05), 59x FY27E ($2.51), 34x FY28E ($4.39). The entire valuation rests on 2028–2031 delivery.

**Quality — superficially clean, fundamentally impaired.** ROE 0.43%, ROIC 1.93% vs 29.5% (FY23) and 4.74% (FY24) — a collapse, not a wobble. Piotroski F = 6/9 (ROA improvement ✗, leverage ✗, asset turnover ✗). Two genuine positives: gross profit/assets 0.404 (Novy-Marx, actually above AVGO's 0.359) and accruals −0.195 (best in group). But FY25 net income was $3.1M against **SBC of $115.6M** — FCF of $132.6M falls to ~$17M post-SBC. Post-SBC FCF yield ≈ 0.08%. That is the hole in the quality story.

**Momentum — the conflict.** Engine: 12-1 = **+4.36%**, 6-month = **−4.90%**. Raw tape: $48.99 (6/30/25) → $152.96 (6/30/26) = **+212%**, YTD 2026 **+108%**. True 12-1 momentum off the raw series (t−252 to t−21: $48.99 → $147.08) is **≈ +200%**. Peer engine values: AMD +28.1%, AVGO −0.6%, MU −16.5%. Rank is 2 of 4 on engine data, 1 of 4 on raw data. Either way momentum is decelerating hard off a compressed base.

**Low Vol — no shelter here.** 75.5% annualized vol; beta 3.02 vs SPY (company profile 5-yr beta 1.81 — a 1.7x dispersion between estimators). MU 93.8% vol / 3.45 beta is the only name riskier.

**Earnings Revision — flag: metric is not measuring what it claims.** The engine compared FY2031E EPS ($9.42, **4 analysts**) against FY2030E ($7.58, 7 analysts) and labelled the +24.3% a "revision." Different fiscal periods — that is an implied growth rate, not a revision. No usable revision signal exists in the data. What the estimate curve *does* show is a hockey stick: FY26E revenue $521M (flat vs FY25's $523M, down 29% from FY23's $737M), then FY27E $998M (**+92%**) and FY28E $1.61B (+62%). Sub-5-analyst coverage on the outer years. Treat all of it as low-confidence.

---

### 2. Price Statistics

| Metric | Value (engine) | Raw-tape check |
|---|---|---|
| Alpha (ann., vs SPY) | **+70.4%** | t ≈ 19 (highly significant) |
| Beta (vs SPY) | **3.04** | profile beta 1.81 — divergent |
| R² | 0.436 | only 44% systematic; 56% idiosyncratic |
| Sharpe (252d / 126d) | **1.226 / 0.684** | 126d halved → momentum decay |
| Sortino (252d / 126d) | **2.021 / 1.092** | downside dev well-controlled |
| Ann. vol | 75.5% | 126d window: 82.9% (rising) |
| Ann. return | 93.4% (126d: 56.7%) | raw ≈ +212% |
| Max drawdown | −40.1% | raw last-252d max ≈ **−19%** (Feb–Mar 26); −39% Feb–Apr 2025 |

Alpha is statistically strong, but be precise about what it is: with beta 3.04 it is largely levered sector factor exposure, not manager-independent skill. R² of 0.44 means two-thirds of the alpha's variance is unexplained by market — i.e., very wide confidence band on any single realization.

---

### 3. Composite Quant Signal: **NEUTRAL (negative tilt)**

The composite is dragged down by the two highest-weighting legs. **No top-quintile factor exposure exists anywhere in this profile**: this is a bottom-quartile value stock, bottom-quartile quality stock, with a mid-pack and decelerating momentum leg, at 3x market beta. The rule-based rank would be **Sell**. I stop at **Neutral** for one reason — the raw price trend is genuinely powerful and Sortino of 2.02 shows the upside capture is real, not noise. A momentum-only tactical position is defensible; a factor-based position is not. If the trend breaks (6-month momentum is already negative), the composite goes to Sell with no offsetting support.

---

### 4. Key Quant Risk Flags

1. **Valuation requires flawless 5-year execution.** Priced at 34x FY28E and 16x FY31E EPS. Any slip in the FY27 revenue doubling (+92% consensus) resets the multiple to 100x+ forward.
2. **Beta/vol regime risk.** Beta 3.04, vol 75.5% and *rising* (126d 82.9%). A 10% SPY drawdown implies ~−30% on equity beta alone; realized max drawdown −40%. Position sizing must accommodate this.
3. **Momentum reversal risk — highest conviction flag.** 12-1 momentum +4.36% (engine) has already flipped to −4.90% at 6 months while price sits 108% above year-end. Late-stage momentum with negative short-term acceleration is the classic exhaustion pattern.
4. **Cash quality distortion.** $115.6M SBC against $3.1M net income means reported profitability and FCF both overstate economics. GAAP earnings are not a usable valuation anchor here — and perversely, the trailing P/E of 6,683x is a *denominator* artifact rather than a multiple.
5. **Factor crowding / liquidity.** Correlation 0.72 with AMD, 0.67 MU, 0.62 AVGO — this is a high-beta semi factor proxy, not a diversifier. Add volume ~$300M/day and thin 4-analyst coverage on outer-year estimates.
6. **Sample-size caveats.** All risk stats are single 252-day windows (n≈252, one regime). Revision signal rests on 4 analysts comparing mismatched fiscal years — not investable.

**Action:** No new factor-driven position. Existing holders: trail stops against the −19% tactical drawdown, which is the empirical risk unit in the current trend. Re-evaluate if P/FCF compresses below ~50x or if genuine same-period estimate revisions turn positive.
