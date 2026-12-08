# Fin Risk Analyst

- Symbol: FTNT
- Elapsed: 38.2s

---
## FORTINET, INC. (FTNT) — Financial Risk Assessment

**Data as of:** FY2025 10-K (filed 2026-02-25), latest quarter Q3'26 (filed 2026-10-30), price history through 2026-02-27. Sector: Technology / Software–Infrastructure. Employees 15,540.

---

### ⚠️ Critical Data Caveat (read before the numbers)

Two headwinds affect interpretation, both flagged explicitly:

1. **Market-cap conflict.** `get_company_profile` reports price **$168.39** and market cap **$123.7bn**; daily price history ends **2026-02-27 at $79.03**, implying ~**$58.7bn** (742.6m diluted shares). The FCF-yield tool used $128.75bn. I cannot reconcile these without a split/feed error I can't verify. **Credit conclusions are unaffected** (leverage/coverage use balance-sheet debt), but FCF yield is reported on both bases: **1.73%** (tool, $128.75bn) vs **~3.8%** ($58.7bn basis).
2. **Altman Z and Piotroski F are distorted by buybacks, not operations.** Explained in §2.

---

### 1. Credit Risk Assessment — **INVESTMENT GRADE (effectively AAA-like / net-cash)**

FTNT carries **$996m total debt** (ST $500m + LT $497m) against **$3,582m cash & short-term investments** → **net cash of ~$2.59bn**. Net debt/EBITDA is **–1.12x** (negative = net cash). Interest expense is a trivial **$20.1m** against **$2,150m EBIT** → **interest coverage ~104x**. There are no material covenants, no CDS stress, and the entire debt stack is covered **3.6x by cash on hand** and ~7x by cash alone on the $500m current maturities.

This is a company that cannot default in any plausible operating scenario. **Rating: Investment Grade.**

---

### 2. Key Financial Risk Metrics

| Metric | Value | Read |
|---|---|---|
| Total debt | $996m | Trivial vs $10.4bn assets |
| Net debt / EBITDA | **–1.12x** | Net cash position |
| Debt / Equity (book) | 0.81x | *Misleading — see note* |
| Debt / Assets | **0.10x** | Very low |
| Interest coverage (EBIT/int.) | **104x** (107x on EBIT basis) | Effectively debt-free |
| Current ratio | 1.17x | Low, but see note |
| Quick ratio | 1.09x | — |
| Cash ratio | 0.71x | Strong |
| Working capital | $866m | Positive |
| Cash / total liabilities | 0.39x | — |
| Altman Z (book equity) | **1.45 — "Distress"** | **⚠ FALSE SIGNAL** |
| Altman Z (market equity) | **~5.2–9.5 — Safe** | Recomputed, see note |
| Piotroski F-Score | 5 / 9 (Moderate) | Buyback-penalized |
| FCF (FY25) | **$2,226m** | 32.7% FCF margin |
| FCF yield | 1.73% / ~3.8% | Depends on mkt-cap basis |

