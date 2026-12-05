# Fin Risk Analyst

- Symbol: CBRS
- Elapsed: 110.3s

---
I have sufficient data. Two important reconciliations before the report: the FY2025 annual figures are **pre-IPO** and now materially stale — the May 2026 IPO transformed the balance sheet (equity from **–$579M to +$9,159M**, cash to **$7.36B**). I've rebuilt the analysis on the latest Q3'26 run-rate.

---

# CBRS — Cerebras Systems Inc. | Financial Risk Assessment

**Sector:** Technology / Semiconductors · **Price:** $105.36 · **Market cap:** $23.87B · **IPO:** 14-May-2026 · **Employees:** 708

---

## 1. Credit Risk Assessment

**Rating: Sub-Investment Grade (unrated) — but liquidity-supported; near-term default risk LOW**

The headline credit picture is bifurcated and the standard screens are misleading. CBRS is a **cash-burning, deeply loss-making AI hardware company with severe revenue concentration**, yet it carries **$5.9B of net cash** and essentially **no refinancing risk**. Default risk over the next 24 months is low; *solvency* risk beyond that is real and entirely dependent on capital-market access and burn discipline.

**Why the standard screens mislead:** The FY2025 annual data (period end 31-Dec-2025) is pre-IPO. Altman Z of **0.327 ("Distress")** is driven almost entirely by negative book equity (x2 = –0.389, x4 = –0.199), an artifact of pre-IPO mezzanine/preferred financing classified within liabilities. Post-IPO, equity is **+$9.16B**.

**Recomputed Altman Z on Q3'26 balance sheet (my calculation):**
| Component | Value |
|---|---|
| X1 (WC/TA) | 0.602 |
| X2 (RE/TA) | –0.128 |
| X3 (EBIT/TA) | –0.063 |
| X4 (Book equity/TL) | 3.296 |
| X5 (Rev/TA) | 0.063 |
| **Z-Score** | **≈ 2.38 → Grey Zone** |

So: **0.33 (Distress, pre-IPO) → ~2.4 (Grey Zone, post-IPO)**. The improvement is purely balance-sheet, not operational — X3 remains negative and is the true signal.

**Interest coverage: N/A / negative.** TTM EBIT is **–$750M** against ~$50M annualised interest — coverage is negative, i.e. **interest is serviced from the cash pile, not from operations**. Q3'26 interest expense was $18.6M (~$74M annualised). Note a data inconsistency: Q1'26 interest $18.9M, Q2'26 $0, Q3'26 $18.6M — the zero is almost certainly a reporting gap.

**Leverage:** Total debt $1.45B (ST $706.5M, LT $122.6M; the ~$620M residual is likely lease obligations). Debt/equity **0.16**, debt/assets **0.12**. Net debt/EBITDA is **not meaningful** (EBITDA negative). This is a **net-cash company** — leverage is not the risk; cash consumption is.

---

## 2. Key Financial Risk Metrics

