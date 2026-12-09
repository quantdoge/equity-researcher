# Fin Risk Analyst

- Symbol: SMMT
- Elapsed: 68.0s

---
I have what I need. Writing the assessment now.

---

# SMMT — Summit Therapeutics Inc.
## Financial Risk Assessment | Data as of Q3 2026 (filed 2026-11-04) + price through 2026-12-08

**⚠️ Framing note before any number:** SMMT is a **zero-revenue, single-asset clinical-stage biotech** (ivonescimab, in-licensed from Akeso). Standard credit/ratio frameworks (Altman, Piotroski, interest coverage, revenue-downside) are **structurally inapplicable** and must be read as artifacts, not signals. I flag each one explicitly and substitute the metrics that actually drive risk here: **cash runway, burn trajectory, dilution, and binary regulatory outcome**.

---

## 1. Credit Risk Assessment

**Rating: Investment Grade on a debt-service basis — but Sub-Investment Grade / Speculative as an equity credit.**

This split is the single most important distinction in the file. The balance sheet is effectively **debt-free**: total debt of **$20.0M** (finance leases only, zero short-term debt, zero long-term borrowings) against **$629.8M** cash at 9/30/26 and a **net cash position of +$130.8M**. Debt/assets = 0.03. There is **no refinancing cliff, no maturity wall, and no covenant structure** — the company retired its prior royalty-backed debt (was $106.1M in FY2023) via equity.

- **Interest coverage: NM / infinite.** Interest expense = $0 in FY2025 and all 2026 quarters. (FY2023 was -4.2x on EBIT of -$88.7M vs $21.0M interest — that obligation is gone.)
- **Net debt/EBITDA: 0.64 is a meaningless artifact** — EBITDA is *negative* (-$1,079M). Flagged as **not interpretable**.
- The credit risk that matters is **not** default risk on debt; it is **permanent capital impairment risk** from clinical/regulatory failure.

---

## 2. Key Financial Risk Metrics

