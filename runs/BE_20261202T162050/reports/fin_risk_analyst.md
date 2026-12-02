# Fin Risk Analyst

- Symbol: BE
- Elapsed: 92.6s

---
## BLOOM ENERGY CORPORATION (BE) — FINANCIAL RISK ASSESSMENT

**As of:** TTM to 30-Sep-2026 | **Price:** $223.25 | **Market cap:** $66.0B | **Sector:** Industrials / Electrical Equipment

> ⚠️ **Critical data note:** The ratio suite (leverage, liquidity, Altman, Piotroski, FCF yield) anchors to the **FY2025 annual period (31-Dec-2025)** and is now **three quarters stale**. BE's business inflected violently during 2026 (revenue +138% YoY in Q3'26). I have recomputed all metrics on a **TTM basis** from quarterly filings. Where the two diverge, I show both. Stale figures materially overstate risk.

---

## 1. Credit Risk Assessment

**Rating: Sub-Investment Grade, upper tier (≈BB+/Ba1-equivalent on current metrics) — UNRATED by Moody's/S&P**

The credit profile has transformed in four quarters. On FY2025 data the company looked levered and barely covering interest; on TTM data it is close to net-debt-neutral.

| Metric | FY2025 (tool) | TTM 9/30/26 (recomputed) |
|---|---|---|
| Total debt | $2,992M | $2,782M |
| Cash & ST investments | $2,454M | $2,487M |
| **Net debt** | $538M | **$295M** |
| **Net debt / EBITDA** | **26.8x** | **0.48x** |
| Total debt / EBITDA | 149x | 4.5x |
| **EBIT / interest** | **1.35x** | **15.8x** |
| EBITDA / interest | 0.4x | 17.3x |
| Debt / equity (book) | 3.77x | 1.42x |
| Debt / assets | 68% | 42% |

