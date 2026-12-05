# Quant Analyst

- Symbol: S
- Elapsed: 97.3s

---
## SentinelOne, Inc. (S) — Quantitative Factor Report
**Price $31.89 · Mkt cap $10.5B · Technology / Software–Infrastructure · FYE Jan-31**

### ⚠️ Data-integrity findings (must read before the table)

Three feed defects materially affect the raw outputs, and I have corrected for each:

1. **Earnings-revision score is an artifact.** The tool reports "+33.56% upgrade" comparing 0.84 (FY2030) to 0.62893 (FY2029). Those are *different fiscal years* — 0.84/0.62893 = 1.3356 exactly. That is forward growth, not a revision. It is also built on **only 2 analysts** (vs 14–19 for nearer years). **No usable revision signal exists; I mark it Unrated.**
2. **Momentum tool contradicts the price series.** Tool returns +4.44% for 12-1. Direct computation from OHLCV: 16.87 (04-Nov-25) → 23.49 (04-Nov-26, endpoint 21 trading days before today) = **+39.2%**. I use +39.2% and flag the tool.
3. **Beta conflict.** Profile beta 0.707 vs 1.152/1.158 from two independent calculators. The profile figure is stale (long-window monthly). I use **1.155**; implied SPY vol from the regression (16.3%) is internally consistent, confirming 1.155.
4. **Max drawdown understated.** Tool says 21.22%. Within the 252-day window the series ran 16.97 → 11.94 (10-Apr-26) = **−29.6%** (−30.4% intraday). I use **−30%**.
5. **FCF overstated.** Reported capex FY26 is **$0.713M** against $54.9M D&A — implausible (FY25 capex was $27.1M). Normalising capex to ~$25M cuts FCF from $75.9M to ~$51M and raises P/FCF from 138.7x to **~205x**.

---

### 1. Factor Scores Table
Peer set = true cybersecurity comps (CRWD, PANW, FTNT). *The `get_sector_peers` tool returned only mega-caps (AAPL/NVDA/MSFT) — not usable comparables.*

| Factor | Score | Sector Rank | Signal |
|---|---|---|---|
| **Value** | 30/100 | **3 of 4** | **Negative** |
| **Momentum** | 85/100 | **1 of 4** | **Positive** |
| **Quality** | 32/100 | **3 of 4** | **Negative** |
| **Low Vol** | 25/100 | **3 of 4** | **Negative** |
| **Earnings Revision** | n/a | n/a | **Unrated** (artifact) |

**Value — 3/4.** Negative P/E (−23.3) and EV/EBITDA (−44.1) = not meaningful. P/FCF 138.7x (normalised ~205x). FCF yield 0.72%. Peer P/FCF: FTNT 61.2 < PANW 86.7 < **S 138.7** < CRWD 204.5. Only CRWD is more expensive. EV/Sales 9.9x on 21.9% growth is rich.

**Momentum — 1/4.** 12-1 +39.2%; 1-yr +87.9%; 3-mo +60.4%. Peers: CRWD +14.8%, PANW −7.3%, FTNT −22.2%. S is the strongest momentum name in cyber — but see concentration flag below.

**Quality — 3/4.** Ranked on three legs: GP/Assets 0.3005 (2nd; FTNT 0.527, CRWD 0.324, PANW 0.167); accruals ratio −0.2163 (**1st**, most conservative); ROE −31.4% (**4th**; FTNT +149.8%, PANW +1.1%, CRWD −3.6%). Piotroski **F-score 3/9 (Weak)** — fails positive ROA, ROA improvement, leverage, equity change, dilution, and gross-margin trend for the second year. Only 2 of 9 points come from profitability.

**Low Vol — 3/4.** Vol 62.93% (CRWD 63.44, PANW 58.96, FTNT 55.63). Beta 1.155 (PANW 1.201, CRWD 1.081, FTNT 0.937). Drawdown −30% (FTNT −39.0, PANW −26.3, CRWD −25.1).

---

### 2. Price Statistics (252-day window, vs SPY)

| Metric | Value | Read |
|---|---|---|
| Alpha (annualised) | **+120.0%** | t ≈ 2.0 — *marginal* |
| Beta | **1.155** | Above market; 0.707 profile figure stale |
| R² | **0.0877** | 91% idiosyncratic — beta nearly uninformative |
| Sharpe (arithmetic) | **1.99** | Tool's basis |
| Sharpe (geometric) | **~1.38** | 87.9% actual 1-yr return / 63.9% vol |
| Sharpe (ex-best day) | **~0.89** | 56.6% return / 63.9% vol |
| Sortino | **3.38** | Implied downside dev 37.7% — favorable skew |
| Max drawdown | **−30%** | 16.97 → 11.94 (Apr-26) |
| Annualised vol | 62.9–63.9% | Top-decile for large-cap software |

