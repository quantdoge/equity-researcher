# Quant Analyst

- Symbol: AZO
- Elapsed: 85.8s

---
# AZO — Quantitative Factor & Risk Report

**Data snapshot caveat up front:** the returns/valuation tools run through a current price of **$3,018.95**, while my raw OHLCV pull (requested to 2026-02-20) stops at $3,748.52. Analyst notes confirm the timeline — AZO printed ~$2,782–$2,895 in Sept 2026 (post-Q4 "underwhelming" print) and $3,399 on 2026-11-30. **There has been a severe ~-28% drawdown from the $4,354 peak (Sept 2025).** All price statistics below are tool-native (through present).

## 1. Factor Scores

| Factor | Score | Sector Rank | Signal |
|---|---|---|---|
| **Value** | **40 / 100** | 2 of 3 (HD/LOW) | **Neutral** |
| **Momentum** | **55 / 100** | n/a (not computed for peers) | **Neutral — reversal risk** |
| **Quality** | **65 / 100** | n/a — *ROE unusable* | **Positive, but decaying** |
| **Low Vol** | **35 / 100** | n/a | **Negative** |
| **Earnings Revision** | **30 / 100** | n/a | **Negative** (reported "+19.83% upgrade" is invalid — see §5) |

**Value detail** (AZO vs Home Improvement peers):

| Metric | AZO | HD | LOW |
|---|---|---|---|
| P/E | 19.79 | 24.49 | **19.44** |
| EV/EBITDA | **17.01** | 16.37 | 13.82 |
| P/FCF | **28.04** | 27.47 | 16.86 |
| P/B | n/a (BVPS **-$148.38**) | 27.12 | n/a (BVPS -$17.71) |

Mid-pack on earnings, but the **most expensive peer on EV/EBITDA and P/FCF**. EV $63.3B vs. mkt cap $50.9B ⇒ ~$12.4B net debt; 17.0x trailing / ~14.3x on FY26E EBITDA of $4.42B.

**Quality detail:** ROIC **36.3%** — high in absolute terms but the trend is the problem: **52.8% (FY23) → 49.7% (FY24) → 40.7% (FY25) → 36.3% (FY26)**, −16.5pp in three years. ROA 15.8% → 11.9% over the same span. Offsets: gross profit/assets 0.492 (Novy-Marx positive), accruals **−3.13%** (negative accruals = high earnings quality, cash conversion ahead of net income: OCF $3.25B vs. NI $2.57B). Piotroski **F-Score 6/9** — fails all three efficiency/improvement tests (ROA trend, gross margin trend, asset turnover trend), confirming the deterioration is real, not just base effects. **ROE of −102.81% is an artifact of negative book equity from buybacks and must be ignored.**

## 2. Price Statistics

| Metric | 252-day | 126-day |
|---|---|---|
| Annualised return | **−19.35%** | +0.71% |
| Annualised volatility | 31.2–31.8% | 29.3–29.8% |
| Beta vs. SPY | **0.142** | **−0.045** |
| Alpha (annualised) | **−28.71%** | **+8.84%** |
| R² vs. SPY | **0.0052** | **0.0007** |
| Sharpe (0% rf) | **−0.62** (−0.86 vol-tool) | +0.024 (+0.307 vol-tool) |
| Sortino | **−0.846** | +0.035 |
| Max drawdown | **−28.09%** | −11.32% |
| 12-1 / 6-1 momentum | **+9.77%** | **+15.80%** |

**The beta and alpha figures are statistically meaningless and must not be used in a risk model.** R² of 0.005 (and 0.0007) means market return explains **0.5% of AZO's variance**. Correlation to SPY is **0.072** — the stock trades on its own news flow, not the tape. Beta is unidentifiable from this sample; the vendor profile beta of 0.361 is a more sensible prior. Correspondingly, the −28.7% "alpha" is not skill or anti-skill, it is stock-specific repricing that the two-factor regression cannot decompose. Note also AZO's correlations run to its **industry** peers (HD **0.534**, LOW **0.508**, TJX 0.383), not the market.

## 3. Composite Quant Signal: **NEUTRAL (negative tilt)** — 45/100

Simple average of the five factor scores (40, 55, 65, 35, 30) = 45, squarely Neutral. The tilt is negative because the two *forward-looking* factors (revisions, momentum) both point down, while the one supportive factor (quality) is high in level but falling fast.

**The single most important number in this report:** 12-1 momentum is **+9.77%** *while* the trailing 252-day total return is **−19.35%**. Those are arithmetically irreconcilable unless the last ~21 trading days delivered roughly **−26%** (the 126-day window implies ~−13%). Either way, this is a **momentum-crash configuration** — the classic signature of a name exiting the momentum long book. The positive momentum signal is stale and about to flip negative at the next rebalance.

## 4. Key Quant Risk Flags

1. **Momentum reversal risk — HIGH.** Positive 12-1 (+9.8%) coexisting with a violent one-month drawdown and price ~28% off the Sept-2025 high. Momentum is a lagging, decaying signal here; expect a negative crossover within 1–2 months.
2. **Earnings-revision signal is a FALSE POSITIVE — highest priority.** The tool reports +19.83%, comparing **$257.97 (FY2030E) against $215.27 (FY2029E)** — two *different* fiscal periods. That is a period roll-forward, not an analyst revision. The genuine revision evidence contradicts it: **≥7 brokers cut targets on 2026-09-23** (UBS $4,230, Raymond James $3,700 from $4,000, BMO $3,500 from $4,000, Roth/UBS $3,850 from $4,023, Baird $3,400 from $3,600, Truist $3,648, Guggenheim $3,750 from $4,000, Mizuho $3,000) after an "underwhelming" Q4. FY26E EPS implies **+2.6% growth** — a sharp deceleration from the ~12-13% embedded in FY27–FY28E.
3. **Factor-crowding / valuation risk.** AZO is a crowded "quality compounder + buyback" name. Negative book equity (−$148.38/sh) means P/B screens are unusable and the entire equity story rests on ROIC persistence — which has fallen 16.5pp in three years.
4. **Beta/correlation breakdown.** R² = 0.005 (252d) to 0.0007 (126d). Do not hedge AZO with SPY or size it off a 0.14 beta — the hedge is non-functional. Idiosyncratic risk is effectively 100% of total risk.
5. **Liquidity is adequate but not deep.** ADV ≈ 130–150k shares (~$450M notional); 300k+ share days cluster around catalysts. Fine for most mandates, but elevated slippage at peak size.
6. **Small-sample caveats.** Sector rank is computed against only HD and LOW (the remaining sector list — AMZN, TSLA, MCD, TJX, BABA, PDD, TM, SBUX — are not comparables). **n=2 for the cross-section is not a rank, it is a comparison.** Peer-level ROIC/ROA were not retrieved. Price-target mean $3,663 / median $3,699 (+21–22% vs. $3,019) is **9–11 months stale and composed mostly of cuts**; treat it as contaminated sentiment, not a valuation anchor.
