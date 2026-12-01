# Quant Analyst

- Symbol: LVS
- Elapsed: 113.0s

---
# LVS — Quantitative Factor & Risk Analytics
**Las Vegas Sands Corp.** | Consumer Cyclical / Gambling, Resorts & Casinos | Price $38.77 | Mkt cap $26.9B | Snapshot: late Oct 2026

---

## 1. Factor Scores Table

Peer set = casino sub-industry (LVS, MGM, WYNN, CZR, BYD), n=5. *(The broad "Consumer Cyclical" sector feed returned AMZN/TSLA/HD/MCD — invalid comparables for a Macau/Singapore casino operator; I used true sub-industry peers instead. Note n=5 is a small cross-section — ranks below are ordinal, not robust z-scores.)*

| Factor | Score | Sector Rank | Signal |
|--------|-------|-------------|--------|
| **Value** | P/E 16.5x (GAAP) / 13.9x FY26E; EV/EBITDA **8.71x**; P/FCF 15.1x; FCF yield 6.6%; EBITDA yield 11.5%; div yield **3.1%**; P/B 13.9x | **2 / 5** (behind BYD 3.08x EV/EBITDA; ahead of CZR 9.59, WYNN 10.91, MGM 36.85) | **Positive** — cheapest profitable name in the group |
| **Momentum** | 12-1m return **−19.58%** | **3 / 5** (CZR −1.9, BYD −9.8, **LVS −19.6**, WYNN −25.0, MGM −30.6) | **Negative** |
| **Quality** | ROIC **17.1%** (rising 13.0→14.6→17.1); ROA 7.4%; GP/assets 29.6%; accruals **−6.4%**; F-score 7/9; ROE 84.1% (distorted) | **1 / 5** (BYD 70.7% ROE next; MGM 6.3, CZR −13.6, WYNN −31.7) | **Strong** — see override note |
| **Low Vol** | Vol **29.0%** (lowest of 5); beta 0.356 (2nd lowest); max DD −37.3% (2nd worst) | **2 / 5** composite (1/5 on vol, 2/5 on beta, 4/5 on drawdown) | **Mild positive** on vol/beta, undermined by drawdown |
| **Earnings Revision** | 8/8 sell-side PT cuts on 2026‑10‑22 (−$4 to −$7 each); FY26E adj. EPS $2.78 **below** FY25 est. $2.92 (−4.8%) | **4 / 5** | **Negative** — overrides the tool output (see §5) |

