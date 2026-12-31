# Quant Analyst

- Symbol: CRWV
- Elapsed: 36.5s

---
## CRWV — Quantitative Factor Report
**As of 2026-12-30 | Last close $53.82 | Mkt cap $30.07B | EV ≈ $90.8B (net debt $60.7B)**
Sector: Technology / Software–Infrastructure | IPO 2025-03-28 | ~1.75 yrs of price history only

---

### 1. Factor Scores Table

Peer cross-section = {CRWV, MSFT, NVDA, AMD, MU} (n=5 — see caveat). Score = 0–100 within-set percentile, higher = more attractive.

| Factor | Score | Sector Rank | Signal |
|---|---|---|---|
| **Value** | **10** | **5 / 5 (bottom)** | **Strongly negative** — P/E −19.15 (loss-making), P/FCF −3.23 (FCF negative), EV/EBITDA 19.96. Worst on 2 of 3 raw inputs; only EV/EBITDA is mid-pack (MU 6.98, MSFT 16.85, **CRWV 19.96**, NVDA 22.82, AMD 105.5) |
| **Quality** | **25** | **4 / 5** | **Negative** — ROE −34.99% (last), GP/Assets 0.075 (last; NVDA 0.742, MU 0.549, MSFT 0.297, AMD 0.223). Accruals ratio −0.086 is the *best* in the set, but that is a mechanical artifact of $4.8B TTM D&A on a $75.7B PP&E base, not earnings quality. Piotroski F = **5/9** ("moderate"); fails positive-ROA, dilution, margin and turnover tests |
| **Momentum** | **0** | **5 / 5 (bottom)** | **Strongly negative** — 12-1 momentum **−40.3%** (MU −29.9%, NVDA −31.1%, AMD −24.7%, MSFT −5.0%). Trailing 12-m total return −27.2% |
| **Low Vol** | **0** | **5 / 5 (bottom)** | **Strongly negative** — annualised vol **105.2%**, beta **3.63–3.65** vs SPY, 252-d max drawdown **−71.4%**. ~6.6% average daily move |
| **Earnings Revision** | **75** *(low confidence)* | n/a (peer revisions not on file) | **Positive but discounted** — FY2030 consensus EPS revised **+142.8%** ($6.91 → $16.78) vs 3 months prior, 13 analysts. **Caveat:** this is a 4-year-distant estimate, not a near-term revision. FY2026 EPS −$3.81 and FY2027 EPS −$1.53 are both *still negative*; first positive year is FY2028 (+$2.03) with a range of **−$8.28 to +$17.79** — dispersion as wide as the mean |

**Composite Quant Score: 22 / 100 → SELL** *(weights: Momentum 25%, Value 20%, Quality 20%, Earnings Revision 20%, Low Vol 15%)*

---

### 2. Price Statistics (252-d window, 2025-12-30 → 2026-12-30, vs SPY)

| Metric | Value | Stat. Significance |
|---|---|---|
| Alpha (annualised) | **−63.97%** | **t ≈ −0.75 — NOT significant** (SE ≈ ±86pp) |
| Beta vs SPY | **3.645** | t ≈ 10 — highly significant |
| R² | **0.337** | Only 34% market-explained; **66% idiosyncratic** |
| Annualised vol | **105.2%** | |
| Sharpe (rf = 0%) | **−0.017** | t ≈ −0.02 — indistinguishable from zero |
| Sortino (rf = 0%) | **−0.031** | |
| Max drawdown (252-d) | **−71.4%** | Peak $137.98 (2026-05-06) → trough $39.51 (2026-11-20) |
| Max drawdown (since IPO) | **−78.5%** | Peak $183.58 (2025-06-20) → same trough |
| 12-1 momentum | **−40.27%** | |
| Trailing 12-m return | **−27.2%** ($73.90 → $53.82) | |
| Since-IPO return | **+34.6%** ($40.00 → $53.82) | With a 78% drawdown en route |

*Data-integrity note:* the risk engine reports "annualised return −1.74%," which is irreconcilable with the raw series (−27.2% over the same window). I use the price-derived −27.2%. All risk ratios above were computed on the identical 252-d window (confirmed via the max-drawdown peak/trough), so vol/Sharpe/beta are internally consistent.

---

### 3. Composite Quant Signal: **SELL**

Not a Strong Sell only because (a) the long-dated estimate revisions are genuinely positive and (b) revenue growth is extraordinary. Everything measurable today is bottom-quintile.

