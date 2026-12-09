# Quant Analyst

- Symbol: JKHY
- Elapsed: 34.3s

---
## JKHY — Quantitative Factor Report
*Data as of close 2026‑11‑20 ($170.68). Benchmark SPY.*

### ⚠️ Three data-integrity findings that condition every number below

1. **The alpha/beta regression is not usable.** The tool returns β = −0.008 (504d), −0.142 (126d), −0.145 (252d) with **R² = 0.00**, and the correlation matrix confirms ρ(JKHY, SPY) = **−0.0039**. A correlation of essentially zero between an $11B US fintech and SPY over 504 days is not economically plausible. FMP's own company profile reports **β = 0.497**. I treat 0.50 as the working beta and discard the regression output.
2. **Therefore the reported alpha of −1.44%/yr is meaningless as stated** — it is measured against a zero-beta null, so it is just the absolute return gap. With β = 0.50 and SPY returning ~14.8%/yr over the window (Sharpe 1.061 × 13.92% vol), JKHY's implied **beta-adjusted alpha is ≈ −9%/yr**, not −1.4%. Risk-adjusted underperformance is far worse than reported.
3. **The "+10.25% earnings revision" is not a revision.** The tool compared FY2029 EPS (8.993) against FY2028 EPS (8.157) — two *different* fiscal years. That is implied forward growth, not a revision of the same period. The panel also thins from 13 analysts (FY2028) to **8 (FY2029)**.

### 1. Factor Scores

| Factor | Score | Sector Rank | Signal |
|---|---|---|---|
| Value | P/E 23.3x, EV/EBITDA 14.3x, P/FCF 16.8x | 4th of 4 on EV/EBITDA & P/FCF; 2nd on P/E | **Sell** |
| Momentum | 12‑1: +1.23%; 6m: +17.98% | n/a (no peer momentum) | **Neutral** (improving, unconfirmed) |
| Quality | ROE 24.5%, ROIC 29.0%, GP/A 34.2%, accruals −8.2%, F‑score 7/9 | 1st–2nd of 4 | **Strong Buy** |
| Low Vol | 29.5% vol (504d) → 34.0% (252d) → 36.5% (126d) vs SPY 13.9% | 4th of 4 | **Strong Sell** |
| Earnings Revision | +10.25% (methodologically invalid); PT trend mildly up | n/a | **Neutral / slight positive** |

**Sector-rank note:** the tool's "sector" list returned AAPL/MSFT/NVDA/AVGO — useless for JKHY (Information Technology Services). I substituted the true payments/fintech comp set (**n = 4**, FIS, PAYX, GPN). *n = 4 is far too small for statistical significance; ranks are directional only.*

### 2. Peer cross-section (the value case fails)

| | P/E | EV/EBITDA | P/FCF |
|---|---|---|---|
| **JKHY** | 23.3 | **14.3** | **16.8** |
| PAYX | 23.7 | 15.0 | 18.0 |
| GPN | 16.0 | 10.4 | 11.0 |
| FIS | 33.6 | 8.9 | 4.7 |
| Peer median | 23.7 | 11.4 | 11.0 |

JKHY is **in line on P/E but a ~25% premium on EV/EBITDA and ~53% premium on P/FCF** to the median comp. This is a quality compounder's multiple, not a value name. The quality factor is *why* it carries the premium — the two factors are the same trade.

**Quality detail — and its caveat.** ROE has risen four straight years (17.9% → 19.9% → 21.4% → 24.5%) and ROIC from 23.0% → 29.0%. Accruals of **−8.2%** are strongly negative, meaning cash earnings comfortably exceed reported net income — genuinely high earnings quality. But the F‑score loses its two points on **leverage (F5 = 0)** and **equity change (F6 = 0)**: part of the ROE expansion is balance-sheet-assisted rather than pure margin expansion.

### 3. Price Statistics

| Metric | 504d | 252d | 126d |
|---|---|---|---|
| Annualised return | −1.75% | +4.08% | — |
| Annualised vol | 29.7% | 34.0% | 36.5% |
| Beta vs SPY | −0.008 *(artifact; use ~0.50)* | −0.145 *(artifact)* | −0.142 *(artifact)* |
| Alpha (annualised) | −1.44% *(understated; ≈ −9% at β=0.5)* | — | — |
| Sharpe (rf = 0) | −0.059 | +0.12 | +0.88 |
| Sortino | −0.084 | +0.182 | — |
| Max drawdown | 35.4% | — | 17.6% |

**Verification gap:** from sampled raw prices the peak-to-trough is **−26.0%** (190.42 on 2026‑01‑15 → 141.20 on 2026‑10‑02). I cannot reproduce the 35.4% figure, which implies a ~$219 peak I have no row for. Treat the 504d max drawdown as unverified.

**Volatility is trending up, not down** (29.7% → 34.0% → 36.5%). On realised vol JKHY is a **2.1x-market volatility stock**. This is the single most important correction to any naive screen: a low-vol model keyed on the broken beta reads JKHY as "low volatility" when it is in fact a high-vol name.

**Momentum sequence:** fell 190 → 141 through H1 2026, bottomed 2026‑10‑02, then **+20.9% recovery** to 170.68. Nov 4 saw a **+10.9% gap** (161.05 → 178.49) on 1.5M shares — an earnings/guidance event — reaching 184.32 before giving back 7.4%. Short-term momentum (+18%) and 12‑1 momentum (+1.2%) diverge sharply: this is a **reversal in progress, not an established trend**.

**Sell-side:** 5 recent targets, median **$199** → **+16.6% implied upside**. D.A. Davidson raised to $212 (Nov 6), Piper Sandler reiterated Overweight $210 (Nov 12), Raymond James 192 → 199; offset by Morgan Stanley cut to $158 (Sep 30). Dispersion is wide ($158–$212), so conviction is low.

### 4. Composite Quant Signal: **NEUTRAL**

Weighted: Quality (strong) offsets Value (premium multiples) and Low‑Vol (fails badly). Momentum is improving off a deep drawdown but is not confirmed. Implied growth is a steady but unspectacular **+9.6%/yr EPS CAGR and +7.1%/yr revenue CAGR** (FY27→FY29 consensus). The quality factor is real and the accruals profile is excellent — but a 16.8x P/FCF for high‑teens implied upside, at 2x market volatility and negative true alpha, does not clear the bar for a Buy.

### 5. Key Quant Risk Flags

- **Momentum reversal risk — high.** The Oct 2026 low of 141.20 sits only 17% below spot; the stock has already printed two >15% drawdowns in 14 months (Jan–Oct 2026, and the Feb 2026 −9.5% single-day shock).
- **Beta model failure = factor misclassification risk.** Any risk system using the vendor beta will materially understate JKHY's market sensitivity and overstate its diversification value. Do not let a 0.00 beta into a portfolio optimiser.
- **Earnings-revision signal is contaminated.** Do not use the +10.25% figure — it is a fiscal-year step-up from a shrinking 8-analyst panel. Real revision evidence must come from PT changes, which are wider than the mean and mixed in sign.
- **Factor crowding in "quality fintech."** JKHY's quality premium is now the *consensus* view — it is priced at a cash-flow-multiple premium to all three comps. Crowding, not quality, is the marginal risk here.
- **Liquidity: adequate, not a constraint.** ~780k shares/day, ~$130M notional; institutional-size positions can be built/exit within days.
- **Sample-size disclaimer:** peer set n = 4; PT sample n = 5; FY2029 estimate panel n = 8. No cross-sectional rank in this report carries statistical significance.
