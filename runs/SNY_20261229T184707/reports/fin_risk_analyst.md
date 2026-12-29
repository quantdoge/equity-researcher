# Fin Risk Analyst

- Symbol: SNY
- Elapsed: 74.2s

---
# Sanofi (SNY) — Financial Risk Assessment

**Important timing note:** the latest audited statements available are **FY2025 (period end 31-Dec-2025, filed 17-Feb-2026)**. Since then, Sanofi has announced a **$41.0bn / €37.6bn all-cash acquisition of Insmed (announced 24-Nov-2026, closing 1H2027)** that will *more than double financial debt*. I therefore assess two states: **reported FY2025** and **pro forma post-Insmed**.

---

## 1. Credit Risk Assessment

**Rating: Investment Grade — high bracket, but with negative momentum. → Reclassified as "Investment Grade / watch-negative"**

| Item | Status |
|---|---|
| Moody's long-term issuer | **Aa3**, outlook revised to **negative** (Nov-2026, post-Insmed) |
| S&P long-term | **AA**, placed on **CreditWatch Negative** (post-acquisition announcement) |
| Moody's downgrade trigger | Adjusted **gross** debt/EBITDA above **2.5x** (raised from 2.25x) |
| Next review window | 12–18 months; a second large debt-funded deal "could prompt a downgrade" |

The FY2025 standalone credit profile is genuinely strong: **net debt/EBITDA 0.95x**, **interest coverage 15.3x**, debt/assets 16%, equity/assets 57%. This is a fortress balance sheet and would normally warrant a **Low** risk rating.

That buffer is about to be spent. Moody's projects **adjusted gross debt/EBITDA peaking at ~3.5x in 2027**, easing to 2.6x (2028), with **adjusted net leverage ~2.1x by 2028**. Post-close liquidity is described as **~€5.5bn cash + €4.0bn 2027 FCF + €7.85bn committed facilities** — adequate, but no longer self-evidently overwhelming for a company of this size.

**Covenant risk:** low. Large-cap A-rated pharma issuers typically carry only incurrence/change-of-control covenants on bonds, not maintenance leverage tests. The 2.5x level is a **ratings threshold, not a default trigger**. Downgrade risk ≠ refinancing failure risk here.

---

## 2. Key Financial Risk Metrics (FY2025, €M unless stated)

| Metric | Value | Assessment |
|---|---|---|
| Revenue | 46,716 (+5.5% y/y) | Solid |
| Gross margin | 72.1% (FY24: 70.2%) | Improving |
| Operating income / EBIT | 9,597 / 6,801 | EBIT **fell** despite sales growth |
| EBITDA | 12,479 (FY24: 11,033) | +13% |
| D&A | 5,678 (FY24: 3,586) | **+58% — driven by €2,241m net impairments (incl. €1,663m tolebrutinib)** |
| Interest expense | 626 (avg. cost ~3.1%) | Low |
| **Debt/Equity** | **0.28x** | Conservative |
| **Debt/Assets** | **0.16x** | Conservative |
| **Net debt / EBITDA** | **0.95x** | Very low |
| **Interest coverage (EBIT/int.)** | **15.3x** | Very strong |
| Current ratio | **1.09x** | Thin for an Aa3 issuer |
| Quick ratio | **0.73x** | <1.0 — inventory-dependent |
| Cash ratio | **0.30x** | Adequate |
| Working capital | 2,607 (2.1% of revenue) | Thin, typical for Sanofi |
| Cash / short-term debt | 8,467 / 4,342 = **1.95x** | Comfortable |
| **Altman Z-Score** | **1.35 ("Distress")** | **See caveat — structurally understated** |
| **Piotroski F-Score** | **7 / 9 (Moderate)** | Fails on rising leverage & falling equity |
| **FCF yield** | **5.51%** | Attractive vs. sector |
| FCF / FCF margin | 7,212 / **15.4%** | Recovered from 13.3% (FY24) |

**Altman caveat (material):** the tool reports X2 (retained earnings/TA) = **0.000** because the retained-earnings field is null in the FY2024/FY2025 balance-sheet feed (it was €67,499m in FY2023). Restating with FY2023's RE/TA (0.53) and market value of equity for X4 (~€110bn / €55.1bn liabilities = 2.0x vs. 1.30x book) lifts the score to roughly **~2.5–2.6 — grey zone, not distress**. The reported 1.35 is an artifact of missing data plus a book-equity X4; I do **not** treat it as a genuine bankruptcy signal, but I cannot compute a clean Z-score from this feed.