**What the tape actually says:**
- Revenue is compounding violently: Q4'25 $1.57B → Q1'26 $2.08B → Q2'26 $2.58B → Q3'26 $3.66B (**+42% QoQ**); TTM $9.89B vs FY2025 $5.13B. This is why the stock is not a Strong Sell.
- But the economics deteriorate as it scales. Gross margin: 74.3% (FY24) → 71.7% (FY25) → 67.7% (Q3'26). Net loss **widened** to −$709M in Q3'26 from −$452M in Q4'25.
- **Interest expense $846M in Q3'26 alone** (~$3.4B annualised) against TTM EBIT of **−$76M**. Interest coverage is negative.
- Balance sheet is the binding constraint: total debt **$66.2B** vs equity **$4.03B** = **16.5x debt/equity**; liabilities are 95.6% of assets; net debt/EBITDA **≈12.9x**. FCF negative (P/FCF −3.23) while PP&E grew $12.4B in a single quarter ($63.3B → $75.7B).
- Dilution: shares 506M → 527M → 551M → 559M = **+10.5% in three quarters** (Piotroski dilution test failed).

---

### 4. Key Quant Risk Flags

1. **Momentum reversal risk — already realised, and persistent.** −40.3% 12-1 momentum with the stock 71% off its 252-d high. There is no momentum support to lean on; the standard 12-1 factor is a clear short.
2. **Statistical significance is the headline risk.** With ~1.75 years of history and 105% vol, **neither the −64% alpha nor the −0.017 Sharpe is statistically distinguishable from zero** (alpha t ≈ −0.75). The *sign* of the evidence is uniformly negative, but the *precision* is poor. Do not present alpha/Sharpe as precise estimates — they are noise-dominated point estimates. Beta (3.65, t≈10) is the one robust parameter.
3. **Factor crowding.** CRWV sits in the most crowded AI-infrastructure/neocloud complex. Down-day volumes are extreme (Oct-14: 111M shares; Nov-11: 165M vs ~25M typical) — signature of institutional distribution, not accumulation. Liquidity itself is fine (~$1.4–2.2B ADV), but the exit is one-directional when the theme breaks.
4. **Leverage/refinancing is the dominant risk, not valuation.** 16.5x D/E with negative interest coverage and negative FCF means the equity is a levered call option on GPU contract renewals. Beta 3.65 and 66% idiosyncratic variance are consistent with that.
5. **Estimate dispersion destroys the revision signal's value.** FY2028 EPS range −$8.28 to +$17.79 (analysts disagree by ~$26 on a $2.03 mean); price targets range **$45 (DA Davidson) to $160 (Rosenblatt)** — a 3.5x spread on a $53.82 stock (median $107.50, mean $98.2). Recent direction of change is **downward** (Mizuho $60, Stifel $60, Argus $100, BofA $140 all cut; Bernstein's raise was only to $55, essentially at spot). Treat the +142.8% "revision" score as a long-dated DCF input revision, not near-term estimate momentum.

---

### 5. Data Gaps & Methodology Caveats

- **Peer set is poor.** CRWV's sector peers as returned are all mega-caps (AAPL, MSFT, NVDA, AVGO, TSM…). Its true comparables are neocloud / GPU-leasing names, which are not in the returned peer list. I used MSFT/NVDA/AMD/MU as the most economically adjacent set. **n=5 is too small for a statistically meaningful cross-sectional quantile rank** — treat "5/5" as *ordinal within four comparables*, not a universe percentile.
- **Earnings revision** is measured on FY2030, not a 1-year-forward period; the tool's own peer revisions were not retrieved, so no sector rank is given.
- **Low-vol/beta disagreement:** the company profile reports a beta of **7.39** while the OLS 252-d estimate is **3.65**. The profile figure likely uses a shorter or return-interval-different regression. I use the OLS estimate.
- No short-interest, borrow-cost, or options-implied-vol data available in this feed — all three would materially inform a name with 105% realised vol.

**Bottom line:** the narrative (hypergrowth AI infrastructure) is real and visible in the revenue line; the numbers that can be measured — value, quality, momentum, volatility, leverage, and the statistical significance of the track record — are all bottom-quintile. The single most defensible statement is: *beta is high and reliably so; alpha is unmeasurable but negative in point estimate; and the balance sheet, not the P&L, is what decides the outcome.* **SELL**, sized for a 3.6-beta, 105%-vol instrument.
