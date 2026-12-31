# Fin Risk Analyst

- Symbol: NTSK
- Elapsed: 58.9s

---
## Netskope, Inc. (NTSK) — Financial Risk Assessment

**Company:** Netskope, Inc. — cloud security / SSE-SASE platform (Netskope One). IPO 18-Sep-2025. FY ends 31-Jan.
**Price / Market cap:** $44.88 (30-Dec-2026) / ~$18.7B (≈416.6M total shares incl. Class B)
**Key caveat up front:** this is a **15-month-old IPO** with a dual-class structure and a violent price history. Several standard risk metrics are mechanically distorted — I flag each one rather than passing them through.

---

### 1. Credit Risk Assessment — **Sub-Investment Grade (strong-liquidity / no near-term default risk)**

By rating-agency convention Netskope is not investment grade: FY2026 (ended 31-Jan-2026) produced **negative EBITDA of –$606.7M** and a **net loss of –$679.4M** on $709.0M revenue. There is no interest coverage, no positive retained earnings, and a thin book equity base. **But default risk is genuinely low**, because:

- **Net cash position.** Cash + short-term investments $1,158.2M vs total debt $755.2M at FY26 year-end → **net cash ~$403M**. Latest disclosed (31-Jul-2026): $220.9M cash + $846.5M marketable securities = **$1,067.4M liquid**.
- **No refinancing cliff.** Debt is two convertible tranches — **3.75% Convertible Senior PIK Toggle Notes due Dec-2028** (~$680M est. of the $755.2M) and **3.00% Convertible Senior PIK Toggle Notes due 2029 ($75.0M issued Sep-2024, $24.70 conversion price)**. Nothing matures before **Dec-2028**.
- **The convertibles are deeply in the money** at $44.88. Fair value rose to $698.1M by Jul-2026 with a $26.5M quarterly fair-value *loss* — i.e. the market expects conversion, which retires the debt with shares, not cash. This is the single most important structural offset.

⚠️ **Two structural credit watches:** (a) **PIK-toggle** coupons let Netskope pay interest in kind — a covenant-pressure escape valve that is itself a mild distress signal and is why reported interest expense shows as **$0**; (b) the low default risk is **valuation-dependent**. If the stock re-rates back toward the March-2026 low of $7.73 (below the $24.70 conversion price), the notes go out of the money and must be settled in **cash** — converting a dilution problem into a real 2028 refinancing problem. Even then, equity value (~$3.2B at $7.73) covers $755M of debt, so it remains manageable.

---

### 2. Key Financial Risk Metrics

