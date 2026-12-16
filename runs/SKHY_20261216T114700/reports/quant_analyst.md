# Quant Analyst

- Symbol: SKHY
- Elapsed: 49.3s

---
# SK hynix (SKHY) — Quantitative Factor Report

**Verdict up front: the fundamental quality data is genuinely elite, but the value factor is unverifiable as delivered and the risk statistics rest on a 110-session sample. Composite = NEUTRAL (quality-led, valuation-constrained, risk-adjusted Sell for vol-sensitive mandates).**

---

## 0. Data Integrity Warning (read before using any number below)

Three independent corruption patterns were confirmed. The raw factor outputs are **not** usable as delivered:

| Issue | Evidence | Consequence |
|---|---|---|
| **P/E, EV/EBITDA, P/FCF broken by KRW/USD mixing** | Tool returned P/E **0.02**, EV/EBITDA **-0.15**, P/FCF **0.03**. SKHY files in KRW; quote is USD | Tool divides USD price by KRW EPS. Meaningless |
| **10× share-count / EPS digit error** | Statement shows 6.9045bn diluted shares and EPS ₩6,204; reconciling NI ₩42.92T ÷ 7.106bn = ₩6,038 "works" only because both legs carry the error. Real SK hynix share base is ~690m, real 2025 EPS ≈ ₩62,000 | Any per-share metric is off 10× |
| **"Earnings revision +61.4%" is not a revision** | Tool compared **FY2030** EPS (₩125,665) against **FY2029** EPS (₩77,869). Different forward periods, 2–3 analysts | The +61.4% is just calendar growth. **Invalid signal** |

Same corruption hit the peer set (TSM returned P/E **0.96**, EV/EBITDA **-0.15**, negative EV). Only USD-reporting peers (MU, NVDA) produced sane ratios. All value work below is reconstructed manually from the statements.

**Sample size flag: SKHY's ADR IPO'd 2026-07-10. Available history is ~110 sessions, not 252.** Every "annualised" statistic is extrapolated from ~5 months. Alpha t-statistic ≈ **0.3** — statistically indistinguishable from zero.

---

## 1. Factor Scores

| Factor | Score (0–100) | Sector Rank (n=4 semis) | Signal |
|---|---|---|---|
| **Value** | **22** | 4 / 4 (most expensive) | **Negative** |
| **Momentum** | **31** | 3 / 4 (mid-pack) | **Negative** (absolute), neutral relative |
| **Quality** | **95** | 1 / 4 (best) | **Strong Positive** |
| **Low Vol** | **5** | 4 / 4 (worst) | **Strong Negative** |
| **Earnings Revision** | **58** (low confidence) | n/a | **Positive but unverified** |

### Value — reconstructed (the tool's output is unusable)
Both plausible market-cap interpretations are shown; the *sign* of the conclusion is identical under both, so the signal is robust even though the level is not.

| Metric | Scenario A: cap = ₩833.8T | Scenario B: cap = $833.8B (₩1,167T @1,400) | MU | NVDA |
|---|---|---|---|---|
| P/E (2025) | 19.4× | 27.2× | 10.0× | 24.3× |
| P/B (₩120.7T equity) | 6.9× | 9.7× | 6.1× | 18.6× |
| EV/EBITDA (₩65.3T) | 12.9× | 18.0× | 7.5× | 19.9× |
| P/FCF (₩24.8T) | 33.6× | 47.1× | 14.4× | 30.2× |
| FCF yield | 3.0% | 2.1% | ~6.9% | ~3.3% |
| Div yield | 0.20% | 0.14% | 0.08% | 0.64% |

SKHY is a **direct memory peer of MU trading at roughly 2× MU's P/E and 1.7–2.4× its EV/EBITDA**, while NVDA-like multiples get applied to a commodity-memory P&L. That is the single most damning quantitative fact in this report. Balance sheet is conservative (net debt ₩9.8T = 8% of equity), so leverage is not the issue — the multiple is.

### Quality — genuinely exceptional, but peak-cycle
- ROIC 32.5% (2025) → 23.6% (2024) → **-9.0% (2023)**; ROE 35.6%, ROA 24.4%
- Novy-Marx gross profit/assets **0.333** (strong)
- Accruals **-0.059** (negative accruals = high earnings quality; consistently negative 2022–2025, never a red flag)
- **Piotroski F-Score 8/9** (only asset turnover failed)
- Revenue +46.8% YoY; net income +116.9%; gross margin 60.4% (vs -1.6% in 2023)
- **EBITDA margin 67.2%** — this is the flag inside the strength. A memory maker at 67% EBITDA margin is at an unprecedented cycle peak; the 2023 loss year is only three years back.