**Quality override:** the `quality_factor_score` tool returns `"quality_signal": "low"` despite ROE 84%, GP/assets 29.6% and accruals −6.4%. I judge that classification inconsistent with its own inputs — the likely driver is the P/B/equity distortion (see flag #7). On cash-based quality metrics LVS is the best of the five.

---

## 2. Price Statistics (252-day window, vs SPY)

| Metric | Value |
|---|---|
| Annualised return | **−42.63%** |
| Annualised volatility | 29.0% – 29.3% |
| Beta vs SPY | **0.356 – 0.358** |
| Alpha (annualised) | **−44.38%** |
| R² vs SPY | **0.0393** (only 3.9% of variance explained) |
| Sharpe (rf = 0) | **−1.453** |
| Sortino (rf = 0) | **−2.158** |
| Sortino / Sharpe | 1.49 → vol is overwhelmingly *downside* vol |
| Max drawdown | −37.34% (tool) |
| Mean analyst PT | $47.25 → **+21.9%** implied upside, but every PT was cut |

**Return decomposition:** 12‑1 momentum is −19.6% while trailing 12m is −42.6%. Solving the wedge, roughly **−29% of the decline occurred in the last ~21 trading days** — a single-month capitulation event (consistent with the same-day cluster of eight PT cuts). This is not a slow-trending downtrend; it is a shock plus drift.

**Correlation matrix:** SPY **0.197**, WYNN 0.641, MGM 0.449, BYD 0.379, CZR 0.112. Low market correlation (hence the 0.04 R²) means low *market* beta but near-total exposure to idiosyncratic Macau/Singapore and China-macro events. Do **not** use beta 0.358 for hedging or CAPM — the standard error is ≈0.11 on a 3.9% R², so the market-hedge ratio is statistically fragile; 29% total vol is the honest risk input.

---

## 3. Fundamental Cross-Check (supports the value/quality reads)

- FY25 revenue $13,017M (+15.2%), EBITDA $4,499M (34.6%), diluted EPS $2.35, FCF $1,780M (capex $1,243M), OCF $3,023M.
- Net debt ≈ **$12.3B**; net debt/EBITDA **2.7x**; EV/EBITDA 8.71x.
- Accruals negative three years running (−6.4%, −8.5%, −9.2%) → high earnings quality, cash conversion well ahead of EPS.
- Consensus appears to be **adjusted** EPS ($2.92 FY25 est.) vs **GAAP** $2.35 → GAAP P/E 16.5x, adjusted ~13.3x. Estimate base is not like-for-like; treat headroom carefully.

---

## 4. Composite Quant Signal: **NEUTRAL**

Two genuinely strong positives (Value rank 2/5, Quality rank 1/5) against a severe negative momentum/revision complex. In a factor-blended score the negatives dominate in the trailing window (Sharpe −1.45, worst in peer group), but the valuation/quality support argues against a Sell rating on fundamentals. On a **forward 12-month** horizon the setup is an upgrade candidate — **conditional on momentum stabilization** (12‑1 turning less negative and FY26E revisions stopping). It is not yet a Buy: positive value/quality scores in the presence of accelerating negative momentum is the classic falling-knife configuration, and value factors underperform during active downgrade cycles.

---

## 5. Key Quant Risk Flags

1. **Revision-factor tool output is contaminated (do not use as-is).** `earnings_revision_score` reports +8.15% "upgrade" — but it compares FY2028 EPS $3.2859 against $3.0384, which is the **FY2027** estimate, not the same-period prior estimate. It is measuring the forecast curve's slope across years, not a revision. The genuine revision signal is unambiguously negative: eight PT cuts in one session (GS 47→41, BofA 50→45, WF 44→40, Susq 51→47, MS 55→49, JPM 54→50, Stifel 54→52, Mizuho 61→54) and FY26E adjusted EPS below FY25.
2. **Momentum reversal / persistence risk.** −19.6% 12‑1 and ~−29% in the last month. Trend/CTA flow remains short; volatility 29% with downside-dominated dispersion (Sortino 1.49× Sharpe) means rallies are likely to be sold until the tape bases.
3. **Capital return exceeds free cash flow.** FY25 dividends $833M + buybacks $2,217M = **$3,050M vs FCF $1,780M** (−$1.27B), funded with balance sheet. Buybacks reduced shares 763M→693M (−9%) at far higher prices than spot (value-destructive capital allocation). If EBITDA softens, the 3.1% yield and buyback are the first things at risk — a dividend-cut / buyback-pause tail risk not captured in the value score.
4. **Factor crowding / concentration.** Correlation 0.64 with WYNN and 0.45 with MGM means this is largely one Macau-concession factor expressed; the "low vol, low beta" profile is a diversification illusion — the risk is a single regulatory/China-consumer event, not market beta.
5. **Measurement inconsistencies to note:** (a) max drawdown −37.3% understates my series-based peak-to-trough of roughly −46% ($68.68 in Dec 2025 → ~$36.5 in Oct 2026); (b) market cap differs by vendor ($24.3B profile vs $26.9B at 693M shares — ~$2.6B gap, likely share-count/timing); (c) Sharpe −1.388 (vol tool) vs −1.453 (Sharpe tool) from differing vol windows. None change the conclusion.
6. **ROE 84% is an artifact, not excellence.** Book equity is only ~$1.9B (BVPS $2.79, P/B 13.9x) after years of repurchases. ROIC 17.1% is the reliable quality metric; strip ROE from any screen that would rank LVS 1st on it.
7. **Liquidity is NOT a constraint** — ADV ~5–7M shares (~$200–270M/day). Position sizing is unconstrained; the constraint is event risk, not exit liquidity.

---

**Bottom line:** statistically cheap and genuinely high-quality cash generation (8.7x EV/EBITDA, 17% ROIC, negative accruals, F-score 7) — but with the worst risk-adjusted performance in its peer group (Sharpe −1.45), negative and accelerating momentum, and a sell-side cohort that just cut targets across the board. Neutral with a positive 6–12 month skew if the revision trend stabilizes; the quant data does not support buying the decline yet.
