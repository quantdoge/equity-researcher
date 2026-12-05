# Fin Risk Analyst

- Symbol: ULTA
- Elapsed: 59.2s

---
# ULTA BEAUTY, INC. (ULTA) — Financial Risk Assessment

**Data basis:** FY2025 10-K period ended 2026-01-31 (filed 2026-03-26); price series through 2026-04-01. Latest close in series: **$536.61**.

---

## 1. Credit Risk Assessment — **INVESTMENT GRADE (quality), but formally UNRATED**

ULTA is a **fundamentally under-levered balance sheet wearing a leveraged-looking coat.** The reported $2.18B of "total debt" is predominantly operating lease liabilities — interest expense for the full year was only **$1.787M** on $1.53B of EBIT. There is no funded-debt refinancing cliff:

- **$1.0B secured revolving credit facility, maturing March 2029** (upsized from $800M), with substantially all assets pledged as collateral — the only meaningful committed backstop, and it is secured, not unsecured.
- **No bond indentures, no term loans, no near-term maturities.** The $369M "short-term debt" line is lease/current maturities, not a maturity wall.
- **Audited ratings status: no S&P, Moody's or Fitch rating is published for ULTA.** It is not "investment grade" in the formal ratings sense. Assessment below is analyst-derived from balance-sheet fundamentals. *Flagging this as a data gap — no CDS spreads exist and no agency rating is available.*

**Verdict:** Balance-sheet credit quality is consistent with a solid investment-grade profile (sub-1x net leverage, enormous coverage). The absence of a rating is a financing-flexibility consideration, not a solvency warning.

---

## 2. Key Financial Risk Metrics

| Metric | FY2025 | FY2024 | FY2023 | Read |
|---|---|---|---|---|
| Revenue ($M) | 12,392.8 | 11,295.7 | 11,207.3 | +9.7% YoY |
| Gross margin | 39.10% | 38.84% | 39.09% | Stable |
| SG&A ($M) | 3,296.4 | 2,808.6 | 2,694.6 | **+17.3% vs rev +9.7%** |
| **Operating margin** | **12.50%** | **13.98%** | **15.05%** | **−370bps in 3 yrs** |
| Net income ($M) | 1,153.5 | 1,201.1 | 1,291.0 | **Declining** |
| EBITDA ($M) | 1,833.8 | 1,847.1 | 1,939.5 | Flat-to-down |

**Leverage / Coverage**
| Metric | Value | Assessment |
|---|---|---|
| Net debt / EBITDA | **0.92x** | Very low — investment grade |
| Debt / equity | 0.78x | Low (mostly leases) |
| Debt / assets | 0.31x | Low |
| Interest coverage (EBIT/int.) | **866.7x** | Nominally off the chart |
| Equity / assets | 0.40x | Adequate for retail |

**Liquidity**
| Metric | Value | Assessment |
|---|---|---|
| Current ratio | **1.41x** | Adequate |
| Quick ratio | **0.43x** | Thin — inventory-dependent |
| Cash ratio | 0.22x | Modest |
| Cash & equivalents | $494.2M | Down from $766.6M (FY23) |
| Working capital | $919.8M | Positive |
| Committed revolver | $1.0B, matures Mar-2029 | **Total liquidity ≈ $1.49B** |

**Distress / Strength Scores**
| Score | Value | Zone |
|---|---|---|
| Altman Z-Score | **3.399** | **Safe** (>2.99) |
| Piotroski F-Score | **6 / 9** | Moderate |

F-Score detail: fails **F3 (ROA improvement)**, **F5 (lower leverage)**, **F9 (asset-turnover improvement)** — all three are *deterioration* signals, which is consistent with the margin trend. Passes accruals quality (OCF $1,503M > NI $1,153M), no dilution (diluted shares 47.40M → 44.99M, −5.1%), and gross-margin improvement.

---

## 3. Market Risk Profile — **Elevated for a low-beta name**

| Metric | Value |
|---|---|
| Annualised volatility (756d) | **36.48%** |
| Beta vs SPY (computed) | **0.736** |
| Beta (profile field) | 0.827 |
| Max drawdown (tool, 756d) | **−36.23%** |
| Sharpe ratio (rf = 0%) | **0.988** |
| Sortino ratio | *Not provided — data gap* |

