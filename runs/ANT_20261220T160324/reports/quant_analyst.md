# Quant Analyst

- Symbol: ANT
- Elapsed: 40.5s

---
## ANT (Anthropic PBC) — Quantitative Factor Report
**As of 2026-12-18 | Price $155.07 | Tech / Software–Infrastructure | IPO 2026-11-19**

### ⚠️ Headline data caveat: 21 days of trading history
ANT listed on 2026-11-19. There are exactly **20 daily returns** available (2026-11-19 → 2026-12-18). Every price-based tool in the stack returned "insufficient price history," so **all** alpha, beta, Sharpe, Sortino, momentum, and low-vol figures below were computed by me directly from raw OHLCV. **None of them are statistically valid.** Treat them as descriptive of one IPO cycle, not as characterisations of the stock.

### 1. Factor Scores

| Factor | Score | Sector Rank | Signal |
|---|---|---|---|
| **Value** | Not computable — P/E **−6.7x**, EV/EBITDA **−7.3x**, P/FCF **−102.0x**, P/B **n/a** (BVPS **−$11.39**) | Bottom / undefined | **Negative (unmeasurable)** |
| **Momentum** | +59.6% since IPO close (20 days); 12-1 month **unavailable** | n/a | **Strong but invalid (n=20)** |
| **Quality** | ROA **−170.2%**, ROIC **−38.3%**, GP/Assets **−0.111**, F-Score **4/9** | Bottom decile | **Strongly negative** |
| **Low Vol** | Vol **101.2%** ann., beta **1.33** vs SPY (29.8%) | Bottom decile | **Strongly negative** |
| **Earnings Revision** | +92.3% reported — **measurement artifact, see below** | n/a | **Invalid** |

**Value:** No multiple is meaningful — EPS, EBITDA and FCF are all negative. Only usable metric is P/S: **61.6x** FY2025A revenue ($4.59bn vs $282.4bn mcap). On the consensus ramp that falls to 5.3x FY2026E ($53.8bn) and 0.5x FY2030E ($581bn) — but see the estimate-quality flag; that ramp implies **11.7x revenue growth in one year** and is not a creditable anchor.

**Quality:** ROE of **+202%** is a pure artifact of **negative equity (−$20.7bn)** — it is not a profitability signal. The real reads are ROA −170%, ROIC −38.3%, **negative gross profit** (FY2025 gross profit −$2.74bn; cost of revenue $7.33bn *exceeds* revenue $4.59bn), and debt-funded operations (**net debt $24.4bn**, total debt $41.8bn). For reference, MSFT scores ROE 30.2%, GP/Assets 0.297, accruals −0.065.

**Earnings Revision — do not use.** The tool compares FY2030E EPS ($5.019) to FY2029E EPS ($2.610) and labels the +92.3% gap a "revision." Those are **different fiscal years**; that is growth, not revision. The same artifact appears on MSFT (FY2031 vs FY2030, +35.5%), confirming a systematic tool defect rather than a one-off. Genuine revision signal is **unavailable**. What the estimate data does show is severe dispersion: FY2026E EPS −$0.42 (13 analysts, tight), FY2027E **−$0.58 (range −$8.76 to +$5.31)**, first positive EPS only in FY2028E (+$0.32). Forward P/E on FY2030E is 30.9x; on FY2028E it is **477x**.

### 2. Price Statistics (computed manually, n = 20 daily returns)
| Metric | ANT | SPY (same window) | MSFT (252d) |
|---|---|---|---|
| Total return since IPO | **+59.6%** | +1.9% | +1.4% |
| Annualised vol | **101.2%** | 29.8% | 36.0% |
| Beta vs SPY | **1.33** *(SE 0.74, t=1.81)* | 1.00 | 0.96 |
| R² vs SPY | **0.15** | — | — |
| Correlation vs SPY | 0.39 | — | — |
| Alpha (annualised) | **+601%** *(t=1.77)* | — | — |
| Sharpe | **6.4** | — | 0.68 |
| Sortino | **9.6** | — | — |
| Max drawdown (close) | **−15.7%** (97.17 → 81.91) | — | −23.9% |
| Max drawdown (intraday) | **−35.8%** (115.10 → 73.85) | — | — |

Alpha, Sharpe and Sortino are **not significant**. The mean daily return (2.55%) carries a t-stat of **1.79** — below the 5% threshold — and annualising a 20-day window mechanically produces absurd figures (601% alpha, 6.4 Sharpe). The honest statement: **ANT's alpha and beta are statistically indistinguishable from zero**; beta's 95% CI is roughly **[−0.2, 2.9]**, spanning essentially the whole plausible range. Genuine statistical inference requires ~6–12 months of post-lockup history.

### 3. Composite Quant Signal: **NEUTRAL (unratable)** — negative quality tilt
The framework cannot certify a directional call. Value is unmeasurable (all-负 denominators), momentum and revision are invalid, and the price statistics lack the sample to support inference. The one factor that *is* measured with confidence — quality — is clearly poor: negative gross margin, negative equity, negative ROIC, F-Score 4/9. **Do not treat the +59.6% post-IPO return or the 6.4 Sharpe as evidence of anything.** The BUY case here is a fundamental/qualitative thesis about AI demand; the quantitative layer offers no independent confirmation.

### 4. Key Quant Risk Flags
1. **Momentum reversal / IPO-cycle risk (high).** A +59.6% move in 20 sessions with a −35.8% intraday drawdown is classic new-issue price discovery. The 15.7% close-to-close drawdown in week one came *before* the rally — the series has no established support or mean.
2. **Lock-up expiry (structural).** Free float is artificially constrained; the first lockup expiry will inject supply with no price history to absorb it. This is the dominant unmodelled risk.
3. **Factor crowding (acute).** ANT is mega-cap AI with a $282bn market cap — highly correlated to the same momentum/AI trade that drives NVDA/AVGO. With R² of only 0.15 vs SPY but concentrated sector exposure, diversification benefit is likely far lower than headline beta suggests.
4. **Estimate dispersion (severe).** FY2027E EPS range −$8.76 to +$5.31; revenue estimate spanning $110bn–$152bn. Consensus has essentially no predictive precision.
5. **Balance-sheet fragility.** Net debt $24.4bn, negative equity $20.7bn, FY2025 operating cash burn $2.64bn. The −1.59 accruals ratio is a *mechanical* "ok" (net loss −$42.0bn vs OCF −$2.6bn) and reflects **~$39bn of non-cash charges** — reported EPS is not an economic measure for this name.
6. **Data-integrity defect.** Company profile reports market cap of **$2.133T**, but 1.821bn diluted shares × $155.07 = **$282.4bn** — a **7.5x discrepancy**. I used $282.4bn (internally consistent with the valuation tool). Verify market cap before sizing any position.
7. **⚠️ Revision-score tool defect (firm-wide).** `calculate_earnings_revision_score` compares adjacent forward fiscal years and mislabels growth as revision. It returned "upgrade" for both ANT and MSFT. **Recommend suspending this tool's output across the entire coverage universe** until the comparison logic is fixed to hold the fiscal period constant.
