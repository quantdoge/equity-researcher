# Quant Analyst

- Symbol: LULU
- Elapsed: 98.7s

---
# LULU — Quantitative Factor & Risk Assessment

**Price $101.06 | Mkt Cap $11.7B | EV $12.02B (net-debt-neutral) | Sector: Consumer Cyclical / Apparel-Retail**

---

## 1. Factor Scores Table

| Factor | Score | Sector Rank (of ~19) | Signal |
|---|---|---|---|
| **Value** | **Top decile** — P/E 7.62, EV/EBITDA 4.40, P/B 2.43, P/FCF 13.06 | **1 / 19** | **Strong positive (but see trap flag)** |
| **Momentum** | 12-1 return **−7.3%**; spot −40% since 11/21/25 | **~17 / 19** | **Strong negative** |
| **Quality** | ROE 31.8%, ROIC **32.7%**, GP/Assets 0.743, accruals −0.28% | **~2 / 19** | **Positive on level, negative on trend** |
| **Low Vol** | Vol **47.2%**, beta 0.81, max DD **−50.6%** | **~18 / 19** | **Negative (fails screen)** |
| **Earnings Revision** | Tool: +12.64% "upgrade" — **artifact, see §5**; true direction **negative** | **~15 / 19** | **Negative** |

**Peer multiple context (raw factor inputs):**

| | P/E | EV/EBITDA | P/B | P/FCF | ROE | GP/Assets | Vol | Beta |
|---|---|---|---|---|---|---|---|---|
| **LULU** | **7.6** | **4.4** | 2.4 | 13.1 | 31.8% | 0.743 | **47.2%** | 0.81 |
| TJX | 28.4 | 19.1 | 15.3 | 31.8 | 53.9% | 0.523 | 26.4% | 0.22 |
| NKE | 17.3 | 12.3 | 3.6 | 24.6 | 20.9% | 0.518 | 37.2% | 0.67 |
| DECK | 11.9 | 7.6 | 4.9 | 11.1 | 41.0% | 0.856 | 39.2% | 1.06 |

LULU is the cheapest name in the peer set on P/E (54% below the next cheapest, DECK) and EV/EBITDA (42% below DECK). **Critically, that cheapness is built on earnings that consensus expects to shrink** — see §5. Forward P/E on FY2027E EPS ($9.61) is **10.5x**; on FY2028E ($8.37) it is **12.1x** — no longer a deep-value multiple.

---

## 2. Price Statistics (252-day window)

| Metric | Value | Read |
|---|---|---|
| Annualised return | **−60.85%** | Catastrophic absolute performance |
| Annualised volatility | 47.2–47.7% | ~2.6× SPY; highest in peer set |
| **Beta vs SPY** | **0.811** (profile: 0.841) | Sub-1 market sensitivity |
| **Alpha (annualised)** | **−71.45%** | Huge negative, but **t-stat ≈ −1.6 → NOT significant** |
| **R² vs SPY** | **0.0762** | Only 7.6% of variance is market — 92% idiosyncratic |
| **Sharpe** | **−1.277** | Bottom-decile risk-adjusted |
| **Sortino** | **−1.596** | Downside dev > total dev ⇒ fat left tail |
| Max drawdown (252d) | **−50.63%** | Peak-to-trough from Dec-24 high ($423.32) ≈ **−76%** |

**Rigour note:** with R² of 0.076, residual vol is ~45.8%, implying a standard error on annualised alpha of roughly ±46pp. The −71% alpha is directionally real but statistically indistinguishable from a large negative draw plus noise. **Do not present the alpha number as precise** — this is a beta-0.81 stock whose risk is almost entirely stock-specific.

**Return decomposition:** beta 0.81 × modest market return explains ~nothing; −61% is idiosyncratic de-rating, not market drag.

---

## 3. Cross-Sectional Correlation Structure

| | LULU | TJX | NKE | DECK | SPY |
|---|---|---|---|---|---|
| LULU | 1.00 | 0.35 | 0.45 | 0.51 | **0.27** |

Lowest SPY correlation of any name measured (TJX 0.13, NKE 0.29, DECK 0.43). LULU offers genuine diversification — and genuine standalone risk. Correlation to DECK (0.51) is the highest, so consumer-discretionary athletic/apparel factor exposure is the dominant shared driver.

---

