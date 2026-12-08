# Quant Analyst

- Symbol: IONQ
- Elapsed: 32.4s

---
## IONQ — Quantitative Factor Report

**Price (2026-02-20 close):** $31.90 | **52-wk range context:** $29.99 (2026-02-05) – $84.64 (2025-10-13 intraday)
**Market cap:** $8.75B (280.3M diluted shares × $31.21); EV ≈ $6.39B → **net cash ≈ $2.36B**
**Data caveat:** `company_profile` reports $13.50B market cap (implies ~432M shares) vs. $8.75B computed from the 280.3M diluted count. Likely fully-diluted + convertible-note treatment. Treat $8.75B as the share-based figure and $13.5B as economic/full-dilution.

### 1. Factor Scores

| Factor | Score (raw) | Sector Rank | Signal |
|---|---|---|---|
| **Value** | P/E n/m (−17.2), EV/EBITDA n/m (−13.5), P/FCF n/m (−29.2), P/B **2.29**, EV/S **49.1x** trailing (12.5x on 2026E) | Bottom quintile — no peer set available (see note) | **Very unattractive** |
| **Momentum** | 12-1 return **−23.2%**; 3-mo **+1.1%** (flat) | Bottom tercile | **Negative** |
| **Quality** | ROE **−13.4%**, ROIC **−16.5%**, gross profit/assets **0.008**, accruals **−0.035**, Piotroski **3/9 (Weak)** | Bottom decile | **Very low** |
| **Low Vol** | Ann. vol **96.5–98.1%**, beta **3.39–3.41**, max DD **−71.3%** | Bottom percentile (worst risk bucket) | **Very poor** |
| **Earnings Revision** | +117.2% (2030E vs 2029E EPS) | **n=1 analyst — not significant** | **Neutral / unreliable** |

**The only genuine fundamental positive in the quality block:** accruals ratio is **−0.035** (negative = conservatively stated earnings, cash burn ahead of accrual recognition). Everything else in the quality block is broken.

**Why Value P/B of 2.29 is not "cheap":** book equity (~$3.8B, $13.60/sh) is composed mainly of fresh equity issuance and acquisition goodwill/investments, not retained earnings. Diluted shares went 202.6M (2023) → 213.0M (2024) → **280.3M (2025)**, +38% in two years, **+31.6% in 2025 alone**. P/B is low *because* the company keeps selling stock.

**Earnings revision signal is invalid.** The tool compared a **2030-12-31** EPS estimate (+$0.0875, `num_analysts: 1`) against **2029-12-31** (−$0.5075). Those are different forecast years, not the same period revised — so the +117% "upgrade" is a period-roll artifact, not a revision. The real revision picture is **downward**: sell-side targets have been cut repeatedly (Morgan Stanley $49→$43, Rosenblatt to $70, BofA to $50, Jefferies $85→$75), even while all remain far above spot. Consensus mean target ≈ **$61.25** (+92% vs. spot) — I weight this **low**; target dates in the feed extend to 2026-11-06, *after* the last price observation, an internal inconsistency.

### 2. Price Statistics

| Metric | Value | Note |
|---|---|---|
| Alpha (ann., vs SPY, 252d) | **−11.58%** | Negative alpha despite +34% raw return |
| Beta | **3.41** (R² 0.326) | Only 33% of variance is market — 67% idiosyncratic |
| Ann. volatility | **98.1%** | 6–7× SPY |
| Ann. return (252d) | **+33.76%** | Highly start-date dependent |
| **Sharpe** | **0.344** (252d); 0.188 (alt. calc); **−0.001** (126d) | See instability note |
| **Sortino** | **0.699** (252d) | Implies downside vol ≈ 48% vs. 98% total |
| Max drawdown | **−71.25%** | From 82.09 → 31.90 = **−61.1%** since Oct-25 peak |

**The Sharpe/Sortino dispersion is the story.** Sortino (0.699) is 2× Sharpe (0.344) → downside vol (~48%) is roughly half total vol (~98%). The trailing-year risk has been **upside-dominated**; a handful of melt-up months carried the return. Over the **last 126 days that edge is gone** (Sharpe −0.001, return −0.07%, vol still 97.7%). This is the classic profile of a name where the point-estimate Sharpe is a **volatility-tax on a narrow, non-repeatable rally**, not a durable risk premium. With 252 daily observations and R² of only 0.33, the alpha estimate is also imprecise — but it is unambiguously *negative* on point estimate and reinforces the beta-decomposition read: **you are paying 3.4 units of market beta for negative excess return.**

### 3. Composite Quant Signal

### **SELL**

Bottom-quintile on **four of five** factors (Value, Quality, Low Vol, Momentum), with the fifth (Earnings Revision) resting on statistically worthless data. The composite is not a Strong Sell for three defensible reasons: (i) **$2.36B net cash ≈ 27–37% of market cap**, (ii) revenue compounding at **2–3×** ($22M → $43M → $130M, 2023–25), (iii) 3-month momentum is flat (+1.1%) rather than collapsing — the stock is basing, not free-falling.

**What the numbers say the market is pricing:** EV/revenue of 49x trailing demands the 2026E $511M consensus (+293% growth) land. Those estimates are not consensus — the 2026 revenue spread is **$511.06M–$511.57M**, a 0.1% range, i.e. one stale model. EPS is not projected positive until **2030**. At 7.2x 2027E revenue the stock is not insane *if* the growth curve holds; the factor model says you are not paid for that uncertainty.

### 4. Key Quant Risk Flags

1. **Momentum reversal risk: MODERATE–HIGH.** −61% off the Oct-25 peak but only −23% on 12-1 and flat on 3-month. Downtrend intact on trend, but oversold enough for violent squeezes — with 98% vol, position sizing dominates signal quality.
2. **Factor crowding: LOW, but wrong crowding.** The peer feed returned AAPL/MSFT/NVDA/AVGO — a **mismatched mega-cap universe**. I could not compute a valid sector percentile; true comps are pure-play quantum (RGTI/QBTS/QUBT), which I did not fetch. **All "sector rank" cells above are directional judgments, not computed cross-sectional z-scores.** This is a genuine data gap.
3. **Liquidity: NOT a problem.** ~$500M/day dollar volume — liquid enough for institutional sizing; note the vol, not the liquidity, is the constraint.
4. **Dilution risk: HIGH.** +38% share count in two years with ongoing convertible issuance. Book value per share is the one number to watch — growth-by-acquisition (Oxford Ionics, ID Quantique, Capella) is being funded with equity at 3.4 beta.
5. **Gross margin compression — the underrated flag.** 63.2% (2023) → 52.2% (2024) → **40.4% (2025)**. Revenue grew 3.0x while gross profit grew 2.3x. Growth is being *bought*. This drives the 0.008 gross-profit-to-assets score and is why Quality scores below even the raw loss figures suggest.
6. **Statistical significance:** Earnings Revision = **n=1 analyst, 5 years out → no signal, do not use.** Alpha/beta: 252 days, R²=0.33, adequate for beta, weak for alpha. Price-target mean: 10 observations on self-inconsistent dates, **treat as unusable**.

**Bottom line:** the story (quantum optionality, $2.4B cash, triple-digit revenue growth) is not supported by the factor data, which labels this a high-beta, negative-alpha, deeply unprofitable, dilutive, high-volatility name with negative momentum. **The numbers win: SELL on factors, with the caveat that the $2.36B net cash pile and flat 3-month tape argue for a small short rather than an aggressive one.**
