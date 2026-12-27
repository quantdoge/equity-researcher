# Quant Analyst

- Symbol: MSTR
- Elapsed: 50.1s

---
Data collection complete. Writing the report.

---

# MSTR (Strategy Inc.) — Quantitative Factor Analysis
**As of 2026-12-24 close · Price $65.90 · Sector tag: Technology / Software-Application**

## First, a Measurement Warning

MSTR is **not a software stock**. Its vendor sector tag returns mega-cap peers (AAPL, MSFT, NVDA) that are meaningless comparables. Being precise about what this asset is matters more than any single factor score:

| Test | Result | Interpretation |
|---|---|---|
| Corr vs COIN (252d) | **0.82** | Crypto-beta vehicle |
| Corr vs MARA / RIOT | 0.56 / 0.44 | Loose miner linkage |
| Corr vs SPY | 0.53 | Only half-market |
| Beta vs SPY / R² | **2.67 / 0.285** | SPY explains 28% of variance → **alpha vs SPY is unreliable** |
| Beta vs COIN / R² | **0.97 / 0.683** | MSTR ≈ 1.0× COIN, no premium |

Regression on COIN gives **alpha of −0.28% (i.e. zero)**. MSTR has delivered *COIN-like returns with none of the outperformance*, while carrying 84% vol. Sector ranking below therefore uses the **digital-asset peer set (COIN, MARA, RIOT)**, not the software tag.

## 1. Factor Scores Table

| Factor | Score (0–10) | Peer Rank (of 4) | Signal |
|---|---|---|---|
| **Value** | 6 | **#1** on P/B; unrankable on earnings | Mixed — cheap assets, unusable earnings |
| **Momentum** | 2 | #2 (only because MARA is worse) | **Strong negative** |
| **Quality** | 2 | #2 | Low |
| **Low Vol** | 1 | #4 (worst) | **Very negative** |
| **Earnings Revision** | 1 | n/a — data invalid | **Unusable / genuinely negative** |

**Value.** P/B **0.39x** (BVPS $170.05, Q3-26 equity $68.50B / ~402.7M sh) is the only genuinely attractive reading and would rank top-quintile in any universe. But P/E −4.33, EV/EBITDA −4.47, P/FCF −162.7 are all *negative*, which means earnings-based value composites reject the name outright rather than score it cheap. This is **asset value, not earnings value** — it is only "cheap" if book ≈ realizable NAV.

**Momentum (12-1).** −36.63%. Compounded with −47.9% (6M) and **−59.2% (3M)** — the decay is *accelerating*, not bottoming. COIN −36.95%, MARA −50.91%, RIOT −18.18%: the entire factor group is broken, so relative rank flatters MSTR.

**Quality.** ROE −7.54%, gross-profit/assets **0.53%** (Novy-Marx penalises this brutally — the asset base is Bitcoin, which generates no gross profit), Piotroski **F-Score 3/9 (Weak)**. Only accruals are clean (−0.0613). COIN is the only peer with positive ROE (8.52%) and GP/A (18.06%).

**Low Vol.** 84.1% annualised vol, beta 2.66, **max drawdown 72.63%**. Bottom decile — this factor contributes nothing but risk.

**Earnings Revision — the tool is wrong, and I am overriding it.** The +416.96% "upgrade" is an artifact: it compares **FY2029** EPS ($100.57) against **FY2028** ($19.45) using **one single analyst**. That is not a 3-month forward revision. The actual near-term revision evidence is bearish:
- **FY2025 actual EPS −$15.23 vs consensus +$16.51** → a −$31.74 miss (−192% of consensus). Estimate accuracy is nil.
- **FY2026E −$6.39** across 6 analysts, range **−$34.38 to +$22.75** — dispersion of ±4.4x the mean. Statistically meaningless.
- FY2026E revenue $501M vs FY2025 $477M = **+5.0%** for the entire operating business.

## 2. Price Statistics (252-day window, 0% risk-free)

| Metric | 252d | 126d |
|---|---|---|
| Annualised return | **−46.7%** | **−50.0%** |
| Annualised volatility | 84.95% | 91.23% |
| **Sharpe** | **−0.55** | −0.548 |
| **Sortino** | **−1.03** | −0.994 |
| Max drawdown | **−72.63%** ($190.20 → $51.65) | — |
| Beta vs SPY | 2.672 | — |
| Alpha vs SPY (ann.) | **−112.0%** (R² 0.285 — low confidence) | — |
| Beta / Alpha vs COIN | 0.968 / −0.28% (R² 0.683) | — |

**Path:** ATH $473.83 (2024-11-20) → **$65.90 = −86.1%**. From the 2025 high of $455.90: **−85.6%**. 52-week: −58.5%. 52-week range ≈ **$51.65–$190.20**.

