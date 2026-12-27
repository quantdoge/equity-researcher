# Fin Risk Analyst

- Symbol: GNRC
- Elapsed: 31.8s

---
## GNRC (Generac Holdings) — Financial Risk Assessment

**Critical framing note:** The ratio tools return FY2025 (period ended 2025-12-31), which is **three quarters stale** and captured the company's trough. Quarterly filings are available through **Q3 2026**, so I present reported FY2025 *and* a TTM-through-Q3'26 view. The two tell materially different risk stories, and the TTM view is the correct basis for a forward credit call.

---

### 1. Credit Risk Assessment — **Sub-Investment Grade (high-quality crossover / "BB+")**

GNRC is a strong sub-investment-grade credit whose *reported* metrics lag its *current* reality.

| Metric | FY2025 (reported) | TTM Q3'26 (current) |
|---|---|---|
| Revenue | $4,209M | $4,619M |
| EBITDA | $465M | $836M |
| Net debt | $992M | **$940M** |
| Net debt/EBITDA | 2.13x | **1.12x** |
| EBIT / interest | 4.09x | **8.6x** |
| Debt/equity | 0.51x | 0.44x |

Deleveraging is genuine and sustained: total debt has fallen from $1,734M (FY23) → $1,334M (Q3'26), a 23% reduction, while equity grew from $2,350M to $3,012M. At 1.1x net leverage and 8.6x coverage, the *metrics* are investment-grade; the rating is held down by end-market cyclicality and earnings volatility, not by balance-sheet stress. S&P rates the secured TLB 'BB+' (Recovery '3'), implying an issuer rating in the BB area (Moody's low-Ba). Moody's commentary cited expectations of debt/EBITDA declining to ~1.7x with **"no significant debt maturities over the next 12 months."** Short-term debt is only $90M against $394M cash.

**Refinancing risk is low.** The old $830M TLB due 2026 has been termed out into a $500M secured TLB due 2031. With the 10Y at 4.97% and 2Y at 4.68% (+29bp, no inversion), a refinancing would cost roughly in line with the current ~4.7% blended rate. *Gap: full maturity ladder and exact Moody's/S&P issuer ratings were not directly retrievable (search returned secondary snippets only).*

---

### 2. Key Financial Risk Metrics

