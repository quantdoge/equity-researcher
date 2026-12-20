# Quant Analyst

- Symbol: QNT
- Elapsed: 27.0s

---
## QNT — Quantinuum Inc. (Technology / Computer Hardware)
**Price $67.70 · Mkt cap ~$17.8B · IPO 2026-06-04 · Pre-revenue quantum computing**

⚠️ **Critical data-integrity finding up front:** the valuation file is internally inconsistent. `calculate_valuation_ratios` reports market cap **$2.25B** off a stale 33.2M diluted share count, while the company profile reports **$17.8B** at the same $67.70 price (implying ~263M shares). Same error flows into BVPS ($50.82 → true ~$6.40). **P/B is 1.33x as reported but ~10.5x on the correct share count; EV/EBITDA −2.8x is really ~−21x.** I size the valuation factor off the profile figure below.

---

### 1. Factor Scores

| Factor | Score (0–100) | Sector Rank | Signal |
|---|---|---|---|
| **Value** | 5 | n/m | **Strong Sell** — P/E −31.5, EV/EBITDA negative, P/FCF −9.6, P/B ~10.5x adj., **P/S 557x FY26E ($32.0M rev) / 259x FY27E ($69.0M)** |
| **Momentum** | 10 | n/m | **Strong Sell** — 12‑1 return **−42.6%**; in bottom decile |
| **Quality** | 15 | n/m | **Sell** — ROE −4.2%, ROIC −31.2% (worse than −15.2% in FY24), GP/assets 1.04%, F‑Score **4/9** |
| **Low Vol** | 2 | n/m | **Strong Sell** — vol **113%** (122% trailing 63d), beta **2.33**, max DD 66.7% |
| **Earnings Revision** | 25 | n/m | **Sell** — FY27 EPS −1.44 → **−1.56 (−8.3%)**; 3 of last 4 price targets cut |

**Sector rank is "n/m" deliberately.** `get_sector_peers` returned AAPL, NVDA, MSFT, Anthropic, AVGO, TSM, SK hynix, MU — mega-cap semis/software. Ranking a $17.8B pre-revenue quantum hardware company against NVDA/AAPL is a category error, not a cross-section. **No valid peer quintile exists**; treat ranks as unavailable rather than computed.

**Composite Quant Signal: STRONG SELL (score ~11/100)** — with a major caveat below.

---

### 2. Price Statistics

| Metric | Value | Note |
|---|---|---|
| Alpha (ann., 252d, vs SPY) | **+91.2%** | **t ≈ 0.64 — NOT significant** |
| Beta | **2.33–2.34** | stable across 63d/252d windows |
| R² vs SPY | **0.138** | 86% idiosyncratic |
| Sharpe (252d) | **0.72** | t ≈ 0.5; not significant |
| Sortino (252d) | **1.67** | |
| Sharpe (63d) | 1.45 | |
| Annualised vol | **113.1%** (252d) / **122.0%** (63d) | vol *rising* |
| Max drawdown | **−66.7%** (since IPO) / −46.2% (63d) | |
| Annualised return | +81.3% | path-dependent |

**Alpha is not statistically real.** Residual vol = 113.1% × √(1−0.138) = 105.1%; with ~135 trading days since IPO, SE(α) ≈ 105.1%/√252 ÷ √135 × 252 = **144%**. So +91% alpha carries a standard error larger than the estimate. R² of 0.14 confirms this is a sentiment/beta‑bomb, not a market-linked return stream.

**Momentum reconciliation.** The −42.6% 12‑1 figure vs +81% annualised return are both "true" — the 21-day exclusion window cuts right through the reversal:

| Window | Move |
|---|---|
| 2026-10-15 → 11-20 | $36.68 → **$27.74 (−24%)** |
| **11-20 → 12-18 (21 sessions)** | **$27.74 → $67.70 = +144%** |
| 2026-12-03 (single day) | +27.7% on **12.2M shares** vs ~2.5M avg |
| 2026-12-18 close | $67.70, at/near session high ($68.31) |

So the "Strong Sell" momentum score is picking up the *pre-reversal* leg and is blind to a vertical 144% squeeze. Also note the 252-day window contains only ~135 observations (IPO June 2026) — **all annualised statistics are extrapolated from ~6.5 months and should be discounted heavily.**

**Consensus:** recent PTs $50 (BofA), $55 (Cantor), $60 (Needham), $62 (Morgan Stanley, upgrade to Overweight). Mean of recent four ≈ **$56.75 → price is ~19% ABOVE consensus**, and above every target set in the last two months.

---

### 3. Key Quant Risk Flags

1. **Momentum reversal risk — SEVERE.** +144% in 20 sessions, closing on the high, on 5x volume. Classic blow-off signature; the 12-1 factor is structurally blind to it.
2. **Sample size / inference risk — SEVERE.** ~135 trading days post-IPO. Sharpe, Sortino and alpha all statistically indistinguishable from zero. Do not allocate on these point estimates.
3. **Valuation data is broken.** P/B, EV/EBITDA, P/E all computed on a 33.2M share count that appears to be pre-IPO. Requires manual override — do not feed reported multiples into any screen.
4. **Factor-crowding / theme risk.** R² 0.14 means 86% idiosyncratic — a quantum-sentiment proxy, correlated to peers by narrative not by factor exposure.
5. **Balance-sheet burn.** FY25 operating CF **−$160M** vs net income −$72M (accruals 0.048, near the 0.05 quality threshold). Pre-revenue with $32M FY26E revenue → recurring equity issuance; dilution risk is live despite F-score credit on F7.
6. **Beta 2.33 with 113% vol** — a 10% SPY drawdown implies ~23% downside mechanically before idiosyncratic moves.

**Bottom line:** every classical factor says avoid — expensive, deteriorating returns on capital, no earnings revisions support, extreme volatility, and a stretched tape. The honest caveat is that this framework was not built for a pre-revenue, catalyst-driven IPO, and the single strongest counter-signal (a violent uptrend) is the one the momentum factor is designed to ignore. **Quant composite: Strong Sell / do not initiate at $67.70 — above consensus and entering on a parabolic extension.**
