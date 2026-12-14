# Quant Analyst

- Symbol: GME
- Elapsed: 34.7s

---
## GME — Quantitative Factor Report

**Snapshot:** GameStop Corp. | Consumer Cyclical / Specialty Retail | Price $23.43 (last close 2026-02-20); valuation engine used $20.85 | Diluted shares 549.1M | Mkt cap $11.45B | **EV $6.80B → net cash ≈ $4.65B (40.6% of mkt cap, ≈$8.47/sh)**

---

### 1. Factor Scores Table

| Factor | Score | Sector Rank | Signal |
|--------|-------|-------------|--------|
| **Value** | P/E 27.1x, P/B 2.10x, EV/EBITDA 16.8x, P/FCF 19.2x, FCF yield ~5.2% | 2 of 2 vs specialty-retail proxy† | **Neutral / mild Sell** |
| **Momentum** | 12-1 = +34.4% (model); 24-mo +20.6% | Top quintile per model† | **Positive (MODEL CONTRADICTED — see flag 1)** |
| **Quality** | ROE 7.7%, ROIC 2.9%, GP/assets 0.113, accruals −1.9%, F-score 6/9 | Bottom decile on GP/assets† (BBY 0.639) | **Sell** |
| **Low Vol** | Vol 43.5% (1Y) / 39.4% (2Y); beta 0.36 (1Y) → 0.67 (3Y) | Worst-quartile vol | **Sell** (vol leg rejects; beta leg unreliable) |
| **Earnings Revision** | +10.5% "revision" | **Not rankable — n=1 analyst** | **VOID (see flag 2)** |

†Sector rank is a **proxy**, not a true cohort rank. The sector-peers tool returned AMZN/TSLA/HD/TM/BABA/MCD/TJX/LOW — mega-caps with no economic resemblance. I anchored on Best Buy (BBY) as the only comparable big-box specialty retailer. Treat all ranks as directional only.

---

### 2. Price Statistics

| Metric | 1Y (252d) | 2Y (504d) | 3Y (756d) |
|--------|-----------|-----------|-----------|
| Alpha (ann., vs SPY) | **−15.66%** | — | **+6.21%** |
| Beta vs SPY | 0.363 | 0.539 | 0.666 |
| R² | **0.019** | — | **0.051** |
| Annualised return | −6.58% | +1.87% | — |
| Annualised vol | 43.9% | 39.4% | — |
| **Sharpe** | **−0.15** | **+0.047** | — |
| **Sortino** | **−0.169** | **+0.06** | — |
| Max drawdown (tool) | −32.64% | −35.46% | — |

**Raw close reconciliation (my own calc from the OHLCV feed):** 1Y return **−13.4%** ($27.04 → $23.43); 2Y **+73.7%** ($13.49); strict 12-1 (2025-02-20 → 2026-01-21) **−19.8%**; recession peak-to-trough **−59.1%** (close $48.75 on 2024-05-14 → $19.94 on 2025-11-20).

---

### 3. Composite Quant Signal: **NEUTRAL (tilt: mildly Sell)**

The statistically robust factors point two ways and the two "positive" signals are the two least trustworthy inputs in the dataset.

**Bear case (higher confidence):** 1Y alpha −15.7% with R² of 1.9%; Sharpe and Sortino both negative over 1Y; ROIC 2.9% is *below* cost of capital — the business is not earning its keep, and the 7.7% ROE is flattered by interest income on the cash pile (net income $418M vs operating income $286M). Revenue is in structural decline: $5.27B → $3.82B → $3.63B. Share count went 305M → 394M → 549M diluted (+80%) — F-score component "no dilution" fails. Trades at a 72% EV/EBITDA premium and 45% P/E premium to BBY despite a fifth of BBY's gross-profit-to-assets.

**Bull offset:** Net cash of $4.65B is 40.6% of the market cap — a hard valuation floor and the reason P/B (2.10x) looks reasonable. Operating income turned positive (+$286M from −$26M), accruals are negative (−1.9%, cash-backed earnings, no quality-of-earnings red flag), F-score 6/9 and improving. 3Y alpha is actually **+6.2%** — over a full cycle it has beaten the market.

Net: net cash + improving operations vs. negative risk-adjusted returns and below-hurdle ROIC. No edge. **Neutral.**

---

### 4. Key Quant Risk Flags

1. **MOMENTUM SIGNAL DOES NOT RECONCILE — do not trade it.** The model reports 12-1 momentum of **+34.4%**, but recomputed from the same raw closes the strict 12-1 return is **−19.8%** and the trailing 1Y is **−13.4%**. A 48-point gap is not noise. Either the model's momentum window or its price basis is misaligned (its 24-mo figure of +20.6% also understates the raw +73.7%). **Flag as unreliable**: the momentum factor is the one input that would otherwise push this to Buy, and it fails verification.

2. **EARNINGS REVISION FACTOR IS STRUCTURALLY VOID.** Reported +10.49% compares EPS of **$1.58 for FY2031 vs $1.43 for FY2030** — two *different* fiscal years, not a 3-month revision of the same period. Coverage is **1 analyst** (1 for revenue). Per the tool's own definition this is not a revision at all; it is a growth extrapolation across a period boundary. Zero statistical content. **Discard entirely.**

3. **BETA IS UNIDENTIFIABLE.** R² of 1.9% (1Y) and 5.1% (3Y) means the market explains under 5% of GME's variance — 95%+ is idiosyncratic/sentiment flow. The computed beta of 0.36 is a *spurious low-vol artifact*, not evidence of defensiveness: realised vol is 43.5%, worst-quartile. The company-reported beta (1.624, monthly 5Y) is three-to-four times the daily estimate. Sanity check: the same feed assigns BBY a 0.44 beta when its true beta is ~1.1, confirming a systematic under-estimation bias in this beta engine. **Do not use this beta for cost of capital, hedging, or low-vol construction.**

4. **Max drawdown figures are understated.** Tool reports −32.6% (1Y) / −35.5% (2Y); the raw close series shows −59.1% peak-to-trough inside that same window. Tail risk is roughly double what the risk module reports. Position sizing should use the −59% figure.

5. **Factor crowding / event-driven distortion.** The 2Y window contains the May–June 2024 squeeze (close $30.45 → $48.75 → $22.21 in five sessions; single-day volume 279M shares vs. 4M today). Momentum, vol, and drawdown statistics over this window are dominated by one non-repeatable event and are not representative of forward risk. Liquidity itself is fine (~4-6M shares/day, $100M+ notional).

6. **Data integrity:** valuation engine price ($20.85) ≠ latest close ($23.43); implied market cap ranges $10.5B (profile) / $11.45B (valuation) / ~$12.9B (at 23.43 × 549M). Fundamental ratios are computed on the lower figure — if the higher price is current, all multiples are ~12% richer (P/E ~30x, EV/EBITDA ~18.8x). **Verify the price basis before quoting any multiple.**

7. **Sample size:** 1Y = 252 obs (adequate); 3Y beta regression spans a regime break (2024 squeeze) — coefficients are not stable across sub-periods.

---

**Bottom line:** On verified data, GME is a high-volatility, low-quality, below-hurdle-ROIC retailer trading at a premium multiple, supported almost entirely by net cash and improving operating trends. Two of the five factor inputs (momentum, revision) are invalid and a third (beta/low-vol) is contaminated. Composite: **Neutral**, and I would not underwrite a Buy on this factor set.
