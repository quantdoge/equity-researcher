# Quant Analyst

- Symbol: ENTG
- Elapsed: 78.8s

---
## ENTG — Entegris, Inc. | Quantitative Factor Report
Sector: Technology / Semiconductors (semicap materials & consumables) | Mkt cap ≈ $20.2B | Diluted shares 152.2M

### ⚠️ Read this first: as-of-date inconsistency across feeds
The data modules are **not synchronised**, and it materially changes the momentum and risk numbers:
- Valuation/profile feed: price **$132.69** (mkt cap $20.2B / 152.2M sh)
- Price history: available through **2026-06-30 at $179.59**
- Analyst price targets: quotes through **2026-10-30** with price-when-posted **$142–166**
- Price-stat modules (vol/beta/Sharpe/momentum): window appears to end **~Feb 2026** (implied by the −41.8% max drawdown, which can only be produced by the Feb→Apr 2025 collapse of −41.6%)

So the 252-day risk statistics **still contain the April-2025 tariff crash** and exclude the 2026 melt-up. I report tool output as computed, then my own recomputation from raw daily closes. Treat the momentum and volatility figures as window-dependent, not as stable characteristics.

### 1. Factor Scores
| Factor | Score (raw) | Sector Rank (n=5) | Signal |
|---|---|---|---|
| Value | P/E 85.6 · EV/EBITDA 28.1 · P/FCF 51.0 · P/B 5.11 | **5 / 5** (worst) | Strongly Negative |
| Momentum | +12.9% (12-1, tool window) / **+72.7%** (12-1, latest 12mo, my calc) | n/a (peers not scored) | Positive → Strong Positive |
| Quality | ROE 5.96% · GP/Assets 0.17 · Accruals −0.055 · ROIC 11.8% | **5 / 5** on ROE & GP/A; **1 / 5** on accruals | Negative |
| Low Vol | σ 80.1% ann. · β 3.24 vs SPY · max DD −41.8% | **5 / 5** (worst) | Strongly Negative |
| Earnings Revision | FY30 EPS $10.01 vs $7.97 (+25.6%) | Positive (targets) | Positive, low confidence |

**Peer benchmark set** (ENTG vs AMAT, LRCX, KLAC, MKSI):
| Metric | ENTG | AMAT | LRCX | KLAC | MKSI |
|---|---|---|---|---|---|
| P/E | **85.6** | 23.6 | 30.3 | 37.0 | 44.6 |
| EV/EBITDA | 28.1 | 19.0 | 25.1 | 29.7 | **20.0** |
| P/FCF | **51.0** | 38.3 | 45.0 | 47.4 | 26.6 |
| ROE | **5.96%** | 38.6% | 58.3% | 76.1% | 10.9% |
| GP/Assets | **0.170** | 0.379 | 0.498 | 0.464 | 0.181 |
| Accruals | **−0.055** (best) | 0.027 | 0.060 | 0.038 | −0.040 |

ENTG is the **most expensive and lowest-quality name in its peer group simultaneously** — a rare and unfavourable combination. The sole offset: best-in-class accruals (negative, i.e. cash earnings exceed reported earnings) and ROIC inflecting (11.8% FY25 vs 6.9% FY24, 6.2% FY23, 5.3% FY22).

**Value detail:** P/B of 5.11 looks cheap next to KLAC's 28x, but that is an artifact — ENTG's book is inflated by CMC Materials goodwill/intangibles. Cash-flow multiples (P/FCF 51.0x, EV/EBITDA 28.1x) are the honest read. Note the GAAP-vs-adjusted gap: 85.6x P/E implies ~$1.55 EPS, while FY25 consensus was ~$2.72 — a ~43% haircut from acquisition amortisation. Adjusted P/E ≈ 45–49x.

**Revision detail:** the +25.6% figure rests on **n=2 analysts for FY2030** — not statistically significant, and I would not trade on it. The corroborating evidence is stronger and broader: PT raises from UBS ($205→$215→$220), Citi ($170→$195), Mizuho ($180→$200), BMO ($153→$167), DB ($145→$155), plus Buy initiations at Truist ($190), Barclays ($212, OW) and Stifel ($200). Consensus path: FY25 $2.72 → FY26 $4.39 (+61%) → FY27 $5.73 (+31%) → FY28 $6.96 (+21%). **Direction of revisions is genuinely up.**

