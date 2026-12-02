# Quant Analyst

- Symbol: OKTA
- Elapsed: 69.7s

---
# OKTA — Quantitative Factor Report
**Okta, Inc. | Technology / Software–Infrastructure (Identity Security) | Price basis: $207.75**

---

## ⚠️ Data Integrity Flags (read before using any number below)

Two internal inconsistencies materially affect this report. **Flagging rather than hiding them:**

1. **Price-scale mismatch.** The ratio/profile feed prices OKTA at **$207.75–209.92** (market cap $37.2B, 179.29M diluted shares). The daily price-history feed ends **2026-02-20 at $74.29** — a **2.80× gap**. Analyst price targets dated 2026-12-02 were posted at $204.98–207.70, which **corroborates the $207.75 level as current**. Conclusion: the price history series is stale/asynchronously-scaled relative to the fundamental feed. All multiples below are on the **$207.75 basis** (internally consistent with FY2026 GAAP net income of $235M → EPS $1.31 → P/E 158.6).
2. **Momentum unreconcilable.** A +44.83% 12-1 return implies a base price of ~$51 (or ~$143 if measured to $207.75) — **neither is present in the available history**. Treat the momentum score as unverified.
3. **Short-window vol looks inflated.** The 252-day volatility of **77.9%** is inconsistent with the visible return distribution; my own estimate from the raw close series is **~50%**, inflated by ~6 earnings-gap days (+24.3%, −16.1%, +11.3%, −9.2%, −8.3%). Prefer the 504-day figures.

---

## 1. Factor Scores Table

| Factor | Score (raw) | Sector Rank (of 5) | Signal |
|---|---|---|---|
| **Value** | P/E 158.6x · EV/EBITDA 98.9x · P/FCF 43.2x · P/B 5.32x · ROE 3.36% | **1 / 5** | **Bearish absolute / Bullish relative** — cheapest EV/EBITDA (98.9 vs peer median 212) and P/FCF (43.2 vs 124) in cohort, but cohort multiples are themselves distorted by near-zero GAAP EBITDA. No absolute margin of safety. |
| **Momentum** | 12-1 return **+44.8%** (252d, ex-last-21d) | **1 / 5** | **Positive, but unverified.** Peers: CRWD +28.3%, ZS +27.9%, PANW −0.2%, NET −2.4%. ⚠️ Contradicted by visible history, which shows a **~40% drawdown from the May-2025 $125 peak to $74** — i.e., the trend into the last observation is *down*. |
| **Quality** | ROE 3.36% · GP/Assets 0.2325 · Accruals **−6.68%** · **Piotroski F = 8/9** | **1 / 5** | **Bullish.** Only positive-ROE name in the cohort (CRWD −3.6%, ZS −2.4%, PANW +1.1%, NET −7.0%). Negative accruals = high earnings quality (NI $235M vs OCF $884M). F-score 8 driven by 8 of 9 tests passing; only **dilution** fails (share count rising). |
| **Low Vol** | β 1.435–1.454 · Vol 62.2% (504d) / 77.9% (252d) · MaxDD **−37.75%** | n/a (peer vol not pulled) | **Bearish.** Fails the screen outright — high beta, high vol, deep drawdown. ⚠️ Vendor profile beta is **0.72** (5-yr monthly) vs **1.44** calculated (2-yr daily). Irreconcilable; use 1.44 for risk budgeting. |
| **Earnings Revision** | Forward EPS **$5.57 vs $5.09 = +9.43%** over 3 months | **1 / 5** | **Bullish but low confidence.** Consensus path: FY26 $3.44 → FY27 $3.96 (+15.1%) → FY28 $4.38 (+10.8%) → FY29 $4.94 → FY30 $5.09 (+3.1%) → FY31 $5.57. ⚠️ The revised period is **FY2031 with only 3–4 analysts** — statistically thin. Growth is decelerating on the near-dated curve. |

**Analyst price targets (n=8, Dec-2026):** 177, 177, 180, 210, 225, 230, 235, 245 → **median $217.50 = +4.7% upside** vs $207.75. All eight were *raised* on 2026-12-02 (post-earnings) — revisions up, but price has already closed the gap. Upside is thin.

---

## 2. Price Statistics

