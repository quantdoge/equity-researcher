# Quant Analyst

- Symbol: OC
- Elapsed: 56.4s

---
## OC (Owens Corning) — Quantitative Factor Report
*Data as of last close 2026-12-08: $131.22 | Mkt cap $10.95B | EV $16.75B | Net debt $5.80B*

**Critical data caveat up front:** FY2025 (end 12/31/25) carries a ~$1.36B non-cash write-down — net income **−$522M** while operating income was **+$1,720M**. Every trailing metric built on net income (P/E, ROE, F-Score, "quality") is therefore *mechanically broken*. I report both reported and normalized figures and do **not** take the raw scores at face value.

### 1. Factor Scores

| Factor | Score | Sector Rank | Signal |
|---|---|---|---|
| **Value** | P/FCF **11.4x** (8.8% FCF yield); EV/EBITDA **15.9x reported → ~6.9x normalized**; fwd P/E **17.0x** (2026E $7.74), **15.7x** (2027E $8.34); P/B 2.81; div yield 2.44% | **1 of 4** (vs MAS/MHK/AWI) | **Strong Buy** — cheapest on FCF; peer P/FCF: MHK 14.8, MAS 20.7, AWI 31.7 |
| **Momentum** | 12-1 **+9.2%** (my calc, 111.11→121.31); provider reports **−10.6%** | **3–4 of 4** (MAS +17.8, MHK +20.6, AWI +2.5) | **Sell/Underweight** — clear laggard; −16.8% since Aug-26 peak of $157.81 |
| **Quality** | ROIC **17.1%** (−tax ≈13.5%), down from 19.6%/22.2%/23.1% (FY24/23/22). GP/assets 0.222 (FY24 0.234). ROE −13.4% *impaired*; normalized ~12–16%. F-Score **3/9** | **3 of 4** (MAS 0.517 GP/A, AWI 0.342, MHK 0.188) | **Neutral** — genuinely high ROIC but on a 3-yr declining trend; margins compressing with revenue −8% |
| **Low Vol** | Vol **46.7%**, beta **1.32**, max DD **−30.3%** | Bottom quintile | **Strong Sell** — 1.3 beta + 47% vol is the opposite of this factor |
| **Earnings Revision** | Provider: **+27.2% "upgrade"** — **INVALID** | n/a | **Broken signal** — see flag below |

**Accruals:** −0.178 (flagged "high quality") — this is an *artifact* of the non-cash charge (OCF $1,786M vs NI −$522M). Real cash conversion is still good (adj. NI ~$1.1B vs OCF $1,786M), but the magnitude is meaningless.

### 2. Price Statistics

| Metric | Provider | My Reconciliation |
|---|---|---|
| Alpha (ann., vs SPY) | **+16.07%** | Overstated (see note) |
| Beta (vs SPY) | **1.32** (R² **0.209**) | ✓ Reliable — matches 1.317 & profile 1.282 |
| Sharpe | 0.96 | **~0.43** on actual +20.3% geometric return / 46.7% vol |
| Sortino | 1.88 | Directionally favorable; magnitude unreliable |
| Ann. vol | 46.9% | ✓ Consistent with price series |
| Max drawdown | **−30.29%** | ✓ Verified: $157.81 (8/11/26) → $110.48 (10/14/26) = −30.0% |
| 12-mo total return | +45.0% (provider) | **+20.3%** (109.05 → 131.22) |

**Alpha/beta quality:** R² of 0.209 means only 21% of variance is market-explained — **79% idiosyncratic**. Alpha of +16% cannot be trusted at this R²; the honest read is an unimpressive risk-adjusted profile.

### 3. Composite Quant Signal: **NEUTRAL** *(value-tilted, not trend-following)*

Genuine deep-value characteristics (11.4x FCF, 17% ROIC, 8.8% FCF yield) offset by negative momentum, high beta/vol, deteriorating margins, and rising leverage. This is a **statistical value trap candidate** — cheap for reasons the numbers confirm (revenue −8%, EBIT coverage 9.9x→6.7x). Not a Strong Buy on any composite that weights all five factors.

### 4. Key Quant Risk Flags

1. **⚠️ Earnings-revision score is mathematically invalid.** The tool compared FY**2028E** ($10.61) against FY**2027E** ($8.34) — a period mismatch, not a 3-month revision. The +27.2% "upgrade" is spurious. Worse, FY2025 consensus was $12.21 vs actual **−$6.26**; 2026 "revision momentum" will be optically massive purely from lapsing the charge. **Do not trade this signal.**
2. **⚠️ Impairment risk is live, not historical.** Goodwill/intangibles = **$4,214M = 32% of assets**, and they just took a $1.36B charge (Masonite/Doors). A second impairment is the highest-probability path to further "quality" degradation.
3. **Leverage re-rating risk.** Net debt $5.80B, net debt/equity **1.49x** (from 1.03x). Net debt/clean EBITDA 2.4x — but **3.5x on 2026E consensus EBITDA of $1,664M**. Consensus expects EBITDA to *halve* vs FY25's $2,414M; either the consensus or the trailing figure is on a different basis — unresolved, and it materially changes the EV/EBITDA multiple (6.9x vs 10.1x). **Flagging as a definitional gap.**
4. **Capital allocation risk:** FY25 buybacks $815M + dividends $232M = $1,047M vs FCF $962M = **109% of FCF**, debt-funded. Unsustainable at these EBITDA levels.
5. **Data integrity issues:** (a) BLD shows ≈0 or negative correlation with *every* name including SPY (−0.003) — series is stale/corrupted, excluded from peer work. (b) Provider's 12-1 momentum (−10.6%) is irreconcilable with the raw price series (+9.2%); I used the raw series. (c) MAS ROE of 1080% is a near-zero-equity artifact, not quality.
6. **Small sample sizes:** FY2028E has only **5 analysts**; 2026E only 9–10. Revision-based inference is underpowered. 252-day window = one regime, one observation of the cycle — max drawdown and Sharpe are single-path estimates, not distributions.
7. **Factor crowding: low.** With momentum negative and vol high, OC screens out of most momentum/low-vol books — the opposite of crowded. But that also means no catalyst-driven flow support.
8. **Sector benchmark invalid:** the "Basic Materials" feed returned LIN/BHP/RIO/SCCO/NEM — miners and chemicals, not comparables. Cross-sectional ranks above use the correct construction-materials set (MAS, MHK, AWI), which I assembled manually.

**Bottom line:** the numerics support *cheap and cash-generative*, not *safe and inflecting*. Compare MAS (20.7x FCF but 0.517 GP/assets) — on the two factors institutions actually pay for (quality + momentum), OC loses to peers; on the one they get paid for (value), OC wins. That asymmetry is a Neutral, sized small, with an entry trigger on momentum stabilization.
