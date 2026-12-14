# Quant Analyst

- Symbol: HAL
- Elapsed: 64.6s

---
## HAL — Quantitative Factor Assessment
**Halliburton Co. | Energy / Oil & Gas Equipment & Services | Price ≈ $35.98 (2026-10-30 close) | Mkt cap ≈ $30.2B**

---

### 1. Factor Scores Table

| Factor | Score | Sector Rank | Signal |
|---|---|---|---|
| **Value** | EV/EBITDA **8.8x** (adj.) · P/FCF **18.1x** · FCF yield **5.5%** · P/B 2.87x · Div 1.9% | **2nd of 3** OFS (vs SLB 9.55x, BKR 10.95x); 3rd of 5 broad | **Neutral** |
| **Momentum (12-1)** | **−9.41%** | 2nd of 3 OFS (SLB −10.0%, BKR −22.0%); worst vs majors (+4% to +5%) | **Negative** |
| **Quality** | ROE **12.21%**, GP/assets **0.139**, accruals **−0.066**, Piotroski **5/9** | **3rd of 4** energy set | **Neutral-Weak** |
| **Low Vol** | Ann. vol **34.3%**, beta vs XLE **1.00**, beta vs SPY 0.155, max DD **36.2%** | **Worst of 4** (CVX 25.9%, XOM 27.9%, COP 31.6%) | **Negative** |
| **Earnings Revision** | **+5.41%** (2030E: $4.05 → $4.27) | **4th of 4** (COP +7.8%, CVX +8.5%, XOM +6.2%) | **Mild Positive / low confidence** |

**Critical adjustment:** the ratio engine valued HAL at **$27.05**, versus a live price of **$35.98** (+33%). Re-marked at spot: P/E **24.0x**, P/B **2.87x**, EV/EBITDA **8.8x**, P/FCF **18.1x**. On an apples-to-apples basis HAL's apparent cheapness **largely evaporates** — SLB is cheaper on P/E (18.4x), P/B (2.27x), P/FCF (12.9x) and yield (2.73%). The "value" case rests on EV/EBITDA alone.

---

### 2. Price Statistics

| Metric | 252-day | 126-day |
|---|---|---|
| Alpha vs SPY (ann.) | −25.68% (R² **0.0055**) | — |
| Alpha vs **XLE** (ann.) | **−35.16%** (R² 0.509) | — |
| Beta vs SPY | **0.155** (profile beta: 0.778) | — |
| Beta vs **XLE** | **1.004** | — |
| Annualised vol | 33.9–34.3% | 34.3% |
| Sharpe | **−0.86** | **−1.23** |
| Sortino | **−1.31** | **−1.82** |
| Max drawdown | **−36.2%** | — |

**Beta interpretation:** market beta of 0.155 is **not usable** — R² of 0.005 means market returns explain 0.5% of HAL's variance. Validation: energy names show *negative* SPY correlation in this window (XOM −0.31, CVX −0.33, COP −0.35), and XLE itself scores beta −0.28 vs SPY. The sector decoupled from the index. The XLE regression is sound (HAL beta 1.004; XOM control 1.046 at R² 0.83) — **use beta ≈ 1.0 vs sector, 1.0–1.2 economically.** HAL offers **zero diversification** against the sector and took **−35% alpha vs XLE**, a statistically meaningful underperformance.

---

### 3. Composite Quant Signal: **NEUTRAL**

Value is the only supportive leg, and it is thinner than headline multiples suggest. Negative momentum (−9.4%), worst-in-class volatility, deteriorating quality, and a −35% sector alpha offset a mildly positive revision trend. Rank 3 of 5 in the energy set.

**The core quantitative problem — earnings collapse vs. consensus hockey stick:**

| | 2023 | 2024 | 2025 |
|---|---|---|---|
| EPS diluted | $2.92 | $2.83 | **$1.50** (−47%) |
| Net income | $2.64B | $2.50B | **$1.28B** |
| ROIC | 22.4% | 19.8% | **12.1%** |
| Gross profit | $4.36B | $4.30B | $3.48B |

Consensus **2026E EPS $2.336 (+55% rebound)** and 2027E $2.90. At spot that is **15.4x 2026E / 12.4x 2027E** — cheap *only if* the rebound lands. HAL has missed this bridge three years running; the +5.41% revision signal is drawn from **2030 estimates covered by just 4 analysts** — too thin to be statistically persuasive.

---

### 4. Key Quant Risk Flags

1. **Data integrity (high).** Price-history feed ends 2026-10-30 at $35.98; ratio engine and profile price it at $27.05/$27.13. Forward P/E, EV/EBITDA and P/B are understated by ~33% on unadjusted snapshots. All valuation conclusions above use the re-marked figures.
2. **Beta understatement (high).** Reported market beta 0.155 with R² 0.0055 materially understates true risk; any optimizer using these inputs will *overweight* HAL. Risk exposure is sector-equivalent: XLE beta 1.00.
3. **Momentum reversal / no price confirmation (medium-high).** 12-1 momentum −9.4% in an industry-wide de-rating (SLB −10%, BKR −22%). −36% max drawdown, and Sharpe/Sortino negative on both 252d and 126d horizons (Sharpe worsening to −1.23 on 3-month).
4. **Idiosyncratic sector risk / low co-movement (medium).** HAL correlates 0.54–0.63 with XOM/CVX/COP vs 0.86–0.89 among the majors themselves — 20–30pp less shared variance. HAL carries company-specific execution risk beyond commodity beta.
5. **Quality decay (medium).** Piotroski 5/9 with **zero** marks for ROA improvement, gross-margin improvement, and asset-turnover improvement (F3, F8, F9 = 0). ROE and ROIC roughly halved in two years. Accruals are clean (−0.066), which is the one genuine quality positive.
6. **Peer-set limitation (methodological).** Sector peers returned are integrated majors; HAL's true comps are SLB/BKR/NOV. I added SLB and BKR manually, giving n=3 for services — **too small for robust quintile ranking**. Treat all ranks as indicative.

**Bottom line:** cheap-looking on EV/EBITDA, but the discount is compensation for a 47% EPS collapse, worst-in-class volatility, and −35% alpha vs its own sector. No quant catalyst until price momentum and ROIC turn.