**The Sortino/Sharpe gap is a tell.** Downside deviation (45.3%) is far *below* total volatility (85%). The upside moves were the violent ones — yet the return was still −46.7%. Translation: **every rally was sold.** The 2026-12-03 session (−15.5% to $70.96 on 95.8M shares, ~4x normal) is textbook distribution.

## 3. The Core Quant Finding: An Inverted Flywheel

| | FY2024 | FY2025 | Q3-2026 |
|---|---|---|---|
| Total equity | $18.23B | $51.04B | **$68.50B** |
| Diluted shares | 192.5M | 277.7M | **~402.7M** |
| **BVPS** | $94.7 | $183.83 | **$170.05** |
| Net debt | $7.22B | $5.98B | $4.27B |

Share count is up **+109% in two years** (Piotroski F7 = 0), yet **BVPS fell 7.5% over the last nine months**. The mechanism is arithmetic: issuing equity at $65.90 when BVPS is $170 **transfers ~61% of each dollar raised away from existing holders**. The accretion flywheel that justified MSTR's historical 1.5–2.5x NAV premium only works when shares are issued *above* NAV. At **0.39x NAV it runs in reverse** — and the company's model is built on continuous issuance.

Valuation context on the operating business: EV ≈ **$27.4B** (Mkt cap $26.54B − cash $5.91B + debt $6.78B) against FY2026E revenue of $501M = **54.7x EV/Sales**. FY2025 gross profit of $327.8M less SG&A $274.9M leaves the software segment roughly breakeven; of the −$5.44B operating loss, ~$5.50B is digital-asset remeasurement. **The operating business is a rounding error; the equity is 100% a levered Bitcoin position.**

## 4. Composite Quant Signal: **SELL**

Four of five factors are negative, one is only conditionally positive, and the positive one is a valuation floor that is actively eroding via dilution. This is a **value trap in a confirmed downtrend** — not a "Strong Sell" only because 0.39x book and a 0.97 COIN beta mean you are now paying a discount for coin exposure that historically cost a premium.

**Upgrade trigger:** P/B troughing *and* 3-month momentum turning positive *and* share count flat for two quarters. None are close.

## 5. Key Quant Risk Flags

1. **Dilution / inverted ATM flywheel (highest conviction).** +109% shares in 24 months; BVPS −7.5% in 9M despite issuance. NAV per share is *shrinking*. This is the dominant, measurable destroyer of value.
2. **Momentum deterioration, not reversal.** −86% from ATH, −59% in 3 months, lower highs intact. No base formation. Momentum-reversal (bounce) risk is real but unconfirmed — every prior rally in this window was distributed.
3. **Factor & idiosyncratic crowding.** Corr 0.82 to COIN, beta 2.67 to SPY. Offers no diversification; it is a concentrated, reflexive crypto-beta bet with daily ±10–15% moves routine.
4. **Leverage convexity.** Net debt $4.27B, plus preferred classes (STRK/STRF/STRD/STRC) ranking **ahead of common** whose liquidation preference is *not* captured in the ratios tool's EV. True common NAV is therefore **materially below** the 0.39x P/B suggests.
5. **Liquidity — not a risk.** ADTV ~20–30M shares (~$1.5–2.0B/day). Exits are available; that is precisely why the drawdown was orderly.
6. **Statistical reliability flags.** (a) Alpha vs SPY rests on R² = 0.285 — treat the −112% figure as noise, not a constant. (b) Revision score rests on **n=1 analyst** and a 2029 horizon — discard it. (c) FY2026 EPS dispersion ±4.4x makes consensus uninformative. (d) 252-day windows are short for a 85%-vol asset; all Sharpe/Sortino values are one-regime estimates.

## 6. Data Gaps

- **Market-cap inconsistency:** profile $26.54B (≈402.7M sh) vs ratios tool $18.30B (stale 277.66M sh). I used the profile figure; P/B on the stale count would be 0.36x vs 0.39x — the conclusion is unchanged.
- **Preferred equity** not isolated in liabilities ($8.65B total vs $6.78B debt → $1.87B other, which may include deferred tax on Bitcoin gains and/or preferred). Common NAV discount is thus an **upper bound**.
- **Q3-2026 retained earnings** swung +$19.1B in one quarter (from −$15.20B), and `goodwill_and_intangibles` returned 0 in the quarterly feed. The Bitcoin fair-value mark is not cleanly separable from equity issuance in that quarter. Recommend verification against the 10-Q before acting on the exact BVPS.
- Operating cash flow for 2025 not retrieved (F-Score implies it was negative).
