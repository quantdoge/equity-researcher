# Quant Analyst

- Symbol: MRNA
- Elapsed: 49.8s

---
## ⚠️ Data Integrity Flag (read first)

Two of the provider's snapshot fields are internally inconsistent with the daily price series, and I am rejecting them:

| Field | Tool output | Verified from daily OHLC | Verdict |
|---|---|---|---|
| Price | $242.11 / $243.21 | **$53.57 (2026-02-27)** | Snapshot is **4.52× too high** |
| Market cap | $94.2bn / $98.4bn | **≈$20.8bn** (389M sh × $53.57) | Reject |
| P/B | 10.89 | **2.41** ($53.57 / $22.24 BVPS) | Reject |
| EV | $89.7bn | **≈$16.3bn** (mkt cap less ~$4.5bn implied net cash) | Reject |

The daily series is continuous and self-consistent (2024-01-02 $112.50 → 2025-12-31 $29.49 → 2026-02-27 $53.57); a jump to $242 has no support. Everything below uses the verified series.

Also unusable as delivered: **annualised vol 164–217%**, **max drawdown 34–35%**, and **alpha +189.9% / Sharpe 1.307**. These come from a corrupted return series. Actual peak-to-trough from the 2024-05-24 high ($166.61) to the 2025-04-04 low ($25.11) is **−84.9%**, and realized vol is **~75–85%** annualised (daily σ ≈ 5%). Ratios are restated accordingly below.

---

## 1. Factor Scores

| Factor | Score / Raw | Sector Rank (of 6 biotech) | Signal |
|---|---|---|---|
| **Value** | P/E −33.4, EV/EBITDA −35.1, P/FCF −45.6, P/B 2.41, EV/Sales 6.9× FY26E / 1.9× FY30E | **3/6** (degenerate — see note) | **Neutral / Not meaningful** |
| **Momentum** | 12-mo +58.3%; **12-1 mo ≈ +30%**; last 21d ≈ +18%; 2026 YTD +81.7% | **1/6** | **Strong Positive** |
| **Quality** | ROE −32.6%, ROIC −30.9%, GP/Assets 0.087, accruals −0.077, Piotroski **3/9** | **4/6** | **Negative** |
| **Low Vol** | σ ≈ 79% ann.; β 1.97 (vs SPY) / 0.90 (provider profile) | **6/6** | **Strong Negative** |
| **Earnings Revision** | +394.7% reported — **spurious** (see note) | n/a | **Unmeasurable** |

**Peer cross-section (FY2025 actuals, 12-1 momentum):** VRTX quality-high / +1.9%; REGN +23.7%; ARGX +0.8%; RVMD −6.1%; INSM +42.1%. MRNA leads momentum, trails badly on quality and vol.

**Value note:** with negative earnings *and* negative FCF, P/E, EV/EBITDA and P/FCF are undefined — only P/B (2.41) and EV/Sales carry information. MRNA is genuinely the cheapest on book value in this cohort, but book is being consumed by losses (BVPS falling, F-score dilution flag = 0), so the discount is a melting-ice-cube discount, not a margin-of-safety discount.

**Revision note — this is the biggest trap in the data set:** the +394.7% "upgrade" compares the **FY2030** estimate ($4.81, 6 analysts) against the **FY2029** estimate ($0.97, 9 analysts). That is a *fiscal-year step*, not a 3-month revision of the same forward period. There is no genuine revision signal here, and I refuse to score it. The real consensus path is the story: FY25 −$7.84 → FY26 −$7.28 → FY27 −$4.19 → FY28 −$2.45 → FY29 +$0.97 → FY30 +$4.81. Consensus profitability is a **2029–2030 event**; near-term estimates are still deeply negative and the FY26 dispersion (−$9.08 to −$6.61) is wide.

## 2. Price Statistics