**FCF trend (€M):** 8,479 (FY21) → 8,423 (FY22) → 7,352 (FY23) → 5,886 (FY24) → 7,212 (FY25). FCF margin 21.6% → 20.8% → 17.7% → 13.3% → 15.4%. **Structurally lower than 2021-22 and directionally deteriorating.**

**Shareholder returns vs. FCF (FY2025):** dividends €4,772m + buybacks €5,030m = **€9,802m vs. FCF €7,212m → over-distribution of €2,590m**, funded from the balance sheet (net debt rose €2.0bn). This is the proximate cause of the FY2026 rating-agency caution about "another large debt-funded purchase."

**Balance-sheet composition risk:** goodwill + intangibles **€67,561m = 53% of total assets and 94% of equity**. **Tangible book equity is only ~€4.1bn.** This is the single largest credit tail risk in the standalone story.

---

## 3. Market Risk Profile

The dedicated volatility tool and the benchmark (`^GSPC`) price feed are **both gated on this subscription** (`historical-price-eod/dividend-adjusted` unavailable). I computed the following directly from the daily SNY series (3-Jan-2023 → 31-Dec-2025, aggregated to 36 monthly returns):

| Metric | Value | Comment |
|---|---|---|
| Annualised volatility | **~21%** (monthly σ 6.1%) | Low for equities; defensive |
| Beta | **0.276** (vendor-supplied, profile) | Not regression-verified — see gaps |
| **Max drawdown** | **−21.9%** (48.06 on 20-Sep-23 → 37.55 on 27-Oct-23) | Post-Q3 pipeline reset |
| Second drawdown | **−20.8%** (53.93 on 6-Mar-25 → 42.70 on 25-Sep-25) | "Beat-and-lower" pattern |
| Sharpe (rf = 0%) | **~0.28** price-only; **~0.48** incl. ~4.4% dividend | Mediocre |
| Sortino (rf = 0%) | **~0.44** price-only; **~0.77** incl. dividend | Downside dev. ~13.3% |
| 3-yr price return | 41.12 → 45.92 = **+11.7%** (~3.7%/yr) | Plus ~4.4%/yr dividend |

**Interpretation:** low beta and ~21% vol confirm the classic defensive-pharma profile — SNY is *not* a market-drawdown amplifier. The risk is **idiosyncratic, not systematic**: both major drawdowns were company-specific (pipeline/late-stage failures, guidance resets), and both occurred on large single-day volume spikes. Sharpe/Sortino are weak on price alone; dividends do the heavy lifting for total return. Note that price data excludes dividend adjustment (adj_close = close in the feed), so total-return metrics are understated.

---

## 4. Downside Scenario Analysis — revenue −20%

### 4a. Standalone FY2025 basis (lost revenue €9,343m; pharma is fixed-cost-heavy, so I use 50–65% EBIT drop-through)

| | Base | −20% revenue, 50% drop-through | −20% revenue, 65% drop-through |
|---|---|---|---|
| Revenue | 46,716 | 37,373 | 37,373 |
| EBIT | 9,597 | 4,925 | 3,524 |
| EBITDA | 12,479 | 10,603 | 9,202 |
| Interest expense | 626 | 626 | 626 |
| **Interest coverage** | 15.3x | **7.9x** | **5.6x** |
| **Net debt / EBITDA** | 0.95x | **1.19x** | **1.38x** |
| Recurring FCF (approx.) | 7,212 | ~4,500 | ~3,700 |
| Dividend cover | 1.51x | **~0.94x** | **~0.78x** |

**Standalone verdict: comfortably survivable.** Even at 65% drop-through, coverage stays >5x and net leverage <1.4x. The pinch point is the **dividend**: a 20% revenue shock pushes the €4.77bn payout above FCF, forcing the buyback (€5.0bn) to be cut first — which is precisely the pre-committed flex. Working-capital release (inventory €10.2bn + receivables €11.0bn; a 20% unwind ≈ **+€4.2bn one-off cash**) would more than bridge the gap in year one.

### 4b. Pro forma post-Insmed (the scenario that matters)

