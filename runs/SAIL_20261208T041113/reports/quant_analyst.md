# Quant Analyst

- Symbol: SAIL
- Elapsed: 115.6s

---
## SAIL (SailPoint, Inc.) — Quantitative Factor Report
**As-of: 2026-12-07 close \$23.57 | Mkt cap \$13.24B | EV \$12.90B | Fiscal YE 31-Jan**

⚠️ **Data reconciliation first.** Two feeds disagreed and I resolved it before ranking anything. The derived-metric feed prices SAIL at \$23.57; my first OHLCV pull (truncated at 2026-02-20) showed \$14.19. The tail pull confirms **"now" = 2026-12-07, close \$23.57**, matching the profile and the last analyst PT (Cantor, 2026-12-04, PT \$30 at \$27.46). There is **no data error** — but the stock's path matters enormously: **\$13.72 (Feb-2026 low) → \$27.46 (2026-12-03) → \$23.57 (2026-12-07), −14.2% in two sessions.** That single week drives most of the statistics below.

### 1. Factor Scores

| Factor | Score (raw) | Sector Rank (quintile, Tech) | Signal |
|---|---|---|---|
| **Value** | P/E −45.3 (neg EPS −0.52); EV/EBITDA −142 (EBITDA −\$90.6M); P/FCF **256x**; P/S 12.4x; **P/B 1.94x** (BVPS \$12.18) | **Q5 (bottom)** | **Strong Sell** |
| **Momentum** | 12-1 = **−6.06%** (vs OKTA −2.44%) | Q3 | Sell (negative) |
| **Quality** | ROE −3.94%; GP/Assets **0.091** (vs OKTA 0.233); accruals −0.045 (good); **F-Score 6/9** | Q4 | Sell (low) |
| **Low Vol** | Vol **71.95%** ann.; beta 1.21 (SPY, R²=0.074) / vendor 2.08; max DD 36.6% | **Q5 (bottom)** | **Strong Sell** |
| **Earnings Revision** | +23.92% on FY2030 EPS — **n = 1 analyst**, not investable | Q2 (see caveat) | Buy, **low confidence** |

**Revision detail — the headline score is unusable, the PT tape is usable.** The +23.92% revision compares FY2030E EPS \$0.63 vs \$0.508 — a single covering analyst, five years out. Statistically meaningless. What *is* real: eight consecutive **target raises** Sept→Dec 2026 (Scotiabank 19→22, Baird 22→25, BofA 22→24, Truist/Cantor 27, Oppenheimer 30, BTIG→25, Cantor→30). Mean PT **\$26.25**, median \$26.50 → **+11.4% vs spot**. Note the targets were set at prices \$18.53–\$27.46 — several are already stale relative to the 12/3 spike-and-fade.

### 2. Price Statistics

| Metric | 252-day | 126-day |
|---|---|---|
| Annualised return | +79.81%* | — |
| Annualised vol | 72.31% | 71.01% |
| **Sharpe** | **1.104** | 1.650 |
| **Sortino** | **1.787** | — |
| Beta vs SPY | 1.213 | 1.248 |
| **Alpha (ann.)** | **+79.53%** | — |
| R² vs SPY | **0.074** | — |
| Max drawdown | 36.64% | 17.87% |

\*The +79.81% is **not** a straight 252-day compounded return — \$23.57 vs the ~\$20.24 close 12 months prior is **+16.5%**. The gap implies partial-window/arithmetic annualisation over a series beginning near the Feb-2026 \$13.72 low (+71.8% since). Use the price anchors, not the annualised figure.

**Statistical reliability — the most important line in this report:**
- **Alpha is not significant.** With R² = 0.074 and 72% vol, se(alpha) ≈ 70% annualised → **t ≈ 1.14**, 95% CI roughly **−57% to +216%**. The +79.5% alpha is indistinguishable from noise. Do not cite it as skill.
- **Beta is barely identified.** se(β) ≈ 0.27 → 95% CI ≈ **[0.68, 1.75]**. The vendor β of 2.079 sits at the CI edge. Both estimates are fragile.
- **Sharpe/Sortino are window-artefacts.** Sortino/Sharpe = 1.62 because downside vol < upside vol in a series containing a +17.6% gap day. Strip 2026-12-03 and both collapse.
- **Risk is sector, not market.** Correlation **OKTA 0.72, PANW 0.65, MSFT 0.34, SPY 0.27**. SAIL is a high-beta *identity-security* trade, not an equity-market beta trade — the SPY beta is the wrong risk model.

### 3. Composite Quant Signal: **NEUTRAL** (high-risk; 2 of 5 factors at Strong Sell)

Value Q5, Quality Q4, Low-Vol Q5 against a Q3 momentum and a positive-but-thin revision signal. For a factor portfolio the z-score composite is **negative** — SAIL is a long-duration, negative-EBITDA, goodwill-heavy 22-month-old IPO; it fails every style screen except revision. The only genuine quant merit is FCF-positive status (\$51.8M, 4.8% margin) and an EV/EBITDA path collapsing fast on estimates (25.5x FY27E, 24.0x FY28E, 22.1x FY29E), plus ~\$340M net cash.

**If held, it is a momentum/revision trade, not a value or quality holding** — and its own momentum signal is negative.

### 4. Key Quant Risk Flags

1. **Distribution after the gap — highest-priority flag.** 12/03: +17.6% to \$27.46 on 10.2M shares; 12/04 −4.3%; 12/07 −10.3% to \$23.57 on 12.0M shares (3x normal volume). The entire earnings move has been retraced. Classic momentum-reversal setup, and 12-1 momentum is already **−6.06%**.
2. **Fundamental quality deterioration beneath the growth.** Revenue +24.3% (FY26 \$1,071M) but operating margin worsened to **−28.7%** from −21.9%, EBITDA flipped to **−\$90.6M** from +\$47.3M, SGA at **72% of revenue**. Gross margin flat at 64.5% (F-Score marks 0 on GM improvement).
3. **Value metrics are degenerate, not cheap.** Negative P/E and EV/EBITDA carry no information. P/FCF 256x and P/S 12.4x mean there is no cash-flow valuation floor. P/B 1.94x is flattered by IPO-raised book equity, and GP/Assets of 0.09 says that book is mostly goodwill, not earning assets.
4. **Factor crowding / sector co-movement.** 0.72 with OKTA, 0.65 with PANW. A de-rating in identity security transmits ~1:1; there is no diversification benefit here.
5. **Short sample.** 22 months of trading (IPO 2025-02-13). No full cycle, no through-cycle factor loadings, no reliable beta. Any backtest is statistically empty — flagging sample size explicitly per mandate.
6. **Peak-to-trough drawdown ~47%.** \$25.70 (2025-02-18) → \$13.72 (2026-02-04). The 36.6% tool figure understates the true risk experienced in SAIL's short life. At 72% annualised vol, position size should be roughly one-quarter of a 20%-vol name for equal risk contribution.
7. **Dilution.** Shares 83.7M → 561.9M post-IPO; F-Score flags 0 on dilution. Count is now stable, but the equity base was reset.
8. **Liquidity is adequate, not a constraint.** ~4.2M shares/day ≈ \$100M turnover; no liquidity flag.

**Gaps:** true same-industry peer multiples for private/other identity-security names and full balance-sheet detail were not pulled within budget; value/quality quintile ranks use the largest-cap Technology peer set plus OKTA/PANW as closest comps, so treat sector ranks as directional beyond Q1/Q5.