### Momentum — negative, but not the outlier it looks like
- 12-1 momentum **-30.97%** (measured over ~4.5 months, not 12 — see sample flag)
- Peer context: TSM -12.7%, MU -29.3%, **SKHY -31.0%**, NVDA -32.2%. The whole semi complex is in drawdown; SKHY is *in line*, not breaking down relative to memory peers.

### Low Vol — worst in the set
- Annualised vol **104.25%**; beta vs SPY **3.47** (regression) / 2.39 (profile)
- Peers: TSM 49.2% (β 2.33), NVDA 57.7% (β 2.47), MU 93.4% (β 3.41)
- SKHY carries ~1.8× TSM's volatility. This is a 3.5-beta instrument; it cannot be sized like a normal core holding.

### Earnings Revision — the rating analysts *are* upgrading
The EPS-revision metric is invalid (period mismatch). The **price-target** record is real and one-directional: Rosenblatt $320→$400 (Oct 28), Wolfe $200→$250 (Sep 23), Needham initiated Buy at $200 then raised to $235. Median target ~$235 vs spot $117.46 — every note published above the current price. That is true positive revision momentum, but n=6 notes from 4 houses is a thin basis.

---

## 2. Price Statistics

| Statistic | Value | Note |
|---|---|---|
| Annualised return | **-26.8%** | since 2026-07-10 |
| Annualised volatility | **104.25%** | |
| **Sharpe ratio** | **-0.257** | 0% rf assumption |
| **Sortino ratio** | **-0.493** | downside deviation > total vol ⇒ fat left tail |
| Alpha (annualised) | **+39.09%** | **t ≈ 0.3 — NOT significant** |
| Beta vs SPY | **3.469** | profile beta 2.391 |
| R² vs SPY | **0.337** | 66% of variance is idiosyncratic |
| Max drawdown | **-47.9%** (tool) / **-49.0%** (calculated: $197.37 Sep 9 → $100.64 Nov 25) | |
| Residual vol | ~84.9% annualised | drives the alpha standard error |

Sortino (-0.493) sitting *below* Sharpe (-0.257) is the diagnostic detail: downside deviation exceeds total deviation, meaning the loss distribution is left-skewed. Realised vol of 104% with a -49% drawdown in five months is a mandate-breaking profile for most long-only books.

---

## 3. Composite Quant Signal: **NEUTRAL**

Equal-weighting the five factors gives ~42/100. The tension is structural, not ambiguous:

- **Quality is top-decile and validated by four independent measures** (ROIC, F-score 8, negative accruals, gross profit/assets) — this is not a soft story, the numbers support it.
- **But the market is already paying an NVDA multiple for it** while MU — the closest economic twin — trades at half the earnings multiple. Quality is real; the price of quality is not attractive.
- **Momentum and volatility both point the wrong way**, and the alpha that looks like +39% is statistically noise on 110 observations.

A quality-tilted mandate could justify **Buy**. A risk-adjusted or valuation-disciplined mandate should treat this as a **Sell / avoid until the multiple compresses or vol normalises.** I will not resolve that tension with false precision — hence Neutral.

---

## 4. Key Quant Risk Flags

1. **Peak-cycle earnings trap (highest severity).** ROIC 32.5% and 67% EBITDA margin are cycle-peak readings; the same company earned -9% ROIC in 2023. Any P/E or EV/EBITDA on trailing 2025 earnings understates true cycle-normalised valuation materially. Normalising ROIC toward the 4-year average (~12%) roughly doubles the implied multiple.
2. **Factor crowding / semi-cycle correlation.** SKHY, MU and NVDA all show -29% to -32% momentum simultaneously. This is a single-factor bet on the memory/AI complex, not a diversifier. R² vs SPY of only 0.34 with beta 3.47 means you get high market sensitivity *and* high idiosyncratic risk — the worst combination for portfolio construction.
3. **Volatility / liquidity-adjacent risk.** 104% annualised vol, beta 3.47, -49% drawdown in five months. A new ADR (5-month history) can show transient spreads; beta 3.47 and vol 104% are extreme enough to distort any risk-parity or vol-targeted sizing.
4. **Statistically insignificant alpha.** +39% annualised alpha with t ≈ 0.3. Do not cite this as evidence of manager or stock skill.
5. **Peer-set insufficiency.** All "sector rank" figures are against n=4 (MU, NVDA, TSM, SKHY). This is not a sector distribution and the ranks are ordinal at best — a true quintile ranking would require the full 30+ semiconductor universe.
6. **Data-feed reliability.** Three separate unit errors (FX crossing, 10× share count, period-mismatched "revision") in the same feed. Any SKHY number from this vendor should be reconciled to the primary filing before it enters a model.

**Bottom line: Strong Quality + Negative Value + Negative Momentum + Worst-in-class Volatility ⇒ Neutral, with the multiple (19–27× P/E vs MU at 10×) as the binding constraint on any positive call.**
