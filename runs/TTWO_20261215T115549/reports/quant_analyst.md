# Quant Analyst

- Symbol: TTWO
- Elapsed: 38.6s

---
# TTWO — Take-Two Interactive Software, Inc.
**Quantitative Factor & Risk Report** | Price ref. $232.38 (close 2026-12-04) | Mkt cap $39.3B

> **Data integrity flags before you read the numbers:**
> 1. **Price discrepancy:** the fundamental/valuation tools return a price of **$210.15**, but the latest close in the OHLCV series is **$232.38 (2026-12-04)** — a 10.6% gap. All ratio-based multiples below are as computed off $210.15 (conservative); market-based stats use the live series.
> 2. **EA is no longer a valid comparable.** Its computed vol is 3.88%, beta 0.006, max drawdown 1.95%, and all multiples return `null` — the signature of a take-private/delisting, not trading behaviour. EA dropped from the peer set.
> 3. Sector taxonomy is unhelpful: `get_sector_peers` returns 50 broad *Technology* names (AAPL, NVDA, TSM), not gaming comps. Cross-sectional ranks below use a hand-built **Electronic Gaming & Multimedia** set: TTWO, NTES, RBLX, SONY (+EA partial).

---

## 1. Factor Scores

| Factor | Raw Score | Sector Rank (1=best of 5) | Signal |
|---|---|---|---|
| **Value** | EV/EBITDA **31.9x** · P/B **11.0x** · P/FCF **83.7x** (FCF yld **1.19%**) · trailing P/E **n/m** (loss) | **4 / 5** — 2nd quintile | **Bearish** |
| **Momentum** | **+6.39%** 12-1 (252d, ex-last-21d) | **2 / 5** | **Mild Positive** |
| **Quality** | ROE **−8.49%** · ROIC **−1.61%** · GP/Assets **0.406** · Accruals **−0.098** · Piotroski **7/9** | **3 / 5** | **Neutral** |
| **Low Vol** | Ann. vol **39.3%** · beta **0.47** · max DD **−26.4%** | **3 / 5** | **Neutral** |
| **Earnings Revision** | EPS **−7.8%** (FY2031: $11.05 vs $11.99) · but price targets **$275→$310**, median **$295** | **3 / 5** | **Neutral (low conf.)** |

**Factor detail:**

- **Value is the weak link.** Trailing GAAP P/E is not meaningful (FY26 net loss −$298M). EV/EBITDA 31.9x on a depressed $1.24B EBITDA base is optically harsh, but *even* on FY2028 consensus EPS of $10.32 (**13 analysts**, the first well-covered normalised year) the forward P/E is **22.5x** — rich for a publisher growing revenue 18%. P/FCF 83.7x and 1.19% FCF yield confirm you are paying for the pipeline, not current cash flow.
- **Quality is genuinely bifurcated.** The negatives are real: negative ROE/ROIC, a **−$25.6B cumulative net loss over FY23–FY26** driven by Zynga goodwill impairment (FY25 operating loss −$4.39B). The positives are equally real: **gross margin 57.2%**, up from 54.4% (FY25) and 41.9% (FY24); **accruals ratio −0.098** (cash earnings comfortably exceed book earnings — high earnings quality); revenue +18.2% y/y. **Piotroski 7/9** = moderate-to-strong; the two failures are *negative ROA* (F1) and **dilution** (F7: shares 175.1M→183.9M, **+5.0% y/y**).
- **Earnings Revision score is the least trustworthy input.** The engine latched onto **FY2031** — a period covered by only **4 analysts** with an EPS range of $9.42–$13.32. That period is not investable and the −7.8% "revision" is more likely a period-rollover artifact than a genuine downgrade. The high-confidence revision evidence points the other way: **11 of 13 price targets raised in the last 30 days**, median **$295** (+27% vs spot).

---

## 2. Price Statistics (252 trading days vs SPY)

| Metric | Value | Assessment |
|---|---|---|
| **Alpha (annualised)** | **+2.16%** | Not statistically significant — see below |
| **Beta vs SPY** | **0.468** (low-vol tool: 0.465) | Statistically significant, but low explanatory power |
| **R²** | **0.0381** | **Only 3.8% of TTWO variance is market-driven** |
| **Sharpe** | **0.295** (low-vol engine: 0.126) | Weak; below a 0.5 hurdle |
| **Sortino** | **0.44** | Downside deviation barely better than total vol |
| **Ann. return** | 11.77% (engine) | Inconsistent with the −5.9% raw 252d price change — arithmetic-vs-geometric artifact; treat with caution |
| **Ann. volatility** | **39.3%** | Very high absolute risk |
| **Max drawdown** | **−26.4%** | Peak-to-trough within window |
| **52-wk range** | **$183.86 – $265.94** (close basis $190.17–$262.29) | Currently **−12.6% off the high**, **+22% off the low** |