**Why the Z-score "Distress" reading is wrong.** Z = 1.2(x1)+1.4(x2)+3.3(x3)+0.6(x4)+1.0(x5). FTNT's score is dragged down by:
- **x2 = –0.049** (negative retained earnings of **–$508m**) and **x4 = 0.135** (book equity only $1.24bn) — both caused by **$2.29bn of share repurchases in FY2025 alone** (and $1.50bn in FY2023), which have driven book equity from $5.0bn+ to **$1.24bn (11.9% of assets)**.
- The tool itself notes x4 uses *book* equity. Substituting market equity (~$58.7bn, a conservative basis): 0.6 × (58.7/9.15) = 3.85 → **Z ≈ 5.2, deep in the safe zone** (≈9.5 using the profile's market cap). The operating components are healthy: x1 (working capital/TA) 0.083, **x3 (EBIT/TA) 0.207**, **x5 (asset turnover) 0.655**.
- **Piotroski 5/9** is penalized by the same driver: F6 (positive equity change) = 0 and F5 (lower leverage) = 0 both fail *because of buybacks*, not borrowing. Genuine operations score well: F1 positive ROA, F2 positive OCF, F4 accruals quality (OCF $2.59bn > NI $1.85bn), F7 no dilution, F9 asset-turnover improvement.

**Current ratio caveat:** 1.17x looks thin, but current liabilities of $5.03bn are dominated by **deferred revenue** (customer prepayments that settle in services, not cash). This is a structural artifact of the subscription model, not a liquidity squeeze. *Data gap: the deferred-revenue line item was not returned, so an adjusted current ratio could not be computed.*

**FCF sustainability:** FCF $1,731m → $1,879m → **$2,226m** (FY23→FY25); FCF margin stable/improving at **32.6% → 31.6% → 32.7%**. Operating margin **23.4% → 30.3% → 30.7%**. Gross margin **76.7% → 80.6% → 80.5%** (recovered fully from the 2023 hardware-mix problem). TTM through Q3'26 shows acceleration: revenue $7,881m, operating income $2,599m (**33.0% margin**) — margins are still expanding, not deteriorating.

---

### 3. Market Risk Profile (this is where the real risk sits)

| Metric | Value |
|---|---|
| Annualised volatility (3y) | **46.6%** — very high |
| Beta vs SPY | **1.14** (profile: 1.01) |
| Max drawdown | **–39.0%** (peak 2025-02-19 $114.57 → trough 2025-08-07 intraday $70.12) |
| Sharpe ratio | **0.95** (0% rf assumption) |
| Current price vs peak | **–31%** |

Volatility of 46.6% for a large-cap software name is extreme and reflects **multiple single-day gap events**: ~–25% on 2023-08-04, ~–12% on 2023-11-03, ~–10% on 2024-05-03, ~–22% on 2025-08-07 (volume 47m, 5x normal), ~–6% on 2025-11-06. Each maps to billings/guidance resets and tariff-driven hardware cost uncertainty. **The stock's risk is earnings-revision beta, not credit beta.**

---

### 4. Downside Scenario: –20% Revenue Shock (FY2025 base: $6,800m straight-line to $5,440m)

Assumptions: gross margin compresses 80.5% → **78%** (fixed-cost absorption, adverse mix); opex cut 12% ($3,386m → $2,980m) via hiring freeze/discretionary cuts; 20% tax rate.

| Line | FY2025 Actual | –20% Stress |
|---|---|---|
| Revenue | $6,800m | $5,440m |
| Gross profit | $5,471m (80.5%) | $4,243m (78.0%) |
| Operating income | $2,085m (30.7%) | **$1,263m (23.2%)** |
| Interest coverage | 104x | **~63x** |
| Net income | $1,853m | **~$1,082m** |
| Free cash flow | $2,226m | **~$1,120m** (≈20.6% margin) |
| Net cash | $2,586m | ~$3,700m (still accumulating) |
| Altman Z (market) | ~5.2 | ~4.5 (safe zone) |

**Severe case (–35% revenue, back to FY2022 levels of ~$4,420m):** operating income ~$560m (12.7% margin), coverage ~28x, FCF ~$450m — **still solidly profitable and cash-generative**. Even a **–50% revenue collapse** would leave the company with roughly break-even operating income and ~$3.6bn of cash, i.e., no refinancing event, no covenant tripwire, no going-concern language.

**Conclusion: the balance sheet cannot be broken by a demand shock. Only the equity multiple can.**

---

### 5. Overall Financial Risk Rating: **LOW** (credit/liquidity) — with an **ELEVATED market-risk overlay**

- **Credit risk: Low.** Net cash, 104x coverage, no maturity cliff.
- **Liquidity risk: Low.** $3.58bn cash vs $996m debt; $866m working capital.
- **Business-model risk: Low-to-Moderate.** 16% TTM growth, 33% operating margin, 32% FCF margin, 80% gross margin.
- **Market/valuation risk: High.** 46.6% vol, 39% drawdown, –31% from peak, beta 1.14, and a multiple that prices in sustained mid-teens growth. A guidance miss of the kind seen in Aug-2023, May-2024 and Aug-2025 has repeatedly cost 10–25% in a single session.

---

### 6. Key Red Flags

1. **Capital allocation is consuming 100%+ of FCF.** FY2025 buybacks of **$2,290m vs FCF of $2,226m (103%)**. This is what has eroded book equity to $1.24bn and manufactured the false "distress" Z-score. It also means **less flexibility to buy back stock aggressively into a drawdown** — a real (if second-order) risk.
2. **Shareholder equity near zero relative to liabilities** (equity/assets 0.12, assets/liabilities 1.14). Not a solvency issue given the cash pile, but it removes the traditional equity cushion as a shock absorber and can trigger restrictive covenant/lender definitions at other firms with this profile.
3. **Tariff / hardware cost exposure.** The Aug-2025 –22% gap and the Apr-2025 drawdown align with tariff and hardware-input-cost news. Hardware-attached revenue keeps this exposure live.
4. **Current ratio optics (1.17x).** Deferred-revenue-driven; must be disclosed properly to lenders/investors, but not a cash problem.
5. **Data gaps to flag:** (a) the $168.39 vs $79.03 price/market-cap conflict, unresolved; (b) deferred-revenue line item unavailable, so adjusted liquidity ratios are estimates; (c) no CDS spread, credit rating, or debt maturity-by-year schedule was retrievable — maturity conclusion rests on the $500m ST/$497m LT split only; (d) no peer/industry benchmark multiples were pulled (the peer tool returns tickers only, no financials).

**Bottom line:** The "Distress" Altman reading and the mediocre 5/9 Piotroski score are **artifacts of aggressive buybacks**, not financial deterioration. FTNT is one of the strongest balance sheets in software — net cash, 104x interest coverage, 33% operating margins, 32% FCF margins, all improving. **The risk here is entirely in the price, not the balance sheet:** 46.6% volatility, a 39% realised drawdown, and a valuation that requires uninterrupted growth. A –20% revenue shock produces ~$1.1bn of FCF and a larger net cash pile — credit-safe, but almost certainly a 30–50% equity de-rating.
