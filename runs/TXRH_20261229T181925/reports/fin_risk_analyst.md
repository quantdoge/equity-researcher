# Fin Risk Analyst

- Symbol: TXRH
- Elapsed: 76.1s

---
# TEXAS ROADHOUSE, INC. (NASDAQ: TXRH) — FINANCIAL RISK ASSESSMENT
**As of:** Dec 29, 2026 | **Price:** $183.32 | **Market cap:** $12.02B | **Sector:** Consumer Cyclical / Casual Dining

---

## 1. Credit Risk Assessment

**Rating: INVESTMENT GRADE (unrated issuer — S&P and Moody's both N/A).**

TXRH carries almost no funded debt. Of the $1,116M "total debt" on the 9/29/26 balance sheet, only **$50M is real long-term debt**; roughly **$1,066M is capitalised lease obligations** (ASC 842). Against $141M of cash, the company is **net cash ~$91M excluding leases**. The $450M unsecured revolver was refinanced in April 2025 and is available as a liquidity backstop. This is a balance sheet that does not present a solvency question — the risk here is entirely operating and equity-valuation risk, not default risk.

Lease-inclusive net debt/EBITDA is **1.35x** — and that figure is conservative on two counts: EBITDA is stated *after* full rent expense while the debt figure *includes* capitalised rent. On a lease-adjusted (pre-rent) basis leverage is closer to 1.1–1.2x.

**Interest coverage is a data gap I could not close.** The dataset reports interest expense of $0.0M in every period from FY2022 through Q3 FY2026, which is not credible for a company with $1.1B of lease liabilities. On funded debt alone, EBIT of $493M against ~$3M of interest implies coverage in excess of 100x, so the ratio is not decision-relevant. The meaningful fixed-charge burden is rent (~$90M/quarter) plus the ~$49M/quarter dividend, both of which are covered by operating cash flow — see the covenant note below.

**Covenant position:** The revolver imposes a **minimum consolidated fixed charge coverage ratio** (historically 2.00x) and a **maximum consolidated leverage ratio**. Exact thresholds for the 2025 facility were not disclosed in the searchable summary — flagged as a data gap. At 1.35x lease-inclusive leverage and EBITDA of $723M against ~$360M of annual rent plus interest, fixed-charge coverage sits comfortably above 2.0x. **No covenant breach is plausible in the base case.** There is no refinancing cliff: $50M of funded debt, no meaningful near-term maturities disclosed.

---

## 2. Key Financial Risk Metrics

| Metric | Value | Assessment |
|---|---|---|
| Net debt / EBITDA (lease-incl.) | **1.35x** | Low |
| Net debt / EBITDA (ex-leases) | **Net cash ~$91M** | Very low |
| Total debt / equity | 0.69x | Low (98% leases) |
| Total debt / assets | 0.30x | Low |
| Interest coverage (EBIT/interest) | **n/m** — $0 interest reported | Data gap; est. >100x on funded debt |
| Altman Z-Score (tool, book equity) | **2.95 — Grey zone** | Misleading, see below |
| Altman Z-Score (recalculated, market cap) | **~4.8 — Safe zone** | Correct reading |
| Piotroski F-Score | **5 / 9 — Moderate** | Quality deteriorating |
| Current ratio | **0.38** | Structurally low (normal for restaurants) |
| Quick ratio | 0.32 | Low |
| Cash ratio | 0.19 | Thin |
| Working capital | **–$460M** | Negative; normal for cash-and-carry model |
| TTM operating cash flow | $806M | Strong |
| TTM capex | $404M (6.3% of revenue; 1.76x D&A) | Growth-heavy |
| TTM free cash flow | $403M (6.3% margin) | Positive |
| FCF yield | 2.8% (FY25) / **3.4% TTM** | Modest |
| Dividend + buyback / FCF | **$326M / $403M = 81%** | Thin cushion |

**Important correction to the tool output:** the Altman Z of 2.95 (grey) uses *book* equity, which badly understates TXRH because its equity base is small relative to a 8x price/book. Recomputing X4 with the $12.0B market cap against $2.08B of liabilities (5.77x) lifts the Z-score to **~4.8 — firmly safe**. Bankruptcy probability is negligible.

The F-Score of 5 is more informative than the Z-score here. TXRH scores **zero** on ROA improvement (F3), leverage reduction (F5), gross-margin improvement (F8) and asset-turnover improvement (F9). That is a coherent picture of a company growing revenue while its unit economics and balance-sheet efficiency slip.

---

## 3. Market Risk Profile

| Metric | 3-Year | 1-Year |
|---|---|---|
| Annualised volatility | 30.2% | **34.4%** (rising) |
| Beta vs SPY | 0.60 | **0.36** |
| Max drawdown | –26.9% | –26.9% |
| Sharpe (tool, 0% rf) | 0.19 | 0.56 |

TXRH is a **low-beta, high-idiosyncratic-volatility** name. Beta of 0.36–0.60 means a –20% market drawdown implies only –7% to –12% of market-driven downside; the 34% annualised volatility comes overwhelmingly from stock-specific factors (beef costs, labour, same-store sales, unit-growth execution). The profile's own 5-year beta of 0.803 sits between the two tool readings, suggesting beta has been drifting down.

The single 26.9% drawdown in both windows is the Nov-2024-to-Apr-2025 selloff ($198.93 → $144.63). The stock has since recovered to $183, ~8% below its December 2026 high of $199.68.

**Data-integrity flag on Sharpe:** the tool's 3-year Sharpe of 0.19 appears inconsistent with the realised price path (Dec-2023 $116.68 → Dec-2026 $183.32, +57%, ~16% CAGR). With a 2-year T-bill at 4.68%, the *true* excess-return Sharpe is materially different from a 0%-risk-free approximation. I would not rely on these ratios; use the volatility and drawdown figures, which are robust.

**Macro backdrop:** the curve is upward-sloping (2Y 4.68%, 10Y 4.97%, 30Y 5.34%, 2s10s +29bp, no inversion) — no recession signal from rates, but a 5.34% long bond is a valuation headwind for a long-duration unit-growth story, and it raises the discount rate applied to lease liabilities.

---

## 4. Downside Scenario Analysis

**Base (TTM):** Revenue $6,368M | EBITDA $723M | EBIT $493M | Net income $419M | FCF $403M

Modelling cost structure as ~60% variable / ~40% fixed (labour is semi-fixed; rent, D&A and G&A are fixed), **incremental EBIT margin on a revenue change is roughly 40%**:

| Scenario | Revenue | EBITDA | EBIT | Net debt/EBITDA | FCF | Liquidity |
|---|---|---|---|---|---|---|
| Base | $6,368M | $723M | $493M | 1.35x | $403M | $591M |
| **–20% revenue** | $5,095M | ~$154M | **–$76M** | **~6.3x** | ~$0–30M (after cutting capex to maintenance ~$120M) | $591M |
| –35% (severe) | $4,139M | ~–$272M | **–$502M** | n/m (negative) | Negative | $591M |

**The –20% case is the one that matters.** A 20% revenue decline swings EBIT from +$493M to roughly **–$76M** — a 116% EBIT swing on a 20% revenue change. That is severe operating leverage, and it is the single most important risk metric in this report. Note the sensitivity: **every 5% of revenue miss moves EBIT by ~26%.**

What breaks in that scenario, and what does not:
- **Does not break:** solvency. Cash of $141M plus the undrawn $450M revolver gives **~$591M of liquidity** against fixed outflows of ~$90M/quarter rent plus ~$49M/quarter dividend. The company could fund negative free cash flow for several quarters without distress. Net debt/EBITDA of 6.3x would breach a typical 3.5–4.0x leverage covenant — but TXRH's facility is a fixed-charge-coverage test, and with rent already inside EBITDA the breach threshold is not clearly reached. This is unverified and is the main unknown.
- **Breaks:** the capital-return programme. The $193M annual dividend plus $134M of buybacks consume 81% of FCF in the base case; in the downside both would be suspended. **Q3 FY2026 FCF was already only $11M (0.7% margin)** — the cushion is thinner than the annual figures imply.
- **Structural constraint:** $1,066M of non-cancellable lease obligations is the genuine fixed-cost trap. Store closures in a downturn would crystallise lease exit costs rather than release capital.

---

## 5. Overall Financial Risk Rating: **MODERATE**

Split by dimension:
- **Credit / solvency risk: LOW.** Net cash ex-leases, 1.35x lease-inclusive leverage, no maturities, $450M undrawn revolver, Z-score ~4.8.
- **Liquidity risk: MODERATE.** Current ratio 0.38 and $460M negative working capital are normal for the cash-and-carry restaurant model but leave little slack; cash has fallen from $245M (FY24) to $141M (Q3 FY26) while capex, dividends and buybacks all rose.
- **Market risk: MODERATE.** 34% volatility, low beta, 27% historical drawdown.
- **Earnings/operating risk: ELEVATED.** This is where the risk actually lives.

---

## 6. Key Red Flags

1. **Margin compression despite double-digit growth.** FY25 operating margin fell to 8.55% from 9.6% in FY24, and net income declined ($405.6M vs $433.6M) on 9.4% revenue growth. Q3 FY26 restaurant margin was 14.6% with **2.0% commodity and 4.1% wage inflation**, and management guides commodity inflation of **~5.0%** ahead. Revenue growth is masking unit-economics deterioration.
2. **Free cash flow is being consumed by shareholder returns at the top of the cycle.** Payout of 81% of FCF; Q3 FY26 FCF of $11M against $49M of dividends and $12M of buybacks — the quarter was funded by the balance sheet, not by cash generation.
3. **Capex intensity is rising faster than depreciation.** Capex/D&A at 1.76x and capex up 9% YoY. This is legitimate growth investment, but it removes the flexibility that would otherwise cushion a downturn.
4. **Piotroski F-Score of 5 with zero credit on four of nine tests** — no ROA improvement, no deleveraging, no gross-margin improvement, no asset-turnover improvement. A classic "growth without efficiency" signature.
5. **Negative working capital of –$460M and a 0.38 current ratio** with only $141M of cash. Manageable given $806M of annual operating cash flow, but there is no liquidity buffer if operating cash flow stutters.
6. **$1.07B of lease liabilities** = 98% of reported debt. Non-cancellable, and it converts a demand shock directly into a fixed-cost problem.

**Data gaps explicitly flagged:** (a) interest expense reported as $0.0M across all periods — interest coverage could not be computed, and the reported debt split ($0 short-term / $0 long-term in the annual file) is internally inconsistent with $974M–$1,116M of total debt; (b) no debt maturity schedule available; (c) exact covenant thresholds for the 2025 credit facility not obtained; (d) TXRH is unrated, so no credit rating or CDS spread exists; (e) no peer multiples computed — the sector screener returned mega-caps (MCD, SBUX) rather than casual-dining comparables, so relative credit benchmarking is absent; (f) quarterly gross-profit/cost-of-revenue lines are internally inconsistent with annual totals and were discarded in favour of operating income and EBITDA; (g) tool Sharpe ratios are inconsistent with realised returns and should not be used.
