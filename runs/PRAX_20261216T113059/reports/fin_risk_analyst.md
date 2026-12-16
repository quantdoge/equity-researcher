# Fin Risk Analyst

- Symbol: PRAX
- Elapsed: 105.3s

---
## PRAX — Praxis Precision Medicines, Inc.
### Financial Risk Assessment | Data as of 15-Dec-2026 (financials to 30-Sep-2026)

**Critical framing note:** PRAX is a **pre-revenue, clinical-stage CNS biotech** (revenue TTM = $0; 168 employees). Standard leverage/coverage/covenant analysis is largely inoperative — there is no debt, no EBITDA, and no interest expense. The binding risks are **cash-burn runway, dilution, and binary clinical/regulatory outcomes**, not solvency. I have re-pointed the framework accordingly and flagged where conventional metrics are non-meaningful.

---

## 1. Credit Risk Assessment — **Investment Grade** (balance-sheet basis; unrated)

| Item | Value | Read |
|---|---|---|
| Total debt (30-Sep-26) | **$0.73M** | Effectively debt-free |
| Debt/equity, Debt/assets | 0.00, 0.00 | Nil |
| Interest expense | **$0** | Coverage **N/A** (no debt service) |
| Net debt | **~–$1.31B** (net cash) | Strong |
| Total liabilities | $52.5M | Trivial vs $1,312M assets |
| Covenants / refinancing cliff | **None** | No revolver, no converts, no maturities |
| Altman Z-Score (FY25) | 6.75 "Safe" | **Low information content** — see caveat |

**Altman caveat:** Z = x1 0.59, x2 **–1.22**, x3 **–0.32**, x4 14.69, x5 **0.00**. The score is driven *entirely* by the equity/assets term; negative working-capital-adjusted earnings and zero asset turnover are masked. Z-score cannot price a single binary FDA event — do not use it as the risk summary here.

**Note:** PRAX is **unrated** with no public bonds/CDS. No external credit signal available — flagged as a data gap.

---

## 2. Key Financial Risk Metrics

| Metric | FY2023 | FY2024 | FY2025 | TTM / Latest |
|---|---|---|---|---|
| Revenue | $2.4M | $8.6M | $0 | **$0** |
| Operating income | –$126.4M | –$200.2M | –$326.2M | **–$406.7M** |
| Net income | –$123.3M | –$182.8M | –$303.3M | **–$359.4M** |
| Free cash flow | –$111.2M | –$131.8M | –$249.1M | **–$323.8M** |
| FCF yield (mkt cap $10.86B) | — | — | –2.85% | **–2.98%** |
| Liquidity (cash + investments) | $81.3M | $392.6M | $599.3M | **~$1.31B (est.)** |
| Current ratio | 5.39x | 10.77x | 10.22x | **14.5x** |
| Diluted shares (wtd) | 6.59M | 17.91M | 22.50M | **29.18M** |
| Piotroski F-Score | — | — | **4 / 9 (Weak)** | — |

**F-Score decomposition — all zeros are structural, not deteriorating:** 0 on positive ROA, 0 on positive operating CF, **0 on no-dilution**, 0 on gross-margin and asset-turnover improvement. 1 pt each on ROA improvement, accruals quality, lower leverage, positive equity change. A 4/9 is *normal* for a clinical biotech; it is not a distress signal but does confirm the funding model is equity-dependent.

**Cash-runway (the metric that matters):**
- TTM FCF burn **$323.8M**; quarterly OCF: –$52.3M (Q1'25) → –$54.8M → –$64.7M → –$77.3M → –$86.1M → –$77.9M → **–$82.5M (Q3'26)**.
- Burn escalated **+89% in FY2025** (131.8→249.1) and **+30% TTM**. This is the single most important negative trend.
- Runway: **$1,309M / $323.8M ≈ 4.0 years**; allowing 20–25% burn growth, **~3.2–3.4 years** → funded into **2029–2030**. No forced raise in FY2027.

> **⚠️ Material data correction — the feed understates liquidity by ~$560M.** The `cash_and_short_term_investments` field ($745.3M) captures only the *current* portion. Non-current assets of $549.3M at 30-Sep-26 consist almost entirely of long-term marketable securities (PPE only $2.6M, goodwill $0). Total cash + investments ≈ **$745.3M + $546.7M = ~$1,309M**. Cross-check: the same derivation gives **$1,375M at 30-Jun-26**, consistent with the company's disclosed "~$1.4 billion in cash, cash equivalents and investments" as of that date. I could not open the IR release to confirm the 30-Sep figure (HTTP 403) — **treat ~$1.31B as a derived estimate (±3%)**, not an as-reported number.

---

## 3. Market Risk Profile

| Metric | Value | Comment |
|---|---|---|
| Annualised volatility (3y daily) | **147.6%** | ~**9.3%/day**, ~**42.6%/month** 1σ |
| Beta vs SPY (756d daily) | **0.95** | Profile's 5-yr beta: **2.73** |
| Max drawdown (3y) | **–68.6%** | Peak $91.83 (14-Feb-25) → ~$28.5 (9-Apr-25) |
| 2026 peak-to-trough | **–40.5%** | $401.71 (2-Dec-26) → $239.02 (14-Oct-26) |
| Sharpe (rf = 0) | 0.993 | High, but entirely path-dependent |
| Price path | $20.90 (Jan-24) → **$388.65** | **+1,759%**; 52-wk +32% |

