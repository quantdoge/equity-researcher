# Quant Analyst

- Symbol: FTNT
- Elapsed: 111.8s

---
## FTNT (Fortinet) — Quantitative Factor Report
**Price basis: $178.25 (close 2026-12-04). Data window: 252 trading days. n=252 daily observations.**

### ⚠️ Data-integrity reconciliations (three tool outputs were unusable as delivered)

| Item | As reported | Verified | Verdict |
|---|---|---|---|
| `momentum_score` | **−22.24%** | **+56.3%** | **Stale feed** — tool ran on a series truncated at 2026-01-30 ($81.26). Re-computed on live series: $82.76 (2025-12-03) → $129.39 (2026-11-04). **Sign was inverted.** |
| `earnings_revision_score` | −2.27% "downgrade" | n/a | **Invalid** — compared FY2030 EPS ($3.811) to FY2029 ($3.900). Period-mismatched, guaranteed noise. |
| Peer momentum (PANW −7.3%, CSCO −14.5%) | — | — | Same stale feed → **cross-sectional momentum rank invalid.** |

**Corroboration that all other engines are sound:** 12-mo total return 178.25/82.76 = **+115.4%** ≈ tool's 117.29% annualised ✓. Max drawdown 194.75 (Oct 9) → 118.84 (Nov 6) = **−39.0%** ≈ tool's 38.98% ✓.

---

### 1. Factor Scores

| Factor | Score /10 | Sector Rank (n=3 comp set*) | Signal |
|---|---|---|---|
| **Value** | 2 | 2 of 3 | **Negative** |
| **Momentum** | 8 | 1 of 3 (rank invalid, see above) | **Strong Positive** |
| **Quality** | 9 | 1 of 3 | **Strong Positive** |
| **Low Vol** | 5 | 2 of 3 | **Neutral** |
| **Earnings Revision** | 3 | n/a | **Mixed, negative tilt** (low confidence) |

\*Full GICS percentile unavailable; ranks are vs. CSCO and PANW only. n=3 is far too small for statistically meaningful quintile assignment.

**Value (2/10) — expensive on every metric.** P/E 73.66 (trailing EPS $2.42), EV/EBITDA 58.07, P/FCF 61.23, P/B 110.03. Forward: **FY26E P/E 50.0x** ($3.563), FY27E 45.8x ($3.890), FY28E 40.6x. vs CSCO 32.9/22.5/34.2 and PANW 1166.5*/255.9/86.7 (*PANW P/E distorted by stub earnings). FTNT is 2.2x CSCO on earnings, 1.8x on FCF. PEG 1.6 on FY26 growth (32% EPS), but **5.0 on FY27 growth (9.2%)** — the growth-adjusted case collapses beyond 2026.

**Momentum (8/10) — genuinely strong, and very fresh.** 12-1 momentum **+56.3%**. Last 21 sessions alone **+37.8%**. Trailing 12-mo +115.4%. 52-wk range $73.55–$197.13; spot sits at the **85th percentile** of range, −9.6% off the high.

**Quality (9/10) — the standout.** ROE 149.8%, ROIC 93.3%, GP/Assets **52.66%** (top-decile Novy-Marx), accruals **−7.1%** (cash conversion well above accounting earnings — negative accruals in 4 straight years: −14.0/−10.9/−5.3/−7.1%). Gross margin 80.5%, operating margin 30.7% (FY23 23.4% → FY25 30.7%). Piotroski **F-Score 5/9** (moderate): fails on leverage, equity change, and gross-margin improvement.

⚠️ ROE/ROIC are **not comparable cross-sectionally** — book value is $1.62/share (P/B 110), equity shrunk by buybacks. **GP/Assets is the reliable quality read, and it still ranks #1 in the comp set.**

**Low Vol (5/10) — beta looks defensive, drawdown does not.** Ann. vol **55.63%**, beta vs SPY **0.937** (only sub-1.0 beta in comp set: CSCO 1.25, PANW 1.20), max DD **−38.98%** (worst in comp set: CSCO −29.8%, PANW −26.3%). Low beta, high total risk — this is *idiosyncratic* vol, not market vol.

