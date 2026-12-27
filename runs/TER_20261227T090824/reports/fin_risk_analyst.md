# Fin Risk Analyst

- Symbol: TER
- Elapsed: 39.6s

---
## TERADYNE, INC. (NASDAQ: TER) — Financial Risk Assessment
**As of: December 27, 2026** | Price $220.35 | Market cap $34.40B | Sector: Technology / Semiconductors (ATE)

⚠️ **Material data caveat up front:** the fundamental data feeds return **FY2025 (period end 12/31/2025)** as the latest annual period — roughly 12 months stale relative to today. Peer comps (AMAT, KLAC) return FY2026 periods, so cross-sectional leverage comparisons are not contemporaneous. Company-reported **Q3'26** results (Oct 27, 2026) are used below to correct where possible. All ratio tools (Z-score, F-score, coverage, liquidity) are computed on stale FY2025 data.

---

## 1. Credit Risk Assessment

**Rating: INVESTMENT GRADE (strong BBB-type profile)** — inferred, not agency-confirmed

- Leverage is effectively nil: total debt $347M vs EBITDA $772M = **0.45x gross**, **net debt/EBITDA 0.03x** (net debt $25.1M).
- Interest coverage **94.9x**; interest expense only $6.8M on $347M debt (avg ~2% — legacy convert/low-coupon legacy).
- Price is not the issue: equity/assets 0.67, assets/liabilities 3.03.
- TER's credit agreement carries a **ratings-based pricing grid referencing BBB-/Baa3** thresholds and a **max consolidated leverage covenant of 3.50:1.00** (4.00x temporarily post large acquisitions). Actual leverage of ~0.03x net implies **near-total covenant headroom** (>100x cushion).
- **Refinancing cliff: essentially absent.** The prior credit agreement (expiring Dec 10, 2026) was replaced by a new **$1.0B revolving facility**. FY2025 shows $200M short-term debt (revolver draw) + $64M long-term. A $200M maturity against a $1B facility and $3.2B revenue base is not a solvency event.

**Verdict:** credit risk is negligible; this is a balance-sheet-fortress company. Distress analysis is not the binding constraint here — *cyclicality and capital allocation* are.

---

## 2. Key Financial Risk Metrics Table

| Metric | TER (FY2025) | AMAT (FY26) | KLAC (FY26) | Read |
|---|---|---|---|---|
| Debt / Equity | **0.12x** | 0.28x | 0.97x | Best-in-class |
| Net Debt / EBITDA | **0.03x** | -0.16x (net cash) | 0.21x | Lowest-risk band |
| Interest coverage (EBIT/int.) | **94.9x** | 40.5x | 19.9x | Strongest of trio |
| Debt / Assets | **0.08x** | 0.16x | 0.34x | Undrawn capacity |
| Operating margin | 20.4% | 32.2% | 41.7% | ← **weak spot vs peers** |
| Current ratio | **1.76x** | n/a | n/a | Adequate |
| Quick ratio | 1.41x | n/a | n/a | Adequate |
| Cash ratio | 0.29x | n/a | n/a | OK |
| Working capital | $834M | n/a | n/a | Positive |
| Cash & ST inv. | $322M | n/a | n/a | Down from $600M |
| **Altman Z-score** | **2.99 (Grey)** | n/a | n/a | ⚠️ See note |
| **Altman Z (mkt-cap x4, restated)** | **~16.8 (Safe)** | n/a | n/a | Correct economic reading |
| **Piotroski F-score** | **5 / 9 (Moderate)** | n/a | n/a | Buyback-distorted |
| FCF yield (FY25) | 1.28% | n/a | n/a | Low cushion |
| FCF yield (TTM est.) | ~2.3% | n/a | n/a | Improving |

**Two ratio artifacts that must not be misread:**

