# Quant Analyst

- Symbol: DOCU
- Elapsed: 37.2s

---
# DOCU — Quantitative Factor Report

**Price used by factor engine: $88.28 | Market cap ~$16.5–18.1B | Shares 204.7M | FY ends Jan-31**

⚠️ **Critical data-integrity flag up front:** the OHLCV series I pulled ends **2026-06-30 at $44.42**, while the valuation/profile engine prices DOCU at **$88.28**. These are not reconcilable. Every ratio and factor below is computed from the engine's $88.28 basis and is internally consistent *across peers* (same source), but the momentum/vol/drawdown figures cannot be true if the OHLCV tape is the live series. I resolve this explicitly in the risk section.

## 1. Factor Scores

| Factor | Score | Sector Rank* | Signal |
|---|---|---|---|
| **Value** | P/E 59.65, P/B 9.42, EV/EBITDA 38.50, P/FCF 17.07 (FCF yield 5.86%) | **3 of 5** (~40th pct) | **Neutral** — expensive on earnings, only fair on cash flow |
| **Momentum** | 12-1: **+33.02%**; 6-1: +13.16% | **1 of 5** | **Strongly positive** (see caveat) |
| **Quality** | ROE 16.12%, ROIC 14.2%, GP/A 0.6044, Accruals **−0.2024**, F-score 6/9 | **1 of 5** | **Strong Buy** — best-in-class |
| **Low Vol** | 252d vol 50.27%, β 0.142, MaxDD 25.53% (504d: 47.7% vol, β 0.493, MaxDD 50.89%) | **~2 of 5** | **Positive** |
| **Earnings Revision** | FY29 EPS 5.7267 vs 5.19131 prior = **+10.31%** | n/a (no peer data) | **Upgrade** — but thin coverage |

\*Peer set = application software (CRM, NOW, WDAY, HUBS) + DOCU. Note: the tool's "Technology sector" peer list returned AAPL/NVDA/MSFT/TSM/AVGO — mega-cap semis and hardware, **not valid comparables** for a mid-cap SaaS name. I substituted a purpose-built app-software cohort.

**Quality is the standout and is genuinely differentiated.** DOCU is the only name in the cohort the model flags "high" quality (CRM, NOW, WDAY, HUBS all flagged "low"). ROIC has inflected hard: −5.85% → 2.49% → 9.4% → **14.2%** over four years. Accruals of −0.2024 mean earnings are backed by *more* cash than reported income (OCF $1,165M vs NI $309M) — high earnings quality, not accrual-driven.

**Value is the weak leg.** 59.65x trailing earnings is 3rd of 5 and well above CRM (23.1x). The 5.86% FCF yield is the only valuation support.

## 2. Price Statistics

| Metric | 504-day window | 252-day window |
|---|---|---|
| Alpha (annualized, vs SPY) | **+14.57%** | — |
| Beta vs SPY | **0.495** | **0.142** |
| R² | **0.0209** | — |
| Annualized return | 20.21% | — |
| Annualized vol | 47.7–48.0% | 50.27% |
| **Sharpe** (rf=0) | **0.421** | 1.94 |
| **Sortino** (rf=0) | **0.637** | — |
| Max drawdown | **50.89%** | 25.53% |

**Beta is not stable and barely meaningful.** 0.142 (252d) vs 0.495 (504d) vs 0.793 (vendor 5-yr). R² of **0.021** means SPY explains **2% of DOCU's variance** — the stock is almost entirely idiosyncratic. The 0.495 beta carries a t-stat of only ~3.3 and is not a reliable risk input. Alpha of +14.57% is arithmetically consistent with the 20.21% return assumption but inherits the same data risk. Sortino/Sharpe of 0.42–0.64 is **mediocre risk-adjusted performance** — you are being paid poorly per unit of total risk.

## 3. Composite Quant Signal

Weighting: Quality 25%, Momentum 20%, Revisions 20%, Value 20%, Low Vol 15%.

**Composite score: 85 / 100 → BUY (moderate conviction, downgraded from Strong Buy)**

The upgrade to Strong Buy is blocked by three things: (a) value ranks only 3/5 and trailing P/E is near 60x; (b) the momentum reading is contradicted by the raw tape; (c) beta R² of 0.02 and the revision sample of **5 analysts** for FY2029 are both statistically thin.

## 4. Key Quant Risk Flags

1. **🔴 PRICE-SOURCE CONTRADICTION (highest severity).** The OHLCV tape shows DOCU at **$44.42 on 2026-06-30**, down **−43%** from $77.89 a year earlier, with a **−55% peak-to-trough** ($92.90 on 2025-06-05 → $41.75 on 2026-02-23). The factor engine reports 12-1 momentum of **+33.02%** and a 25.5% max drawdown. **These cannot both be true.** If the OHLCV series is live, DOCU ranks **5 of 5** on momentum, not 1 of 5, and the composite collapses to **Neutral/Sell**. The +33.02% and 0.421 Sharpe figures appear to be computed on a stale (~mid-2025) price basis. **Do not act on the momentum signal until this is reconciled.**

2. **Momentum reversal risk.** Even taking the +33.02% at face value, the tape (if live) shows a failed rally — a run to $57.02 in June 2026 followed by −22% back to $44.42, failing below the declining 200-day. That is a classic momentum-reversal pattern.

3. **Factor crowding / de-rating risk.** SaaS multiples across the cohort are compressing. HUBS trades at 221x earnings and −13.55% momentum; NOW −18.63%. DOCU's quality premium is real but the sector's value factor is deteriorating.

4. **Thin estimate coverage.** The +10.31% revision is measured on the **FY2029** period with only **5 EPS analysts** (vs 16 for FY2026). Low statistical power — treat the revision signal as indicative, not confirmatory. Revenue estimates imply a decelerating growth path: +9.5% (FY27), +8.1% (FY28), +7.5% (FY29).

5. **Earnings-based valuation risk.** 59.65x P/E against ~8% forward revenue growth leaves no room for execution error. The entire bull case rests on FCF (17.07x P/FCF) rather than GAAP earnings.

6. **Liquidity adequate.** 252d dollar volume is healthy (typical sessions 2–5M shares, ~$200M+ notional). Not a constraint.

**Bottom line:** DOCU screens as a **high-quality, low-beta, cash-generative but richly-valued** name with a positive (if thin) revision trend. Quality and accruals are the only top-quintile factors; value is middling. The composite reads Buy **only conditional on the momentum data being valid** — and that is precisely the number I could not verify. I would not size a position on this report until the $88.28 vs $44.42 discrepancy is resolved; on the observable tape, the signal is materially weaker than the factor engine suggests.
