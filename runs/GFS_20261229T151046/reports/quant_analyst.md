# Quant Analyst

- Symbol: GFS
- Elapsed: 54.1s

---
# GFS — GlobalFoundries Inc. | Quantitative Factor Report
**Sector:** Technology / Semiconductors · **Market cap:** $21.15B · **Last close (2026-11-20):** $35.45 · **Data as of:** 2026-11-20

---

## 1. Factor Scores

Peer set = semiconductor pure-plays (NVDA, AVGO, TSM, MU, AMD, ASML), n=7 incl. GFS. Ranks are cross-sectional within that set.

| Factor | Score / Raw | Sector Rank | Signal |
|---|---|---|---|
| **Value** | P/E 24.2 · EV/EBITDA **8.69** · P/FCF 21.3 | **2 of 6 valid** (behind MU only) | **Positive** |
| **Momentum** | 12-1 return **−20.06%** | **3 of 7** (AVGO −9.2, TSM −15.9, then GFS) | **Negative (absolute + relative-to-peer-group all negative)** |
| **Quality** | ROE 7.4% · GP/Assets **0.099** · Accruals −0.049 | **5 of 5** (last) | **Negative** |
| **Low Vol** | Vol 67.1% · Beta 2.37 | **5 of 7** (TSM 49.8, ASML 52.5, AVGO 52.7, NVDA 59.8 ahead) | **Negative** |
| **Earnings Revision** | EPS fwd est +15.31% | n/a (methodology artifact — see flags) | **Unreliable / do not score** |

**Value detail:** EV/EBITDA of 8.69x is the standout — roughly a third of AVGO (31.2x) and ASML (42.6x), and below NVDA (23.6x). P/FCF 21.3 → FCF yield ~4.7%. Score is driven by genuine cheapness, not accounting noise (accruals negative → cash earnings exceed reported). *TSM excluded from the value rank: reported P/E 1.04 and EV/EBITDA −0.10 are clearly a data error (ADR/share-count mismatch).*

**Quality detail:** GP/Assets of 0.099 is the weakest in the peer group by a wide margin (MU 0.549, AVGO 0.359, TSM 0.288, AMD 0.223) — Novy-Marx quality is structurally poor for a trailing-edge foundry. ROIC path is deteriorating: **9.11% (2022) → 8.12% (2023) → −1.63% (2024) → 5.82% (2025)**. At 5.82% ROIC, GFS is likely earning below its cost of capital → value destructive on an economic basis despite reporting positive net income. Piotroski F-Score **7/9** (moderate; fails on no-dilution F7 and asset-turnover improvement F9) — this is the single most favourable quality datapoint and conflicts with the factor score, so treat quality as "weak but stabilising."

---

## 2. Price Statistics (252-day window)

| Metric | Value |
|---|---|
| 1Y total return | **+4.67%** (verified: $33.75 → $35.45, +5.04%) |
| SPY same window | $649.88 → $687.57 = **+5.80%** |
| Excess vs SPY | **≈ −0.8pp** |
| **Alpha (annualised, OLS)** | **−36.28%** — *see significance note* |
| **Beta vs SPY** | **2.377** (R² = **0.351**) · 5Y published beta 1.855 |
| Annualised volatility | **67.04%** |
| **Sharpe** | **0.07** |
| **Sortino** | **0.106** |
| **Max drawdown** | **−60.32%** (peak $89.33 on 2026-05-26 → $35.45) |
| 52-week range | **$31.97 – $89.33** |
| Last 1 month | 43.24 → 35.45 = **−18.0%** |
| Avg daily volume | ~4–5M shares (~$170M) — **liquidity is not a constraint** |

**Significance warning — this is the most important number in the report.** With 67% annualised vol and R² of only 0.351, the residual (idiosyncratic) volatility is ≈54%. The standard error on a 1-year annualised alpha is therefore ≈54pp → **t-stat on alpha ≈ −0.67. The −36% alpha is statistically indistinguishable from zero.** Beta is similarly imprecise (SE ≈ 3.4 on a point estimate of 2.38). The alpha/beta decomposition must be read as *"GFS is high-idiosyncratic-risk and market-insensitive-in-practice,"* not *"GFS destroyed 36 points of risk-adjusted value."* The raw return and drawdown figures are the trustworthy evidence; the regression parameters are not.

