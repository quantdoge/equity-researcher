# Quant Analyst

- Symbol: ULTA
- Elapsed: 52.8s

---
# ULTA Beauty (ULTA) — Quantitative Factor Analysis

**Price:** $673.89 | **Mkt cap:** ~$30.3B | **EV:** ~$32.0B | Sector: Consumer Cyclical / Specialty Retail; Beta (profile, 5y monthly) 0.827

Peer cohort used for cross-sectional ranks (n=5, true beauty/specialty comps — the tool's "sector" list is a mega-cap Consumer Cyclical grab-bag): **ELF, EL, SBH, BBWI** + ULTA.

---

## 1. Factor Scores

| Factor | Score / Raw | Sector Rank (of 5) | Signal |
|---|---|---|---|
| **Value** | P/E 26.3 · EV/EBITDA 17.5 · P/FCF 28.4 · P/B 10.8 · FCF yld 3.5% | **3 / 5** (middle) | **Neutral / Negative** |
| **Momentum** | +19.63% (12-1, ex-last-21d) | **1 / 5** | **Positive** |
| **Quality** | ROE 41.1% · GP/Assets 0.692 · Accruals −0.050 | **1 / 5** | **Strong (level) / decaying (trend)** |
| **Low Vol** | 36.0% ann. vol · β 0.481 · maxDD −35.2% | **1 / 5** | **Positive (relative only)** |
| **Earnings Revision** | +11.59% (see caveat) | **1 / 5** | **Upgrade — low confidence** |
| *Supporting* | Piotroski F-Score **6/9** (Moderate) · ROIC 31.1% | — | Neutral |

**Peer comparison detail (absolute values):**

| | P/E | EV/EBITDA | P/FCF | ROE | GP/A | 12-1 Mom | Vol | Beta | EPS Rev |
|---|---|---|---|---|---|---|---|---|---|
| **ULTA** | 26.3 | 17.5 | 28.4 | **41.1%** | **0.692** | **+19.6%** | **36.0%** | **0.48** | **+11.6%** |
| ELF | 281.0 | 49.6 | 38.6 | 2.3% | 0.483 | +2.7% | 54.3% | 1.14 | +9.7% |
| EL | 228.1 | 28.8 | 31.6 | 4.8% | 0.575 | +2.8% | 47.1% | 1.12 | −14.6% |
| SBH | 9.0 | 9.7 | 8.5 | 22.5% | 0.670 | +13.0% | 43.7% | 0.71 | +6.5% |
| BBWI | 5.9 | 5.5 | 4.4 | −50.7% | 0.629 | +16.8% | 57.8% | 0.99 | +9.8% |

ULTA is the **only name ranking top-quartile on quality, momentum, low-vol AND revisions simultaneously** — the classic rare "multi-factor" profile. But it ranks only 3rd on value, and the *cheaper* names on the value axis (SBH, BBWI) are structurally compromised (BBWI ROE −50.7%).

---

## 2. Price Statistics

| Metric | 504-day (2y) | 252-day (1y) |
|---|---|---|
| Annualised return | **31.19%** | **13.18%** |
| Annualised volatility | 33.75% | 36.44% |
| **Beta vs SPY** | **0.494** | **0.484** |
| **Alpha (annualised)** | **+22.01%** | **−2.09%** |
| R² vs SPY | 0.042 | 0.047 |
| **Sharpe (rf=0)** | **0.924** | **0.362** |
| **Sortino (rf=0)** | **1.343** | **0.481** |
| Max drawdown | −36.23% | −35.20% |
| Implied downside deviation | 23.2% | 27.4% |

**Alpha significance:** With R²≈0.04, residual vol is ~99% of total. At 504d, se(α) ≈ 0.42%/mo → **t ≈ 4.3, statistically significant**. At 252d, se(α) ≈ 0.65%/mo → **t ≈ −0.27, not significant**. The 22% two-year alpha is real but is **entirely idiosyncratic and is decaying** — the trailing year has delivered zero risk-adjusted excess return.

**Correlation structure (252d):** SPY **0.216** | SBH 0.473 | EL 0.327 | ELF 0.295 | BBWI 0.268. The market correlation is remarkably low — ULTA trades on its own earnings story, not on the tape. Genuine diversifier, but a **poor vehicle for sector beta exposure**.

---

## 3. Composite Quant Signal

### **BUY** (composite score: strong; conviction: moderate)

Four of five factor legs are top-ranked, and risk-adjusted performance over 2 years is solid (Sharpe 0.92, Sortino 1.34). Withheld from Strong Buy on three counts: (a) value ranks mid-pack at 26.3× earnings against an ~11% EPS CAGR (PEG ≈ 2.4); (b) quality is high in *level* but decelerating sharply in *trend*; (c) the momentum is a rebound, not a trend.

---

## 4. Key Quant Risk Flags

1. **⚠ Quality decay (highest-conviction flag).** ROIC has fallen monotonically for four straight years: **42.7% → 40.3% → 35.8% → 31.1%**. ROE: **63.4% → 56.6% → 48.3% → 41.1%**. The quality factor scores "high" on level but the derivative is negative. F-Score 6/9 with **zeros on ROA improvement, asset-turnover improvement, and leverage** — all three efficiency tests fail. This is the single biggest disconnect between the factor screen and the fundamentals.

2. **⚠ Momentum reversal risk.** The +19.6% 12-1 return was earned *recovering* from a −35.2% peak-to-trough drawdown inside the trailing year (price ~$517–548 in Aug–Sep, now $673.89). Rebounds-from-lows have materially higher reversal rates than trend-continuation momentum. Confirmed by the alpha collapse: +22.0% (504d) vs −2.1% (252d).

3. **⚠ Beta is unreliable / understated.** Daily beta 0.48 vs profile 5-year monthly beta 0.83. R² of 0.04–0.05 means ~95% of variance is unexplained by the market — **capital-asset-pricing risk models will mis-size this position**. Do not use beta 0.48 for hedging or position-sizing; the true economic sensitivity is closer to 0.8.

4. **⚠ Earnings-revision signal is data-compromised.** The tool reports +11.59% on the **FY2031** estimate ($44.40 vs $39.79) — but $39.79 is exactly the current FY2030 consensus, indicating a **fiscal-period mismatch rather than a true 3-month revision**. Coverage is only **n=3 analysts** on that horizon. *Corroborating evidence is nonetheless bullish*: 12 price targets over the past 4 months show a clear upward drift (Jefferies 670→730, BofA 650→700, DA Davidson →730, Piper →710, Goldman →667); median of the 5 most recent PTs ≈ **$710** (~+5% vs spot). Treat the *direction* as valid, the *magnitude* as unusable.

5. **⚠ Statistical insignificance of ranks.** Cross-sectional ranks are computed against **n=5 peers**. No quintile rank on a 5-name sample is statistically meaningful — treat ranks as ordinal context, not z-scores. Factor crowding within beauty is also asymmetric: the value leg (SBH, BBWI) is a value trap (negative/fragile ROE, declining mall traffic), leaving ULTA as the crowded "quality at a price" long.

6. **⚠ Valuation / estimate-gap risk.** 26.3× P/E and 28.4× P/FCF price in ~11% EPS growth (FY27 $29.19 → FY31 $44.40). With gross margin already under pressure (UBS flagged gross-margin decline in Aug), the multiple offers no cushion. Dividend yield: none.

7. **Liquidity:** No flag — mega-cap, ~$30B, deep liquidity.

---

**Bottom line:** A rare four-leg top-ranked factor profile on quality, momentum, low-vol and revisions — genuinely attractive on a cross-sectional screen. But the numbers behind the quality score are decelerating every year, the momentum is a mean-reversion bounce off a −35% drawdown, the alpha has already gone to zero over the trailing twelve months, and the revision signal that supports the thesis is arithmetically suspect. **BUY on the factor stack, sized with beta ~0.8 not 0.48, and monitored on ROIC trend — a fifth consecutive year of ROIC decline would break the thesis.**