## 4. Quality Detail — level is elite, trend is deteriorating

| FY End | ROE | ROA | ROIC |
|---|---|---|---|
| Feb-2026 | 31.8% | 18.7% | **32.7%** |
| Feb-2025 | 42.0% | 23.9% | 42.5% |
| Jan-2024 | 36.6% | 21.9% | 37.8% |
| Jan-2023 | 27.2% | 15.3% | 31.5% |

ROIC has fallen ~980bp in two years. **Piotroski F-Score = 6 ("Moderate")** with three zeros that matter: **no ROA improvement, no gross-margin improvement, no asset-turnover improvement**. Accruals are clean (−0.28%), so this is *not* an accounting-quality problem — it is an operating-decline problem. That distinction is the difference between a cheap stock and a value trap's early innings.

---

## 5. Earnings Revision — the tool's +12.6% is an artifact

`calculate_earnings_revision_score` returned **+12.64% (upgrade)** by comparing the **FY2031** consensus ($10.57, 9 analysts, range $9.93–$11.38) against **FY2030** ($9.38). That is a *growth rate across different fiscal years*, not a revision to the same forward period — the function's own spec says it should hold the period constant. **I discount it entirely.**

The actual revision evidence is decisively negative:
- Consensus EPS curve: **FY26 $13.05 → FY27 $9.61 (−26%) → FY28 $8.37 (−13%)** — a two-year earnings contraction priced in.
- Price targets: **8 of the 10 most recent are cuts** (Baird $140→115, Stifel $134→100, Piper $110→80, MS $83, UBS $120→106, WF $95 "Where's the Bottom?"), plus a fresh BMO **Underperform at $70**. Cluster of PTs $70–$120, median ≈ **$100** vs spot $101 — the sell side now sees **zero upside**.
- Dispersion is wide (FY29 range $5.82–$14.06 across 14 analysts on a 2.4× spread) → **low-confidence estimates; treat far-dated consensus as noise.**

---

## 6. Composite Quant Signal

### **SELL** (moderate conviction — not Strong Sell)

**Scoring:** Value +2, Quality +1 (level) / −1 (trend), Momentum −2, Low Vol −2, Revisions −2 → **net negative**.

**The bull case the numbers do support:** top-decile cheap, top-quintile returns on capital, clean accruals, net-debt-free EV, and the lowest market correlation in the group. If FY2027 EPS stabilises at ~$9.60, the stock trades ~10.5x with a 32% ROIC — that is a legitimate re-rating candidate.

**Why it still scores Sell:** cheapness is measured on stale earnings, and every forward-looking input — momentum, revisions, PT direction, ROIC slope — is negative. This is textbook **value-trap morphology**: low multiple + negative momentum + negative revisions + flat gross margin. Deploying on value alone historically underperforms in exactly this configuration.

---

## 7. Key Quant Risk Flags

1. **Momentum reversal / falling-knife:** −50.6% drawdown and −76% from the Dec-2024 peak; price down another ~40% since 11/21/25. No statistical evidence of a momentum trough.
2. **Value trap (highest risk):** P/E 7.6 backed by EPS the Street expects to fall 26% and 13%. Consensus PTs cluster at the current price — no valuation cushion in the sell-side model.
3. **Volatility regime:** 47% annualised vol, Sortino (−1.60) worse than Sharpe (−1.28) → fat left tail. Position sizing must assume a repeat of −50% is plausible, not tail.
4. **Estimate dispersion / data quality:** 2.4× spread on FY2029 EPS, 6–9 analysts on far-dated years, and a period-mismatched revision tool. **Low-confidence consensus** — weight revisions less, weight the realised FY27/FY28 curve more.
5. **Factor crowding:** *low* on market factor (0.27 SPY corr) but moderate on apparel peers (0.45–0.51). Crowding is not the risk here; standalone de-rating is.
6. **Liquidity:** **No flag.** ~3M shares/day (~$300M) — ample. Sample size (252d daily, n≈252) is adequate for vol/Sharpe/beta; it is **not** adequate for the alpha estimate (low R²) or for any statement about a 2-year-plus regime break.

**What would flip this to Buy:** two consecutive quarters of stabilised FY27 guidance (revision direction turning), gross margin inflecting positive (currently F-score = 0), and 12-1 momentum crossing above zero. Any one alone is insufficient; revisions plus momentum together is the entry trigger.
