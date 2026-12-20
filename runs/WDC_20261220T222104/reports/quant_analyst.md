# Quant Analyst

- Symbol: WDC
- Elapsed: 37.5s

---
# WESTERN DIGITAL CORP (WDC) — Quantitative Factor Report

**Price $365.10 · Mkt cap ~$136.7B · Technology / Computer Hardware · 52-wk range implied $252–$799**

⚠️ **Data integrity note before the numbers:** several FMP fields are internally inconsistent and I have flagged rather than trusted them. P/E of 15.0x on a $136.7B cap implies ~$9.42B net income (14.5x cap/NI — consistent). But EV/EBITDA of 27.85x implies EBITDA of only ~$5.0B, which is *impossible* alongside $9.42B of net income. Similarly the FY26 consensus revenue field ($12.9B) is too small for $9.42B of NI. I use the P/E, accruals, and ROIC figures (mutually consistent) and discount EV/EBITDA.

---

## 1. Factor Scores

Sector rank is measured across a 5-name comp set — **WDC, STX, SNDK, MU, DELL** (Computer Hardware + memory). Score is my own 0–100 composite, constructed from the raw outputs; the vendor returns raw values only, not z-scores.

| Factor | Score | Sector Rank | Raw Inputs | Signal |
|---|---|---|---|---|
| **Value** | 45 / 100 | **3 of 5** (Q3) | P/E 15.0 · P/B 15.8 · P/FCF 39.8 · EV/EBITDA 27.9 | **Neutral** |
| **Momentum (12-1)** | 35 / 100 | **2 of 5** (Q2) | −35.61% (excl. last 21d) | **Bearish** |
| **Quality** | 25 / 100 | **4 of 5** (Q4) | ROE 106.3% · GP/Assets 0.455 · Accruals **+0.396** · F-Score 7/9 | **Bearish** |
| **Low Volatility** | 20 / 100 | **2 of 5** on vol, 3 of 5 on beta | Vol 87.6% · Beta 2.99 · MaxDD 65.0% | **Strong Bearish (absolute)** |
| **Earnings Revision** | 45 / 100 | n/a (peers not sampled) | Tool: +29.5% "upgrade" — **but see caveat** | **Ambiguous** |

**Value detail.** WDC screens cheap on earnings (15.0x vs STX 44.1x, DELL 40.8x) but expensively on capital and cash: P/B 15.8x, P/FCF 39.8x, P/EV-EBITDA 27.9x. It is the *third* cheapest of five behind SNDK (10.0x P/E, 8.3x EV/EBITDA, 10.0x P/FCF) and MU (10.9x / 8.1x / 15.6x). This is a depressed-multiple-on-peak-earnings setup, not a deep-value setup — the 15x P/E rests on an earnings base that has already tripled.

**Momentum detail.** Best-in-peer-group is misleading: **every name in the comp set is negative.** MU −29.4%, WDC −35.6%, DELL −38.2%, STX −39.5%, SNDK −55.4%. This is a sector-wide momentum crash, not idiosyncratic weakness. WDC's stock ran from ~$46 (Jan-25) to a $745 close / $799 intraday peak (18-Jun-26) — roughly 13x in 18 months — and has since given back ~51–54% from the high.

**Quality detail — the single most important number in this report.** Accruals ratio of **+0.396** (net income $9.42B vs operating cash flow $3.93B) means earnings are running **2.4x cash generation**. Peers are all *negative* (STX −0.049, SNDK −0.011, MU −0.024, DELL −0.052), i.e. cash-backed. WDC is the only name in the group converting less than half its accounting profit into operating cash. F-Score passes at 7/9 but the two failures are diagnostic: **F4 accruals quality = 0** and **F7 no-dilution = 0** (share count rose). ROIC has swung −2.8% → −2.2% → 22.5% → 44.9% over four years — extreme cyclicality, so 106% ROE is a peak-cycle artefact, not a durable quality trait.

**Earnings revision — treat the tool output with suspicion.** The +29.5% "upgrade" compares the **FY2030** consensus EPS ($69.22 now vs $53.45 three months ago) — and that FY2030 number is covered by **exactly one analyst** (n=1; FY26 n=11, FY27 n=13, FY28 n=12, FY29 n=5). A one-analyst long-dated estimate is not a statistically valid revision signal. Worse, it *diverges* from the price-target record: of 9 unique broker notes published 23–26 Oct 2026, **six cut targets** (Argus $600→$500, TD Cowen $540→$430, Rosenblatt $800→$650, Cantor $900→$625, Susquehanna $460→$405, Mizuho $590→$490, GS $615→$540) against **two raises** (JPM $600→$650, MS →$668). Target *levels* remain high — median **$582.50**, mean $558.30, range $405–$668 — implying **+59.6%** upside to median — but the *direction of revision* is down. Consensus embeds FY27E rev $21.3B / EPS $24.97 and FY28E rev $30.0B / EPS $40.52 off an FY26 base of ~$12.9B: a doubling of revenue in two years, i.e. the NAND/HDD upcycle extrapolated to 2028.