**The alpha is one day.** On 04-Dec-26 S gapped 26.58 → 31.89 (**+20.0%**, ≈5.0σ). That single print contributes ~16% of the arithmetic mean return and lifts annualised alpha ~13pp. Remove it and alpha falls to ~107% with R² unchanged at 0.09 and an uninformative t-stat. **R² of 0.088 means this is not a market-exposure story — it is a stock-specific event stream.**

**Return lumpiness is structural, not random.** Four earnings events drove the entire year:

| Date | Return | Likely event |
|---|---|---|
| 05-Dec-25 | **−14.4%** | Q3 FY26 |
| 29-May-26 | **−8.2%** | Q1 FY27 |
| 27-Aug-26 | **+10.7%** | Q2 FY27 |
| 04-Dec-26 | **+20.0%** | Q3 FY27 |

Compounded, these four days ≈ **+4%** — i.e. essentially all net progress came from one of four binary prints. Between them the stock did ~+33%.

---

### 3. Composite Quant Signal: **NEUTRAL (43/100)**

Equal-weighting the four measurable factors (30, 32, 85, 25) = **43/100**. One factor is decisively positive, three are negative, one is unmeasurable.

**The profile is textbook "high-beta momentum, low-quality":** rich multiple, negative GAAP earnings, no revision visibility, and a price chart driven by 5σ events. That combination is precisely the setup for momentum *reversal* — the factor the data says to own, until it isn't.

I cannot upgrade to Buy. Momentum at +39% with a fresh +20% gap and a −30% drawdown inside 12 months is a low-quality momentum signal (high vol-adjusted reversal risk). I cannot go to Sell either: FCF is genuinely positive and improving, accruals are the best in the group, and 3.38 Sortino shows real upside/downside asymmetry.

---

### 4. Key Quant Risk Flags

🚩 **SBC is 29.7% of revenue — the FCF story is an accounting artifact.** FY26 stock-based comp **$297.6M** vs reported FCF **$75.9M**. FCF net of SBC = **−$221.7M**. Cash compensation is being paid in shares: shares outstanding rose 314.8M → 330.1M (**+4.9% dilution**), and Piotroski flagged no-dilution failure. SBC is falling as % of revenue (34.9% → 32.6% → 29.7%) — real progress, but from an extreme base. **Any valuation framed on "S is FCF-positive" overstates economic profitability by roughly 4x.**

🚩 **Momentum reversal / event risk (highest-probability risk).** 63% vol, four prints/yr at ±8–20%, and the largest single day was *yesterday's*. Post-earnings-drift cuts both ways: a +20% gap on 2-analyst-covered FY30 estimates is exactly the condition where a single guidance miss produces −15%. Position sizing, not conviction, is the issue.

🚩 **Earnings-quality divergence.** Operating income *improved* (−$329M → −$309M) while net income *worsened* (−$288M → −$451M). The $142M gap is non-operating and unexplained by the statements available. F-score ROA-improvement leg fails on this.

🚩 **Decelerating growth into a 9.9x EV/Sales multiple.** Revenue growth 47.1% → 32.2% → 21.9%, consensus 20.6% → 18.1% → 16.9% → 15.2%. Gross margin compressed 74.3% → 73.2%. Rule of 40 on operating margin = **−9.0** (fails); on FCF margin = 29.6 (passes only on the SBC-inflated FCF). The multiple requires the FCF read to be right.

🚩 **Factor crowding.** S now ranks #1 of 4 on momentum after a +20% day while ranking near-last on quality and value. Crowded low-quality momentum is the most reversal-prone cell in the factor matrix.

⚪ **Liquidity: adequate, not a concern.** $10.5B cap; recent volumes 5–42M shares/day; nothing here to flag.

⚪ **Sample size caveat.** All revision figures rest on 2–6 analysts; the FY30 estimate is effectively unestimable. Five factor legs, 252 observations, and a return series dominated by 4 event days gives an effective sample of roughly **4 independent observations** — wide confidence intervals throughout. Treat every t-stat above as indicative.

---

**Bottom line:** The numbers do not support a strong case in either direction. Momentum and Sortino are genuinely strong; value, quality, and volatility are genuinely poor; the revision signal that would break the tie does not exist in this dataset. **Neutral, momentum-tilted, sized for a ±20% event on every earnings print.** The one metric I would watch as the true tell on this thesis is **SBC/revenue** — if it breaks below ~25% while growth holds above 18%, the quality factor repairs and the FCF multiple becomes defensible.