| Metric | Value | Period | Read |
|---|---|---|---|
| Revenue | $709.0M (+31.7% y/y) | FY26 | Strong growth; Q3 FY27 $233.3M, +27%, ARR $960M |
| Gross margin | 68.1% (FY26) → **74%** (Q2/Q3 FY27) | | Improving, genuinely SaaS-like |
| Operating margin | **–92.0%** | FY26 | Driven by SBC, not gross margin |
| Operating margin ex-SBC | **–19.2%** (≈–$136M) | FY26 | SBC was $516.2M = **72.8% of revenue** |
| EBITDA | **–$606.7M** | FY26 | ⇒ Net debt/EBITDA **not meaningful** (tool's 0.66x is an artifact) |
| Total debt | $755.2M (LT $721.0M, ST $10.8M) | FY26 | Convertible, PIK-toggle |
| Net debt | **–$403.0M (net cash)** | FY26 | Tool: –$403.0M. ⚠️ Balance-sheet row shows +$284.4M — **inconsistent**, and cash ratio (cash/liabilities 0.73 → $1,152M) confirms the net-cash reading. Use net cash. |
| Debt/Equity | **3.88x** (book) | FY26 | Misleading — book equity is only $194.5M post-IPO |
| Debt/Assets | 0.43x | FY26 | More meaningful; moderate |
| Interest coverage (EBIT/interest) | **n/m (negative EBIT; cash interest $0)** | FY26 | Est. accrued PIK ≈ $21–26M ⇒ coverage ≈ –25x to –31x |
| Current ratio | **2.13x** | FY26 | Strong |
| Quick ratio | **2.12x** | FY26 | Strong |
| Cash ratio | **1.70x** | FY26 | Very strong |
| Working capital | **$767.4M** | FY26 | Positive |
| Equity/Assets | 0.11x | FY26 | Thin; was **–$485.6M** in FY25 (fixed by IPO) |
| Altman Z-Score (as reported) | **–2.298 → "Distress"** | FY26 | ⚠️ **Mechanically broken** — see below |
| Altman Z (market-cap adjusted) | **≈ +4.7 → Safe zone** | FY26 | My recompute |
| Piotroski F-Score | **6 / 9 (Moderate)** | FY26 | Loses F1 (no positive ROA), F7 (dilution), F9 (turnover) |
| FCF (FY26) | **+$15.2M** | FY26 | Turnaround from –$144.4M in FY25 |
| Q3 FY27 FCF | **+$25.1M** (vs +$10.6M y/y) | Q3 FY27 | Inflecting positive |
| FCF yield | **0.08%** (on $18.7B) / 0.16% (tool, Class A only) | | ≈ zero margin of safety |

**Altman Z correction (important).** The reported **–2.298** is driven by x2 = –1.483 (retained earnings –$2.63B / total assets) and x4 = 0.123, which uses *book* equity. Substituting market capitalisation for x4 ($18.696B / $1.5778B liabilities = 11.85) gives **Z ≈ +4.7, firmly in the safe zone**. Altman's model was never designed for a VC-funded, accumulated-deficit SaaS company 15 months post-IPO. **Treat the "Distress" label as a false positive; treat the thin book equity as a real but non-lethal fact.**

---

### 3. Market Risk Profile — **High**

| Metric | Value | Note |
|---|---|---|
| Annualised volatility | **80.7%** | Extreme; ~4x a typical large-cap |
| Beta vs SPY | **1.24** (tool) / **2.99** (profile) | ⚠️ Discrepancy. The 1.24 is computed on post-IPO daily data only; the 2.99 is likely a short-window monthly figure. Use **1.2–3.0 range — the stock trades like a high-beta growth proxy**, assume ≥1.5 for drawdown modelling. |
| Max drawdown | **–34.1%** (tool) | ⚠️ **Understated.** Actual peak-to-trough since IPO: **$25.79 (22-Sep-25) → $7.73 (27-Mar-26) = –70.0%** |
| Sharpe ratio | **3.03** (tool) | ⚠️ **Not usable** — artifact of the +430% rally from the June-2026 low of $8.47 to $44.88. A 15-month single-regime window cannot produce a meaningful Sharpe. |
| Return since IPO | **+99.6%** ($22.49 → $44.88) | But with a –70% drawdown in between |

**The real market-risk story:** this stock has already demonstrated a **–70% drawdown within six months of listing** (lockup/quiet-period expiry around March-2026, with a –21% single-day gap on 12-Mar-2026 and a –19% gap on 4-Jun-2026), then tripled. Single-day moves of ±20–31% occur (3-Dec-2026: +31%). For a risk function, the practical implication is that **equity-holder drawdown risk is severe even though creditor risk is low** — the two must not be conflated.

---

### 4. Downside Scenario: Revenue –20%

Base: FY2027 guided revenue $899–901M, gross margin 74% (Q3 FY27 actual), total opex ~$1.0–1.05B annualised.

| Line | Base FY27E | Downside (–20% rev) |
|---|---|---|
| Revenue | ~$900M | **$720M** |
| Gross margin | 74% | 70% (cloud-hosting semi-fixed) |
| Gross profit | $666M | **$504M** |
| Opex (assume 15% cost action) | ~$1,025M | **$871M** |
| Operating income (GAAP) | ~–$359M | **–$367M** |
| SBC (cut with headcount) | ~$470M | ~$400M |
| Operating income ex-SBC | ~+$111M | **+$33M** |
| FCF | ~+$50M | **–$100M to –$150M** |

**Findings:**
1. **A 20% revenue decline is survivable without any balance-sheet event.** The loss is opex/SBC-driven, not gross-margin-driven — gross profit still covers roughly 55% of a forced-down opex base.
2. **Contracted revenue cushions the shock.** Deferred revenue **$670.7M** and **RPO $1.4B** (≈1.5 years of revenue) mean a demand shock hits the P&L with a lag of several quarters.
3. **Cash runway is not a constraint.** Liquid assets ~$1.09B (Oct-2026) against downside burn of ~$150M/yr = **~7 years of runway**, with no maturity before Dec-2028. Even a –35% revenue scenario (~$585M rev, –$250M FCF) leaves ~4+ years.
4. **The scenario that actually bites is a de-rating, not a downturn:** a 20% revenue miss would likely compress the multiple from ~20x forward revenue toward 8–10x, cutting equity value 50–60% (consistent with the observed –70% drawdown) *and* pushing the 2028/2029 notes out of the money — at which point ~$755M must be refinanced in cash in Dec-2028. That is the tail risk to underwrite.

---

### 5. Overall Financial Risk Rating: **MODERATE**

Split the rating explicitly, because the two halves diverge sharply:

- **Solvency / credit risk: LOW.** Net cash, 2.1x current ratio, 1.70x cash ratio, no maturity before Dec-2028, ~7 years of downside runway, FCF inflecting positive (Q3 FY27 +$25.1M), RPO $1.4B.
- **Market / equity risk: HIGH.** 80.7% vol, already a –70% drawdown, beta 1.2–3.0, FCF yield ~0.08%, ~20x forward revenue leaves no valuation cushion.
- **Blended: MODERATE**, with the explicit caveat that the low credit risk is **contingent on the equity price**. Netskope's convertibles are its escape hatch; a sustained re-rating below ~$25 removes it.

---

### 6. Key Red Flags

1. **Stock-based compensation at 72.8% of revenue ($516.2M vs $709.0M).** This is the whole loss. GAAP operating margin of –92% overstates the cash problem but **understates the dilution problem** — Piotroski F7 fails for good reason (weighted diluted shares 97.5M → 213.9M, and total shares ~416.6M including Class B today).
2. **Negative EBITDA makes every coverage ratio meaningless.** Ignore the reported net debt/EBITDA of 0.66x — it is a sign artifact on a negative denominator.
3. **PIK-toggle convertibles.** Interest expense reported as **$0** despite $755M of debt. Cash interest is currently deferred/capitalised. Under a stress case this is a legitimate credit-deterioration signal, and it is a **data gap** in every standard ratio.
4. **Altman Z of –2.298 ("Distress") is a false positive** from book-equity x4 and a –$2.63B accumulated deficit. Market-cap-adjusted Z ≈ +4.7. Both figures should be disclosed in the memo, not just the alarming one.
5. **Thin book equity ($194.5M, 0.11x assets) and 3.88x book D/E.** Equity was **negative $485.6M** just one year earlier; the IPO, not earnings, fixed it. Any large impairment or loss year returns the balance sheet to a negative-equity optics problem.
6. **Short IPO history corrupts the risk statistics.** Sharpe 3.03 and max drawdown 34.1% both misfire; the true drawdown is –70%. Beta estimates range 1.24–2.99. **Do not use these in a composite factor model without override.**
7. **Group-level peers are unusable for comparison.** `get_sector_peers` returned AAPL, MSFT, NVDA, Anthropic, AVGO, TSM — trillion-dollar diversified platforms, not SSE-SASE comparables. **No valid peer-based leverage or multiple benchmarking is possible from this data.** Gap flagged.
8. **4–5% workforce restructuring (Q3 FY27, $3.5M charge)** alongside a "shift to an AI-native business" — worth monitoring as an execution and further-restructuring risk.

### Data gaps (explicit)
- Interest expense reported as **$0**; PIK accretion not broken out → coverage ratios are estimates (I modeled 3.00–3.75% on ~$700M).
- **Market cap conflict:** $18.696B (profile, total shares) vs $9.60B (FCF-yield tool, Class A diluted 213.9M). FCF yield is therefore 0.08%–0.16% depending on denominator.
- **Net debt conflict:** –$403.0M (leverage tool, net cash) vs +$284.4M (balance-sheet row). I used net cash; the cash ratio corroborates it.
- FY2026 (Jan-2026) annual statements are ~11 months stale vs the Dec-2026 price. Q3 FY2027 (Oct-2026) figures are press-release level, not full statements.
- No credit rating, CDS spread, or covenant package available — covenant headroom **cannot be assessed**.