**Two critical observations the summary stats obscure:**

1. **The beta understates the risk.** Beta of 0.74–0.83 implies ULTA is defensive, but **36.5% realized vol is near 2.5x the market's**. This is idiosyncratic, single-name risk — diversification provides little protection.

2. **Max drawdown is understated.** The tool's −36.23% does not reconcile with the price series: ULTA closed at **$567.18 (2024-03-13)** and bottomed at **$314.47 (2025-03-13)** — a **−44.6% peak-to-trough**. Separately, it fell **−27.9%** from $706.82 (2026-02-17) to $510.09 (2026-03-30) in six weeks. I would underwrite a **45% drawdown** as the realistic tail, not 36%.

**Earnings gap risk is the dominant exposure.** Realized single-day moves on report dates:

| Date | Move | Driver |
|---|---|---|
| 2024-12-06 | **+13.0%** | Q3 beat |
| 2025-05-30 | **+11.8%** | Q1 beat/guide up |
| 2025-08-29 | −7.1% | Q2 mixed |
| **2026-03-13** | **−14.2%** | Q4 FY25: EPS $8.01 vs $8.03 est; **FY26 guidance disappointed** |

A −14.2% move against 2.30% daily vol is a **~6 sigma event** — normal VaR modeling is useless here. Average absolute earnings-day move is ~10%. **1-day 99% VaR from vol alone = 5.35%; the realized gap risk is roughly 3x that.**

---

## 4. Downside Scenario Analysis — Revenue −20% ($12,393M → $9,914M)

Base cost structure: COGS 60.9% | SG&A 26.6% (largely fixed: rent, store labor, corporate) | D&A 2.4% | Effective tax 25.4%.

| | **Base** | **Scenario A: Moderate** | **Scenario B: Severe** | **Scenario C: Tail** |
|---|---|---|---|---|
| Revenue | 12,392.8 | 9,914.2 | 9,914.2 | 9,914.2 |
| Gross margin | 39.1% | 37.1% (−200bps) | 36.0% | 35.0% |
| Gross profit | 4,845.2 | 3,678.2 | 3,569.1 | 3,470.0 |
| SG&A | 3,296.4 | 3,032.7 (−8%) | 3,164.5 (−4%) | 3,296.4 (flat) |
| D&A (+impairment) | 300.8 | 300.8 | 400.8 | 450.0 |
| **Operating income** | **1,548.8** | **344.7** | **3.8** | **(276.4)** |
| **Operating margin** | 12.50% | **3.48%** | **0.04%** | **(2.79%)** |
| Δ vs base | — | **−78%** | −100% | Loss |
| Net income (est.) | 1,153.5 | ~255.8 | ~2.8 | ~(230) |
| **Implied Altman Z** | 3.40 | **~2.55 (grey)** | ~2.2 (grey) | ~1.9 (grey) |

**FCF under stress — the decisive finding:**

| | Base | Scenario A | Scenario C |
|---|---|---|---|
| Operating cash flow | 1,502.8 | ~594 + WC release | ~580 (inventory liquidation) |
| Capex (cut to maintenance) | (434.8) | (250.0) | (200.0) |
| **Free cash flow** | **1,067.9** | **~350–450** | **~+380** |

**ULTA remains FCF-positive even at a −20% revenue shock**, because a retailer converts inventory to cash precisely when sales fall. Total liquidity of ~$1.49B (cash $494M + $1.0B undrawn revolver to 2029) against a **zero funded-debt maturity schedule** means there is **no covenant-breach or refinancing path to distress** in this scenario.

**The actual casualties are equity-level, not solvency-level:**
- Buyback of $915M (86% of FCF, no dividend) would be **suspended immediately** — this is the shock absorber, and it is fully discretionary.
- Margin recovery baked into FY2026 consensus would be invalidated → **EPS down ~75–80%**, which at any maintained multiple implies a share price well below the 45% drawdown already observed.
- ~$1.8B of operating lease obligations become a *fixed cost* problem, not a *default* problem — lease renegotiation/store closure is the lever, but it carries restructuring charges.