---

## 2. Price Statistics

| Metric | 504-day (2y) | 252-day (1y) |
|---|---|---|
| Annualised return | **+149.56%** | ~+76.5% (implied) |
| Annualised volatility | 78.35% | 87.58% |
| **Alpha (annualised, vs SPY)** | **+111.60%** | — |
| **Beta (vs SPY)** | **2.881** | 2.987 |
| R² (vs SPY) | **0.284** | — |
| **Sharpe** | **1.897** | 0.874 |
| **Sortino** | **2.97** | — |
| Max drawdown | 65.0% | 65.0% |

**Reading these numbers honestly.** The +111.6% alpha is not manager skill — it is a single memory-cycle repricing. **R² of 0.284** says only 28% of WDC's variance is market-explained; idiosyncratic vol is 78.35% × √(1−0.284) ≈ **66% annualised**. At beta 2.88, WDC delivers ~2.9x market moves plus a 66%-vol idiosyncratic bet on NAND/HDD pricing. Sharpe of 1.897 is a *backward-looking* statistic that is almost entirely a function of one leg up; the 252-day Sharpe has already collapsed to **0.874**, less than half. Sortino/Sharpe ratio of 1.57 indicates a moderately well-behaved downside distribution historically, but a 65% max drawdown is the binding constraint — it requires a ~186% gain to recover, and the stock is currently *inside* that drawdown, not through it.

Risk-adjusted verdict: excellent *realised* history, deteriorating *current* risk-adjusted profile. Position sizing, not conviction, is what these numbers argue for.

---

## 3. Composite Quant Signal

**Composite score: 34.8 / 100 → NEUTRAL** (cautious side).

Weighting: Value 20% (45) · Momentum 25% (35) · Quality 20% (25) · Low Vol 15% (20) · Revisions 20% (45).

**The bull case the data supports:** 15x earnings, 44.9% ROIC, 45.5% gross-profit-to-assets, F-Score 7, median PT implying +60%, and the strongest 2-year Sharpe/Sortino in the peer group. If the memory cycle holds through FY28, WDC trades at 14.6x FY27E ($24.97) and 9.0x FY28E ($40.52).

**The case that wins on rigour:** momentum has reversed (−35.6% on 12-1, half the comp set worse but all negative), **earnings quality is objectively poor** (+0.396 accruals vs negative for all four peers), the beta-2.88 / 66%-idiosyncratic-vol / 65%-drawdown profile offers no risk-adjusted compensation at current levels, target *revisions* are net negative, and the "earnings upgrade" signal rests on a single analyst's 2030 estimate. Four of five factor buckets are at or below 45/100. **No factor in the top quintile; none close.** A stock scoring this way does not earn a Buy on quant evidence alone.

---

## 4. Key Quant Risk Flags

1. **Earnings-quality deterioration (highest severity).** Accruals +0.396 = NI is 2.4x OCF. Alone among peers, WDC's accounting profit is not cash-backed. Historically the strongest single predictor of negative earnings surprises and de-rating in cyclical hardware. Demand an OCF reconciliation before underwriting the 15x P/E.
2. **Momentum reversal, mid-stream.** 12-1 momentum −35.6% and *accelerating* — 252d Sharpe has halved from 1.90 to 0.87. Factor-crowding unwind risk is high: this was a consensus AI/memory momentum long, and the peer group's uniform −29% to −55% shows correlated de-grossing.
3. **Peak-cycle earnings on a trough multiple.** A 15x P/E on $24.27 trailing EPS and 44.9% ROIC is a *peak-cycle* multiple. If FY27E $24.97 is right, WDC is cheap; if the cycle mean-reverts toward the FY25 $4.84 EPS base, the multiple is ~75x. The variance here dwarfs the valuation signal.
4. **Extreme volatility and beta.** 87.6% annualised vol, beta 2.99, 65% max drawdown, R² 0.284. This is not a diversifying holding — it is ~3x levered market exposure plus a 66%-vol idiosyncratic bet.
5. **Estimate coverage is thin precisely where the thesis rests.** FY29E n=5, FY30E n=1. The long-dated growth that justifies the multiple is the least-covered part of the curve. Low liquidity of *estimates*, not of shares (ADV ~7–10M shares — that is fine).
6. **Price-target dispersion is enormous.** $405 to $668 (±24% around a $582 median) with six of nine targets cut in the last week. Wide, falling dispersion = active disagreement, usually a precursor to further vol, not resolution.

**Sample-size caveats:** the peer comp set is n=5 (ranks are quintiles of five — treat a "Q2" as ranking 2nd of 4 comparables at best, not a universe-wide percentile). The 252-day beta/vol estimates carry meaningful standard error given a single cycle; the 504-day alpha is statistically fragile at R²=0.28 and should be decomposed into cycle beta + idiosyncratic shock rather than read as repeatable excess return. **No estimate of forward factor returns here should be treated as significant at conventional confidence levels.**
