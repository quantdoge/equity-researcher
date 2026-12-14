# Fin Risk Analyst

- Symbol: GME
- Elapsed: 66.5s

---
# GME — Complete Financial Risk Assessment
**GameStop Corp. | Consumer Cyclical / Specialty Retail | Price $20.80 | Market cap ~$10.5B (basic; ~$12.1B fully diluted)**

> **Structural note up front:** GME is no longer a normal retailer to credit-score. As of the latest 10-Q (Oct 31, 2026) it is a **net-cash shell with a $2.95B zero-coupon convert stack, $5.2B cash/ST securities, and a $5.3B single-stock position in eBay (43.4M shares)** — plus a live, non-binding **$55.5B proposal to acquire eBay** backed by a TD Securities letter for up to $20B of financing. Solvency risk today is negligible; the risk is **capital allocation and equity volatility**, not covenant or liquidity distress.

---

## 1. Credit Risk Assessment — **INVESTMENT GRADE (balance-sheet driven), NEGATIVE WATCH**

| Item | Reading | Interpretation |
|---|---|---|
| Total debt (Oct-26) | $2,948M | $1.1B 0% converts due **2030** + $1.7B 0% converts due **2032** |
| Cash + ST debt securities | $5,192M | Covers **all debt 1.76x** and **all liabilities 1.36x** |
| Net debt | **–$2,244M** (net cash) | Improved from –$1,942M at Jan-26 after the $1.4B debt-for-equity exchange (Aug/Sep-26) |
| Interest expense | **$0** | 0.00% coupon — interest coverage is *not meaningful / effectively infinite* |
| Debt/Equity | 0.39x (0.80x at Jan-26) | De-levered by the exchange |
| Net debt/EBITDA | **–3.6x** (cash only); **–12.0x** incl. eBay stake | Negative leverage |

**Credit read:** No maturity inside 4 years, zero cash interest, no dividend, positive FCF, and enough cash to extinguish 100% of debt today. No financial maintenance covenants were disclosed on the converts (unsecured, unguaranteed). This is investment-grade *by balance sheet*, but the operating business underneath (17.6% TTM operating margin earned on a shrinking, collectible-led sales base) would screen far lower on a standalone basis. No agency rating or CDS spread was available — **data gap**.

---

## 2. Key Financial Risk Metrics

| Metric | FY2025 (Jan-26, audited) | Latest (Oct-26 / TTM) | Risk Read |
|---|---|---|---|
| Revenue | $3,630M | $3,476M TTM (–4.2%) | **Structural decline** (–41% vs FY2022 $5,927M) |
| Gross margin | 32.4% | **40.7% TTM** (Q3-26: 45.9%) | Sharp mix shift to collectibles (>50% of sales) |
| Operating income | $286M (7.9%) | $612M TTM (17.6%) | Genuine turnaround — **but see caveat** |
| Net income | $418M | $850M TTM | Loaded with non-operating items |
| FCF | $597M | $741M TTM | FCF margin 21.3% — **low quality** |
| CapEx | $17.5M (0.5% of sales) | $30M (0.9%) | Chronic underinvestment; FCF ≈ OCF |
| Current ratio | 15.3x | 7.5x | Fell only because cash moved into eBay stock |
| Quick ratio | 14.7x | ~6.4x | Exceptional |
| Cash ratio | 13.8x | 6.6x | Exceptional |
| Working capital | $9,357M | $5,103M | |
| Debt/Equity | 0.80x | 0.39x | |
| **Altman Z-Score** | **2.24 (Grey)** | ~2.8 (my calc, market-cap x4) | Mechanics distorted: X5 = 0.30 and X2 = 0.08 penalize a low-turnover retailer hoarding securities. Not a distress read. |
| **Piotroski F-Score** | **6/9 (Moderate)** | n/a | Lost points on **F5 (leverage up), F7 (dilution), F9 (asset turnover down)** |
| FCF yield | 5.2–5.7% | ~7.1% | Attractive only if FCF is sustainable |
| Diluted shares | 549M | **580.9M** (Q3-26) | vs 304M in FY2022/23 → **+91% dilution** |

**Data-quality flags:** (a) quarterly "EBITDA" fields are internally inconsistent (Q1-26 EBITDA $511M vs operating income $143M) — I used annual audited EBITDA ($403.5M) and operator EBIT+D&A; (b) FY2025 total liabilities of $4,944M vs $4,362M "total debt" implies only ~$0.58B of non-debt liabilities, which is implausibly low for a retailer with a store portfolio — **operating-lease debt is not separately disclosed** in the feed and lease-adjusted leverage is therefore not computable.

---

## 3. Market Risk Profile — **SEVERE**

| Metric | Value | Comment |
|---|---|---|
| Annualised volatility (3Y) | **51.4%** | ~3x the S&P 500; all-equity risk, no credit cushion needed |
| Beta vs SPY (3Y daily) | **0.67** | *Understates* risk — see below |
| Beta (profile, 5Y monthly) | 1.62 | Divergence = decorrelation from market |
| Max drawdown (756d, closes) | **–49.0%** | Tool output |
| Peak-to-trough (raw series) | **–59% closes** ($48.75 → $19.94); **–69% intraday** ($64.83 → $19.94) | My calc from daily OHLCV |
| Sharpe (rf = 0%) | **0.27** | Poor risk-adjusted return |
| Sortino | **Not available** | Data gap |
| 3Y price change | $17.20 → $20.80 | +21% over 3 years with a full 70% round-trip |