| Metric | Value | Comment |
|---|---|---|
| Price / Mkt cap | $53.57 / $20.8bn | verified |
| 2-yr price return | **−52.4%** (Jan-24 → Feb-26) | CAGR ≈ −29% |
| 12-mo return | **+58.3%** | rebound off −85% base |
| 12-1 momentum | **≈ +30%** | ex last month |
| Last 21 days | **≈ +18%** | spike-dominated |
| 2026 YTD | **+81.7%** | |
| Annualised vol | **≈ 79%** (restated; tool said 165–217%) | top decile of market |
| Beta vs SPY | **1.97** (R² 0.03) / 0.90 (provider) | poorly identified |
| Alpha (ann.) | **Not statistically distinguishable from 0** | R² 0.03 ⇒ ~97% idiosyncratic; t-stat ≈ 0 |
| Sharpe (2-yr) | **≈ −0.36** (restated; tool 1.307) | negative absolute return |
| Sharpe (12-mo) | **≈ +0.75** | |
| Sortino (tool 4.636) | restated **≈ 0.9–1.1** (12-mo) | downside dev ≈ 6%/day |
| Max drawdown | **−84.9%** (May-24 → Apr-25); tool's −35.5% is wrong | |
| Liquidity | ~8–10M sh/day ≈ $450–550M ADTV | no liquidity constraint |

**On beta and alpha:** with R² = 0.03 the regression explains 3% of MRNA's variance. An "alpha" of +190% annualised with that R² has a standard error wide enough to span ±300pp — it is noise, not skill, and the same corrupted series that produced it also produced the impossible 165% vol. My honest position: MRNA is a **high-beta (~1.5–2.0), near-zero-market-correlation idiosyncratic binary** — catalysts (pipeline data, cost cuts, cash runway) dominate market direction. Treat market-hedged positions as ineffective hedges.

## 3. Composite Quant Signal: **NEUTRAL**

Momentum is the only factor working, and it is the only one:
- **Momentum (+):** #1 in cohort, +30% 12-1, though ~18 of the 58 points arrived in the last month.
- **Value (0/−):** optically cheap on P/B and 1.9× FY30E sales, but the company is loss-making with negative FCF and a ~$1.9bn/yr operating cash burn against ~$4.5bn implied net cash — roughly 2–3 years of runway before financing.
- **Quality (−):** ROIC −30.9%, GP/Assets 8.7%, Piotroski 3/9 (negative ROA, negative OCF, share count rising).
- **Low vol (−):** worst in cohort, ~79% vol, β ~2.
- **Revisions (n/a):** no valid signal.

A stock scoring top-quintile momentum with bottom-quintile quality, vol and earnings support is a **trading vehicle, not a factor investment**. The framework's own logic says: don't pay up for a momentum name where the other four factors all point the other way. Neutral, with an explicit acknowledgment that the cross-sectional momentum rank is real and could persist for a quarter.

## 4. Key Quant Risk Flags

1. **Momentum reversal / freshness risk (high).** The signal is 12 months old at most and turned positive only in Dec-2025/Jan-2026; 31% of the 12-month return came in the last 21 days. Short-term reversal is the single most likely failure mode. A 21-day drawdown of −20% would erase most of the 12-1 gain.
2. **Data-quality risk (high).** Price, market cap, EV, P/B and all risk ratios were wrong in the feed by a 4.5× scale factor. Any screen built on the raw snapshot would have ranked MRNA as a $94bn mega-cap. Valuation conclusions must be re-derived from the OHLC series.
3. **Spurious revision signal (high).** The headline "+394.66% upgrade" is a fiscal-year mismatch (FY30 vs FY29), not a revision. Do not let this enter a composite score.
4. **Factor crowding / short-interest mechanics.** MRNA is a well-known retail and quant-screen name; a momentum screen on this universe will surface it mechanically. High co-movement with speculative biotech rather than with SPY (R² 0.03) means market beta understates true risk for anyone hedging with index futures.
5. **Balance-sheet / dilution risk.** FY25 net loss −$2.82bn, OCF −$1.87bn, Piotroski dilution flag failed (share count increasing). Equity is being burned; book value per share is a depreciating anchor. Value ranking on P/B is therefore unreliable as a floor.
6. **Sample-size caveats.** Earnings-revision data rests on 6 analysts for FY30 and 9 for FY29 — too thin for inference. Peer set n=5. The 504-day beta regression is invalid (R² 0.03). All momentum, quality and vol figures above are single-name point estimates without confidence intervals; treat rank ordering within a 6-name cohort as indicative, not significant.

**Bottom line:** +58% 12-month momentum, −85% max drawdown, ~79% vol, 3/9 Piotroski, no valid earnings revisions, and consensus profitability five years out. Composite **Neutral** — momentum-only, and the momentum is one month old.