**Beta divergence is diagnostic, not contradictory.** Low *market* beta (0.95) alongside 147.6% total volatility means almost all risk is **idiosyncratic** — diversification provides essentially no protection. The 2.73 figure is a longer/coarser-window estimate and reflects episodic event beta.

**Observed single-session gaps (24 months):** –40.6% (28-Feb-25), **+183.6%** (16-Oct-25), +30.6% (5-Dec-25), –23.0% (2-Jun-26), +15.9% (6-Aug-26), +19.9% (9-Nov-26). This is a pure event-driven security; a ±20% day is routine, not tail.

**Macro backdrop (16-Dec-26):** 2Y 4.68%, 10Y 4.97%, 30Y **5.34%**; 2Y-10Y **+29bp, not inverted**. The long end at 5.34% is a mild valuation headwind for long-duration, cash-flow-deferred equities — directly relevant to a 2029+ breakeven story.

---

## 4. Downside Scenario Analysis

A "revenue –20%" test is **non-operative** (base = $0). I have substituted the three scenarios that actually bind.

| Scenario | Trigger | Financial Impact | Runway | Equity Impact |
|---|---|---|---|---|
| **A. Base** — approval & launch (PDUFA **29-Jan-2027**) | Commercial build-out | Burn → **$450–550M/yr** | **2.4–2.9 yrs** | Requires 2027–28 raise; **~10–20% dilution** |
| **B. Opex +20%** (slippage, trial expansion) | Cost shock, revenue-neutral | Burn $389M | **3.4 yrs** | Modest; balance sheet still funds to ~2029 |
| **C. CRL / rejection** (the true –20%+ analogue) | Binary regulatory failure | Burn falls (trial wind-down) but **EV de-rates** | **>5 yrs** | Historical analogue **–41% one-day**, **–69% peak-to-trough**; at 2σ monthly = **±84%** |

**Key asymmetry:** Even in the worst case the company **does not breach, default, or face a refinancing wall** — net cash of ~$1.3B with $52.5M of liabilities means *liquidity* survives a severe outcome. The loss falls on **equity holders**, not creditors. At 147% vol, a 50–70% permanent impairment is well inside observed history.

**Valuation context:** EV ≈ **$9.55B** (mkt cap $10.86B – net cash $1.31B). EV/TTM burn = **29.5x**; cash = only **12.0%** of market cap. Effectively none of the market capitalization is backed by current cash flows — **100% of the equity value is pipeline/approval optionality.**

---

## 5. Overall Financial Risk Rating: **HIGH**

**Split verdict — and the split is the finding:**
- **Solvency / liquidity risk: LOW.** Debt-free, 14.5x current ratio, ~$1.3B net cash, >4-year runway, no covenants, no maturities.
- **Market / equity risk: CRITICAL.** 147.6% vol, –68.6% realized drawdown, ~$9.5B EV against –$324M FCF, binary PDUFA in ~6 weeks.
- **Blended: HIGH.** Balance-sheet strength does *not* translate into low shareholder risk here.

---

## 6. Key Red Flags

1. **Binary regulatory cliff — 29-Jan-2027 PDUFA** (ulixacaltamide/essential tremor). A single-asset, single-date outcome risk roughly six weeks from the valuation date.
2. **Volatility of 147.6% annualized** with six >15% single-day moves in 24 months; –68.6% max drawdown already realized in 2025.
3. **Accelerating cash burn:** –$131.8M → –$249.1M → –$323.8M TTM (+30% TTM) with **zero revenue**. OpEx TTM **–$406.7M**.
4. **Severe dilution history:** diluted shares **6.59M → 17.91M → 22.50M → 29.18M** (+25.7% in FY2025, **4.4x since FY2023**). Piotroski deducts for this explicitly.
5. **Valuation unanchored:** EV/burn 29.5x; FCF yield –2.98%; cash is only 12% of market cap.
6. **Long-end rates at 5.34%** raise the discount-rate sensitivity of a 2029+ breakeven.
7. **Data-quality flags:** (a) feed cash line understates liquidity by ~$560M (corrected above); (b) gross profit is reported negative because **R&D appears misclassified into cost_of_revenue** (FY2025 COGS $0.14M vs Q4'25 alone $77.5M — internally inconsistent); (c) SBC reported as $0 in Q1'26 and Q4'25, which is implausible given $33.9M FY2025 SBC; (d) Q1'25 quarterly cash flow absent.

**Green flags:** no debt, no covenants, no refinancing cliff, net cash ~$1.3B, ~4-year runway, sharp recent reduction in ATM usage (shares +1% Q1→Q3'26).

**Data gaps:** no credit rating or CDS (unrated, no public debt); company IR release returned HTTP 403 so the 30-Sep-26 cash total is derived, not as-reported; **peer multiples omitted** — the sector screen returned only mega-cap pharma (LLY, JNJ, ABBV, MRK, UNH, NVS, AZN, AMGN), which are not valid comparables for a pre-revenue clinical-stage biotech.
