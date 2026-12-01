# Quant Analyst

- Symbol: ZS
- Elapsed: 48.1s

---
## ZS — Zscaler, Inc. | Quantitative Factor Report

**Critical context that invalidates the raw factor output:** On **2026-11-23** CrowdStrike (CRWD) agreed to acquire ZS in an **all-stock deal at 1.135 CRWD shares per ZS share** (~$43.9B, ~34% premium). ZS closed $260.46 on 2026-11-30; CRWD closed $235.24. **Live deal value = 1.135 × $235.24 = $266.99**, i.e., a **+2.51% gross spread**. ZS is no longer a factor bet — it is a merger-arbitrage position / CRWD share proxy. Factor scores below are reported as requested but are **look-through, non-actionable** for the equity.

### 1. Factor Scores Table

| Factor | Score | Sector Rank | Signal |
|--------|-------|-------------|--------|
| Value | 2 / 5 | 1 of 3 (PANW, CRWD, ZS) | **Expensive absolute, least-bad relative.** EV/EBITDA 215.0x vs PANW 221.5x, CRWD 1,267.9x. P/FCF 48.96 vs 75.04 / 179.95. P/B 16.06, P/E −667.85 (loss-making → meaningless). Extreme on any absolute anchor. |
| Momentum | 4 / 5 | **1 of 5** (CRWD +31.6%, PANW +4.7%, NET +0.6%, FTNT −9.8%) | **Buy on tape — but event-contaminated.** 12‑1 return +35.94%; the Nov 23 gap (+$34.42 close-to-close, +18%) is ~96% of the last 30 days' move. Pre-deal (Nov 20) close was $194.82. Residual pre-announcement momentum is weak. |
| Quality | 2 / 5 | 1 of 2 (vs CRWD) | **Low.** ROE −2.43%, ROIC −2.99%, ROA −0.80%, GP/assets 0.327, Piotroski F **5/9** (fails F1 negative ROA, F3 ROA deterioration, F7 dilution). Accruals ratio −0.152 reads "high quality" but is an **artifact** of SBC-heavy comp (OCF $1.13B vs NI −$63M), not genuine earnings quality. FCF is real: ~$852M, 25% margin. |
| Low Vol | 1 / 5 | n/a (peer vols not pulled) | **Worst-in-class volatility.** 252d vol **76.0%**, 504d vol **61.8%**, beta 1.257 (252d) / 1.271 (504d), max drawdown **64.9%** over 504d vs 32.9% over 252d. Post-close, vol and beta should converge to 1.135 × CRWD. |
| Earnings Revision | n/a — **tool artifact** | n/a | Tool returned **+57.33% "upgrade."** This is **not a revision**: it compares FY**2031** EPS ($11.32) against FY**2030** EPS ($7.195) — different periods, not the same period 3 months prior. Discard. See §4. |

### 2. Price Statistics

| Metric | 504d (2y) | 252d (1y) |
|---|---|---|
| Alpha vs SPY (ann.) | **−10.82%** | — |
| Beta vs SPY | 1.274 | 1.257 |
| R² | **0.0821** | — |
| Annualized return | 7.56% | — |
| Annualized vol | 61.81% | 76.02% |
| Sharpe (rf=0) | **0.121** | 1.42 |
| Sortino (rf=0) | **0.145** | — |
| Max drawdown | **−64.89%** | −32.94% |

**Alpha is not statistically significant.** SE(α) ≈ 62.28 / √2 × √(1−0.082) ≈ **42.3%**. t = −10.82 / 42.3 ≈ **−0.26**. R² of 8.2% means 92% of ZS variance is idiosyncratic — SPY explains almost nothing, so beta 1.274 is a poorly-conditioned estimate. The apparent "Sharpe 1.42 / +35.94% momentum" turnaround is **entirely an M&A gap**; the two-year record (7.56% return for 62% vol, 65% drawdown) is poor.

### 3. Composite Quant Signal: **NEUTRAL (HOLD — arbitrage, not fundamental)**

- **Standalone factor composite:** Sell/Below-market — negative ROIC, 215x EV/EBITDA, −10.8% alpha, bottom-quintile volatility, F-score 5.
- **Actual actionable signal:** merger arbitrage. At $260.46 vs $266.99 deal value, the **2.51% gross spread** implies the market prices **≈91%+ probability of close** (break-even: p×25.2% downside = (1−p)×2.51% → p ≈ 90.9%, where downside is the $194.82 pre-deal price, −25.2%). Return is capped at the exchange ratio and **uncorrelated with every factor above**.

### 4. Key Quant Risk Flags

1. **Deal-break asymmetry (dominant risk):** +2.5% upside to close vs **−25%** on break. Poor payoff; only justified if close probability is genuinely >91%. Antitrust risk is material (cybersecurity platform consolidation; both are top-tier).
2. **Momentum reversal risk:** the +35.94% is a one-day gap. Signal is unreproducible and will decay to zero on close; post-close the equity ceases to exist.
3. **Earnings-revision data is unusable:** tool compares FY2031 to FY2030. Separately, FY2029 consensus EPS spans **$1.53 – $11.77** (low/high) on 9 analysts, and FY2030/FY2031 estimates carry only **5–7 analysts**. Dispersion of >7x on a near-term year means no revision signal can be inferred. Confidence: **very low**.
4. **Price targets are stale/inconsistent:** Oct 7 cluster raised to $240–285; Nov 24 saw six downgrades (Macquarie, Wedbush, Morgan Stanley, Stifel, Jefferies, TD Cowen, Bernstein) as price converged to deal value. Median PT ≈ $260 ≈ spot — targets now describe the deal, not fundamentals.
5. **Peer-set weakness (sample bias):** "Technology" sector returns ~50 mega-caps spanning semis, hardware, and software — an invalid comparison set. I substituted a hand-built security-software peer group of **n=4** (PANW, CRWD, FTNT, NET). Ranks on value (n=3), quality (n=2), and low-vol (n=1, none available) are **not statistically meaningful** and should be read as directional only.
6. **Factor crowding:** ZS was a high-multiple, high-beta growth name with ~$1.2B/day turnover — well-hedged now by the deal, but the pre-deal factor exposure (long quality-growth/short value) is exactly the crowded side that unwound in the 64.9% drawdown.

**Bottom line:** ZS's quant profile is decoupled from its fundamentals. The only live numbers that matter are the **1.135 exchange ratio, the 2.51% spread, and the ~91% implied close probability.** Evaluate as merger arbitrage with CRWD as the underlying risk, not as a factor position.
