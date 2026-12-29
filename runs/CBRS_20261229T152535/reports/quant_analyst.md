# Quant Analyst

- Symbol: CBRS
- Elapsed: 40.0s

---
# CBRS — Quantitative Factor Report
**Cerebras Systems Inc.** · Technology / Semiconductors · Price $123.20 (2026-12-29) · Mkt cap ≈$26.5B

## ⚠️ Critical data-integrity flag (read first)
CBRS IPO'd **2026-05-14**. The full price history available is **156 trading days** (5/14 → 12/29). All tools labelled "252-day" are therefore **computed on a ~156-day truncated sample** — they are not true 12-month statistics. Statistical significance caveat applies to every number below.

An additional artifact: `calculate_earnings_revision_score` reported a **+163% "upgrade"** by comparing the **FY2028** EPS estimate ($5.08) against the **FY2027** estimate ($1.93). Those are different fiscal years for different periods — this is **not a genuine revision** and must be discarded as a signal.

## 1. Factor Scores

| Factor | Raw Score | Sector Rank (n=5 semis) | Signal |
|---|---|---|---|
| **Value** | P/E 300.5x · EV/EBITDA 91.9x · P/FCF **−67.5x** (neg. FCF) · P/B n/a (BVPS **−$2.69**) | **5 / 5** (worst) | **Strong negative** |
| **Momentum** | 12-1 proxy **−69.7%** (5/14 $311.07 → 11/27 $94.24); tool reported −49.8% | **5 / 5** | **Negative** (1-mo +23.7% = reversal attempt) |
| **Quality** | ROE **−41.1%** · GP/Assets **8.6%** · accruals **10.7%** (high) · F-Score 5 | **5 / 5** (NVDA GP/A 74.2%, ROE 76.3%) | **Negative** |
| **Low Vol** | Vol **118.6%** · β **3.08** · MaxDD **−73.7%** · Sharpe −0.67 | **5 / 5** | **Strong negative** |
| **Earnings Revision** | +163% — **artifact, void** | n/a | **Unreliable / Neutral** |

**Value — forward path (the only bull case):** 2026E EPS $0.12 → 2027E $1.93 → 2028E **$5.08**. Forward P/E: 1,027x / 63.8x / **24.3x**. EV/Sales: 50.3x (2025A) → 27.0x (2026E) → 8.4x (2027E) → **3.5x (2028E)**. Requires revenue compounding +87% → +221% → +138%.

**Quality divergence to note:** `calculate_return_on_capital` shows **ROIC 45.9%** for 2025 against **ROE −41.1%**. This is arithmetic noise from **negative shareholders' equity** — ROIC is not usable here. Piotroski F-Score 5 (moderate) but components are weak: negative operating cash flow (F2=0), poor accruals (F4=0), no gross-margin or turnover improvement (F8, F9=0).

## 2. Price Statistics

| Metric | CBRS | NVDA | MU | AVGO | TSM |
|---|---|---|---|---|---|
| **Alpha (ann., vs SPY)** | **−80.7%** | — | — | — | — |
| **Beta (vs SPY)** | **3.10** | 2.58 | 3.36 | 1.96 | 2.32 |
| R² vs SPY | **0.199** | — | — | — | — |
| **Sharpe** | **−0.669** | −0.172 | 1.283 | 0.841 | 0.327 |
| **Sortino** | **−1.324** | — | — | — | — |
| Ann. vol | **118.6%** | 59.8% | 93.8% | 52.7% | 49.8% |
| Max drawdown | **−73.7%** (close-to-close); **−79.9%** intraday ($386.34 → $77.84) | −50.1% | −51.0% | −39.3% | −34.5% |
| Ann. return | −79.4% (tool) / **−77.6%** (my calc, geometric) | — | — | — | — |

**Recent-window (90d):** vol 110.3%, beta **3.17**, max DD −61.5%, Sharpe −0.567 — risk profile is *not* improving.

**Statistical validity of alpha/beta:**
- Beta t-stat ≈ **6.2** (SE ≈ 0.50) → β≈3.1 is **reliable**; the stock is genuinely ~3x market.
- Alpha t-stat ≈ **−0.6** → the −80.7% alpha is **NOT statistically significant**. R² of 0.20 means 80% of variance is idiosyncratic; with 156 observations the alpha estimate is essentially noise. Do **not** claim demonstrated negative skill.
- Correlations (90d): MU 0.70, NVDA 0.60, SPY 0.57 → high co-movement with AI-semi complex; little diversification benefit.

**Path:** −60.4% from day-one close, but **+23.7% in the last month** and **+50.8% off the 11/5 trough ($81.71)**. Analyst PT median ≈ **$190** (range $150–$250, n=9) = **+54%** implied upside — though 11/13 saw clustered cuts (UBS→$155, Needham→$200, Mizuho→$240) and the newest initiation (Susquehanna, 12/16) is the lowest at $150.

## 3. Composite Quant Signal: **SELL**

Weighted composite **−67 / 100** (value 20%, momentum 25%, quality 25%, low-vol 15%, revision 15%). Four of five factors sit in the **bottom quintile** of the semiconductor peer set, with negative risk-adjusted performance (Sharpe −0.67, Sortino −1.32) and beta >3.

**Why Sell, not Strong Sell:** (a) alpha is statistically indistinguishable from zero — the drawdown is beta-driven, not evidence of negative skill; (b) short-term momentum has genuinely inflected (+23.7% 1-mo); (c) 2028 valuation of 24x EPS / 3.5x EV-sales is defensible if the ramp lands; (d) consensus PTs sit 54% above spot.

## 4. Key Quant Risk Flags

1. **Sample-size / short-history risk (severe).** No 12-month history exists. All vol, beta, Sharpe, Sortino, momentum and alpha figures rest on ~156 days spanning a single IPO de-rating. Expect the "252-day" numbers to shift materially as the window fills.
2. **Beta / factor-crowding risk.** β ≈ 3.1 (t = 6.2) into a crowded AI-compute trade; 90-day correlation 0.70 with MU and 0.60 with NVDA. Simultaneous de-rating of the complex is the dominant risk.
3. **Momentum reversal risk — two-sided.** 12-1 momentum is −69.7%, but the 11/5 low plus the 12/1 (+34M sh) and 11/13 (+37M sh) volume spikes mark violent repricing events. The current +24% bounce is unconfirmed and sits inside a still-intact downtrend.
4. **Earnings-quality risk.** Accruals ratio **10.7%** (>0.05 threshold) and **negative operating cash flow** — reported profit is not cash-backed. Negative book value (−$2.69/sh) removes any P/B floor.
5. **Estimate-dispersion risk.** FY2028 EPS range **$1.64–$6.29** (3.8x spread) across only 6 analysts; revenue range $5.1B–$8.7B (12 estimates). Valuation on 2028 consensus is effectively a bet on the top of a very wide distribution.
6. **Liquidity:** adequate — median ADV ≈ 6–7M shares (~$800M–1.2B at $123), no constraint — but volume is event-driven and gap-prone (daily ranges routinely 10–20%).
7. **Peer-data gap (disclosed):** TSM's value score returned invalid values (P/E 1.05, EV/EBITDA −0.1 — ADR/fundamental mismatch) and was excluded from value ranking; NVDA/TSM P/B and peer FCF yields were unavailable. Value rank rests on a 3-name comparison and is **illustrative only**.
