# Quant Analyst

- Symbol: FLUT
- Elapsed: 37.8s

---
## FLUT — Flutter Entertainment plc | Quantitative Factor Report
**Price $71.16 (30-Dec-2026) · Mkt cap $12.74B · EV $22.23B · Net debt ~$9.49B · 179M sh**

---

### 1. Factor Scores Table

Peer group = gaming operators (FLUT, DKNG, MGM, CZR). **The `get_sector_peers` feed returned Consumer Cyclical mega-caps (AMZN, TSLA, HD, MCD, TM) — not comparable to a sportsbook/iGaming operator. I substituted the true peer set and ranked against it.**

| Factor | Score (−2…+2) | Sector Rank | Signal |
|---|---|---|---|
| **Value** | **+1** | **2 of 4** | Mildly attractive |
| **Momentum** | **−2** | **4 of 4** | Strongly negative |
| **Quality** | **−1** | **3 of 4** | Weak |
| **Low Vol** | **−1** (signal rejected) | n/a | Artifact — see flag #1 |
| **Earnings Revision** | **−2** | n/a | Downgrades (tool output invalid — see flag #2) |

**Value detail:** EV/EBITDA 11.63x (2nd cheapest of 4 vs CZR 9.61, DKNG 29.44, MGM 36.68); P/FCF 11.81x (2nd vs MGM 6.10, CZR 11.89, DKNG 13.29); P/B 1.31x (BVPS $54.18 — only peer with a meaningful positive book); EV/Sales 1.36x. P/E of −41.1x is not interpretable (TTM EPS −$1.73).

**Quality detail:** ROE −3.92% (3rd of 4), gross profit/assets 25.3% (**2nd best**, Novy-Marx quality is genuinely decent), accruals ratio −5.34% (negative = cash earnings exceed accounting earnings — a real positive). But operating margin collapsed to **0.22%** (from 6.19% in 2024) and Piotroski F-Score is **3/9 (Weak)**.

**Momentum detail:** 12-1 momentum **−21.2%** (worst of 4: CZR −1.1%, MGM −11.3%, DKNG −19.4%); 6-month **−14.6%**. Both windows negative and confirming.

**Revision detail:** 8 of 9 price targets were **cut** between 22-Oct and 5-Nov-2026 (Wells Fargo $86, Citizens $116, Stifel $124, UBS $130 from $140, Craig-Hallum $95 from $100, MoffettNathanson $92 from $105); only BTIG raised ($96). Consensus PT mean **$111.90** (median $106) vs $71.16.

---

### 2. Price Statistics

| Metric | 252-day | 504-day |
|---|---|---|
| Alpha (annualised) | **−46.98%** | **−93.16%** |
| Beta vs SPY | **0.292** | 0.563 |
| R² | **0.0101** | 0.0307 |
| Annualised return | −40.15% | — |
| Annualised volatility | 48.85% / 49.23% | — |
| **Sharpe** | **−0.815** | — |
| **Sortino** | **−1.258** | — |
| Max drawdown (tool) | −41.1% | — |

**Directly computed from the raw price series:**
- 1-year total return (30-Dec-25 → 30-Dec-26): **−67.3%** ($217.46 → $71.16)
- 2-year (2-Jan-25 → 30-Dec-26): **−72.1%** ($254.64 → $71.16)
- Calendar-2026 peak-to-trough: **−70.8%** ($226.56 on 6-Jan → $66.19 on 25-Nov)
- Off the 25-Nov low: **+7.5%** (early stabilisation, not yet a trend reversal)

**Correlation matrix (252d):** FLUT–DKNG **0.697** · FLUT–MGM 0.378 · FLUT–CZR 0.045 · FLUT–SPY **0.100**

---

### 3. Composite Quant Signal: **SELL** (one notch shy of Strong Sell)

Weighted: Value +1, Momentum −2, Quality −1, Low Vol −1, Revision −2 → composite **−5.5 / ±10 (−0.55σ)**.

**Why not Strong Sell:** the value leg is real (1.36x EV/Sales, 11.8x FCF, 1.31x book), cash conversion is genuinely strong (OCF +$1.184B vs net income −$380M), and 2025 revenue still grew **+16.6%** to $16.38B. This is a de-rating on earnings quality and leverage, not an accounting or demand-collapse story.

**Why not Buy:** momentum and revisions — the two most predictive factors in my framework — are both at maximum negative, and they are confirmed by the tape rather than contradicted by it.

---

### 4. Key Quant Risk Flags

**1. The low-volatility factor is contaminated — do not act on it.** FLUT screens with a beta of 0.292, which any naive low-vol screen would read as "defensive." It is not. Realised volatility is **48.9% — roughly 3.5x the market.** The low beta is an artifact of near-zero correlation with SPY (ρ = 0.100, R² = 1.0%), not of low risk. With R² = 0.01 and n = 252, the standard error on beta is ≈0.24, so **beta is statistically indistinguishable from zero (t ≈ 1.2)**. The same applies to alpha: at 49% vol, the standard error of the annualised mean return is ~49%, so **neither the −47% nor the −93% alpha is statistically significant** — the decline is fully within the noise band of this stock's own volatility. Sample size is adequate; signal-to-noise is not.

**2. The earnings-revision score of +13.16% is methodologically invalid.** The tool compared the **FY2030** EPS estimate ($12.36) against the **FY2029** estimate ($10.923) and labelled the difference a "revision." That is a five-year growth rate between two different forward periods, not a revision of the same period. I have discarded it and substituted the price-target evidence, which points the opposite way (8 of 9 cuts). Flagging this because a naive read would flip the composite to Neutral.

**3. Leverage and interest coverage.** Net debt ~$9.49B = **5.0x** 2025 GAAP EBITDA ($1.911B). Interest expense $588M against EBIT of $394M → **interest coverage 0.67x**; against operating income of $36M it is ~0.06x. This is the single most important non-price risk.

**4. Peer contagion / factor crowding.** FLUT–DKNG correlation of **0.697** means these are effectively one position. Any gaming-sector allocation is concentrated, not diversified.

**5. Estimate reliability is poor.** FY2028 consensus EPS ranges **$3.41 to $16.02** — a 4.7x spread — and analyst coverage decays with horizon (14 analysts on FY2026 → 5 on FY2030). Consensus FY2025 EPS was **$7.59**; the actual print was **−$1.73**. A bull case built on FY2027–28 estimates ($5.74 / $7.91, implying 12.4x / 9.0x) requires a recovery that this management team has not yet demonstrated.

**6. Liquidity is adequate, not a constraint** — median daily volume ~2.5M shares (~$180M), with identifiable event spikes (15.8M on 5-Aug-26, 22.0M on 27-Feb-26).

---

**Data gaps:** peer low-vol and revision scores not retrieved (budget); the $1.911B GAAP EBITDA differs sharply from the $3.82B FY2025 consensus EBITDA estimate in the estimates feed, almost certainly GAAP vs. adjusted — **on adjusted EBITDA the EV/EBITDA would be ~5.8x, materially changing the value read.** This reconciliation should be resolved before the value leg is relied upon.
