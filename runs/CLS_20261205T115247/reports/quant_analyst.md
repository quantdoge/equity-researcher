# Quant Analyst

- Symbol: CLS
- Elapsed: 48.4s

---
# CLS — Celestica Inc. | Quantitative Factor Report
**Data as of Nov 13, 2026 close (~$240.34). Sector: Technology / Hardware, Equipment & Parts. Market cap ~$25.9B.**

> **Data-integrity note up front:** the snapshot fields (profile/valuation) report a stale price of **$205.10** — that matches the Nov 5–6, 2026 low, not the current tape. My OHLC pull runs to **$240.34 (Nov 13, 2026)**, and I use that for all forward multiple math. I flag this rather than silently pick one.

---

## 1. Factor Scores

Scores are on an estimated 0–100 percentile scale (100 = best). **Caveat: the `get_sector_peers` tool returns only mega-cap Technology (AAPL, NVDA, MSFT…), which are not valid EMS/manufacturing comps — true peers (FLEX, Jabil, Sanmina) were not retrievable within budget. Sector ranks below are therefore analytical estimates, not computed cross-sectional percentiles.**

| Factor | Score | Sector Rank (est.) | Signal |
|---|---|---|---|
| **Value** | 30 / 100 | Bottom-third | **Negative** — P/B 10.8×, EV/EBITDA 19.9×, P/FCF 52× (1.9% FCF yield). Only forward P/E looks reasonable (see below). |
| **Momentum** | 15 / 100 | Bottom decile | **Strong Sell** — 12-1 momentum **−33.1%**; in a clear downtrend off June 2026 highs. |
| **Quality** | 88 / 100 | Top quintile | **Strong Buy** — ROIC **34.2%**, ROE 37.6%, gross-profit/assets 0.208, accruals 0.024 (clean), Piotroski F **7/9**. |
| **Low Vol** | 8 / 100 | Bottom decile | **Strong Sell** — 84% annualized vol, **beta ≈ 3.0**, max drawdown **59%**. Worst-in-class on this factor. |
| **Earnings Revision** | 72 / 100 | Top-third | **Buy** — but on *long-dated* consensus; see caveat below. |

**Earnings Revision caveat:** the +18.7% upgrade is measured on the **2030** EPS estimate ($44.50 vs $37.49 prior) — a forward period covered by only **4 analysts**. Nearer 2029 has just 2. This is a thin, highly speculative long-tail estimate, not a near-term revision signal. Treat as directional-only; confidence **low**.

---

## 2. Price Statistics (252-day window vs SPY)

| Metric | Value | Read |
|---|---|---|
| Alpha (annualized) | **−32.7%** | Severe underperformance vs market |
| Beta (regression) | **3.02** | Extremely high market sensitivity |
| R² | **0.337** | Only 34% of variance is market — 66% idiosyncratic. Huge single-name risk. |
| Annualized vol | **83.8–84.1%** | ~4–5× the market |
| Max drawdown | **59.4%** | Confirmed in tape: ~$472 (Jun-2) → ~$197.5 (Nov-5, intraday) ≈ −58% |
| Sharpe | **−0.001** | Risk-adjusted return ≈ zero over 12m |
| Sortino | **−0.002** | No downside compensation |
| 12-1 Momentum | **−33.1%** | Negative |
| 52-wk range | **~$197.5 – $474.0** | ~2.4× peak-to-trough spread |

**Divergence flag:** profile beta is 1.345 (5-yr monthly) vs the 252-day realized beta of **3.0**. The recent regime is far more levered to market/AI-sentiment swings than history implies — size positions off the *current* 3.0, not the legacy 1.35.

**Tool inconsistency to discount:** the Sharpe/Sortino tool prints an "annualized return −0.09%," which does *not* reconcile with a price that fell from ~$282 (Nov-25) to ~$240 — nor with the −33% momentum. I treat the **return/alpha/momentum** figures as the reliable performance reads and the embedded annualized-return line as a computation artifact.

---

## 3. Composite Quant Signal

### **NEUTRAL — with a tactical Sell tilt and a genuine quality offset**

The factor book is deeply split:

- **Scores that say avoid (near-term):** Momentum (15), Low-Vol (8), Value (30). For any momentum-, risk-parity-, or low-vol-mandated strategy, CLS is a **Sell/underweight** — beta 3.0, 84% vol, −33% momentum, −59% drawdown is disqualifying on risk-control grounds.
- **Scores that say own (fundamental):** Quality (88) + Revisions (72). Business momentum is exceptional — **revenue +28.5% y/y (2025), EPS +102%, ROIC 34% and rising five straight years, FCF $458M, clean accruals.**
- **Valuation is the swing factor:** trailing multiples look rich (P/E 28×), but on consensus the stock is *not* expensive: **2026E P/E ≈ 21×, 2027E ≈ 10.9×** at $240. If the AI-hyperscaler revenue ramp (Helios/AMD rack-scale) is even half-real, value resolves upward. If it slips, the 52-week high of $472 was a bubble and downside remains.

**Verdict:** On a pure, equal-weighted factor composite the negatives (momentum, low-vol) outvote the positives → **Neutral**. This is not a "clean" buy on quant; it is a **high-quality, high-growth business trapped in a violent momentum drawdown**. Wait for either (a) momentum stabilization / a base above the ~$197 low, or (b) confirmation of the near-term (2026–27) revenue ramp, before adding on a systematic basis. Long-horizon quality investors can accumulate; tactical/momentum mandates should stay out.

---

## 4. Key Quant Risk Flags

- **⚠ Momentum reversal risk (downside still live):** −33% 12-1 momentum with price still below the 50/200-day area. The Nov-5 low ($197.5) is the line in the sand; a break re-opens the 59% drawdown.
- **⚠ Extreme factor crowding on AI-theme / high-beta:** Beta 3.0 + 84% vol + R² only 0.34 means CLS trades as a levered AI-sentiment proxy, not a diversified holding. Correlation to the AI trade is the dominant risk.
- **⚠ Estimate quality risk:** Consensus 2030 revenue of **$78.5B** (vs $12.4B in 2025) rests on 2–4 analysts. A 6.3× revenue assumption over 5 years is unusually aggressive — the forward P/E "cheapness" is entirely a function of these estimates holding.
- **⚠ Valuation floor absent on trailing cash:** P/FCF 52× and P/B 10.8× give little support if growth expectations compress.
- **✔ Genuine risk mitigant:** Low accruals (0.024), F-score 7, and improving operating margin (6.2%→8.6%) mean the *reported* earnings are high quality — this is not an accounting story.
- **Data gaps:** No valid peer percentile (invalid sector comp set); near-term (2026E) revision history unavailable, so the +18.7% revision rests on a long-dated, thin estimate.

**One-line quant summary:** *Top-decile quality and improving fundamentals, bottom-decile momentum and risk profile, stretched trailing valuation but cheap forward P/E if AI estimates hold — a high-conviction business, low-conviction entry. Signal: NEUTRAL (tactical Sell / strategic watch-buy).*