| Metric | 504-day (2y) | 252-day (1y) |
|---|---|---|
| Annualised return | **+71.15%** | — |
| Annualised volatility | 62.24% | 77.91% ⚠️ |
| **Beta vs SPY** | **1.435** | 1.454 |
| **Alpha vs SPY (ann.)** | **+45.90%** | — |
| R² vs SPY | **0.103** | — |
| Sharpe (rf = 0%) | **1.132** | 2.177 ⚠️ |
| Sortino | **1.968** | — |
| Max drawdown | **−37.75%** | −27.33% |

**Statistical significance (do not skip this):**
- **Alpha is NOT significant.** Residual vol = 62.24% × √(1−0.103) = **58.9%**. SE(α) ≈ 58.9/√2 = **41.7%** → **t ≈ 1.10 (p ≈ 0.27)**. The +45.9% alpha is indistinguishable from zero. With R² = 0.103, **~90% of OKTA's variance is idiosyncratic** — it is a stock-specific bet, not a market-exposure bet.
- **Beta is barely identified.** SE(β) ≈ (58.9/16)/√2 ≈ **2.6** → t ≈ 0.55. Beta 1.44 is not statistically separable from 1.0 *or* from the vendor's 0.72.
- **Sharpe is not significant.** t ≈ 1.25 over 2 years. The Sortino/Sharpe ratio of **1.74** does indicate genuinely positive skew (downside deviation only ~57% of total vol) — the one robustly favourable performance property.

---

## 3. Composite Quant Signal

### **NEUTRAL** (composite z ≈ 0.0)

The factor profile is genuinely contradictory — the classic signature of a stock where the **fundamental revision cycle is improving while the price and valuation are no longer cheap**:

| Supports Buy | Opposes Buy |
|---|---|
| Piotroski F = **8/9** | P/E **158.6x**, EV/EBITDA **98.9x** |
| Accruals **−6.7%** (clean earnings) | Alpha/Sharpe **statistically insignificant** |
| ROIC inflection: −10.4% → −7.2% → −1.0% → **+2.0%** | Beta 1.44, vol 62%, MaxDD −38% |
| Cheapest value rank in security cohort | Price targets imply only **+4.7%** |
| Revisions **+9.4%**, all 8 PTs raised | Revision base = FY2031, **4 analysts** |
| Momentum rank #1 of 5 | Momentum **unverified / trend rolled over** |

**Upgrade trigger → BUY** if 12-1 momentum is confirmed positive on a clean, current price series *and* FY27/FY28 EPS revisions turn positive (currently the near-dated curve is decelerating).
**Downgrade trigger → SELL** if FY2027 EPS estimate ($3.96) is cut — that would break the revision leg while leaving the 158x P/E unsupported.

---

## 4. Key Quant Risk Flags

1. **Momentum-reversal risk — HIGH.** The +44.8% momentum print sits directly against a visible −40% drawdown from the 2025 high into the last observed close. If the momentum tool's window is misaligned, this is a *late-stage* momentum name already in reversal — the single biggest risk to a long position. Crowding risk in the high-multiple security cohort (CRWD 1229x, NET 1067x EV/EBITDA) is extreme; a factor de-rating hits OKTA by association.
2. **Valuation risk — HIGH.** 158.6x GAAP P/E and 98.9x EV/EBITDA leave zero room for disappointment. Note the sensitivity: at the $74.29 history close the *same* fundamentals imply P/E ~56.7x, EV/EBITDA ~14.3x, P/FCF ~15.4x, P/B ~1.9x. **The entire multiple is a function of which price feed is correct — resolve this before sizing.**
3. **Liquidity — LOW risk.** ~2.7M shares/day avg; ~$560M/day at $207.75. Institutional-size liquidity is not a concern.
4. **Statistical robustness — WEAK.** Only 2 years of data; R² = 0.10; alpha, beta, and Sharpe all fail significance tests. **No factor conclusion here should be treated as high-conviction.**
5. **Dilution.** The sole F-score failure (F7) and the fact that net income ($235M) is ~27% of operating cash flow ($884M) mean per-share economics lag the operating improvement.
6. **Data gaps:** peer low-vol/beta metrics not collected (4-peer sample only; the "sector peer" API returns mega-cap Technology, not security-software comparables — CRWD/ZS/PANW/NET were hand-selected). Sector ranks are therefore out of 5, not a true sector-wide quintile.
