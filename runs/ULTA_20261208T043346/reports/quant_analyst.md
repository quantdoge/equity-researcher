# Quant Analyst

- Symbol: ULTA
- Elapsed: 38.9s

---
I have sufficient data to complete the full quant workup. Writing the report now.

---

# ULTA Beauty (ULTA) — Quantitative Factor Report
**Price used: $673.89 (close 2026-12-04) | Mkt cap ~$27.5B | Sector: Consumer Cyclical / Specialty Retail (Beauty)**

## 1. Factor Scores

| Factor | Score | Sector Rank | Signal |
|--------|-------|-------------|--------|
| **Value** | P/E 25.5 · EV/EBITDA 17.0 · P/FCF 27.6 · P/B 10.5 | **Top quintile vs beauty peers** (cheapest by wide margin); ~median vs broad mkt | **Attractive (relatively)** |
| **Momentum** | 12-1 return **+19.4%**; 6M **+45.7%** | **Top quintile** (ULTA +19.4% vs ELF +9.4%, EL +4.0%) | **Bullish** |
| **Quality** | ROE **41.1%** · GP/Assets **0.692** · Accruals **−0.050** · ROIC 31.1% | **Top quintile** (vs ELF ROE 2.3%, EL 4.8%) | **Strong (but deteriorating)** |
| **Low Vol** | Ann. vol **36.1%** · Beta **0.49** | Mixed — high vol, low beta | **Neutral / below avg** |
| **Earnings Revision** | Tool: +12.3% (⚠ **ARTIFACT — see flag**) | n/a | **Unreliable; PT direction positive** |

**Value, peer-anchored (the real signal):** ULTA trades at 25.5x earnings and 17.0x EBITDA vs **ELF at 272x P/E / 48.2x EBITDA** and **EL at 227x P/E / 28.6x EBITDA**. On every multiple ULTA is the cheapest true beauty comp — a genuine relative-value edge, even though it is not cheap in absolute terms.

**Quality detail:** Piotroski F-Score **6/9** (moderate). ★ Excellent: negative accruals (−5.0%, cash-backed earnings), no dilution, positive op CF. ✗ Weak spots: no ROA improvement, rising leverage, falling asset turnover. **ROIC has declined four straight years: 42.7% → 40.3% → 35.8% → 31.1%** — still elite, but the trajectory is the key quality caveat.

## 2. Price Statistics

| Metric | 12-Month | 6-Month |
|--------|----------|---------|
| Alpha vs SPY (ann.) | **−2.02%** ⚠ statistically meaningless (R²=0.049) | — |
| Beta vs SPY | **0.49** (daily, 1Y) / 0.83 (profile, 5Y monthly) | 0.49 |
| R² vs SPY | **0.049** — only 4.9% of variance is market | — |
| Sharpe (0% rf) | **0.198** | **2.704** |
| Sortino | **0.265** | **5.716** |
| Ann. volatility | **36.1%** | 33.4% |
| Max drawdown | **−33.4%** (tool) / **≈−36.2%** peak-to-trough on closes (Feb→Jun 2026) | — |

**The Sharpe paradox is the single most important finding:** 12M Sharpe of 0.20 vs 6M Sharpe of 2.70. The trailing year contains a brutal H1 2026 drawdown (706.82 → 450.75, **−36.2%**), then a violent V-recovery (+45.7% off the June low to $673.89). Returns from raw prices: **+26.2% trailing 12M, +71.0% over 2 years.** Realized daily vol 36% with a beta of only 0.49 confirms: this is a **low-correlation, high-idiosyncratic-risk** name (ULTA-SPY ρ = 0.22; ULTA-ELF ρ = 0.30; ULTA-EL ρ = 0.33). Beta is *not* an adequate risk proxy here.

## 3. Composite Quant Signal: **BUY**

Four of five factors lean positive — top-quintile relative value vs peers, top-quintile quality, positive momentum, and low market correlation. What caps it below Strong Buy: (a) absolute valuation is full at 26x forward / 20.7x FY28; (b) ROIC/margin decay trend; (c) the 6-month +46% move leaves the stock **near/above consensus price targets** (mean PT ≈ $662–685 vs $674 spot — essentially no upside vs consensus).

**Forward P/E ladder @ $673.89:** FY26 $25.69 → **26.2x** · FY27 $29.23 → **23.1x** · FY28 $32.51 → **20.7x**

## 4. Key Quant Risk Flags

- **⚠ Earnings-revision data error (critical):** the tool compared **FY2031 EPS ($46.08) against FY2030 EPS ($41.03)** — two *different* forecast years — and labeled the gap a "+12.31% revision." That is embedded growth, not a revision, and rests on only **3 analysts**. **Do not use this reading.** Better proxy: recent sell-side **price targets were raised repeatedly** (D.A. Davidson→$730, Piper→$710, Jefferies→$730, BofA→$700, Goldman→$667, UBS→$710), so genuine revision momentum is **modestly positive**, but it is not confirmed by the EPS-revision tool.
- **Momentum reversal risk — elevated.** +45.7% in 6 months, price at $673.89 vs consensus PT mean ~$665. Late-stage momentum in a post-crash recovery is the highest-risk entry point for the momentum factor.
- **Drawdown / tail risk — severe.** Realized max drawdown ~36% within the last 12 months. 36% annualized vol is roughly double the market.
- **Quality decay — watch.** ROIC −11.6pts over 4 years; F-Score lost points on ROA, leverage, and turnover. Gross-margin pressure was the explicit theme in the UBS Aug-2026 note.
- **Sample-size caveat:** "sector rank" here is anchored to only **two** true beauty comps (ELF, EL). The tool's raw "sector peers" screen returned mega-caps (AMZN, TSLA, HD, MCD…), which are **not** valid comparables for a specialty beauty retailer — rankings against that broad set would be misleading. Treat quintile calls as directional, n≈3.
- **Alpha estimate unusable:** R² of 0.049 means the −2.02% annualized alpha has a standard error far larger than the estimate. Ignore it.
- **Liquidity:** adequate (~0.5–1M ADV), but note sporadic 2–4.5M volume spikes on earnings/news days — slippage risk around catalysts.