TTM EBITDA of $616M is the swing factor — FY2025 EBITDA was only $20M because the year was back-half-loaded. **Interest expense is also falling** ($14.4M/qtr in mid-2025 → $7.5M/qtr in Q3'26), consistent with the 2.5% Green Convertible Notes due Aug-2025 being settled in May-2025 (a $32.3M extinguishment loss) and replaced by **$1.75B of 0% convertible senior notes due 2030** issued Oct-2025.

**Refinancing cliff: none.** Short-term debt is only **$45.7M** against $2,487M cash. Long-term debt $2,616M is dominated by the 2030 zero-coupon converts. There is no maturity wall before 2030 — this is the single biggest de-risking event of the past two years. *(Gap: full maturity ladder and covenant terms not available from tools; SEC 10-Q fetch was blocked with a 403.)*

**Altman Z-Score:** 0.148 at FY2025 (tool) → **0.996 on TTM** — still nominally "distress," but the score is being destroyed by one line: **retained earnings of –$3,471M** (X2 = –0.53), the residue of a decade of cumulative losses. Using market capitalisation for X4 instead of book equity (the tool's own caveat), Z = **6.83 — deep in the safe zone**. The book-equity Z is not informative for a company trading at 22x book.

**Piotroski F-Score:** tool reports **4/9 (Weak)** on FY2025 vs FY2024. Reconstructed on TTM vs prior TTM, I score **~8/9** — the divergences are ROA improvement, leverage reduction, and asset-turnover improvement, all of which turned positive in 2026. The one genuine failure is **F7 (dilution)**: diluted shares 324.3M vs basic 294.8M, **+10.0%**.

---

## 2. Key Financial Risk Metrics Table

| Category | Metric | Value | Read |
|---|---|---|---|
| **Leverage** | Net debt/EBITDA | **0.48x** | Strong |
| | Debt/equity (book) | 1.42x | Moderate |
| | Debt/assets | 42.3% | Moderate |
| **Coverage** | EBIT/interest | 15.8x | Strong |
| | EBITDA/interest | 17.3x | Strong |
| **Liquidity** | Current ratio | 3.74x | Strong |
| | Quick ratio | 3.08x | Strong |
| | Cash ratio | 1.79x | Strong |
| | Working capital | $3,816M | Strong |
| | Cash to liabilities | 54% | Strong |
| **Solvency** | Altman Z (book) | 0.996 | Distress (artifact) |
| | Altman Z (mkt cap) | 6.83 | Safe |
| | Piotroski F | 4 (FY25) / ~8 (TTM) | Improving |
| **Cash gen.** | TTM OCF | $691M | Positive |
| | TTM capex | $254M | Rising sharply |
| | **TTM FCF** | **$437M** | Positive |
| | FCF yield (TTM) | 0.66% | Very low |
| | FCF yield (FY25, tool) | 0.11% | Very low |
| | SBC (annualised) | ~$190M | **31% of EBITDA** |

**Cash conversion is the weak spot.** TTM net income $519M vs TTM FCF $437M looks fine, but strip out **$190M of stock-based compensation** and SBC-adjusted FCF is ~$247M — a 48% conversion rate. TTM change in working capital was **–$252M**, and Q3'26 alone burned **–$181M of FCF** despite $249M of net income, driven by a $356M working capital absorption.

**Balance-sheet intensity:** receivables $635M (DSO ~61 days) and **inventory $928M (DIO ~131 days)**. Inventory is up 71% year-over-year. On a 24% gross margin COGS base, a demand air-pocket creates real write-down risk against that $928M.

---

## 3. Market Risk Profile

| Metric | Value |
|---|---|
| Annualised volatility (756d) | **110.6%** |
| Beta vs SPY (756d) | **2.56** |
| Beta (5Y, profile) | **3.62** |
| Max drawdown (3Y) | **–58.8%** |
| Sharpe ratio (rf = 0%) | 1.82 |
| Sortino ratio | *not computed — data gap* |

This is one of the highest-beta large-caps in the US market. At beta 2.56–3.62, a garden-variety 20% S&P drawdown implies a **50–72% decline in BE**. The stock went from ~$9 (Sep-2024) to $223 (current) — a ~24x move — with realised intra-3-year drawdowns of 59%. Volatility of 110% means **daily standard deviation of ~7%**; 3-sigma days are ±21%.

Note: price history tool returned data only through 20-Feb-2026 ($147.55), while the profile shows $223.25. I use the profile/market-cap figure as current. The Sharpe of 1.82 is a *trailing artefact of an enormous rally* and should not be extrapolated.

---

## 4. Downside Scenario Analysis

**Scenario A — Revenue –20% (to $3,064M), gross margin compresses 32.3% → 26.0%**

| Item | Base TTM | Stress |
|---|---|---|
| Revenue | $3,830M | $3,064M |
| Gross profit | $1,238M | $797M |
| Opex (–10%) | $676M | $608M |
| **EBIT** | $562M | **$188M** |
| EBITDA | $616M | $242M |
| Interest | $36M | $36M |
| Net income (15% tax) | $519M | $130M |
| **Net debt/EBITDA** | 0.48x | **1.22x** |
| **EBIT/interest** | 15.8x | **5.3x** |
| FCF | $437M | **≈ –$66M** |

**Verdict: the company survives comfortably.** Leverage at 1.2x and coverage at 5.3x are still investment-grade territory. Liquidity of $2.49B covers the modest cash burn for years. **This is a solvency non-event.**

**But the equity is a different asset.** At 17.2x TTM sales and 108x EV/EBITDA, a 20% revenue miss with margin compression would compress the multiple toward 8x sales → **~$83/share, –63%**. The downside is a *valuation* event, not a *credit* event.

**Scenario B — Severe: revenue –40% (to $2,298M), GM 15%**

Gross profit $345M, opex cut 20% to $541M → **EBIT –$196M, EBITDA –$142M**. Interest coverage goes negative. FCF burn ~–$240M/yr, but against $2.49B cash and only $46M of near-term maturities, **runway exceeds 8 years even with zero mitigation**. No covenant breach is likely absent financial maintenance covenants, which are not disclosed. *(Gap.)*

---

## 5. Overall Financial Risk Rating

# MODERATE
### (Credit: improving to strong. Equity/market risk: HIGH.)

The balance sheet is no longer the problem. Net debt/EBITDA of 0.48x, cash of $2.49B, 15.8x interest coverage, and a maturity wall pushed to 2030 make BE credit-safe through a prolonged downturn. The risk has migrated decisively from the **balance sheet to the P&L and the multiple**.

---

## 6. Key Red Flags

1. **🔴 CUSTOMER CONCENTRATION — SEVERE.** Two customers accounted for **~43% and ~26% of Q3'26 revenue — 69% combined.** This is the single largest risk in the file. The loss of one AI/data-centre customer would produce precisely the –40% revenue scenario above. This concentration is *increasing* as the AI mix grows.
2. **🔴 VALUATION AS A RISK FACTOR.** 17.2x TTM sales, 108x EV/EBITDA, 127x TTM earnings, 0.66% FCF yield. The equity embeds flawless execution of FY2026 guidance ($4.4–4.6B, +122% YoY). Any miss is a multiple event of –50% to –70%.
3. **🟠 WORKING CAPITAL / INVENTORY.** Inventory $928M (+71% YoY), DIO ~131 days, TTM WC drag –$252M. Q3'26 FCF was **–$181M** on +$249M net income. If the order pipeline slips, this inventory is a write-down candidate.
4. **🟠 DILUTION.** +10% diluted share count from converts; SBC running ~$190M/yr (31% of EBITDA), inflating headline FCF. F7 of the Piotroski score is the one clean failure.
5. **🟠 UNRATED.** No Moody's/S&P corporate rating found. For a company this size with this leverage profile, absence of a rating is itself a governance/transparency signal and restricts the institutional credit buyer base.
6. **🟡 NEGATIVE RETAINED EARNINGS –$3.47B.** No dividend capacity; book equity of $1.96B is thin relative to $6.57B of assets. Book D/E of 1.42x flatters nothing — it is the accumulated deficit, not debt, that constrains.
7. **🟡 DATA INTEGRITY FLAG.** Goodwill & intangibles appear as $215.5M at 6/30/26 and $0 at 9/30/26 in the balance sheet feed — almost certainly a vendor error, but it means the 9/30/26 tangible book figure should be treated as unverified.

---

## Explicit Data Gaps
- **Full debt maturity ladder and covenant package** — SEC 10-Q fetch returned HTTP 403; not obtainable within budget.
- **Credit rating / CDS spread** — no agency rating located; BE appears unrated.
- **Sortino ratio** — not computed by available tooling.
- **Peer comparables** — the sector tool returned mega-cap aerospace/rail/ag names (GE, RTX, CAT, UNP) that are not meaningful comps for a fuel-cell developer. True comps (PLUG, FCEL, GEV) were not retrievable; **no peer-multiple validation is possible in this report.**
- **FY2025 annual ratios are stale by three quarters** and should not be used for decision-making without the TTM recomputations above.
