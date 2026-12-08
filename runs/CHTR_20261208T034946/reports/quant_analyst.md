# Quant Analyst

- Symbol: CHTR
- Elapsed: 63.8s

---
## CHTR — Quantitative Factor Profile
**Price $160.02 (2026-12-07) · Mkt cap ~$22.0B · EV ~$118.7B**

### ⚠️ Data Integrity Caveats (read first)
1. **Beta/alpha vs SPY is unusable.** Reported beta −0.058 with R²=0.0002. The correlation matrix shows *every* name in the set has ~zero/negative SPY correlation (CHTR −0.015, CMCSA −0.007, VZ −0.184, T −0.149) while peer-to-peer correlations are sane (VZ–T 0.82, CHTR–CMCSA 0.74). The SPY return series is date-misaligned. **I substituted CMCSA (r=0.74) as benchmark proxy** — results are credible.
2. **The earnings-revision score is an artifact.** The tool reports +27.55% "upgrade," but it is comparing FY2030 EPS ($77.09) against FY2029 EPS ($60.44) — *different periods*, not a revision of the same period. I reject it and substitute observed price-target flow.
3. Analyst coverage is thin (2–9 analysts on out-year EPS); FY2028 EPS range is $28.97–$86.11 (a 3× spread). **No statistical power** on revision signals.

### 1. Factor Scores
| Factor | Score | Sector Rank (of 5) | Signal |
|---|---|---|---|
| **Value** | P/E 4.42 · EV/EBITDA 5.60 · P/FCF 4.99 · P/B 1.07 | **1–2 (top quintile)** | **Strong Buy** |
| **Momentum** | 12-1 ≈ **−41%** (tool: −20.4%) | **5 (worst)** | **Strong Sell** |
| **Quality** | ROE 24.3% · GP/Assets 0.1645 · Accruals −0.0719 · ROIC 11.3% · F-Score 7/9 | 3 (mid) | **Neutral** |
| **Low Vol** | Vol 60.8% · Beta 1.31 · Max DD 58.2% | **5 (worst)** | **Strong Sell** |
| **Earnings Revision** | Target cuts: UBS $235→$140, DB $215→$150, Bernstein $150→$120, RBC $160→$150; Wolfe→Underperform | **5 (worst)** | **Sell** |

**Value detail (peer set CMCSA/VZ/T/TMUS):** CHTR has the lowest P/E in the group (4.42 vs 4.67 / 12.0 / 7.56 / 17.37) and 2nd-cheapest EV/EBITDA and P/FCF. Caveat: its only true peer, CMCSA (4.67 P/E, 4.19 EV/EBITDA), is *equally* cheap — the whole cable complex is discounted for structural decline. This is a **value-trap signature**, not a mispricing.

**Quality detail:** The "low" quality label is driven entirely by gross profit/assets (0.1645, rank 4/5) — a capital-intensity artifact of cable. The other components are genuinely strong: highest ROE in the group (24.3%), best accruals (−0.0719, i.e. cash earnings exceed reported), F-Score 7/9. **But ROE is leverage-distorted** — ROA is only 3.23%, and net debt is ~$96.7B against a $22.0B equity value. ROIC has been flat at ~11.1–11.5% for four years: no capital-efficiency improvement.

### 2. Price Statistics
| Metric | 252-day | 126-day |
|---|---|---|
| Annualised return | −25.78% | **+66.16%** |
| Annualised vol | 61.62% | 58.24% |
| **Sharpe** | **−0.418** | **+1.136** |
| **Sortino** | **−0.53** | **+2.266** |
| Max drawdown | **−58.24%** | — |

- **Beta vs CMCSA: 1.314**, R² 0.557, **alpha −9.65% annualised** — negative alpha on 56% of variance explained, so the underperformance is *not* just sector beta.
- **Estimated beta vs SPY: ~1.1–1.2** (via 1.31 × CMCSA's market beta). Treat the reported −0.058 as corrupt.
- **Peak-to-trough: $427.25 (2025-05-16) → $102.18 (2026-10-26) = −76.1%.** The 58% figure is only the trailing-year window.
- Current price is **+56.6% off the October low** — a violent short-covering rally, which is why 126-day Sharpe (+1.14) diverges so sharply from 252-day (−0.42).

### 3. Composite Quant Signal: **SELL**
Value is the single genuinely exceptional score, but it is contradicted on four of five factors. A stock cannot earn a Buy from a 4.4× P/E when momentum is −41%, beta is 1.31, vol is 61%, and analysts are cutting targets by 30–40% in a single note. **The numbers say the cheapness is compensation for risk, not an edge.**

### 4. Key Quant Risk Flags
- **Momentum reversal risk (two-sided):** −76% peak-to-trough yet +57% off the low in seven weeks. High probability of a violent counter-trend move in either direction; position sizing should reflect 61% vol, not the headline P/E.
- **Factor crowding:** CHTR and CMCSA both screen top-quintile cheap on identical metrics — a classic deep-value cluster that has de-rated together. Long CHTR is partly a levered bet on cable sentiment.
- **Leverage/quality trap:** $96.7B net debt vs $22.0B equity. EV/EBITDA of 5.6 is far less striking than P/E of 4.4; the equity is a thin residual on a large, slowly-shrinking asset base.
- **Liquidity:** adequate but deteriorating — several 8–18M share volume days (vs ~1.5M normal) mark distribution and forced selling.
- **Estimate dispersion:** FY2028 EPS range $28.97–$86.11 with 6 analysts. Any "consensus" here is not a consensus.
- **Small-sample flags:** 126-day Sharpe/Sortino rest on ~6 months and one V-shaped reversal — not statistically meaningful. Revision scores rest on 2–9 analysts.
