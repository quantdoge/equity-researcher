# Quant Analyst

- Symbol: RIVN
- Elapsed: 37.6s

---
## RIVN — Quantitative Factor Scorecard

**Snapshot:** Price $12.40–12.44 · Market cap $14.7B (calc, 1.186B sh) / $18.15B (profile) · EV $15.3B · BVPS $3.87 · Sector: Consumer Cyclical / Auto Manufacturers · 15,232 employees

⚠️ **Structural caveat up front:** RIVN is a pre-profit company. P/E (−4.04), EV/EBITDA (−5.96) and P/FCF (−5.91) are all **negative, therefore undefined** as value measures. Value and Quality factors are *mechanically* bottom-ranked for loss-makers regardless of merit. Read the trend lines below, not the quintile ranks alone.

### 1. Factor Scores

| Factor | Score | Sector/Peer Rank | Signal |
|---|---|---|---|
| **Value** | **n/a** — P/E −4.04, EV/EBITDA −5.96, P/FCF −5.91 all undefined. Sole usable multiple P/B **3.20** on −79% ROE | Bottom (undefined) | **Negative** — 3.2× book for a −32% ROIC business is expensive |
| **Momentum** | **−22.6%** (12-1) | **3rd of 3** vs TSLA +6.6%, TM +9.1% (lags by 29–32pp) | **Negative** — decisively worst in peer group |
| **Quality** | ROE −79.4%, ROIC −31.9%, GP/Assets **0.97%**; Piotroski **4/9 (Weak)** | Bottom | **Negative** (directionally improving) |
| **Low Vol** | Vol **60.1%**, beta **1.80**, max DD **48.7%** | Highest vol of peers (TSLA 50.1%, TM 27.6%); 2nd-highest beta | **Negative** — fails low-vol screen outright |
| **Earnings Revision** | **+210% "upgrade" — SPURIOUS (see below)** | See note | **Neutral** (corrected) |

#### 🔴 Earnings-revision tool error — do not use the headline number
The tool reports 2030E EPS of **+$0.53** vs "prior" of **−$0.48**, a +210% upgrade. The prior figure (−0.48144) is **exactly** the **2029-12-31** consensus (−0.48144). The tool compared the *2030* estimate against the *2029* estimate — a **period mismatch**, not a 3-month revision for the same period. **This signal is an artifact and should be discarded.**

Corrected revision read:
- Consensus EPS path: 2026 −1.93 → 2027 −1.89 → 2028 −1.34 → 2029 −0.48 → **2030 +0.53**. Losses narrowing monotonically; breakeven ~2029–30.
- **Coverage is dangerously thin at the turn:** only **4 analysts** on the 2030 estimate (vs 12 on 2026), range $0.41–$0.62.
- **Dispersion is extreme:** 2027 EPS range **−2.55 to −1.39** — a 1.16/share spread. Low-confidence consensus.
- Price targets (8 recent): median **$17.00** (+37% vs spot), mean $17.50. Direction: **raised** July 2026 (RBC $16←$14, MS $14←$13, WF $16←$15, Piper upgrade→OW $20) then **trimmed** 30-Oct-2026 (Cantor $16 "lowered", Needham $18 "lowered"). Revision momentum **rolling over**.

### 2. Price Statistics (365-day window)

| Metric | Value |
|---|---|
| Annualised return | **−11.46%** |
| Annualised volatility | **66.3%** (70.5% on alt calc) |
| Beta vs SPY | **1.88** |
| **Alpha (annualised)** | **+0.62%** |
| **R²** | **0.16** ⚠️ |
| Sharpe | **−0.17** |
| Sortino | **−0.29** |
| Max drawdown | **−54.0%** (365d) / −48.7% (252d) |
| Correlation w/ market | 0.40 (√0.16) |

**Statistical reliability warning:** R² = 0.16 means beta explains only **16% of RIVN's variance** — **84% is idiosyncratic**. Consequently the +0.62% alpha is **not statistically distinguishable from zero**, and beta 1.88 is a poor risk descriptor (it will over-hedge). Beta also drifts across windows (1.64 profile, 1.80 / 1.87 / 1.88 calc) — unstable. **One year is too short a window** for reliable factor estimation on a 66%-vol name; treat all risk-adjusted metrics as indicative only.

**Internal inconsistency flagged:** `price_volatility` reports a Sharpe of **+0.259** on the same 365d window. This is irreconcilable with a −11.46% annualised return (which yields −0.173 = −11.46/66.33, internally consistent). I use **−0.17 / −0.29** and treat the +0.259 as a computational artifact.

### 3. Composite Quant Signal: **SELL**

Pure factor composite is unambiguously bearish: bottom-quintile value, worst-in-class momentum, weak quality, highest volatility. It falls short of **Strong Sell** only because the *trend* of fundamentals is genuinely inflecting:

| Trend | 2022 | 2023 | 2024 | 2025 |
|---|---|---|---|---|
| Revenue ($B) | 1.66 | 4.43 | 4.97 | 5.39 |
| Rev growth | — | +167% | +12.1% | **+8.4%** ⚠️ |
| Gross margin | −188% | −45.8% | −24.1% | **+2.7%** ✅ |
| ROIC | −43.9% | −40.3% | −38.1% | **−31.9%** ✅ |
| FCF ($B) | −6.42 | −5.89 | −2.86 | **−2.49** ✅ |

**First positive gross margin in company history** (+26.8pp YoY), 12pp of ROIC improvement over 3 years, and FCF burn cut 61% from peak. Piotroski credits three improving items (ROA, gross margin, asset turnover). This is a real inflection — but it is a **fundamental** story, not a **factor** one, and factors are what this analysis scores.

### 4. Key Quant Risk Flags

1. **Severe dilution — the most under-priced risk.** Shares: 913M (2022) → 947M → 1,013M → **1,186M (2025)** = **+30% in three years, +17% in 2025 alone.** F-score flags `no_dilution = 0`. SBC of **$741M = 13.8% of revenue**. Per-share value creation is being structurally eroded; EPS-based signals are contaminated.
2. **Revenue growth collapse.** +167% → +12% → +8.4% is a deceleration path that undermines the growth premium embedded in 3.2× book.
3. **Momentum reversal risk — high but two-sided.** At beta 1.88 with 84% idiosyncratic variance, RIVN trades on news, not factors. −22.6% momentum plus a bottom-quintile factor stack makes it a **crowded short**; the July PT raises and Piper upgrade argue squeeze potential. Factor crowding risk is on the *short* side, not the long side.
4. **Cash-burn / runway unverified.** FCF −$2.49B/yr against a $15.3B EV. I did **not** retrieve the cash balance — **ability to fund the ~2029 breakeven is unconfirmed and is the single most important open question.** Do not treat this report as a solvency assessment.
5. **Estimate dispersion / thin coverage.** 2027 EPS spread of $1.16; 2030 covered by 4 analysts. Consensus confidence is low.
6. **Revision-tool artifact** (section 1) — any process ingesting that +210% as a buy signal is malfunctioning.
7. **Liquidity: NOT a risk.** $15–18B cap, heavy ADTV, 15k employees, US large-cap listing. This name screens clean on liquidity.

**Bottom line:** Factor-model **Sell**, with the qualifier that this is a company the factor framework is poorly equipped to judge. The correct stance is not "bad business" — it is "unproven business at a price requiring flawless execution," with dilution and the unverified cash runway as the two items that would change the call.

*Gaps: balance-sheet cash/investments not retrieved; no true cross-sectional z-score against a full auto-industry universe (ranked vs TSLA/TM only); alpha/beta rest on a 1-year window with R² = 0.16 and are not statistically robust.*
