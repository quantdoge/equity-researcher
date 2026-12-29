# Quant Analyst

- Symbol: LRCX
- Elapsed: 27.8s

---
## LRCX — Quantitative Factor Report
**Lam Research Corp. | Technology / Semiconductors (WFE) | Price $183.87 (2026-12-29) | Mkt cap ~$232B**

### 1. Factor Scores Table

| Factor | Raw Metric | Score (0–100) | Sector Rank | Signal |
|---|---|---|---|---|
| **Value** | P/E 31.9 · EV/EBITDA 26.5 · P/FCF 47.4 · P/B 18.6 | **30** | **3 of 4** | **Negative** — expensive on every multiple; only ASML richer |
| **Momentum** | 12-1 return **−31.2%** | **25** | 2 of 4 (all negative) | **Negative** — but best-in-tight-group; sector-wide de-rating |
| **Quality** | ROE 58.3% · ROIC 49.4% · GP/Assets 0.498 · F-Score **8/9** | **72** | 2–3 of 4 | **Positive w/ flag** — elite profitability, but accruals 5.98% (>5% threshold, worst-in-class after NVDA) |
| **Low Vol** | Vol **76.8%** · Beta vs SPY **3.20** · Ann. return 4.2% | **8** | **3 of 4** (only MU worse) | **Strongly negative** — highest-vol tier in semis |
| **Earnings Revision** | Reported +19.2% "upgrade" | **n/a — invalid** | — | **Data artifact, see §4**; true direction: **negative** |

**Composite score: 36/100 → SELL**

### 2. Price Statistics (252-day window vs SPY)

| Metric | LRCX | ASML | MU | NVDA |
|---|---|---|---|---|
| Alpha (ann.) | **−58.9%** | — | — | — |
| Beta | **3.22** (R² 0.49) | 2.07 | 3.36 | 2.59 |
| Ann. volatility | **76.6%** | 52.5% | 93.8% | 59.8% |
| Sharpe (0% rf) | **0.054** | 0.30 | 1.28 | −0.18 |
| Sortino | **0.087** | — | — | — |
| Ann. return | 4.2% | — | — | — |
| Max drawdown | **−60.4%** | −37.2% | −51.0% | −50.1% |

**Verification:** I checked these against the raw tape — the extremes are *real*, not feed errors. Peak close $432.18 (2026-06-30) → $171.27 (2026-12-15) = **−60.4%**, matching the reported max drawdown exactly. Daily moves include −20% (11/05), −10% (11/20), +7% (6/25); a 77% annualised vol and 3.2 beta are arithmetically consistent with that path. Alpha of −58.9% implies SPY compounded ~19.6% over the window while LRCX returned 4.2% at triple the market beta — i.e. **severe downside capture with no upside participation.**

### 3. Composite Quant Signal: **SELL**
Weighted (Value 25% / Momentum 25% / Quality 25% / Low-vol 15% / Revision 10%) = **36/100**.
Quality is the sole support (F-Score 8, ROIC 49.4% rising from 31.5%→40.4%→49.4%). Everything that is *forward-looking and price-based* — momentum, vol, beta, drawdown, accruals — is negative. This is a high-quality business in a broken tape.

### 4. Key Quant Risk Flags

1. **⚠️ Earnings Revision score is invalid — do not use.** The tool compared EPS of *different fiscal years* (FY2031 $18.67 vs FY2030 $15.66), not the same forward period 3 months apart. The +19.2% is simply the modeled growth curve (FY28 $12.00 → FY29 $14.17 → FY30 $15.66 → FY31 $18.67), not revision momentum. Same flaw affects peers. **Substitute evidence:** the actual Oct-22-2026 revision cluster was uniformly downward — Needham $390→$290, BofA $385→$345, UBS $425→$400, Mizuho $365→$360. One fresh upgrade since (New Street, Buy, $270, 12/07 at $190.42). Net true revision direction: **negative, with a single contrarian uptick.**
2. **Momentum reversal / falling-knife risk:** −31% 12-1 and still making lower lows into year-end ($432 → $184). No sign of base formation; the last 21 days added another −4.4%.
3. **Volatility & beta risk:** 3.2 beta on 77% vol means a 10% SPY drawdown mechanically implies ~30%+ LRCX drawdown. Position sizing must be scaled down ~3x vs market-neutral weight.
4. **Factor crowding:** entire peer group is in the same drawdown (NVDA −31.4%, MU −32.0%, ASML −21.6% on 12-1). This is a **sector-level de-rating, not idiosyncratic** — no diversification benefit from swapping names within semis.
5. **Earnings-quality deterioration:** accruals flipped from −4.4%/−3.8% (FY24/FY25) to **+5.98%** (FY26): net income $7.27B exceeds operating cash flow $5.86B by ~$1.4B. F-Score confirms with F4 (accruals quality) = 0. First accrual red flag in four years.
6. **Small-sample caveat:** sector rank is computed against **n=4** semis peers (ASML, MU, NVDA, LRCX) — quartile buckets, not statistical quintiles. Treat ranks as directional only. Alpha's R² of 0.49 means half the variance is unexplained; the −58.9% alpha carries a wide standard error and is heavily path-dependent on the single June–December drawdown.
7. **Bullish counterweight (noted, not scored):** sell-side median PT ~$345–350 vs $184 spot (~+88%), but notes are stale (posted at $230–260) and were being *cut*, not raised. Stale targets are not a signal.

**Bottom line:** Elite quality (ROIC 49%, F-Score 8) at an expensive price (P/E 32, P/FCF 47) with the worst volatility profile and a 60% drawdown in progress. Quant composite **SELL** — the numbers do not support buying a high-beta, high-multiple name mid-drawdown with deteriorating accruals, regardless of how good the franchise is.