Combined gross debt ~**€45bn** (Moody's ~3.5x peak), net debt ~**€40bn**, EBITDA ~€13bn, revenue ~€50bn, interest ~€1.6bn/yr.

| | Base PF | −20% revenue (30% EBITDA drop) | −20% revenue (45% EBITDA drop) |
|---|---|---|---|
| EBITDA | ~13,000 | ~9,100 | ~7,150 |
| **Net debt / EBITDA** | ~3.1x | **~4.4x** | **~5.6x** |
| EBIT (post higher D&A) | ~5,500 | ~1,600 | ~(350) |
| **Interest coverage** | ~3.4x | **~1.0x** | **negative** |
| Rating implication | Aa3 neg. | **Multi-notch downgrade risk** | **Sub-investment-grade / hybrid territory** |

**The deal converts a shock-absorber into a shock-amplifier.** Pre-deal, −20% revenue is a bad year; post-deal it is a multi-notch downgrade event. Mitigants: the €7.85bn committed facilities, €5.5bn post-close cash, €4.0bn projected 2027 FCF, the ability to halt the buyback entirely, and a €31bn+ equity base. Also, Insmed adds ~$1.5bn of revenue and a respiratory franchise that partially de-risks the **2031 Dupixent patent cliff** — the underlying strategic logic is sound; it is the *timing and financing* that carry the risk.

---

## 5. Overall Financial Risk Rating

**Moderate** — with the explicit proviso that this migrates to **High** upon deal completion in 1H2027 if adjusted gross leverage runs above ~3.0x, and to **Critical** only under a combined adverse scenario (major revenue shock *plus* deal integration slippage *plus* a large intangible impairment).

- **Solvency / credit: Low risk today** (0.95x net leverage, 15.3x coverage, Aa3/AA).
- **Trajectory: Negative** (negative outlook, CreditWatch Negative, doubling of debt).
- **Liquidity: Adequate but tightening** (current ratio 1.09x, quick ratio 0.73x, post-close cash ~€5.5bn).
- **Market risk: Low** (21% vol, beta 0.28, max DD −21.9%).
- **Earnings quality: Moderate** (F-score 7, €2.24bn of 2025 impairments, D&A +58%).

---

## 6. Key Red Flags

1. **Debt set to more than double** — €41bn Insmed deal vs. €20.3bn current gross debt; adjusted gross leverage ~3.5x peak vs. a 2.5x downgrade trigger. Two agencies now on negative/CreditWatch.
2. **Shareholder returns exceed free cash flow** — €9.8bn returned vs. €7.2bn FCF in FY2025; net debt rose €2.0bn *before* the acquisition.
3. **€2,241m net impairment charge in FY2025**, including **€1,663m on tolebrutinib** — a meaningful late-stage pipeline write-down and evidence that the acquired-intangible asset base is impairment-prone.
4. **Tangible equity of only ~€4.1bn** against €67.6bn of goodwill/intangibles (94% of book equity). Post-deal, tangible equity will be **deeply negative** — accounting equity ceases to be a meaningful loss-absorbing cushion.
5. **Dupixent concentration / 2031 patent cliff** — the strategic rationale for the deal, but also the reason the risk is being taken at this point in the cycle.
6. **Thin working capital** — current ratio 1.09x, quick ratio 0.73x; limited near-term buffer if receivables/inventory build during integration.
7. **FCF margin structurally lower than 2021-22** (15.4% vs. 21.6%), with FY2024 as a trough at 13.3%.

---

## Data Gaps (explicitly flagged)

- **No FY2026 financials available.** Latest audited data is FY2025 (Dec-2025). The Insmed transaction post-dates it and is analyzed from rating-agency commentary and press reporting, not pro forma statements — all post-deal figures above are **my estimates**, not reported.
- **Beta not self-computed.** The benchmark price feed (`^GSPC`) and the `calculate_price_volatility` tool are gated on this subscription. Beta of 0.276 is vendor-supplied and unverified; vol, drawdown, Sharpe and Sortino were **derived manually** from 36 monthly returns (approximation, ±1-2pp).
- **Altman Z-Score is unreliable as reported** — retained earnings field is null for FY2024/FY2025 (X2 forced to 0) and X4 uses book equity. Treat 1.35 as a data artifact, not a signal.
- **Dividend-adjusted price history unavailable** — all return metrics exclude dividends and are therefore understated.
- **No CDS spread data** and no bond-level maturity ladder (only the balance-sheet split: €4.3bn short-term / €14.2bn long-term). I cannot verify the post-deal refinancing wall year by year.
- Per-share figures reflect the ADR ratio (1 ADR = ½ ordinary share); this is consistent, not an error, but note share counts (~2,440m) are ADR-equivalents.
