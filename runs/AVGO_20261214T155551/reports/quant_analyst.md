# Quant Analyst

- Symbol: AVGO
- Elapsed: 45.4s

---
# AVGO — Quantitative Factor Scorecard
**Broadcom Inc.** | Technology → Semiconductors | Price: **$347.01** (close 2026‑11‑13) | Mkt cap ≈ $1.73T
*(Note: profile field reports $362.02; I use the last actual close, $347.01. A 4% gap — likely a stale/intraday mark — shifts absolute levels but not rankings.)*

---

## 1. Factor Scores Table

| Factor | Score / Raw Inputs | Peer Rank | Signal |
|---|---|---|---|
| **Value** | P/E 38.8x · EV/EBITDA 28.0x · P/FCF 39.0x · FCF yield ~2.6% | Outside top 9 of 25 market‑cap universe (below NVDA's −26.19 composite) → ~10–15/25; among semis: 3rd cheapest of 5 with valid data (MU 10.6x P/E, NVDA 26.2x, AVGO 38.8x, AMD 163x) | **Sell** |
| **Momentum** | 12‑1 return **−2.66%** · 6‑1 return **−4.02%** · −27.7% off 52‑wk closing high ($479.93) | Outside top 9 of 25 → bottom ~64% | **Sell** |
| **Quality** | ROE 40.4% · ROIC 32.3% · Gross profit/assets 0.359 · Accruals −0.87% · Piotroski **8/9** | **5/25** universe; semis: NVDA 76.3 > MU 61.4 > **AVGO 40.4** > SKHY 35.6 > TSM 31.5 > AMD 6.9 → **3/6** | **Strong Buy** |
| **Low Vol** | Ann. vol **52.3%** · Beta vs SPY **1.97** · Max DD **39.3%** · Beta vs SOXX 0.65 | Bottom quintile on SPY‑relative beta/vol; *inverse* — 2nd‑lowest sector beta in peer set | **Sell** |
| **Earnings Revision** | +21.5% headline (FY2030 EPS $49.15 vs $40.45) — **n = 2 analysts** | Directionally positive; magnitude unreliable | **Buy (low confidence)** |

**Quality detail — the one genuinely exceptional pillar.** ROIC re‑rated from 17.4% (FY25) → **32.3% (FY26)**, ROA 13.5% → 22.4%, with negative accruals every year for four years (−0.9%, −2.6%, −8.5%, −5.5%). Cash conversion is real: FY26 net income $45.5B vs operating CF $47.2B. Piotroski loses exactly one point, on **F7 (share dilution)** — a live flag given the ongoing software M&A playbook.

**On the revision signal — I do not trust it.** The "prior" estimate of $40.45 is *identical* to the current FY2029 consensus, and the "current" $49.15 is an FY2030 figure carried by **2 analysts** (vs 17 on FY2026, 32 on FY2028). This is very likely a fiscal‑year‑roll artifact rather than a true three‑month revision. My honest read: the underlying growth trajectory is genuinely steep — FY2026 $11.68 → FY2027 $19.67 (+68%) → FY2028 $31.17 (+58%) — but that is *expectation level*, not revision momentum. At $347.01 the implied forward P/Es are 29.7x (FY26), 17.6x (FY27), **11.1x (FY28)** — the valuation case rests entirely on multi‑year delivery, not on analysts nudging numbers up.

---

## 2. Price Statistics

| Metric | 252‑day | 126‑day |
|---|---|---|
| Annualised return | **+30.53%** | −1.71% |
| Annualised volatility | 52.8% | 53.8% |
| **Sharpe** (rf=0) | **0.578** | **−0.032** |
| **Sortino** (rf=0) | **0.779** | −0.042 |
| Alpha vs SPY (ann.) | **+4.29%** | +21.29% |
| Beta vs SPY | **1.98** | 1.93 |
| R² vs SPY | 0.385 | 0.399 |
| Alpha vs SOXX (ann.) | **−7.28%** | — |
| Beta / R² vs SOXX | **0.651 / 0.546** | — |
| Max drawdown | **39.26%** | — |

**Alpha is statistically indistinguishable from zero.** With 52% vol and R² = 0.385, residual vol is ~41%, so the standard error on a one‑year annualised alpha is roughly 41–43%. The +4.29% print implies a **t‑stat near 0.1**; the 126‑day +21.29% implies t ≈ 0.4. The two windows disagree by 17 points — pure estimation noise, not signal. Directionally the sector‑relative number is the more informative one and it is **negative (−7.3% vs SOXX)**: AVGO has lagged its own industry.

**The beta split is the interesting anomaly.** Beta 1.98 vs SPY but only **0.65 vs SOXX** (R² 0.55). AVGO is a high‑beta market stock but a *low‑beta semis* stock — it has been the defensive-ish leg inside an extremely volatile sector. That combination does not reduce portfolio risk; it converts sector volatility into market‑directional volatility.

**Momentum reversal is confirmed, not a blip.** Sharpe goes from +0.58 (12m) to −0.03 (6m) on essentially unchanged volatility (52.8% → 53.8%). That is a mean‑shift in returns, not a vol event. Price sits 27.7% below the June high of $479.93 and ~19% above the November low close of $291.53. The most recent session (2026‑11‑13) closed at $347.01 after a −4.8% day on 31.7M shares — elevated volume on down days.

*Data‑consistency note:* the volatility tool reports Sharpe 0.387 while the dedicated Sharpe/Sortino tool reports 0.578 on the same 252‑day window — differing return‑series construction. I use 0.578 (with a matching annualised return of 30.53%) and treat both as "Sharpe roughly 0.4–0.6, i.e. mediocre for a 52%‑vol name."

---

## 3. Composite Quant Signal: **NEUTRAL**

Quality alone would justify a Strong Buy; the other four factors pull against it. With equal weights across the five pillars, three are negative (value, momentum, low vol), one strongly positive (quality), one positive‑but‑fragile (revision). That is the definition of a wash.

There is a coherent story in the tension: **this is a high‑quality business trading at a high multiple in a broken uptrend.** Quality and revisions say the franchise is intact and accelerating; value, momentum and volatility say the price already capitalises years of that acceleration and the market has begun to re‑rate it lower. When quality and momentum disagree this violently, the historical base rate favours the trend over the fundamentals for the next 1–2 quarters — hence Neutral, not Buy.

**What would move me:** a reclaim of ~$400 (the September/October shelf) with the 12‑1 momentum back above zero would flip momentum to Buy and lift the composite to Buy. A break of $291.53 (52‑wk closing low) would put the composite at Sell regardless of quality.

---

## 4. Key Quant Risk Flags

1. **Momentum reversal / trend break — HIGH.** 12‑1 −2.7%, 6‑1 −4.0%, 27.7% below the 52‑wk high, 39.3% peak‑to‑trough drawdown, Sharpe now negative on the trailing 6 months. Momentum factors are persistent; the current reading is a headwind, not noise.
2. **Valuation compression — HIGH.** 38.8x trailing earnings and 39x free cash flow, a ~48% P/E premium to NVDA and 3.7x MU's multiple. FCF yield ~2.6% offers no cushion. Note the 11.1x FY2028 P/E only works if the $31 EPS is delivered — i.e. the stock's "cheapness" is an artifact of long‑dated estimates.
3. **Factor crowding / semi‑complex beta — MEDIUM‑HIGH.** Correlation 0.735 to SOXX, 0.657 to AMD, 0.638 to TSM, 0.575 to MU. Any de‑risking of the AI‑semiconductor complex transmits nearly one‑for‑one in direction. Mitigant: correlation to NVDA is only 0.446, so AVGO is *not* the purest NVDA proxy.
4. **High idiosyncratic volatility — MEDIUM‑HIGH.** 52% annualised vol, R² of just 0.385 vs SPY means ~62% of variance is unhedged, stock‑specific. Beta 1.98 amplifies any market drawdown roughly 2x.
5. **Estimate‑revision data quality — MEDIUM.** The +21.5% revision rests on **n = 2** analysts at a 4‑year horizon. Do not size a position on it. Treat as indicative only.
6. **Dilution / capital allocation — LOW‑MEDIUM.** Sole Piotroski failure is F7; accruals are clean, so this is a governance/issuance flag rather than an earnings‑quality flag.
7. **Liquidity — NO FLAG.** ~$1.7T cap, 20–40M shares/day, tight spreads. Fully investable at institutional size.

**Peer data gaps I could not close:** TSM's returned valuation multiples are corrupt (P/E 1.0, EV/EBITDA −0.12) and were excluded from peer comparison — I ranked against MU/NVDA/AMD only. The "sector peer" list mixes semis with software/infrastructure names, so I hand‑filtered to semiconductor comps; the value‑factor ranking is drawn from the 25‑name top‑market‑cap universe rather than a clean semi‑only cohort, so the AVGO value rank is approximate (10–15 of 25) rather than exact.