### 2. Price Statistics
| Metric | 252d (tool) | 126d (tool) | 504d (tool) | My calc (Jun-25→Jun-26) |
|---|---|---|---|---|
| Alpha (ann. vs SPY) | +28.72% | — | +26.58% | — |
| Beta vs SPY | 3.25 | 3.23 | 3.17 | — |
| R² | 0.444 | — | 0.410 | — |
| Ann. volatility | 80.1% | 83.5% | — | ≈55–60% (est.) |
| Ann. return | 51.6% | 27.6% | — | +123.8% |
| Sharpe (rf=0) | 0.636 | 0.323 | — | ≈2.1 (est.) |
| Sortino | 1.019 | 0.519 | — | — |
| Max drawdown | −41.8% | −25.4% | — | −31.3% |

Alpha of +27–29% annualised is real and persistent across 252d and 504d windows, but **R² of only 0.41–0.44 against a beta of 3.2** is the key structural fact: this is a levered, largely idiosyncratic bet, not a market proxy. Sharpe 0.64 / Sortino 1.02 is mediocre for a stock that nearly doubled — the volatility consumed the return. Max drawdown −41.8% (and −31.3% even inside the up-trending 12 months) confirms brutal path dependency.

My own recomputation from raw closes: **+123.8%** trailing 12 months ($80.23→$179.59), **+72.7%** on standard 12-1 momentum, **+113.8%** in the last 6 months. The tool's +12.9% momentum is a window artifact (it spans Feb-2025→Jan-2026, so it *includes* the crash and *excludes* the recovery). **True current momentum is far stronger than the reported figure** — but so is reversal risk.

### 3. Composite Quant Signal: **NEUTRAL (Hold)**
Genuine positive momentum and a broad, verified upgrade cycle are offset by the worst-in-class valuation *and* quality *and* volatility profile. Alpha is high (+27%), but it is beta-3.2 alpha — a levered cyclical expression, not a durable factor edge. At $179 (Jun-26) versus a $190–220 target cluster, upside is ~10–15%; against the stale $132.69 feed price it looks like +49%, which I do not believe. **Not a quant buy here.** A momentum-following overlay would stay long with a tight trailing stop; a factor-ranked portfolio would not initiate.

### 4. Key Quant Risk Flags
1. **Momentum reversal risk — high.** +124% in 12 months, now decelerating: −11.0% on the 126-day window, −12.3% off the 2026-06-22 peak ($183.72→$161.19), and a −31.3% drawdown already logged Oct–Nov 2025. Late-stage momentum in a high-beta name is where reversals bite hardest.
2. **Factor crowding / no diversification.** Correlations: LRCX 0.851, KLAC 0.861, MKSI 0.840, AMAT 0.821, SPY 0.663. ENTG is a levered proxy for the same AI-capex/semicap factor as its peers. Adding it to a semicap book adds concentration, not diversification.
3. **Beta 3.2 / σ 80%.** In a market drawdown ENTG amplifies ~3x. Position sizing must reflect this; a 1% "normal" weight carries 3% market risk.
4. **Valuation with no quality floor.** Lowest ROE (5.96%) and lowest GP/Assets (0.17) in the peer set, at the highest P/E. If momentum breaks there is no quality or value support beneath it — the classic "no safety net" setup.
5. **Earnings-quality optics.** GAAP 85.6x vs adjusted ~48x reflects heavy CMC intangibles amortisation. Positive: negative accruals ratio (−0.055) and F-Score 5/10 (moderate) confirm cash conversion is sound.
6. **Statistically weak revision score** (n=2 for FY2030) — corroborated by target actions, not by the score itself.
7. **Liquidity: not a flag** — ~2–3M shares/day, $20B cap.
8. **Data-integrity flag (material).** Three feeds disagree on "today's" price by 25–35%. Any cross-sectional ranking built on these modules should be re-run once the as-of dates are aligned.
