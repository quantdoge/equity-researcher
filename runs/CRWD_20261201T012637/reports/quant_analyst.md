# Quant Analyst

- Symbol: CRWD
- Elapsed: 45.1s

---
## CRWD — Quantitative Factor Scorecard
Price $235.24 | Mkt cap ~$242B | Technology / Software-Infrastructure (cybersecurity) | Latest FY: 2026-01-31

### 1. Factor Scores Table
Cross-sectional ranks vs. comms/security peers **PANW, FTNT, ZS, NET** (n=5). *Caution: n=5 makes quintile ranks coarse — treat as directional, not statistically precise.*

| Factor | Score / Raw | Sector Rank (n=5) | Signal |
|---|---|---|---|
| **Value** | P/E n.m. (‑1,470x, negative EPS); P/B 52.7x; EV/EBITDA 1,267.9x; P/FCF 180.0x; div yield — | **4–5 of 5** (worst EV/EBITDA; only NET more expensive on P/FCF) | **Strong Sell** |
| **Momentum** | 12‑1 return **+31.6%**; but 6‑month **‑0.67%** | **2 of 5** (ZS +35.9% only higher) | **Buy (decaying)** |
| **Quality** | ROE ‑3.63%; ROA ‑1.47%; ROIC ‑5.54%; GP/Assets 0.324; accruals ‑0.160; Piotroski **4/9** | **4 of 5** (only NET worse on ROE) | **Sell** |
| **Low Vol** | Ann. vol **62.0%**; beta 1.08; max DD 25.1% (1y) / 37.2% (2y) | **3 of 5** on vol, **2 of 5** on beta | **Neutral** |
| **Earnings Revision** | +14.98% (FY31 EPS $2.985 vs FY30 $2.596) | n/a — no peer revision data | **Buy (low confidence)** |

Peer raw comparison (Value/Quality): FTNT P/FCF 49.6, ROE +149.8%, GPA 0.527, **quality=high** · PANW 75.0x, ROE 1.1%, GPA 0.167 · ZS 49.0x, ROE ‑2.4%, GPA 0.327 · NET 443.6x, ROE ‑7.0%, GPA 0.268. CRWD sits mid-pack on gross profitability but bottom-tier on returns and multiples.

**Revision-metric caveat:** the +14.98% figure compares *FY2031* estimates to *FY2030* — that is a 4-year growth differential ($1.278 FY27 → $2.985 FY31 = 23.6% EPS CAGR; revenue $6.08B → $13.03B = 21.0% CAGR; implied FY31 EBITDA margin 36.2%), **not** a 3-month same-period revision. Only **5 analysts** cover FY31 (26–28 cover FY27/FY28), so this is statistically thin. Treat estimate-revision momentum as **unconfirmed**.

### 2. Price Statistics
| Metric | 252-day | 504-day |
|---|---|---|
| Ann. return | **+131.96%** | ~+60% (implied) |
| Ann. volatility | 62.54% | 53.42% |
| **Beta vs SPY** | 1.082 | 1.300 |
| **Alpha (ann.)** | +134.85% | +40.22% |
| R² | **0.079** | **0.114** |
| **Sharpe** | **2.11** | 1.13 |
| **Sortino** | **3.83** | n/a |
| Max drawdown | 25.06% | 37.18% |

- **Sharpe 2.11 / Sortino 3.83** is genuinely strong on the trailing year (Sortino/Sharpe of 1.81 confirms fat right-tail, thin left-tail in this window), but it is not repeatable: the vol-tool's alternate Sharpe of 2.375 uses a different annualization basis; I use 2.11 from the dedicated calculator.
- **Alpha is not statistically distinguishable from noise.** R² of 0.08 means ~92% of variance is idiosyncratic. Implied t-stat on alpha: **≈2.2 (1y)**, **≈1.1 (2y)** — below conventional significance over two years. The 1-year alpha of 135% is a single-event artifact, not a repeatable edge.
- Correlations (252d): PANW **0.867**, FTNT 0.683, ZS 0.623, NET 0.576, SPY **0.279**. Peer-basket average 0.69.

### 3. Composite Quant Signal: **NEUTRAL** (momentum-long, quality-short)
Top-quintile momentum and a positive (if unverified) estimate trend are offset by bottom-quintile value, below-median quality, meaningless GAAP earnings, and an alpha that fails significance. This is a **crowded, momentum-driven name**, not a factor-compounder. Upgrade to Buy requires 6-month momentum to re-accelerate and GAAP ROE to inflect; downgrade to Sell on any 12-1 momentum break below +10%.

### 4. Key Quant Risk Flags
1. **Momentum reversal risk (highest priority).** 12-1 is +31.6%, but the trailing **6 months are ‑0.67%**. Essentially the entire 12-month gain is >6 months stale — the classic signature of a rolling-over momentum factor. In a 62%-vol name, rank decay from 2/5 to 5/5 can happen inside a quarter.
2. **Factor crowding / no diversification.** CRWD–PANW correlation of **0.867** is near-substitute territory. Long CRWD is largely long the cyber basket; position sizing must be done at the basket level.
3. **Alpha insignificance.** Low R² (0.08–0.11) + wide alpha standard errors = the +135% alpha is noise-dominated. Do not attribute this to skill/factor edge, and do not extrapolate.
4. **Valuation asymmetry.** 180x P/FCF, 1,268x EV/EBITDA, 52.7x book, negative P/E. The 23.6% 4-year EPS CAGR needed to justify this is already the consensus — zero margin of safety on estimate cuts.
5. **Earnings-quality optics.** Accruals ratio of ‑0.160 looks excellent (OCF $1.61B vs net income ‑$162M), but the gap is largely **non-cash SBC add-back** — a real economic cost. Piotroski F7 = 0 (share dilution) confirms this; ROE has deteriorated 3.82% → ‑0.58% → ‑3.63% over three years.
6. **Beta instability.** 1.08 (1y) vs 1.30 (2y) vs archive 1.15 — hedge ratios will drift; use 1.15–1.30 for risk budgeting, not the 1-year figure.
7. **Drawdown window bias.** 1-year max DD of 25% understates risk; 2-year is 37.2%, in line with FTNT (39.0%) and worse than ZS/NET (~32–33%).
8. **Data gaps.** No peer revision scores (revision rank unavailable); FY31 estimates rest on 5 analysts; peer set n=5 supports ranks but not z-scores. Street PT median **$262.50** (+11.6% vs spot) from 12 notes dated Nov 2026 — directionally supportive, but a $209–$235 posting price range means much of that is already realized.