**Return path context:** GFS round-tripped. It ran from ~$32 (Nov 2025) to $89 (May 2026, +180%), then gave back 60% in under six months. The positive 1-year return is an artifact of the measurement window starting at a depressed price, not evidence of durable performance. Risk-adjusted performance (Sharpe 0.07, Sortino 0.11) is **effectively zero**.

---

## 3. Composite Quant Signal: **SELL**

| Factor | Direction | Weight in composite |
|---|---|---|
| Value | + | 1 of 4 |
| Momentum | − | 1 of 4 |
| Quality | − | 1 of 4 |
| Low Vol | − | 1 of 4 |

Three of four factors are negative. The value signal is real and material (8.7x EV/EBITDA), but it is the classic value-trap configuration: cheap multiple + bottom-quintile quality + negative momentum + 60% drawdown + ROIC below cost of capital. Empirically that combination continues to underperform until either (a) estimate revisions turn durably positive, or (b) momentum inflects. Neither is present.

**Valuation is the reason this is Sell and not Strong Sell** — with a $21B cap, ~$1.7B operating cash flow, and EV/EBITDA under 9x, downside is partially cushioned.

---

## 4. Key Quant Risk Flags

1. **Momentum reversal / dead-cat configuration.** −60% from the May 2026 peak, −18% in the last month alone, and the stock sits 11% off its 52-week low. Momentum is negative in *absolute* terms and has deteriorated sharply while the peer group fell only 9–16%. This is idiosyncratic breakdown, not sector beta.
2. **Statistically insignificant alpha — do not over-read the regression.** R² of 0.35 with 67% vol means the model explains almost nothing. Beta of 2.38 vs the published 5Y beta of 1.86 is a window artifact. Any thesis built on "beta 2.4 means X" is unsupported.
3. **Estimate-revision score is a methodology artifact — override it.** The tool reports +15.31% by comparing **FY2030 EPS of $5.80 against $5.03, which is the FY2029 consensus** — a different forecast period, not a revision of the same period. Coverage also collapses to **5 analysts on FY2030** vs 15 on FY2027/2026. **Sample too small and periods mismatched: no statistical significance.** The clean read on revisions is *negative*: sell-side price targets have been cut hard — from $125 (May) / $95 (Jun) → $75 / $60 → **$50 (Jefferies, Nov 4, "PT Lowered")** and **$51 with a downgrade to Neutral (BNP, Oct 5)**. Median of the last three targets ≈ **$51**; median of the last five ≈ **$60** vs spot $35.45. Target *direction* is down, which is the predictive component.
4. **Factor crowding / sector-wide negative momentum.** Every semi in the peer set has negative 12-1 momentum (−9% to −32%). GFS's own value cheapness means it is *not* crowded on the value leg — the crowding risk is on the growth/AI-adjacent leg that drove the 2026 round trip.
5. **Correlation / co-movement.** GFS–TSM 0.637, GFS–ASML **0.699**, GFS–AMD 0.659, GFS–MU 0.670, GFS–NVDA 0.471 (lowest). At ~0.65–0.70 correlation to fab-equipment and logic peers, GFS offers **very little diversification** — it behaves as a high-beta proxy with idiosyncratic execution risk layered on top.
6. **Liquidity: not a concern.** ~$170M/day. Earnings-day spikes (52.6M shares 2025-12-19; 21.7M 2026-05-27) are event-driven, not structural. No slippage flag.

**Data gaps:** TSM valuation ratios are corrupt (excluded from ranking). No peer earnings-revision scores were computable on a consistent basis, so the revision factor is unscored rather than ranked. Only 252 daily observations support the alpha/beta estimates — a single-year window is too short for a 2.4-beta, 67%-vol name to produce a significant alpha.