**Earnings Revision (3/10) — negative through Q3, just inflected.** Oct 29, 2026 print: stock **−20.1% in one session** ($174.08 → $139.10) with six PT cuts in a day (RBC $205→$165, DB $160→$130, Stifel $175→$140, Piper $175→$140, Wedbush $155→$140, Scotiabank $163→$140). Dec 3–4: **+20.3% in two sessions** (147.84 → 178.25) on a Scotiabank upgrade to Sector Outperform, PT $140→**$240**. Net 3-month revision direction: **negative**, with one week of sharp positive reversal. Consensus PT cluster ($130–165) is now **below spot**; $240 is a lone outlier.

---

### 2. Price Statistics (252d, vs SPY)

| Metric | Value |
|---|---|
| Annualised return | **+117.29%** (verified: +115.4% actual) |
| Annualised volatility | **55.63%** (≈3.5x SPY) |
| **Beta** | **0.941** (vol tool: 0.937) |
| **Alpha (annualised)** | **+111.66%** |
| R² | **0.0742** |
| **Sharpe** (rf=0%) | **2.075** (vol tool: 2.166); 2.00 at rf=4% |
| **Sortino** | **2.81** |
| Max drawdown | **−38.98%** (Oct 9 → Nov 6, 2026) |
| 12-1 momentum | **+56.3%** |
| Trailing 1-month | **+37.8%** |

**Statistical caveats (important):** R² of 0.074 is extraordinarily low for a large-cap — 93% of FTNT's variance is unexplained by the market. Consequently:
- **Beta 0.94 has a 95% CI of roughly 0.52–1.36** — statistically indistinguishable from 1.0 (t vs 1.0 = −0.3).
- **Alpha's t-stat is only ≈2.0** (SE ≈ 54pp). The +111.66% alpha is directionally real but *marginally* significant and highly fragile — it is almost entirely idiosyncratic, not factor-driven.

---

### 3. Composite Quant Signal: **NEUTRAL (6.3/10)**

Weights: Quality 30%, Momentum 30%, Value 20%, Low Vol 10%, Revisions 10%.

Quality (9) and momentum (8) are both top-tier and their concurrence is historically the strongest two-factor combination. **But the composite is capped by valuation and by what actually drove the return:**

> **Return decomposition: 12-month +115% = ~108pts multiple expansion + ~7pts EPS growth.**
> Dec 2025: $82.76 / $2.42 = 34.2x. Today: $178.25 / $2.42 = **73.7x**. FY2025 diluted EPS grew just **+6.2%** (net income $1.853B) on revenue +14.2% — operating income rose 15.6% but tax/other items absorbed the difference.

This is a pure re-rating, not an earnings compounding story. It upgrades the *risk* profile without upgrading the *fundamental* case. Quality + momentum justify holding; 73.7x trailing with decelerating EPS growth justifies not adding.

---

### 4. Key Quant Risk Flags

1. **🔴 Multiple-expansion exhaustion** — 100% of the trailing return is re-rating (34x → 74x). No earnings cushion: a de-rate to 50x (still the forward multiple) implies −32%.
2. **🔴 Short-term reversal risk (highest conviction flag)** — +37.8% in 21 sessions, +11.3% and +8.3% in the final two days. The 12-1 momentum score deliberately excludes this window, so the reported +56.3% **understates how young the move is**; fresh catalyst-driven spikes are the classic reversal setup.
3. **🟠 Event fragility / revisions still net negative** — a −20.1% one-day gap on Oct 29 proves the stock is priced for perfect execution. Six PT cuts within one day. Consensus PTs now sit *below* spot.
4. **🟠 Alpha is statistically marginal** — t ≈ 2.0, R² = 0.074. One quarter explains most of the 12-month alpha; treat the 111% alpha as non-persistent.
5. **🟠 Drawdown asymmetry** — −39.0% peak-to-trough *during a +115% year*, at 0.94 beta. Vol of 55.6% means position sizing must be ~40% of a market-beta equivalent for equal risk contribution.
6. **🟡 Quality-metric distortion** — ROE 149.8%/ROIC 93.3% inflated by a $1.62 book value. Piotroski only 5/9.
7. **🟡 Factor data gaps** — momentum rank and peer momentum invalid (stale feed, n=3 effective); revision score invalid (period mismatch). Confidence in the momentum *rank* and revision *score* is low; confidence in quality and value is high.
8. **🟢 Liquidity — no concern** — ~5–10M shares/day (~$1B+ notional), no crowding or slippage issue.

**Bottom line:** A genuinely high-quality, high-momentum name with negative accruals and 80% gross margins — trading at a price that already discounts a flawless 2027. **Neutral: hold quality exposure, but the quant evidence does not support initiating at $178.**
