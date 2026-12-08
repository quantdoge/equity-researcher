# Quant Analyst

- Symbol: SNDK
- Elapsed: 42.3s

---
# SNDK — Quantitative Factor Diagnostic

**SanDisk Corp | Technology / Computer Hardware (NAND flash) | Price $239.49 (2026-07-10) | Mkt cap ≈$103.4B**

⚠️ **Data integrity note up front:** the company profile's `price` field reads **$90.83** while the last close in the price history is **$239.49**. I triangulated which figure the multiples actually use: P/B implied by equity ($15.74B) ÷ ~432M shares = $36.45 BVPS → P/B 6.57, and P/B ÷ ROE = 6.57/0.7266 = **9.04x** — which reconciles to the reported P/E of 9.85. **The multiples are correctly built off ~$103B market cap; the $90.83 price field is stale.** I used $239.49 throughout and did *not* rescale multiples.

---

## 1. Factor Scores

| Factor | Score (raw) | Sector Rank | Signal |
|---|---|---|---|
| **Value** | P/E 9.85 · EV/EBITDA 8.18 · P/FCF 9.8 · P/B 6.57 | **Q1 absolute** vs mega-cap tech; **2 of 3** vs memory peers (MU 9.12/6.77/13.15) | **Attractive** — cheaper than MU on FCF, richer on P/E & EV/EBITDA |
| **Momentum** (12-1) | **−43.77%** per model | Q5 | **Negative (UNRELIABLE — see flag)** |
| **Quality** | ROE 72.66% · GP/Assets 0.643 · Accruals −1.06% · F-Score 7/9 | **Q1 — best in peer set** (MU: 61.4% / 0.549 / −2.4%, F-Score n/a) | **Strong** — brand-new record; no prior-year comparison |
| **Low Vol** | Vol 116.3% · Beta 4.01 (profile β 5.65) · MaxDD 74.8% | **Q5 — worst in peer set** (MU 93.5% / 3.59 / 51.0%) | **Strongly Unattractive** |
| **Earnings Revision** | −21.52% on FY2030E | Unscorable | **Neutral / statistically void — n=1 analyst** |

**Revision detail (critical caveat):** the model compares FY2030 EPS of **$27.81 vs $35.43**, but FY2030 carries **1** EPS analyst (5 revenue). This is one person changing their mind about a year four cycles out — **not** a signal. The near-term book is the opposite story: FY2027E EPS $28.34 (13 analysts), FY2028E $35.86 (12 analysts), both tightly bracketed (±5%). No negative revision is visible where the coverage is real, but there is no time series to score direction. **Treat revision momentum as unmeasured.**

**Accruals check:** FY2026 FCF $11.49B vs net income $11.43B, accruals ratio **−1.06%** — earnings are cash-backed. Quality signal is genuine, not accounting-driven.

---

## 2. Price Statistics

| Metric | Value | Assessment |
|---|---|---|
| Annualised return | **+80.7%** | Exceptional |
| Annualised volatility | **116.2%** | ~4.5× SPY |
| Beta vs SPY | **4.01–4.03** (profile β 5.65) | Extreme market sensitivity |
| R² vs SPY | **0.314** | Idiosyncratic; only 31% market-explained |
| **Alpha (annualised)** | **+52.5%** | ⚠️ **t ≈ 0.55 → NOT significant** |
| **Sharpe** | **0.69–0.75** | Modest given 80% return (0% RF assumed; ~0.66 at 4.3% RF) |
| **Sortino** | **1.18** | Downside dev ≈68% annualised — reward per unit of *bad* vol is thin |
| Max drawdown | 74.8% (model) | Highest in peer set by far |

**Alpha significance — the key statistical point.** SE(α_annual) ≈ σ·√(1−R²)/√T = 116 × √0.686 / √1 ≈ **96%**. t = 52.5/96 = **0.55** (p ≈ 0.58). With ~1 year of data, a 4-beta stock and R² of 0.31, **the 52% alpha cannot be distinguished from zero**. This is not skill evidence; it is a high-variance sample. Beta (4.03) is highly significant even with n=1yr against daily returns, so the beta estimate is trustworthy; the alpha is not. Any 2-year-plus claim would require a longer history than exists.

