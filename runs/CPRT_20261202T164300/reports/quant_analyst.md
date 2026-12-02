# Quant Analyst

- Symbol: CPRT
- Elapsed: 79.3s

---
## CPRT (Copart, Inc.) — Quantitative Factor Report
**Price $29.28** (close 2026‑09‑18) | Mkt cap **$28.8B** | 956.9M diluted sh | Industrials / Specialty Business Services

⚠️ **Data integrity note up front:** the risk-stat module (vol/beta/Sharpe/DD) is computed on a series ending **2026‑02‑20**, ~7 months stale versus the price/valuation data (FY ends 2026‑07‑31, PTs to 2026‑09‑16). I recomputed trend statistics from raw OHLC through 2026‑09‑18 and report both. Two tool outputs are internally inconsistent (Sharpe −0.419 in the low‑vol module vs −0.713 in the Sharpe/Sortino module on the same 252‑day window).

---

### 1. Factor Scores Table
Ranks are within a 4-name large-cap Industrials comparator set (CPRT, UNP, CAT, DE) — 1 = best of 4. The `get_sector_peers` list returned aerospace/defence/rail/machinery mega-caps with no true auction-services comp, so a genuine sector percentile is **not computable**. Treat ranks as directional only (n=4).

| Factor | Score (−2…+2) | Sector Rank | Signal |
|---|---|---|---|
| **Value** | **+1.5** | **1 / 4** | **Attractive.** Cheapest on all four multiples: P/E 19.4 vs 25.4/31.6/36.0; EV/EBITDA 11.8 vs 16.3/21.2/19.6; P/FCF 22.7 vs 32.9/37.7/81.5; P/B 3.16. ~19x is a multi-year de-rating low for a name that historically cleared 30–35x |
| **Momentum** | **−1.5** | **4 / 4 (worst)** | **Bearish.** 12‑1 momentum **−25.5%** (33.85 → 45.46); trailing 12m total return **−35.6%**. Below 50‑DMA (~30.6) and 200‑DMA (~31.3). −57.4% peak-to-trough since 2025‑05 |
| **Quality** | **−0.75** | **3.5 / 4** | **Below peers.** ROE 16.3% (lowest; DE 17.2%, UNP 38.7%, CAT 41.6%); GP/Assets 0.208 (3rd of 4); accruals −1.2% (least clean of 4). Absolute quality still respectable: ROIC 18.0%, F‑Score 5/9, +$1.60B OCF |
| **Low Vol** | **−1.0** | n/a | **Poor.** 35.2% annualised vol (504d: 30.1%); max DD −57.4%; beta ≈ 0. Not a defensive name in practice |
| **Earnings Revision** | **+0.25** | n/a | **Low-confidence / "upgrade" is an artifact** — see below. Underlying tape is downgrade-biased |

**Revision score caveat (important):** the tool's **+14.9%** compares FY2030 EPS of $2.19 (**n = 1 analyst**) against the *prior* estimate for a *different* period (FY2029, $1.906, n = 2). Not apples-to-apples. The same-period read is weak: FY2027 consensus $1.586 vs FY2026 $1.583 = **+0.2% EPS growth**, with an unusually tight 4-analyst range ($1.577–$1.627). Sell-side direction is down: Baird $48→$42→$38; Jefferies $47→$45; Barclays $32→$26→$25; HSBC cut to Hold (2026‑09‑16). PT dispersion is extreme: **$25 to $40**.

---

### 2. Price Statistics

| Metric | Tool value (window ends 2026‑02‑20) | My recompute (12m to 2026‑09‑18) |
|---|---|---|
| Annualised vol | 35.16% (252d) / 30.14% (504d) | ~29% (monthly-aggregated, n=12 — **low confidence**) |
| Beta vs SPY | **−0.041** (252d); 0.128 (504d); profile 1.002 (long-run) | n/a (SPY series unavailable for gap) |
| Alpha (annualised) | **−14.21%**, R² **0.0003** | n/a |
| Sharpe (rf = 0) | −0.713 (module A says −0.419 ⚠) | ≈ **−1.3** |
| Sortino (rf = 0) | **−1.197** | ≈ **−1.6** (downside dev ≈ 24.8%) |
| Max drawdown | −31.7% (252d) / −47.4% (504d) | **−57.4%** (peak $63.84 on 2025‑05‑16 → $27.17 on 2026‑07‑21) |
| Annualised return | −25.23% | **−35.6%** compound |

**Alpha/beta are not statistically usable here.** R² = 0.0003 implies correlation ≈ 0.