1. **Altman 2.99 "Grey" is a false signal.** The tool's x4 uses *book* equity ($2.80B). TER trades at **~12.3x book**; substituting market cap ($34.40B / $1.374B liabilities) gives x4 = 25.0 and a Z of **~16.8 — deep safe zone**. The grey reading is purely a by-product of buybacks shrinking book equity ($2.82B → $2.80B despite $554M net income), not of financial stress.
2. **F-score 5/9 weak components are also buyback-driven.** The four misses are F5 (higher leverage — the $200M revolver draw), F6 (negative equity change — $702M repurchase), F8 (gross margin flat, 58.2% vs 58.5%), F9-adjacent ROA decline (13.3% vs 14.6% on a larger asset base). Scoring *profitability* is 4/4. This is a capital-return fingerprint, not a deterioration fingerprint.

---

## 3. Market Risk Profile

| Metric | 3yr (756d) | 2yr (504d) | 1yr (252d) | Reliability |
|---|---|---|---|---|
| Annualised volatility | **70.5%** | 77.3% | **88.7%** | ⚠️ Implausibly high — see below |
| Beta vs SPY | **2.36** | 3.09 | **3.31** | ⚠️ Inconsistent w/ profile beta 1.78 |
| Max drawdown | 57.7% | 57.7% | 57.7% | ⚠️ Identical across windows = single full-sample value |
| Sharpe (0% rf) | 0.841 | 1.117 | **0.04** | Vol-dependent |

**Data-quality flag:** 70–89% annualised vol and a beta of 2.4–3.3 are not credible for a $34B, highly profitable semicap name, and they *contradict* the company profile's reported beta of **1.777** (which is itself well above market). Identical max drawdown across all windows confirms the drawdown is computed once on the full series. **Treat the vol/beta/Sharpe outputs as directionally indicative, not precise.** The direction is nonetheless unambiguous and corroborated qualitatively:

- TER is a **high-beta cyclical**: beta 1.78 (profile) to ~2.4 (measured). A market drawdown of -20% implies roughly **-36% to -48%** on TER.
- **~58% peak-to-trough drawdown** in the measurement window is consistent with the semiconductor-test cycle (revenue fell -15% in 2023 alone) plus an AI-driven re-rating and subsequent de-rating.
- **Sharpe of 0.04 over 1 year vs 0.84 over 3 years** is a large regime break — return per unit of risk has collapsed recently, i.e., the stock has likely given back a large prior run. This is the signature of a crowded AI-momentum name, and it is the single biggest *investor* risk (as opposed to creditor risk) in the name.
- Segment concentration compounds it: Q3'26 Semiconductor Test = **$1,072M of $1,306M (82%)** of revenue; the thesis is levered to memory/HBM and AI datacenter capex.

---

## 4. Downside Scenario Analysis — Revenue -20%

Base = FY2025 actual: revenue $3,190M, gross margin 58.2%, total opex $1,207M (SG&A $651M + implied ~$556M R&D), EBIT $650M. Note the income statement as delivered does **not** cleanly reconcile (gross profit $1,857M − SG&A $651M = $1,206M vs reported operating income $650M), implying an unlisted ~$556M R&D line — flagged as a **data gap**; I model total opex of $1,207M and split 70% fixed / 30% variable.

| Scenario | Revenue | Gross margin | EBIT | Interest cov. | Net income | FCF (est.) | Net debt | Verdict |
|---|---|---|---|---|---|---|---|---|
| Base (FY25A) | $3,190M | 58.2% | $650M | 95x | $554M | $450M | $25M | Reference |
| **-20%** | $2,552M | ~54% | **~$243M** | **~35x** | ~$200M | **~$150M** | ~$25M | Comfortable |
| **-40%** (severe 2-yr cycle) | $1,914M | ~46% | **~-$50M** | n/m (no real debt service) | ~-$70M | ~-$150M | ~$175M | Survivable; no covenant risk |
| **Empirical 2022→2023** | -15.2% | 57.4% | $501M | 139x | $449M | $426M | net cash | **Actually happened** |

**Key conclusion:** the material downside is **EPS/FCF compression, not solvency.** Even a 40% revenue collapse leaves TER with ~$322M cash, a $1B undrawn revolver and no meaningful maturity wall. There is no plausible operating scenario in which TER breaches its 3.50x leverage covenant — revenue would have to fall ~85%+ *and* be accompanied by a large debt-funded acquisition.