| Metric | FY2025 (pre-IPO) | Q3'26 / TTM (current) | Assessment |
|---|---|---|---|
| Revenue (TTM) | $510.0M | **$755.7M** | Strong growth (~+48% y/y) |
| Gross margin | 39.0% | **29.7%** (Q3'26: 20.0%) | ⚠️ **Severe compression** |
| Operating income (TTM) | –$145.3M | **–$750.0M** | ⚠️ Losses widening sharply |
| Net income (TTM) | +$237.8M* | **–$651.3M** | *FY25 flattered by non-operating gains |
| EBITDA (TTM) | +$279.3M* | **–$590.1M** | *Inconsistent with EBIT; see gaps |
| Total debt | $261.8M | $1,450.2M | Rising but modest |
| Cash & ST investments | $1,108.2M | **$7,360.8M** | IPO-funded |
| Net cash | $846.4M | **$5,910.6M** | Strong |
| Debt/Equity | –0.45 (neg. equity) | **0.16** | ✅ De-risked by IPO |
| Debt/Assets | 0.11 | 0.12 | ✅ Low |
| Interest coverage | N/A (0 interest) | **Negative** | ⚠️ Not self-funding |
| Current ratio | 2.15 | **5.27** | ✅ Excellent |
| Quick ratio | 2.06 | **5.19** | ✅ Excellent |
| Cash ratio | 1.54 | **4.38** | ✅ Excellent |
| Working capital | $824.1M | $7,185.0M | ✅ |
| Altman Z | 0.327 (Distress) | **≈2.38 (Grey)** | Balance-sheet fix only |
| Piotroski F | **5/9** (Moderate) | **≈3/9** (my est.) | ⚠️ Deteriorating |
| FCF | –$392.8M | **≈–$1.6B TTM** (Q3'26 alone: –$838.6M) | ⚠️ **Burn accelerating** |
| FCF yield | –1.73% | **≈–6.7%** (my est.) | ⚠️ Deeply negative |
| Capex (quarterly) | — | Q1 $132M → Q2 $417M → Q3 **$497M** | ⚠️ Explosive |

**Piotroski detail (FY2025, tool):** Fails on negative operating cash flow (F2=0), accruals quality (F4=0 — net income positive but OCF negative), gross margin trend (F8=0), asset turnover (F9=0). Passes on ROA improvement, lower leverage, positive equity change, no dilution. **F=5/9 understates current weakness** — on TTM data I estimate **~3/9** (ROA negative, OCF negative, ROA deteriorating, dilution from IPO/SBC, GM deteriorating, turnover deteriorating; only accruals quality and leverage improve).

---

## 3. Market Risk Profile

| Metric | Value | Comment |
|---|---|---|
| Annualised volatility | **119.2%** | Extreme — ~6x market |
| Beta vs SPY | **3.14** | Highly amplified drawdown exposure |
| Max drawdown | **–73.7%** | From $386.34 IPO high to $105.36 |
| Sharpe ratio | **–1.03** | Negative risk-adjusted return |
| Sortino ratio | Not available | Data gap |

**Price action:** IPO'd 14-May-2026 with a $350 open, spiked to $386.34, closed day one at $311.07. It has since fallen to **$105.36 — down 66% from the first-day close and 73% from the peak.** The decline is fundamentally driven, not noise: Q2'26 results (filed 12-Aug) showed gross margin collapsing to **14.2%** and a **–$450.5M** net loss; Q3'26 (12-Nov) showed continued losses and a **–$838.6M** FCF quarter.

**Caveat:** volatility, beta and Sharpe are computed on roughly **5.5 months of post-IPO history**. Beta of 3.14 is statistically fragile — it reflects a single high-beta, news-driven IPO window, not a through-cycle relationship. Treat as directional only. Sortino unavailable.

---

## 4. Downside Scenario Analysis — Revenue –20%

**Base (TTM to Q3'26):** Revenue $755.7M · GM 29.7% · SG&A $400.7M · implied R&D ~$573.4M · total opex ~$974.1M · operating loss –$750.0M.

**Scenario:** Revenue falls 20% to **$604.6M** (entirely plausible — see concentration below). Opex held roughly fixed (R&D is largely committed headcount and tape-out costs).

| Line | Base | –20% Revenue | Δ |
|---|---|---|---|
| Revenue | $755.7M | $604.6M | –$151.1M |
| Gross profit @ 29.7% | $224.1M | $179.6M | –$44.5M |
| Opex (fixed) | $974.1M | $974.1M | — |
| **Operating income** | **–$750.0M** | **–$794.5M** | **–$44.5M** |
| GM compression to 20% (alt.) | — | GP $120.9M → op. loss **–$853.2M** | –$103.2M |

**Cash runway under stress** (cash $7.36B, debt $1.45B):

| Capex assumption | Annual FCF burn | Runway |
|---|---|---|
| Capex held at Q3'26 run-rate ($1.99B/yr) | ≈–$3.36B | **~2.2 years** |
| Capex cut 40% ($1.19B/yr) | ≈–$2.79B | **~2.6 years** |
| Capex cut 60% ($0.80B/yr) | ≈–$2.16B | **~3.4 years** |
| 9-month 2026 average burn ($478M/qtr) | ≈–$1.91B | **~3.8 years** |

**Conclusion:** A 20% revenue decline is **survivable for roughly 2–3.5 years without new capital**, and management has a clear lever — capex is discretionary and is the single largest cash drain ($497M in Q3'26 alone, PP&E up from $926M to $2.08B in nine months). **The company does not face a near-term liquidity crisis.** However, the burn is *accelerating* (FCF –$120M → –$477M → –$839M across Q1→Q3'26), so the runway is shortening faster than the cash balance suggests. A 20% revenue decline combined with continued capex escalation would force a dilutive raise within ~24 months.

**Key asymmetry:** there is **no debt covenant or refinancing cliff** to trigger default. The risk transmits through **equity dilution**, not insolvency.

---

## 5. Overall Financial Risk Rating

# **HIGH**

**Rationale:** Balance-sheet liquidity is genuinely strong (5.3x current ratio, $5.9B net cash, no maturities), which caps *credit* risk at moderate. But the **operating and market risk profile is severe**: gross margin has collapsed from 44.6% to 20.0% in two quarters, TTM operating losses of –$750M and widening, FCF burn of ~$1.6B TTM and accelerating, 86% revenue concentration in two related-party counterparties, 119% volatility, beta 3.14, and a –74% drawdown. The company is **not self-funding and will not be for years**. The FY2025 "profitability" and pre-IPO Altman distress reading are both artifacts that obscure the true picture in opposite directions.

**Credit Risk: Sub-Investment Grade (liquidity-supported) · Liquidity Risk: Low · Market Risk: Very High · FCF Sustainability: Critical**

---

## 6. Key Red Flags

1. **🔴 Extreme customer concentration — the dominant risk.** **86% of 2025 revenue came from two customers, G42 and MBZUAI — both Abu Dhabi entities and related parties to each other.** The largest customer was 47% of 2025 revenue and **49% in 2026**. Any single-customer decision (geopolitical, export-control, or budget) removes roughly half of revenue overnight. A –20% scenario is not a stress test here — it is a base case.
2. **🔴 Gross margin collapse.** 44.6% (Q1'26) → 14.2% (Q2'26) → 20.0% (Q3'26), versus 39.0% for FY2025. Revenue is growing while unit economics deteriorate — the classic signature of buying growth. This is the most alarming operational datapoint in the file.
3. **🔴 Accelerating cash burn.** FCF: –$120M → –$477M → –$839M (Q1→Q3'26). Capex tripled in two quarters to $497M/qtr. Runway compresses with every passing quarter.
4. **🟠 Earnings quality.** FY2025 reported **net income of +$237.8M** against **operating income of –$145.3M** — the profit is entirely non-operating. The reported "EBIT" of +$244.9M and "EBITDA" of +$279.3M are irreconcilable with operating income of –$145.3M. **Do not use FY2025 net income or EBITDA as a proxy for earning power.**
5. **🟠 Heavy stock-based compensation / dilution.** SBC was **$377.0M in Q2'26 alone** and $155.1M in Q3'26, against a ~$24B market cap. Share count rose from 215.2M to 238.9M. Piotroski's "no dilution" test fails on a forward basis.
6. **🟠 Market risk is extreme.** Beta 3.14 and 119% annualised vol mean a 10% S&P drawdown plausibly translates to a 30%+ CBRS decline. The stock has already fallen 74% from its IPO peak.
7. **🟡 Rising debt.** Total debt up from $262M to $1.45B, with $706.5M short-term. Immaterial against $7.36B cash, but the direction is wrong for a company with negative interest coverage.
8. **🟡 Share repurchase of $416.7M in Q2'26** by a company burning $839M/quarter is capital misallocation or, more likely, net-settlement withholding on RSU vesting — worth clarifying.

---

## 7. Data Gaps & Caveats (explicitly flagged)

- **Stale annual data:** All tool-computed ratios (leverage, liquidity, Altman, Piotroski, FCF yield) use **FY2025 (pre-IPO)**. I rebuilt the analysis on Q3'26 quarterlies; my recomputed Altman (~2.38) and FCF yield (~–6.7%) are **my own calculations, not tool output**.
- **Price history truncated at 30-Jun-2026** while financials run to Q3'26. The profile price ($105.36) and market cap ($23.87B) are current; the OHLCV series ends at $221.00. The –73.7% max drawdown is consistent with a peak-to-current decline and I've treated it as valid, but the series I retrieved does not itself contain the final leg down.
- **Short trading history:** ~5.5 months post-IPO. Volatility, beta and Sharpe are statistically unreliable and not through-cycle.
- **Interest expense inconsistency:** $18.9M (Q1'26), $0 (Q2'26), $18.6M (Q3'26). Coverage ratios are therefore approximate.
- **EBIT/EBITDA fields inconsistent** with operating income in both FY2025 and Q3'26 (D&A reported as $0 in Q3'26 despite $2.08B PP&E). I used operating income as the reliable measure.
- **Sortino ratio: unavailable.**
- **No credit rating or CDS spread available** — CBRS is unrated and has no traded CDS.
- **Peer comparison not meaningful:** the sector screen returns mega-caps (NVDA $3.35T, AVGO $1.51T, MU $825B) that share neither CBRS's scale nor its risk profile. No valid comparable set was obtainable, so no peer-relative multiples are presented.
- **Liability composition unverified:** the FY2025 $2.90B of liabilities against only $261.8M of debt implies ~$2.64B of non-debt obligations (likely pre-IPO preferred/mezzanine, deferred revenue, customer prepayments). I inferred this from the post-IPO equity swing rather than confirming it from the filing.
