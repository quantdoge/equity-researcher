# Quant Analyst

- Symbol: AVGO
- Elapsed: 39.8s

---
# AVGO — Broadcom Inc. | Quantitative Factor Report
*Data through 2026-11-30. Latest close $324.30. Sector: Technology / Semiconductors.*

---

## 1. Factor Scores

| Factor | Score / Raw Input | Sector Rank | Signal |
|---|---|---|---|
| **Value** | P/E **37.7x**, EV/EBITDA **27.2x**, P/FCF **37.8x**, P/B **15.2x**, div yield 0.76% | **4th of 5** (behind MU 10.2x, NVDA 26.0x, CSCO 35.3x; ahead of AMD 158.6x) → ~25th pctl | **Bearish / Expensive** |
| **Momentum** | Vendor score **−0.6%** (252d, 12-1); *my recomputation from raw tape:* **−18.5%** (2025‑11‑28 → 2026‑10‑30) | 2nd of 3 semis (NVDA −25.9%, MU −16.5%) | **Bearish** |
| **Quality** | ROE **40.4%**, ROIC **32.3%** (vs 17.4% prior yr), GP/assets **0.359**, accruals **−0.87%** (negative = clean), **Piotroski F = 8/9** | 3rd of 4 on ROE & GP/A (NVDA 76.3%/0.742, MU 61.4%/0.549) | **Bullish** |
| **Low Vol** | Ann. vol **48.6%**, beta vs SPY **2.03**, max DD **−39.3%** | Bottom of peer group on risk | **Strongly Bearish** |
| **Earnings Revision** | +21.5% "upgrade" — **artifact, see caveat** | n/a — not statistically usable | **Inconclusive** |

**Critical caveat on the revision score:** the tool compared the **FY2030** estimate ($49.15, *2 analysts*) against the **FY2029** estimate ($40.45, *6 analysts*). That is **cross-period growth, not a revision** — it cannot be interpreted as estimate revision momentum. The usable estimate structure is instead:
- FY2026 (near-complete): EPS **$11.68**, dispersion $11.55–$11.75 (17 analysts) — tight, high confidence
- FY2027: EPS **$19.67** (28 analysts); FY2028: **$31.17** (32 analysts)
- Implied growth of +68%/yr with revenue $106B→$284B is **far above anything in the historical record** and is dominated by long-dated bull-case models. Treat as unreliable.

---

## 2. Price Statistics

| Metric | 504d (2yr) | 252d (1yr) |
|---|---|---|
| Annualised return | 30.4% | negative (see below) |
| Annualised vol | **48.7%** | 52.3% |
| Beta vs SPY | **2.04** (R² = 0.35) | 1.97 |
| **Alpha (annualised)** | **+6.56%** | — |
| Sharpe (rf = 0%) | 0.62 | 0.31 |
| Sortino | 0.88 | — |
| Max drawdown | **−39.26%** | −39.26% |

**Alpha is not statistically significant.** With R² = 0.352, residual vol ≈ 39.2%, so standard error on the 2-year annualised alpha ≈ 27.7% → **t ≈ 0.24**. The +6.6% alpha is indistinguishable from zero; 65% of AVGO's variance is idiosyncratic. Beta 2.04 (daily, 2yr) vs the vendor's 5yr short-form beta of 1.50 — the risk load has risen materially.

**Realised return path (computed from raw closes):**

| Window | Return |
|---|---|
| 1 month | −0.5% |
| 3 months | −11.9% |
| 6 months | −29.3% |
| 12 months | **−18.9%** |
| YTD 2026 | −5.8% |
| 24 months | **+103.5%** (42%/yr) |
| From 52-wk high $479.93 (2026‑06‑02) | **−32.4%** |

The stock is in a confirmed drawdown: −39.3% peak-to-trough (June 2 → Nov 5 low $291.53), with a lower-high sequence since. Dividend-adjusted 2-year compounding is strong, but **all of it was earned in the first 12 months**; the trailing 12 months destroyed 19% of capital.

---

## 3. Cross-Sectional Position (Sector)

AVGO is the **high-quality / high-price / high-beta** name in semis, while Micron is the cheap-and-high-quality outlier:

| | P/E | EV/EBITDA | P/FCF | ROE | GP/A | 12-1 Mom |
|---|---|---|---|---|---|---|
| **AVGO** | 37.7 | 27.2 | 37.8 | 40.4% | 0.36 | −18.5% |
| MU | 10.2 | 7.6 | 14.7 | 61.4% | 0.55 | −16.5% |
| NVDA | 26.0 | 21.3 | 32.3 | 76.3% | 0.74 | −25.9% |
| CSCO | 35.3 | 24.1 | 36.7 | n/a | n/a | n/a |
| AMD | 158.6 | 93.7 | 102.1 | n/a | n/a | n/a |

**Correlation (252d):** AVGO–SPY **0.62**, AVGO–AMD **0.66**, AVGO–MU **0.57**, AVGO–NVDA **0.45**, AVGO–CSCO 0.48. Moderate idiosyncratic content but high absolute beta — this is a market-beta exposure, not a diversifier.

---

## 4. Composite Quant Signal: **NEUTRAL**

Factor-weighted: Quality (+2) + Value (−2) + Momentum (−2) + Low-Vol (−2) + Revisions (0) → **net negative tilt, but held at Neutral** because business quality is genuinely elite and accelerating (ROIC 17.4% → 32.3%, F-score 8, negative accruals, OCF $47.2B vs NI $45.5B).

The debate is purely price vs. quality: **32% ROIC at 37.7x earnings and 2.0 beta**. Valuation is discounting the FY2027–28 estimate hockey-stick, which carries only 2–6 analysts at the long end. This is not a value or momentum candidate; it is a quality-momentum-reversal situation.

**Upgrade triggers:** 12-1 momentum turning positive; P/E < 30x; beta compression below 1.6.
**Downgrade triggers:** further negative estimate revisions to FY2027; break below $291.53.

---

## 5. Key Quant Risk Flags

1. **Momentum reversal / broken trend.** −19% 12-month, −32% off high, and the entire semi peer group is negative (NVDA −26%, MU −16%). This is a **sector-wide momentum unwind** — a crowded, now-de-rating factor.
2. **Factor crowding in AI semis.** All five names carry high SPY beta (0.60–0.70 correlation); a market drawdown hits AVGO at 2.0x.
3. **Valuation risk is the dominant factor.** 27x EV/EBITDA and 38x P/FCF price in an estimate path with enormous dispersion. Any FY2027 downgrade re-rates the multiple violently.
4. **Statistical power is limited.** Alpha t ≈ 0.24 (not significant); the revision score is a **methodology artifact** (FY2030 vs FY2029, 2 analysts) and must not be cited as an upgrade signal. Long-dated estimates rest on 2–6 analysts.
5. **Data integrity flags:** (a) valuation tool uses a reference price of **$350.80 vs latest close $324.30** (−7.6%), so multiples are ~8% overstated on a mark-to-market basis (adjusted: P/E ≈ 34.8x, P/FCF ≈ 35.0x); (b) vendor momentum (−0.6%) conflicts with the raw tape (−18.5%). I trust the raw tape, but **both agree on direction: negative**. (c) FY2026 period-end dated 2026‑11‑01 is effectively the just-completed fiscal year.
6. **Not low-vol, not defensive.** 48.6% vol, −39% drawdown — position sizing must reflect a 2x-beta instrument.

*Bottom line: elite business, poor entry point. Quality earns a Buy on fundamentals only; the factor composite supports Neutral until momentum inflects or valuation compresses below ~30x.*