The real-world precedent is in the data: in 2022→2023 TER absorbed a -15% revenue decline with EBIT margin falling only from 26.4% → 18.7% and FCF falling just 9% (to $426M). Decremental margins are real but the model is not fragile.

**Where the downside *does* bite:**
- On the FY2025 capital-return run-rate (dividends $76M + buybacks $702M = **$778M** vs FCF $450M), the company returned **1.7x FCF** and covered the gap with a $250M revolver draw plus a $278M cash drawdown. In a -20% scenario ($150M FCF), that policy is unaffordable and must be cut — a **re-rating catalyst**, not a default catalyst.
- At ~29x TTM EPS (est. ~$7.5 on ~$1.25B TTM net income), the equity has **little valuation cushion**; a 20% revenue decline plausibly implies a 40-50%+ equity drawdown, consistent with the 58% historical max drawdown.

---

## 5. Overall Financial Risk Rating

# M低

**MODERATE**

- **Credit/solvency risk: LOW.** Leverage 0.03x net, coverage 95x, enormous covenant headroom, no refinancing cliff, $1B revolver. Effectively zero default risk.
- **Equity/market risk: HIGH.** Beta 1.8–2.4, measured vol 70%+, ~58% max drawdown, 1-yr Sharpe 0.04, 82% revenue concentration in a cyclical, capex-driven end market, 1.28% FY25 FCF yield.
- **Blended: MODERATE**, driven by market/cyclical risk, not balance-sheet risk.

---

## 6. Key Red Flags

1. **Receivables ballooned — DSO 61 → 88.5 days** ($471M → $774M on +13% revenue). A 27-day jump is the most concrete accounting-quality warning in the dataset. Could reflect genuine Q4-weighted AI orders, but it materially lags revenue.
2. **Inventory cut 43%** ($664M → $380M) while revenue rose 13% — inventory days 207 → 104. Very aggressive drawdown; either lean-ops excellence or an inability to rebuild ahead of demand. Watch for revenue-at-risk if supply can't respond.
3. **Working capital swung to a $72.5M drag** (from +$23.9M) and **FCF fell 5%** ($474M → $450M) despite +13% revenue and +2% net income. Cash conversion is deteriorating even as growth accelerates.
4. **Capital returns exceeded FCF by ~$330M** ($778M returned vs $450M FCF); cash fell $278M and short-term debt jumped to $200M. Underwritten by the revolver — acceptable today, but it couples the buyback to credit access.
5. **Extreme cyclical + customer/segment concentration:** Semis Test = 82% of Q3'26 revenue; revenue is levered to AI/memory capex. Q3'26 revenue +70% YoY, with Q2'26 ($1,329M) already above Q3'26 ($1,306M) — sequential growth has flattened at a high level.
6. **Weakest operating margin in the peer set** (20.4% vs AMAT 32.2%, KLAC 41.7%). TER converts revenue less efficiently than its closest comparables; any pricing pressure hits harder.
7. **Data-quality flags (explicit):** (a) fundamentals one year stale vs peers' FY2026; (b) volatility/beta/Sharpe internally inconsistent and above profile beta 1.777; (c) max drawdown identical across all windows; (d) income statement does not reconcile (missing ~$556M R&D/other opex); (e) balance-sheet `net_debt` field ($53.4M) ≠ total debt − cash ($25.1M) — suggests ~$28M of off-line items (pension/leases); (f) no CDS spread or confirmed agency rating was retrievable — the BBB/Baa3 assessment is **inferred** from the credit agreement's ratings grid, not confirmed.

**Bottom line:** This is a fortress balance sheet bolted to a high-beta cyclical. Any thesis built on *solvency* or *covenant* risk is wrong — TER can withstand a 40% revenue collapse without touching its revolver. Risk here sits entirely in (i) multiple compression on a ~29x TTM earnings base with a 1.3% FY25 FCF yield, (ii) receivables/working-capital quality, and (iii) a capital-return program that was funded 1.7x out of FCF in FY2025 and is the first thing to break in a downturn.