| Metric | FY2025 | Current (Q3'26) | Read |
|---|---|---|---|
| Debt/equity | 0.51x | 0.44x | Low |
| Net debt/EBITDA | 2.13x | **1.12x** | Strong |
| Interest coverage (EBIT) | 4.09x | **8.6x** | Strong |
| Debt/assets | 0.24x | 0.22x | Conservative |
| Current ratio | 2.03x | 1.97x | Adequate |
| Quick ratio | 1.00x | 1.06x | Thin — inventory-heavy |
| Cash ratio | 0.28x | 0.28x | Adequate |
| Working capital | $1,247M | $1,379M | Positive, expanding |
| **Altman Z** | **2.48 (Grey)** | **~2.66 (Grey)** | Improving |
| **Piotroski F** | **5 / 9** | n/a | Trailing a trough year |
| FCF yield | 1.89% | **~2.9–3.1%** | Recovering |

**Altman Z caveat worth surfacing:** the tool's x4 uses *book* equity ($3.01B / $3.13B liabilities = 0.96). Using market capitalisation (~$14.2B / $3.13B = 4.5x) lifts the Z-Score to roughly **4.7 — comfortably in the safe zone**. The grey-zone reading is an artifact of the book-equity convention, not an insolvency signal.

**The real balance-sheet weakness is asset quality, not leverage.** Goodwill + intangibles are $2,322M — **37.8% of total assets and 77% of equity**. Tangible book equity is only ~$690M. That is a thin asset cushion behind $1.33B of debt, and this company has a history of impairment charges (the FY2025 Q4 SG&A spike to $319M vs. a ~$200–230M run-rate, producing a $9.3M operating loss, is consistent with one-off/write-down items). TTM ROE ~12.9%, ROA ~6.2%.

**F-Score of 5 is misleading** — it scores leverage up, ROA down, and asset turnover down, all measured against the FY2025 trough. On the 2026 trajectory it would score materially higher.

---

### 3. Market Risk Profile — **High**

| Measure | Value |
|---|---|
| Annualised volatility (3y) | **53.4%** |
| Beta vs SPY (3y) | **1.54** (profile beta 1.78) |
| Max drawdown (3y) | **-47.8%** |
| Sharpe (rf = 0%) | 0.57 |
| Sortino | *not provided — data gap* |

This is extreme risk for an Industrials/Machinery name — roughly 3x the volatility of the sector. Beta of 1.54–1.78 means a 20% market drawdown mechanically implies a ~30–36% loss before any company-specific shock. The realised record confirms it:

- **Aug 2023: -24.4% in one session** (153.38 → 115.95); stock bottomed at $82 in Oct 2023 from a $153 high, exactly the -47.8% drawdown.
- **Jul 2025: +19.6%** in one session; **Feb 2026: +18.0%** (182.30 → 214.99 on 4.3M shares) — the latter despite a halved FY25 operating profit.
- Sep 2025: -10.3% single day.

Earnings-gap risk is the dominant exposure: the stock repeatedly moves 15–25% on a single print. Sharpe of 0.57 is mediocre and reflects a return stream driven by a handful of violent re-rating events rather than steady compounding. Note the price series ends 2026-02-20 (~$229) while the profile quotes $239.55 — a data inconsistency I am flagging rather than smoothing over.

---

### 4. Downside Scenario Analysis — Revenue -20%

This is not hypothetical: revenue fell 11.9% in FY2023 and EBITDA fell 22.9%, implying a **~30% decremental margin**. I use a more conservative 40% decremental margin (given the FY2025 evidence of a 31% EBITDA decline on a 2% revenue dip).

| Line | Base (TTM) | **Revenue -20%** | Severe: -35% |
|---|---|---|---|
| Revenue | $4,619M | $3,695M | $3,002M |
| EBITDA | $836M | $466M | ~$195M |
| Net debt/EBITDA | 1.12x | **2.02x** | **4.8x** |
| EBIT | $564M | $194M | ~$2M |
| Interest coverage | 8.6x | **3.0x** | **~0.0x** |
| FCF | $414M | ~$150–200M | **negative** |
| FCF yield | ~3.0% | ~1.3% | negative |

**Verdict on the downside:** a 20% revenue decline is *survivable without credit stress* — leverage at 2.0x, coverage at 3.0x, FCF still positive, and no maturity wall. The equity, however, is not protected: with beta ~1.5 and historical drawdowns of ~48%, a 20% revenue shock plausibly takes **40–55% off the share price**. In the -35% tail case the company would burn cash and breach leverage comfort at ~4.8x, though even then the 2031 maturity means no forced refinancing. **The risk here is equity volatility and multiple compression, not solvency.**

Note the base emits $414M TTM FCF (~9% margin) after $186M capex, and management has stopped repurchasing shares in 2026 (zero in Q1–Q3 vs. $148M in FY2025) — prudent and liquidity-preserving.

---

### 5. Overall Financial Risk Rating — **MODERATE**

Balanced between a genuinely strong, deleveraging balance sheet (1.1x net leverage, 8.6x coverage, no near-term maturities, positive FCF) and a highly cyclical, operationally leveraged business with a heavy intangible asset base and 53% realised volatility. Consensus-style BB-rated issuers rarely carry this much liquidity headroom; equally, few carry this much earnings whipsaw.

---

### 6. Key Red Flags

1. **Brutal operating leverage.** FY2025 operating income halved ($537M → $289M) on a 2% revenue decline; SG&A jumped 20% to $978M. EBITDA is highly sensitive to modest top-line moves.
2. **Q4 2025 was a loss-making quarter** — operating loss of $9.3M, net loss of $24.5M — revealing a thin cushion at the trough. The 2026 recovery (Q2'26 operating margin 18%) is real but only three quarters old.
3. **Intangibles dominate the balance sheet** — $2.32B of goodwill/intangibles, 77% of equity. Tangible book is just $690M against $1.33B of debt, and the impairment history is live.
4. **Liquidity is inventory-dependent.** Quick ratio of 1.06 and cash ratio of 0.28 mean current liabilities are covered only by converting $1.29B of inventory. A demand shock would strand working capital — exactly what happened in 2022 (FCF of -$28M).
5. **Valuation vs. cyclicality.** TTM diluted EPS of ~$6.2 puts the stock at ~37x after an 18% post-earnings gap — a rich multiple for a business that has fallen 24% in a single day. Multiple compression is a live risk.
6. **Data gaps:** Sortino ratio, CDS spreads, full debt maturity ladder, exact issuer ratings, and covenant thresholds were unavailable. The full-year FY2026 10-K is not yet filed; my "current" metrics are reconstructed from Q1–Q3 2026 filings and should be treated as estimates.
