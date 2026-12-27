# Quant Analyst

- Symbol: SMTC
- Elapsed: 63.3s

---
## SMTC (Semtech Corp.) — Quantitative Factor Report
**Sector:** Technology / Semiconductors · **As-of:** 2026-12-24, Price **$112.11** · Mkt cap **$9.9–10.5B** · EV **$10.21B** · Book/share **$6.22**

### 1. Factor Scores Table
| Factor | Score (raw) | Peer Rank (semis: MU/AMD/AVGO/NVDA/SMTC) | Signal |
|---|---|---|---|
| **Value** | P/E **n.m. (−243.7)**, P/B **18.0**, EV/EBITDA **169.5**, P/FCF **62.0**, ROE −7.3% | **5 / 5 (worst)** | **Strongly negative** |
| **Momentum** | 12-1 return **−44.5%** (tool) · reconstructed 12-mo **+48.4%** | **5 / 5 (worst)** — MU −35.1, NVDA −30.2, AMD −20.8, AVGO −11.2 | **Negative / reversing** |
| **Quality** | ROE −7.3%, GP/Assets **0.384**, accruals **−0.149** (best in group), Piotroski **7/9** | **4 / 5** | **Low** (tool flag) |
| **Low Vol** | Vol **97.9%**, beta **3.28**, max DD **56.2%** | **5 / 5 (worst)** — MU 94.1%, AMD 82.6%, NVDA 59.9%, AVGO 53.0% | **Strongly negative** |
| **Earnings Revision** | **+27.98%** upgrade — *but forward period is FY2030, n=2 analysts* | — | **Weak positive (low confidence)** |

**Peer valuation context (key finding):** SMTC's EV/EBITDA of **169x** is the most expensive in the group (AMD 107, AVGO 31, NVDA 24, MU 7.6) and its ROE (−7.3%) the worst. Its only genuine quality wins are accruals (−0.149, most conservative accounting in the group) and a solid GP/Assets (0.384, ahead of AMD 0.223 and AVGO 0.359).

### 2. Price Statistics
| Metric | Value |
|---|---|
| Alpha (annualised, vs SPY) | **+37.90%** |
| Beta (vs SPY) | **3.30** |
| R² | **0.321** — 68% of variance is idiosyncratic |
| Sharpe (252d) | **1.127** |
| Sortino (252d) | **1.792** (Sortino/Sharpe = 1.59 → upside vol dominates) |
| Ann. return (arith.) / Vol | +111.4% / **97.9–98.8%** |
| **Max drawdown** | **−56.2%** (tool); peak-to-trough Oct-2 $201.99 → Nov-24 $86.46 = **−57.2%** |
| Correlations | SOXX **0.81**, SPY 0.56, AVGO 0.53, NVDA 0.52 |

**Return decomposition (from raw series, adjusted close):** $24.34 (21-Apr-25 trough) → $201.99 (2-Oct-26 peak) = **+730%**; then **−42.5%** to $112.11 (from Oct-2 close $194.88). 21-day return **+7.7%**, 12-month **+48.4%**, since 2-Jan-25 **+80.5%**. Alpha is real but almost entirely the Oct-2026 blow-off top — not repeatable.

### 3. Composite Quant Signal: **SELL** (high-risk, not "Strong Sell" for the reasons below)
Four of five factors sit in the bottom quintile of the semi group; value is screen-toxic (negative earnings, 169x EBITDA) and volatility/beta are the highest in the peer set. Offsetting credit: Piotroski 7/9 with improving ROA, operating CF, gross margin and leverage; accruals quality is the best in the group; Sortino (1.79) exceeds Sharpe materially; and sell-side targets sit at a median **~$178 (+59%)** (Rosenblatt $175, Needham $185, MS $157, D.A. Davidson $230).

**The whole valuation is a 2030 option.** Consensus EPS ladder: FY26 **1.70** → FY27 3.72 → FY28 6.86 → FY29 9.87 → FY30 **12.63**. At $112.11 that's **7.5x FY30E EBITDA ($1.36B)** and ~8.9x FY30E EPS — cheap *if* delivered. But FY2026 actual came in at a **loss** (P/E −243.7) versus the 1.70 consensus, i.e. consensus already missed badly on the near end, and FY30 rests on **2 analysts**.

### 4. Key Quant Risk Flags
1. **Momentum reversal risk — highest priority.** Any trailing window ending at the Oct-2026 peak shows a −44% to −57% reversal while the 12-month number still looks positive. Trend is broken; +7.7% over 21 days is a dead-cat bounce off a 57% drawdown, not a new uptrend.
2. **Data-vintage inconsistency (material).** The momentum module returns −44.54%, which coincides *exactly* with the peak-to-current decline ($201.99 → $112.11), while my reconstructed 12-1 momentum from the raw price series is **+37.8%** (75.55 24-Dec-25 → 104.13 23-Nov-26). The factor feed runs a slightly later vintage than `get_price_history` (which hard-stops at 2026-12-24, matching the profile price precisely). Reported tool values are used above because they are internally consistent across the five semis; treat the magnitude as ±10pp.
3. **Factor crowding / group de-rating.** All five semis have negative 252-day momentum and 53–98% annualised vol. This is a sector-wide regime break, not company-specific — SMTC is the highest-beta expression of it (β 3.30, corr to SOXX 0.81).
4. **Statistically weak revision signal.** "Upgrade +27.98%" compares the **FY2030** estimate (12.63) against the **FY2029** figure (9.87) — a different-period comparison, not a same-period 3-month revision, on **n=2** analysts. Also note two price targets were *lowered* in Nov-2026 (Needham $185, MS $157), so revision *direction* at the near end is down.
5. **Valuation on undefined multiples.** Negative P/E makes P/E, EV/EBITDA and P/FCF economically meaningless as absolute screens — only meaningful relative to forward estimates, which carry 2-analyst coverage.
6. **Liquidity/liquidity-quality:** adequate (ADV 1–2M shares, $100–200M/day) — not a liquidity flag, but 5.4M–19.3M share capitulation days (Jun-18, Jun-26, Nov-24) signal institutional de-risking.
7. **Sample size:** 252-day estimates (alpha, Sharpe, Sortino, beta) rest on one year of a name whose regime changed mid-window — R² of 0.32 means the 3.30 beta is a poor predictor, and Sharpe 1.13 vs Sortino 1.79 are non-overlapping signals.

**Bottom line:** Quantitative evidence does not support the bullish story. Bottom quintile on value, momentum, quality and low-vol simultaneously is the rarest and most negative four-factor configuration. Any long position is a concentrated, 2-analyst bet on a FY2030 inflection, in a stock currently 42% off its high with 98% realised vol.