**Statistical significance — read this carefully.** TTWO is an **idiosyncratic, event-driven name, not a market proxy**.
- Beta t-stat ≈ **2.8** (σ_ε ≈ 39.1% annualised, σ_mkt ≈ 15%) → beta is reliably *below 1*, i.e. TTWO does not amplify broad market moves.
- Alpha t-stat ≈ **0.88** → the +2.16% alpha is **indistinguishable from zero**. With R² of just 3.8%, the standard error on alpha (~2.5pp) swamps the estimate. **Do not underwrite a single basis point of this alpha.**
- The **39.3% vol against a 0.47 beta** is the defining risk signature: TTWO's risk is *almost entirely stock-specific* — release timing, review scores, unit guidance — and therefore **unhedgeable with index exposure**.

---

## 3. Composite Quant Signal: **NEUTRAL**

| Factor | Score | Weight | Contribution |
|---|---|---|---|
| Value | −1.0 | 25% | −0.250 |
| Momentum | +0.5 | 25% | +0.125 |
| Quality | 0.0 | 20% | 0.000 |
| Low Vol | 0.0 | 15% | 0.000 |
| Earnings Revision | 0.0 | 15% | 0.000 |
| **Composite** | | | **−0.13 → NEUTRAL** |

**The quant model says Neutral. Not Buy.** The bull case for TTWO is a *catalyst/event* thesis (GTA VI monetisation curve, price targets at $295 median), and that thesis is **not corroborated by the factor data**: valuation is bottom-quintile, quality is loss-making on a GAAP basis, risk-adjusted returns are weak (Sharpe 0.30, Sortino 0.44), and there is no statistically defensible alpha. Momentum at +6.4% is real but **third-best in the gaming peer set** (RBLX +20.2%, NTES +4.4%, SONY/EA lower). A top-quintile value + momentum + quality trifecta — the configuration that actually generates systematic excess return — is **absent on all three legs**.

**What would flip this to Buy:** two consecutive quarters of positive GAAP EPS with upward FY2028 EPS revisions, and a forward P/E compressing below ~18x without price depreciation.

---

## 4. Key Quant Risk Flags

1. **Momentum reversal risk — elevated.** Price has round-tripped **$190 → $241 → $229** in six weeks around the GTA VI launch window. The 12-1 signal (+6.4%) is positive but **decaying**, and the last-21-day window (excluded from the momentum score by construction) is **negative**. Classic post-event "sell the news" setup: the +27% gap between spot and the $295 median target is exactly the kind of dispersion that precedes target *cuts* if launch data disappoints.
2. **Single-catalyst concentration risk.** With R² = 0.0381, essentially none of this stock's risk is diversifiable through sector or index exposure. **One franchise's reception is the entire thesis.**
3. **Dilution and negative tangible book.** Shares +5.0% y/y (Piotroski F7 fails). Book equity of ~$3.5B against $9.4B total assets implies **deeply negative tangible book value** (Zynga/Blizzard-era goodwill) — P/TBV is not a usable support level. P/B of 11.0x offers **zero valuation floor**.
4. **Valuation is a pure pipeline bet.** 22.5x forward FY2028 EPS, 83.7x P/FCF, 1.19% FCF yield. Any EBITDA normalisation shortfall compresses the 31.9x EV/EBITDA multiple violently.
5. **Estimate-revision data is unreliable here.** The −7.8% reading rests on **4 analysts** over a **FY2031** horizon — below any reasonable significance threshold. I would not act on it in either direction.
6. **Liquidity is NOT a concern.** ~2.5M shares/day, ~$580M dollar volume, $39B mkt cap. No crowding or capacity issue.

**Bottom line: the numbers do not support the story.** The GTA VI narrative is compelling and the sell-side is uniformly bullish (median PT $295), but cross-sectionally TTWO ranks in the **bottom quintile on valuation**, **middling on every other factor**, and delivers a **Sharpe of 0.30** with an **alpha that fails significance at t ≈ 0.9**. Neutral, sized as a catalyst position at most — not a factor-portfolio holding.
