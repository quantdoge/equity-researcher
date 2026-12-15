# Quant Analyst

- Symbol: PDD
- Elapsed: 45.1s

---
## PDD Holdings (PDD) — Quantitative Factor Report
**Price $86.08 | Mkt cap ~$127.6B | Sector: Consumer Cyclical / Specialty Retail | As-of ~Nov 2026**

---

### ⚠️ Data Integrity Warning (read first)
Two feed defects materially change the answer, so I rebuilt the affected metrics by hand:

1. **Currency mismatch.** Income statement/balance sheet are reported in **CNY**; price and market cap are **USD**. The tool's `pe_ratio 1.32`, `pb_ratio 0.31`, `ev_ebitda -2.97`, `price_to_fcf 1.21` are **artifacts — do not use them.** Corrected below at CNY/USD 7.10.
2. **Earnings-revision tool is invalid.** It compared the **FY2029E** consensus (RMB 88.95) against the **FY2028E** consensus (RMB 96.78) — two different fiscal years, not a revision of the same period. The −8.08% "downgrade" is a term-structure slope, not revision momentum. I substituted the analyst price-target/rating tape, which is genuine revision evidence.

---

### 1. Factor Scores Table

| Factor | Score (0–100) | Sector Rank | Signal |
|---|---|---|---|
| **Value** | **91** | **1 of 4** (Q1) | **Strongly attractive** |
| **Momentum** | 34 | 2 of 4 (Q3) | Negative — `-3.26%` 12-1 |
| **Quality** | 68 | 1–2 of 4 (Q2) | High level, **deteriorating trend** |
| **Low Vol** | 31 | 3 of 4 (Q4) | 37.6% vol; low beta is misleading |
| **Earnings Revision** | 22 | 4 of 4 (Q4) | **Net downgrade cycle**, late inflection |

**Corrected valuation (the decisive factor):**
| Metric | Tool (corrupt) | **Rebuilt (correct)** |
|---|---|---|
| P/E | 1.32x | **9.3x** |
| P/B | 0.31x | **2.18x** |
| EV/EBITDA | −2.97x | **3.4x** (5.7x on 40% cash haircut) |
| FCF yield | — | **11.7%** |
| Earnings yield | — | **10.8%** |
| Forward P/E (FY26E EPS RMB71.38) | — | **8.6x** |
| Net cash / mkt cap | — | **54.2%** (RMB 491B = ~$69B) |

**Quality detail (FY2025, CNY):** ROE 23.6% (FY24 35.9%), ROIC 22.1% (FY24 33.5%), gross-profit/assets 0.386, accruals **−1.44%** (negative = conservative, no red flag). Piotroski **F=5** — points lost on ROA trend (15.5% vs 22.3%), gross-margin trend (56.3% vs 60.9%), asset-turnover trend (0.69 vs 0.78) and minor dilution.

---

### 2. Price Statistics

| Statistic | 1Y (252d) | 2Y (504d) |
|---|---|---|
| Annualised return | — | **−8.1%** |
| Annualised vol | **37.6%** | 34.0% |
| Beta vs SPY | **0.38** | **0.64** |
| Alpha (annualised) | — | **−14.3%** |
| R² vs SPY | — | **0.072** |
| **Sharpe** | **−0.422** | **−0.238** |
| **Sortino** | — | **−0.357** |
| **Max drawdown** | **−30.1%** | — |
| 5Y beta (profile) | **−0.01** | — |

**Statistical significance — the number that matters most:** R² of 0.072 means SPY explains only **7%** of PDD's variance; 93% is idiosyncratic. Residual vol ≈ 32.8%, so the standard error on the 2Y alpha is ≈ 23.2% → **alpha t-stat ≈ −0.6**. Sharpe t-stat ≈ −0.34. **Neither is statistically distinguishable from zero.** There is no significant evidence of skill *or* of destruction here; the return series is noise-dominated. Treat the −14% alpha as unproven.

---

### 3. Composite Quant Signal: **NEUTRAL** (value-tilted, not actionable long yet)

**Valuation is genuinely extreme** — 9.3x earnings, 3.4x EV/EBITDA, 11.7% FCF yield, half the market cap in net cash. That is Q1 across every value sub-screen. But every dynamic factor points down: negative momentum, negative and unproven alpha, negative Sharpe/Sortino, and a 2026 rating tape that reads as a **downgrade cascade** (Barclays → Equal Weight, Macquarie → Neutral, Daiwa → Hold, Arete → Neutral, Morgan Stanley → Equal Weight) against only two late upgrades (Jefferies PT $120, Macquarie → Outperform, Nov 2026). Cheap + deteriorating + no catalyst = classic value-trap setup. **The upgrades in the last two weeks are the single most important thing to monitor** — if revisions inflect, this re-rates violently; if not, it stays cheap.

---

### 4. Key Quant Risk Flags

1. **⚠️ Deep-value trap risk (highest conviction).** P/E 9.3x with FY2025 net income **−13.0% YoY** (RMB 112.4B → 97.8B) despite revenue +9.7%. Operating margin compressed **−590bps** (27.5% → 21.6%), gross margin **−460bps**. A cheap multiple on a falling earnings base is not cheap — it's a de-rating in progress.
2. **⚠️ Capital-return failure.** Zero dividends, **zero buybacks** (FY2025 repurchases = RMB 0) against ~$69B net cash and 25.5k employees. Cash is not being returned → cash-adjusted multiples may never be realized. This is the mechanism by which PDD's value factor stays "cheap" indefinitely.
3. **Momentum reversal risk.** 12-1 momentum −3.26%; 1-month Sharpe −0.42. Price has oscillated $76–$87 through 2026 with no trend. Nothing in the tape supports entry yet.
4. **Factor crowding — low.** China-nexus ADR sentiment is deeply negative (BABA 12-1 momentum −15.6%); this is contrarian, not crowded. Mitigant, not a risk.
5. **Low-vol factor is a trap.** Beta of 0.38–0.64 looks defensive, but 37.6% total vol and −30.1% max drawdown mean the risk is **entirely stock-specific**, not hedgeable with index shorts. Do not size this as a low-vol position.
6. **Sample-size / data caveats.** (a) Alpha and Sharpe are statistically insignificant (|t| < 0.7, n=504d). (b) Peer cross-section is **only n=3–4** with usable data (AMZN 35.3x, TJX 28.4x, BABA ~13.8x rebuilt) — my "sector rank" is indicative, **not** a true multi-hundred-name quintile. (c) The FY2029E consensus sits *below* FY2028E on just 12 analysts — likely sparse coverage, not a real forecast cut.
7. **Analyst dispersion is wide:** PT range **$80–$129** (mean ≈ $101, +17% vs spot), spanning Sell-disguised-as-Hold to Outperform. High disagreement = low information content in consensus.
8. **Liquidity: not a constraint.** ~$0.5–2B average daily dollar volume; 254.7M... 25,474 employees, $127.6B cap. Execution risk is negligible. The relevant risk is geopolitical/ADR, not liquidity.

**Bottom line:** Top-quintile value and solid quality *levels* are fully offset by negative momentum, an unproven (statistically zero) alpha, and a margin-compression-driven downgrade cycle. The quantitative case for a long requires one more data point: **a confirmed turn in forward EPS revisions.**
