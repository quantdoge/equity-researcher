# Quant Analyst

- Symbol: DELL
- Elapsed: 45.2s

---
## Quant Report — DELL Technologies (Computer Hardware, Technology)
**Price $300.80 as of 2026-12-11 | Mkt cap $205.7B | EV $225.7B**

### 1. Factor Scores

| Factor | Raw Score | Sector Rank (of ~5 hardware-comparable set) | Signal |
|---|---|---|---|
| **Value** | P/E 34.7 · EV/EBITDA 19.0 · P/FCF 24.1 · P/B n/a (neg. equity) | **5th / bottom quintile** | **Negative** |
| **Momentum (12-1)** | **+166.6%** (hand-computed; see flag) | **1st / top decile** | **Strong Positive** |
| **Quality** | ROIC 28.1% · GP/Assets 22.4% · Accruals −5.2% · F-Score 5/9 | **2nd / above median** | **Positive** |
| **Low Vol** | Vol 91.9% · Beta 2.95 · MaxDD 52.7% | **5th / worst quintile** | **Strong Negative** |
| **Earnings Revision** | *No valid signal* — tool defect | n/a | **Unrated** |

**Value anchor (hardware cohort):** HPQ trades 10.8x P/E, 8.1x EV/EBITDA, 8.2x P/FCF. DELL pays a **2.1x P/E, 2.4x EV/EBITDA, 2.9x P/FCF premium** to its most direct comparable. Note both DELL (−$2.47B) and HPQ have negative/tiny book equity, so ROE (DELL −240%, HPQ +460%) is a **meaningless artifact for both** — ROIC is the only usable profitability metric here.

**Quality detail:** ROIC has compounded upward 21.7% → 22.7% → 26.9% → 28.1% (FY23→FY26) — genuinely excellent. Accruals −5.2% and CFO/NI of 1.88x confirm cash-backed earnings. F-Score 5/9 loses points on leverage, negative equity change, **gross margin (−220bp: 22.2% → 20.0%)**, and asset-turnover decline.

### 2. Price Statistics

| Metric | 252-day | 126-day |
|---|---|---|
| Annualized return | +133.6% | **−29.7%** |
| Annualized vol | 93.1% | 94.2% |
| **Sharpe** | **1.434** | **−0.315** |
| **Sortino** | **2.696** | **−0.523** |
| Beta vs SPY | 2.96 | **3.60** |
| Alpha (annualized) | +113.2% (t≈1.43) | +5.6% (t≈0.06) |
| R² | 0.279 | 0.446 |
| Max drawdown | **−52.7%** (peak close $587.59 on 2026-09-17 → $278.02 on 2026-11-20) | — |

**Alpha is not statistically significant in either window.** With 93% vol, the 1-year residual sigma is 79%, so a 113% alpha carries a t-stat of only ~1.4; over six months it is ~0.06. This name's returns are dominated by idiosyncratic variance, not skill or market loading (R² of 0.28 confirms it).

**Correlations (252d):** SMCI 0.58 · NVDA 0.50 · HPQ 0.40 · SPY 0.53. DELL now co-moves with **AI-infra momentum names**, not PC hardware — it is being traded as an AI server derivative. Correlation to SPY (0.53) is *below* its beta of 2.95, meaning the risk is gap-driven, not steady market leverage.

### 3. Composite Quant Signal: **NEUTRAL (Hold — do not add)**

The factor stack is violently split: top-decile momentum and top-quartile ROIC vs. bottom-quintile value and bottom-quintile low-vol. That combination is not "rare and attractive" — it is a **crowded high-beta AI momentum trade that has already broken**. The 6-month Sharpe flipping from +1.43 to −0.32 with beta *rising* to 3.60 is the signature of a deleveraging momentum reversal, not a healthy consolidation.

### 4. Key Quant Risk Flags

1. **Momentum reversal in progress — highest-conviction flag.** 12-1 momentum is still +167%, but the last 3 months are **−47%** from the 2026-09-11 close ($566.51 → $300.80) and the stock sits −48.8% from peak. Realized 6-month Sharpe is negative. Trailing 12-1 momentum is a *lagging* reading of a move that has already unwound.
2. **Working-capital build vs. revenue — earnings-quality watch item.** Revenue +18.8%, but receivables +67% ($15.6B→$26.0B) and inventory +55% ($6.7B→$10.4B). Gross profit rose only +6.9%. Growth is being bought with balance-sheet working capital at shrinking margin — the classic signature of low-margin AI server volume with aggressive revenue recognition timing.
3. **Factor crowding / beta blow-off.** Beta 2.95 (1y) and 3.60 (6m) vs a 5-year book beta of 1.51 — the market sensitivity has roughly doubled, and 0.58 correlation to SMCI places DELL inside the most crowded AI-hardware basket.
4. **Leverage & negative equity.** Net debt $20.0B, net debt/EBITDA 1.69x, interest expense 17.7% of EBIT, equity −$2.47B, and 87% of FY26 FCF ($7.47B of $8.55B) returned via buybacks/dividends — no cushion if FCF normalizes.
5. **Valuation has no margin of safety.** 34.7x trailing P/E on stale FY26 (Jan-2026) EPS of $8.68 — nearly 11 months out of date — for a business with a 5.2% net margin and 20.0% and falling gross margin. *If* the FY2027 consensus EPS of $29.74 were real, DELL would trade ~10x; that is the entire bull case and it rests on a **low-confidence estimate**.

### Data-Quality Caveats (read before quoting any number above)

- **Momentum tool is defective.** It returned −24.49%, which I reproduced exactly as the 50-trading-day move (371.17/491.52 − 1), not a 12-1 window. The true 12-1 momentum from the OHLCV feed is **+166.6%** (139.24 → 371.17, 2025-11-12 → 2026-11-12, 21-day skip). I used my hand computation; do not use the tool's value.
- **Earnings-revision score is invalid.** It compared the **FY2030** estimate ($49.67, 4 analysts) against the **FY2029** estimate ($39.81, 6 analysts) and labelled the +24.8% cross-period growth an "upgrade." That is not a revision. No same-period revision history is retrievable (the quarterly estimates endpoint is not on this plan), so the factor is **unrated**.
- **Consensus estimate levels look unreliable.** Implied FY2027 revenue of $202.9B is a **+79%** jump on FY2026's $113.5B actual with margin expanding from 5.2% to 9.5% — not credible as a base case. All forward multiples should be treated as indicative only.
- **Sample size:** 252 daily observations ≈ 1 year of independent data. With this volatility, both Sharpe and alpha carry wide standard errors (>1.0 in Sharpe terms); rank statistics (quintiles) were estimated against a 5-name hardware anchor set (HPQ, SMCI, NVDA, plus DELL), not a full cross-section, and are **approximate**. The sector peer list supplied was mega-cap software/semiconductor names (AAPL, MSFT, NVDA, TSM, AVGO) — not a valid comparable set for a computer-hardware OEM, so I anchored on HPQ and SMCI instead.