---

## 3. Composite Quant Signal

> ### **NEUTRAL → BUY (low conviction, size-constrained)**

**Scoring:** Value +2 (Q1) · Quality +2 (Q1) · Momentum −2 (Q5) · Low Vol −2 (Q5) · Revision −1 → **net −1 = Neutral.**

The fundamental side of this name is genuinely top-quintile — cheap, cash-generative, negative accruals, 7/9 Piotroski. The veto is entirely risk-side: **116% vol, beta 4.0–5.6, a 75% peak-to-trough drawdown, and one unmeasurable revision datapoint.** If the momentum input is corrected (see flag), the composite flips to **Buy/Strong Buy**. I will not lean on a number I believe is broken, so I score it Neutral and flag the upside case.

**Forward context worth noting:** on consensus net income (FY2027E $34.0B, FY2028E $40.5B) against a $103B cap, the stock trades at **~3.0x / ~2.6x forward earnings**. That is not a discount — that is the market explicitly refusing to capitalize NAND supercycle-peak margins. Treat forward multiples as a *cycle-peak trap*, not value.

---

## 4. Key Quant Risk Flags

1. **🚩 MOMENTUM MODEL CONTRADICTS PRICE PATH — DO NOT USE.** Model reports −43.77% (Q5). The actual tape: **$4.50 (Feb-2025 spin) → $291.88 (2026-06-25 peak) → $239.49**. True 12-1 momentum is strongly **positive**, not −44%. MU also prints −26.22% in the same supercycle. The momentum feed is mis-windowed. Score discarded, not used in the composite.
2. **🚩 Share-count inconsistency corrupts all EPS-based metrics.** FY2026E net income $10.14B ÷ EPS $8.35 implies **~1.21B shares**; market cap ÷ price implies **~432M**. Piotroski **F7 = 0 (dilution)** corroborates real issuance. *Use net income, not EPS, for any valuation.*
3. **🚩 Beta 4.01 (R² 0.31) / profile β 5.65 — worst vol profile in the sector.** A 1% SPY move is a 4–5.6% SNDK move. This alone forces position sizing at roughly one-quarter of an average-tech-size position.
4. **🚩 Cycle-peak earnings base.** FY2026 ROE 72.7% and ROIC 76.8% vs FY2025 ROE **−17.8%** and FY2024 **−6.1%**. Two years of losses into one year of 77% ROIC is the definition of a memory inflection, not a durable franchise. Value and quality scores are both peak-cycle artifacts.
5. **🚩 Accruals-quality caveat / cycle reversal risk:** working capital swung **−$2.79B** in FY2026 versus cash generation — FCF of $11.5B is partly a working-capital draw that reverses in a down-cycle.
6. **Goodwill $4.99B = 32% of equity** — a large impairment candidate if NAND pricing deflates.
7. **Max drawdown 74.8% is not verifiable from the tape** (largest close-to-close peak-to-trough I can measure is −46% in the Mar–Apr 2025 de-rate and −30.7% from the June-2026 peak). Directionally consistent with 116% vol, but the exact figure is a feed artifact.
8. **Liquidity is NOT a problem** — $88M daily dollar volume on the latest session; ~$100M+ median. Not flagged.
9. **Factor crowding:** momentum and low-vol are both bottom-quintile; there is no crowded-long-quant positioning to unwind. That is actually the one *positive* risk asymmetry here.

---

**Bottom line:** Statistically, SNDK is a **cheap, cash-backed, high-quality cyclical trading in the top quintile on value and quality, wrapped in the single worst volatility and beta profile in large-cap technology.** Alpha is not statistically proven (t=0.55, n≈1yr). Signal: **Neutral**, with a Buy tilt if you accept cycle risk and size at ≤25% of a standard position.
