# Quant Analyst

- Symbol: SNAP
- Elapsed: 33.8s

---
# SNAP — Quantitative Factor Scorecard

**Price $5.78 | Mkt cap ~$9.98B | Comm. Services / Internet Content | Beta (profile) 1.08**

> **Data caveat up front:** Internal inconsistency in the return series. The 252-day Sharpe block reports annualised return of **+32.4%** while the actual price history shows SNAP at **$7.82 on 2025‑11‑03 vs $5.78 now (−26%)**. The 504-day block (−5.72% ann.) is directionally consistent with the price tape; the 252-day return/Sharpe pair is **not usable as stated**. I report both but weight the 504-day figures and the raw price tape.

---

## 1. Factor Scores Table

| Factor | Score | Sector Rank (of 4) | Signal |
|---|---|---|---|
| **Value** | P/E **−21.4** (N/M), EV/EBITDA **−70.7** (N/M), P/B **4.35**, P/FCF **22.7** | **2 / 4** | **Neutral** — cheapest peer on P/FCF (META 35.8, GOOGL 48.8, SPOT 46.3), but earnings-based multiples are undefined |
| **Momentum (12‑1)** | **+1.08%** | **3 / 4** | **Neutral** — weak positive; META +11.2%, SPOT +11.6%, GOOGL −19.5% |
| **Momentum (6‑1)** | **+4.68%** | — | **Improving** — short-term trend turning up |
| **Quality** | ROE **−20.2%**, GP/Assets **0.425**, Accruals **−0.145** | **3 / 4** | **Sell** — ROE worst in peer set; but GP/Assets ranks **2/4** and accruals **2/4** (both genuinely good) |
| **Low Vol** | Ann. vol **65.2%**, beta **2.34**, max DD **31%** | **4 / 4** | **Strong Sell** — highest vol *and* highest beta in the peer group by a wide margin |
| **Earnings Revision** | **+14.35%** | **n/a** | **Buy (low confidence)** — see caveat below |

**Earnings Revision detail:** the +14.35% upgrade is measured on the **FY2030** forward EPS ($0.462 → $0.528) with only **10 analysts** and a 27-quarter horizon. That is not the standard 3-month FY1/FY2 revision signal and is **statistically weak** — do not treat as a conviction buy trigger. The genuine revision signal sits in the level path: EPS **−$0.856 (2023) → −$0.463 (2024) → −$0.329 (2025) → −$0.012 (2026E) → +$0.182 (2027E) → +$0.284 (2028E)**. Consensus has SNAP crossing to profitability in 2027, with 2026 essentially breakeven (27 analysts). FY2026 estimates are tightly clustered (low −$0.0142 / high −$0.0104), indicating high near-term conviction. **This is a credible, monotonic improvement path — the single strongest quantitative fact in the dataset.**

---

## 2. Price Statistics

| Metric | 504‑day (2yr) | 252‑day (1yr) |
|---|---|---|
| Alpha (ann., vs SPY) | **−40.60%** | +12.28% ⚠️ |
| Beta vs SPY | **2.13** | 2.35 |
| R² | 0.243 | 0.333 |
| Annualised return | −5.72% | +32.44% ⚠️ |
| Annualised vol | 59.88% | 66.37% |
| **Sharpe** | **−0.095** | +0.489 ⚠️ |
| **Sortino** | **−0.136** | +0.772 ⚠️ |
| Max drawdown | **−62.03%** | −31.0% |

⚠️ = internally inconsistent with the observed price tape; treat as unreliable.

**Correlations (252d):** SPY **0.575**, GOOGL **0.470**, META **0.451**, SPOT **0.218**. SNAP is the most market-correlated name in the peer set (META 0.513, GOOGL 0.566) with the *lowest* R² (0.24 over 2yr) — meaning **76% of its variance is idiosyncratic**, i.e. it is a high-beta single-name bet, not an efficient way to express a sector view.

---

## 3. Composite Quant Signal

### **NEUTRAL** (with a negative tilt — borderline Sell)

The factors split cleanly and there is no honest way to resolve them in one direction:

**Bears (dominant in magnitude):** 2-year alpha of **−40.6%**, negative Sharpe (−0.095) and Sortino (−0.136) over 2 years, 60% vol, beta 2.1, a **62% peak-to-trough drawdown**, ROE of −20%, and the worst low-vol score in the sector. The 2027 breakeven is 18 months of model risk away, and the stock has repriced from $9.09 (Nov 2025) to $5.78 — a persistent downtrend with repeated −20%+ gap events (Feb 2026, Jun 2026, Nov 2026).

**Bulls (real but fragile):** accruals of **−0.145** signal high cash conversion (OCF $656M in FY25 vs net income −$460M); GP/Assets of 0.425 is top-half; ROIC improving every year for four years (−20.7% → −20.7% → −11.8% → **−7.6%**); cheapest peer on P/FCF; and a monotonic consensus EPS path to profitability. F-Score of **5** (moderate) is a fair summary — genuinely mixed.

---

## 4. Key Quant Risk Flags

1. **No margin of safety in the factor blend.** Value is un-rankable (negative EBITDA/earnings), so the "cheap" reading is entirely a P/FCF and P/B artefact. In factor-model terms, **negative-EV/EBITDA names systematically crowd into the value-decile trap bucket** — the apparent cheapness is a distress signal, not a discount.

2. **Maximum factor crowding risk on the short side.** SNAP is the *highest-beta, highest-vol* name in Communication Services with the most negative momentum/quality in the peer group. If positioning is already short (highly likely given the −62% drawdown), a profitability surprise or an M&A/stake rumour produces violent squeezes — the Feb→Apr 2026 +50% move ($3.93 → $6.04) and the Aug 2026 pop ($4.69 → $5.79 on results) are both textbook short-squeeze signatures. **The short side carries more risk than the fundamentals imply.**

3. **Statistical significance is weak on several inputs.** Peer ranking is against **n=3** comparables (META, GOOGL, SPOT) — not a true sector cross-section, and PIL/PINS-type ad peers are absent. The +14.35% revision signal rests on **10 analysts at a FY2030 horizon**. R² of 0.24 means the alpha estimate (−40.6%) has wide standard error; over 504 days this is *suggestive, not conclusive*.

4. **Return-series integrity issue** (see caveat). Any 1-year Sharpe/Sortino produced from this feed should be discarded in favour of the raw price path (−26% over 13 months).

5. **Liquidity is a non-issue** — 25–50M shares/day, ~$10B cap, ~$11.7B EV. Exclude from the risk list; hedge capacity is ample.

**Actionable read:** neutral, **not** a factor-portfolio long. Any position is a *directional catalyst bet on the 2027 profitability crossover*, which should be sized against 60% vol and beta 2.1 — roughly **one-third the notional** of a market-neutral factor position for equivalent risk contribution. Analyst target cluster ($5.25–$8.00, median ~$6.75) implies ~+17% upside, consistent with the neutral call and nowhere near enough to justify a strong buy.