| Metric | Value | Read |
|---|---|---|
| Revenue (FY25, FY24, FY23) | **$0 / $0 / $0** | Pre-revenue, 4th straight year |
| Net loss FY2025 | **-$1,079.6M** | vs -$221.3M FY24, -$614.9M FY23 |
| Operating cash flow FY2025 | **-$322.9M** | vs -$142.1M FY24, -$76.8M FY23 |
| **TTM operating cash burn** | **-$525.6M** | Q4'25→Q3'26 |
| **Latest qtr burn (Q3'26)** | **-$159.8M** (≈$639M annualized) | Accelerating |
| Cash & investments (9/30/26) | **$629.8M** | |
| **Pro-forma cash (incl. AZ $2.0B)** | **≈$2.63B** | Received post-Q3 |
| Total debt | $20.0M | Leases only |
| Net cash | **+$130.8M** (Q3'26) | Negative net debt |
| Current ratio | **6.0x** (Q3'26); 9.87x (FY25) | Strong |
| Quick / cash ratio | 6.0x / 5.72x | No inventory |
| Debt/equity | 0.03 | Trivial |
| Equity/assets | 0.88 (FY25); 0.81 (Q3'26) | |
| Retained earnings | **-$2,907.7M** | Cumulative deficit |
| **Altman Z-Score** | **-3.70 (Distress)** | ⚠️ **Artifact** — x5=0.00 (no revenue), x2=-3.05 (deficit). Not predictive here |
| **Piotroski F-Score** | **2 / 9 (Weak)** | ⚠️ **Artifact** — 0 on ROA, op CF, dilution by construction |
| FCF yield | **-1.69%** (FY25); **-2.6%** (TTM) | Negative, cash-consuming |
| Shares outstanding | 766M → **798M** (Q3'26), 3 quarters | **+4.2% dilution** |
| SBC FY2025 | **$732.4M** | **68% of net loss** — non-cash, highly dilutive |

**Critical nuance:** FY2025's $1.08B net loss overstated cash burn — **$732M was stock-based comp** (non-cash). Actual cash consumed was $323M. Always use OCF, never net income, for runway here.

---

## 3. Market Risk Profile

| Metric | Value |
|---|---|
| Annualised volatility (750d) | **108.9%** |
| Beta vs SPY (computed, 750d) | **1.748** |
| Beta (vendor-reported) | **-1.243** ⚠️ **conflicts with computed** |
| Max drawdown (750d) | **-72.89%** |
| Sharpe (0% rf) | 0.588 |

**⚠️ Data conflict flagged:** the profile reports beta of **-1.243** while my 750-day regression against SPY gives **+1.748**. The negative figure is almost certainly an artifact of low correlation and enormous idiosyncratic variance. **Neither is decision-useful** — with 109% annualized vol, ~97% of SMMT's variance is idiosyncratic, not market. Beta is not a meaningful risk measure for this name.

**Realised event risk (from price history):**
- Nov 14, 2026 FDA action date → **CRL** (ivonescimab missed statistical significance on overall survival)
- Nov 13 → Nov 20, 2026: **$14.15 → $9.95 (-30%)**
- Nov 30, 2026: **$10.63 → $20.41 (+92%) on 63.3M shares** (7x normal volume)
- Dec 3, 2026 peak **$28.32**; last close **$25.54** (Dec 8)
- **+157% in six trading days.** A ±25% single-day move is routine here, not tail.

---

## 4. Downside Scenario Analysis

**The requested "-20% revenue" scenario is undefined — revenue is $0.** Reframed into the three scenarios that actually determine solvency:

| Scenario | Assumption | Cash Position | Runway | Equity Impact |
|---|---|---|---|---|
| **A. Base** | Burn $639M/yr, pro-forma $2.63B | ~$2.63B | **~4.1 years** (to ~2030) | Funded through HARMONi-3 readout |
| **B. Commercial build-out** | Burn accelerates to $900M/yr pre-launch | ~$2.63B | **~2.9 years** | Likely 1 more raise (~10-15% dilution) |
| **C. Clinical/regulatory failure** | No approval; wind-down | Liquidate to cash less wind-down costs | — | **Floor ≈ $3.00-3.30/share** |

**Scenario C quantified (the true downside):** pro-forma cash of ~$2.63B ÷ ~800M shares ≈ **$3.29/share** (dilutes toward **~$3.00** if AZ's $2.0B was issued in new shares at current levels, pushing count toward ~880M). Against $25.54, the market is paying **~$22/share — 86% of the price — for pipeline optionality**. Total-failure downside is **-87% to -88%**, and that is a *plausible*, not remote, outcome given the November CRL.

**Asymmetry:** downside -87% (to cash floor) vs. upside dependent on HARMONi-3 squamous NSCLC, HARMONi-7, and HARMONi-GI3. This is a levered binary option, not an operating business.

---

## 5. Overall Financial Risk Rating: **HIGH**

Decomposed honestly, because the composite masks two opposite realities:

| Risk Type | Rating | Driver |
|---|---|---|
| **Credit / default risk** | **LOW** | Debt-free, $2.63B pro-forma cash, no maturities |
| **Liquidity risk** | **LOW** (post-AZ) → was **CRITICAL** pre-AZ | 4-year runway |
| **Market / equity risk** | **CRITICAL** | 109% vol, -73% max DD, -87% failure case |
| **Business-model risk** | **CRITICAL** | $0 revenue, single asset, single licensor |

The **High** overall rating is driven by market and binary-outcome risk, *not* by solvency. Note the **AstraZeneca $2.0B equity investment (received post-Q3) is the event that moved liquidity from Critical to Low** — without it, $629.8M against a $639M run-rate was **~12 months of runway**.

---

## 6. Key Red Flags

1. **FDA Complete Response Letter (Nov 2026)** — ivonescimab's HARMONi OS result was not statistically significant (HR 0.76; 95% CI 0.61-0.95; nominal p=0.0151, missing the multiplicity-adjusted bar). The entire equity thesis now rests on **later-line trials**. Highest-severity flag.
2. **Burn inflecting violently:** -$77M → -$142M → -$323M → -$526M TTM. **~7x in three years.** Run-rate roughly doubles annually.
3. **Massive structural dilution:** SBC of **$732M** in FY2025 alone; share count +4.2% in three quarters. The AZ $2.0B raise is *also* dilution — "strong liquidity" was purchased with equity, not earned with cash flow.
4. **Pre-AZ runway was ~12 months.** Liquidity is entirely dependent on continued capital-market and strategic-partner access. A single failed readout closes that window.
5. **Concentration:** one molecule (ivonescimab), one licensor (Akeso, China), and now one dominant strategic shareholder (AstraZeneca). AZ is simultaneously partner, collaborator, and largest equity holder — a governance and alignment consideration.
6. **Vendor beta of -1.243 contradicts computed +1.748** — do not use beta from either source for this name.
7. **Stale company profile:** the description references *ridinilazole / CDI / infectious disease* and "established in 2003" — it describes the **pre-2023 company**. The real business is oncology (PD-1/VEGF bispecific). Any automated screen using this profile will misclassify SMMT.
8. **Altman Z (-3.70) and Piotroski (2) are being widely misread** — both are mechanical artifacts for a pre-revenue issuer and should **not** be cited as evidence of financial distress.

---

### Bottom line
**Solvency is not the risk; the binary is.** SMMT has a fortress-quality, debt-free balance sheet and ~4 years of funded runway post-AstraZeneca — genuinely Investment-Grade on debt service. But it generates **$0 revenue**, burns **$640M/year** and accelerating, and just absorbed a **regulatory rejection** that pushed the stock to $9.95 before a +157% six-day reversal to $25.54. With 109% volatility and a **-87% downside to the cash floor**, the equity is a speculative option on HARMONi-3 and HARMONi-7 — **High financial risk, not because it might default, but because it can lose most of its value without ever missing a payment.**

**Data gaps:** no CDS spread (not applicable — no traded debt); no credit rating (unrated); consensus revenue estimates unavailable; exact AZ share issuance price/count not confirmed from primary filing; all runway figures are estimates from OCF run-rates, not company guidance.