**Critical caveat on coverage metrics:** The 866x interest coverage is **not economically meaningful**. It excludes ~$1.8B of lease obligations whose cost flows through rent expense inside COGS/SG&A. Estimating ~$400M annual rent, true fixed-charge coverage is closer to **EBITDA/(interest + rent) ≈ 4.6x** — solid, but three orders of magnitude below the headline. *Rent expense is not in the returned data; this is an estimate and should be verified against the 10-K lease note.*

---

## 5. Overall Financial Risk Rating

| Dimension | Rating |
|---|---|
| **Solvency / Credit** | **LOW** |
| **Liquidity** | **LOW** |
| **FCF sustainability** | **LOW** |
| **Earnings quality / margin trajectory** | **MODERATE–HIGH** |
| **Market / gap risk** | **MODERATE–HIGH** |
| **COMPOSITE** | **MODERATE** (entirely earnings- and market-driven; balance sheet is not the risk) |

**FCF sustainability:** FY25 FCF $1,068M = **8.6% margin**, **3.5% yield** on the $30.3B cap used by the tool (4.7% on the $22.9B implied by the April-1 close of $536.61). Trajectory is noisy but not deteriorating: $1,170M → $1,041M → $964M → $1,068M. Capex is a modest 3.5% of revenue. Cash conversion is high quality (OCF/NI = 1.30x).

---

## 6. Key Red Flags

1. **Three consecutive years of operating-margin erosion: 16.2% → 15.1% → 14.0% → 12.5% (−370bps).** Revenue is growing and profit is shrinking. This is textbook negative operating leverage and the single most important risk in the file.
2. **SG&A +17.3% vs revenue +9.7%** — and goodwill/intangible assets jumped from **$11M to $430M**, confirming an acquisition (Space NK) is absorbing both P&L and balance sheet. Integration execution risk is new and unproven.
3. **Piotroski fails all three deterioration tests** (ROA, leverage, asset turnover). Scores of 6/9 with that composition is weaker than the number suggests.
4. **FY2026 guidance disappointment drove a −14.2% single-day gap (Mar 13, 2026)**; stock is down 24% from its February high. Guidance credibility is impaired.
5. **Cash declined from $766.6M to $494.2M** while buybacks ran $915M–$1,027M — in FY2024 the buyback ($1,027M) *exceeded* FCF ($964M). Capital returns have been part-funded by balance-sheet drawdown.
6. **Quick ratio 0.43x** — near-term obligations depend on inventory turning. Fine in normal conditions; a markdown cycle compresses the recovery rate on that $2.18B of inventory.
7. **Revolver is secured by substantially all assets** — in a genuine stress event, unsecured claim capacity is limited. Not a current concern, but it ranks any future unsecured issuance behind the facility.
8. **Inventory +10.8% YoY** ($1,968M → $2,181M) vs revenue +9.7% — roughly in line, but a $351.8M working-capital outflow signals inventory is absorbing cash.

## 7. Explicit Data Gaps
- **No published credit rating or CDS spread** — credit assessment is fundamentally derived.
- **Sortino ratio not available.**
- **Rent expense / lease-cost breakdown not in returned data** — fixed-charge coverage is my estimate, not a sourced figure.
- **Interest expense reported as 0** in FY2022–FY2024, making the coverage ratio non-comparable across years.
- **Balance sheet internally inconsistent:** total_debt $2,182M vs long_term_debt $0 — the lease/funded-debt split must be confirmed from the 10-K lease note.
- **Market-cap inconsistency:** profile snapshot implies 42.75M shares at $673.89 (≈$28.8B), while the price series ends at $536.61 (≈$22.9B). FCF yield ranges from 3.5% to 4.7% depending on which is used. No peer multiples were gathered within budget.

---

**Bottom line for the investment memo:** ULTA cannot be killed by its balance sheet — 0.92x net leverage, ~$1.5B of liquidity, no funded-debt maturities until 2029, and FCF that stays positive through a 20% revenue decline. **The risk here is a profitability de-rating, not a credit event.** Underwrite the equity for 45% drawdowns and ±10% earnings-day gaps, and treat the 3-year, 370bps margin slide plus FY2026 guidance credibility as the variables that actually matter.