**Interpretation:** The low measured beta is *not* a risk mitigant — it is evidence that GME trades on idiosyncratic retail-flow sentiment rather than macro factors. Do not use beta for drawdown budgeting; use the 51% vol and the observed –59%/-69% drawdowns. The stock has spent the last ~9 months pinned in a $20–26 band after the May-2024 and 2025 meme spikes fully retraced.

---

## 4. Downside Scenario Analysis — Revenue –20%

Base TTM: Revenue $3,476M, GP margin 40.7% (recent) / 32.4% (FY25), SG&A $810M, EBIT $612M.

| Scenario | Revenue | GP | EBIT | FCF (est.) | Debt serviceable? |
|---|---|---|---|---|---|
| **A. –20% rev, 40.7% GM (mix holds), SG&A flat** | $2,781M | $1,132M | **+$322M** | ~+$210M | Yes, trivially |
| **B. –20% rev, GM reverts to 32.4%, SG&A flat** | $2,781M | $902M | **+$92M** | ~+$40M | Yes |
| **C. –30% rev, 32.4% GM, SG&A flat** | $2,433M | $789M | **–$21M** | ~–$45M | Yes — offset by ~$208M interest income + ~$75M eBay dividend |
| **D. –20% rev + eBay stock –35% (–$1.86B)** | as A | | still positive | Equity falls to ~$5.8B | Yes; cash cushion shrinks but debt 2x covered |

**Conclusion:** Even a severe –30% revenue shock does not threaten solvency. The company cannot breach a leverage covenant (none exist), has no maturity before 2030, and carries a liquid-asset cushion of ~$10.5B against $2.95B of debt. **Survival is not the question — per-share value is.** Note that SG&A has real flexibility (Q3-26 SG&A fell 19.1% YoY on store closures and the French business sale), which further cushions the downside.

**The scenario that actually matters is the eBay transaction.** Pro forma, ~$20B of third-party acquisition financing plus assumed eBay debt would take gross leverage from 0.4x to roughly **6–8x EBITDA** on a combined basis, converting an investment-grade balance sheet into a sub-investment-grade, integration-heavy credit — with GME (a ~$10.5B company) absorbing a target ~5x its size.

---

## 5. Overall Financial Risk Rating: **MODERATE**
*(Solvency sub-rating: LOW. Equity/capital-allocation sub-rating: HIGH.)*

The balance sheet is a fortress; the business is in secular decline; the equity is a 51%-vol sentiment instrument trading ~20x EV/EBIT ex-liquid-assets. Weighted together, **Moderate**, deteriorating to **High** if the eBay transaction is pursued with $20B of debt.

**Valuation check (FYI to risk view):** EV = $12.1B diluted cap + $2.95B debt – $5.19B cash – $5.30B eBay stock ≈ **$4.5B → ~7.4x TTM EBIT / 7.2x TTM EBITDA**. Cheap on trailing numbers, but the trailing numbers lean on non-operating gains and a 21.9% Q3 operating margin earned on collectibles.

---

## 6. Key Red Flags

1. **eBay transaction risk (the #1 risk).** $55.5B proposed equity value, 50% cash, ~$20B debt facility, target ~5x GME's size, Ryan Cohen as CEO of the combined entity. Transformational leverage + execution risk. Non-binding; disclosed as a proposal only.
2. **$5.3B concentrated single-name equity position** = 69% of book equity ($7.65B). Partly built **via derivatives** (disclosed $285.3M derivative asset), which adds counterparty/margin risk. A 35% EBAY drawdown wipes ~$1.9B of the cushion and flows straight through the P&L as unrealized gains/losses (Q3-26 booked a **+$330.7M unrealized gain** — earnings are now equity-market dependent).
3. **Earnings quality.** Q3-26 GAAP net income $33.3M vs adjusted $175.3M; a **$430.5M loss on the convertible exchange** with no tax benefit, plus the eBay mark. Headline net income is not a reliable cash-earnings proxy.
4. **91% share dilution** (304M → 580.9M diluted since FY2022). The cash hoard was substantially funded by ATM equity issuance. Per-share intrinsic value has lagged headline balance-sheet growth materially.
5. **Structural revenue decline:** –41% since FY2022; European sales now **$0** (French business sold); –9.1% YoY in Q3-26. Growth now rests on collectibles (+47% YoY, >50% of sales) — a fad-sensitive, low-visibility category.
6. **FCF quality / underinvestment.** CapEx is 0.9% of revenue; FCF ≈ operating cash flow and swings with working capital ($172M WC inflow in Q1-26 alone). Do not capitalise this FCF at a normal multiple.
7. **Piotroski deterioration signals:** leverage increase (F5=0), dilution (F7=0), asset-turnover decline (F9=0) — the three components that most often precede multi-year underperformance.

**Data gaps explicitly noted:** no credit rating or CDS; Sortino unavailable; no operating-lease breakdown (lease-adjusted leverage not computable); no quarterly debt-maturity ladder beyond the disclosed 2030/2032 convert balances; market cap in the feed (~$10.5B, ~504M shares) appears to lag the 580.9M diluted count (I used the diluted figure where relevant).
