# Fin Risk Analyst

- Symbol: SMMT
- Elapsed: 56.5s

---
# SMMT — Summit Therapeutics Inc.
## Financial Risk Assessment

**Analyst note on framing:** SMMT is a **pre-revenue, single-asset clinical-stage biotechnology company** (ivonescimab, a PD-1/VEGF bispecific in-licensed from Akeso). Reported revenue is **$0.00** in every period shown, and trailing net loss is ~$833M. Conventional credit/valuation ratios (Altman Z, Piotroski, net debt/EBITDA, FCF yield) are **structurally non-diagnostic** here — I report them for completeness but explicitly discount them and substitute a **liquidity/runway and dilution-based framework**, which is where the actual risk sits.

---

## 1. Credit Risk Assessment

**Rating: Investment Grade on balance-sheet terms — but this is misleading and should not be read as a credit endorsement.**

| Item | Value | Read |
|---|---|---|
| Total debt (Q3'26) | $20.0M | Finance leases / equipment only |
| Interest expense | **$0** in all 8 quarters | No funded debt, no revolver drawn |
| Net cash (cash + ST investments − debt) | **+$609.8M** | Net creditor, not net debtor |
| Debt / assets | 0.03 | Negligible |
| Equity / assets | 0.88 | 4.4x assets-to-liabilities |
| Credit rating / CDS | **Not rated / no CDS** | No public debt outstanding |

**Conclusion:** There is **no credit risk in the traditional sense** — no interest coverage test to fail, **no refinancing cliff**, no covenant package, no maturity wall. The company cannot default on debt it does not have. The $21.1B enterprise value is essentially **100% equity-funded option value** on ivonescimab's clinical/regulatory outcome.

The real "credit-like" risk is **equity-dependency**: solvency is a function of continued access to the equity capital markets, not of cash generation.

---

## 2. Key Financial Risk Metrics

| Metric | Value | Assess. |
|---|---|---|
| Revenue (TTM) | $0 | Pre-revenue |
| Net loss (TTM) | ≈ –$833M | Worsening |
| Operating cash flow (TTM) | –$525.5M | — |
| Free cash flow (TTM) | **–$527.2M** | — |
| Stock-based comp (TTM) | ≈ +$290M (55% of net loss) | Non-cash, but dilutionary |
| Current ratio (Q3'26) | **6.0x** (9.87x at FY25) | Strong |
| Quick ratio | 6.0x | Strong (no inventory) |
| Cash ratio | 5.7x | Strong |
| Working capital | +$550M | Strong |
| Total debt / equity | 0.03 | Strong |
| Interest coverage | **N/A** (zero interest) | N/A |
| Net debt / EBITDA | N/A (negative EBITDA); tool shows 0.64x | **Discard — net cash** |
| **Altman Z-Score** | **–3.70 (Distress zone)** | **Discard — see note** |
| **Piotroski F-Score** | **2 / 9 (Weak)** | Partially informative |
| FCF yield | –1.65% (FY25) to **–2.49%** (TTM / $21.1B cap) | Burn metric, not valuation |
| Cash & equivalents | ~$150.8M | Implied from net-debt calc |
| Short-term investments | ~$479M | Implied — held w/ cash $629.8M |
| **Cash runway** | **~3.9 quarters (~12 months)** | **KEY METRIC** |

**Explicit data-quality flags:**
- **Altman Z = –3.70 is an artifact, not a signal.** With X5 (revenue/TA) = 0.00, X3 (EBIT/TA) = –1.20, and X2 (retained earnings/TA) = –4.20, the model mechanically outputs distress for *any* pre-revenue biotech with an accumulated deficit ($2.91B). It carries **zero information** here. Do not cite it in the memo without this caveat.
- **Piotroski F = 2/9** is directionally useful but structurally biased: F1/F2/F3/F8/F9 are unwinnable without revenue. The **informative** components are F7 = 0 (**net dilution**) and F5 = 0 (**leverage rose**) — both genuine warnings.
- **Cash composition:** of $629.8M liquid resources, only ~$150.8M is cash & equivalents; ~$479M sits in short-term investments. High quality, but not all instantly fungible intraday.
- **Inconsistency:** the FCF-yield tool reports FY25 FCF of –$323.6M; summing reported FY25 quarters gives –$255.6M. I use the TTM quarterly build (–$527.2M) and flag the ~$68M discrepancy as unresolved.

---

## 3. Market Risk Profile

| Metric | Value | Interpretation |
|---|---|---|
| Annualised volatility (3y) | **108.2%** | Extreme — ~5x the market |
| Beta vs SPY (regression, 756d) | **1.77** | Amplifies market drawdowns |
| Company-reported beta | –1.243 | **Conflicts with regression; use 1.77** |
| **Max drawdown (3y)** | **–72.9%** | Peak $36.70 (24-Apr-25) → trough $9.89 (20-Nov-26) |
| Recovery from trough | **+167% in 8 sessions** | To $26.42 (current) |
| Sharpe ratio (tool, rf = 0%) | 0.631 | **Window-sensitive — see below** |
| Realised 2-yr return (my calc) | $18.99 → $20.41 = **+7.5%** total (≈3.6% CAGR) | ~2.1 years |

**Correcting the Sharpe figure:** a 0.631 Sharpe at 108% volatility implies ~68% annualised return, which is inconsistent with the realised +3.6% CAGR over the ~2-year window I pulled. **Against a 4.31% T-bill rate (2Y 4.68%, 10Y 4.97%), the excess return is negative — true Sharpe ≈ 0.0 or below.** Risk-adjusted return quality is **poor** and highly start/end-date dependent.

**Tail risk is the defining feature.** Documented single-session moves in the 25-month window:
- **–36.1%** (25-Apr-25, 24.7M shares)
- **–25.1%** (08-Sep-25, 16.2M shares)
- **–24.9%** (01-May-26, 18.1M shares)
- **–16.5%** (16-Nov-26, 24.4M shares)
- **+92.0%** (30-Nov-26, 63.3M shares — HARMONi-3 win)

Five >15% moves in ~2 years. This is a **binary-outcome security**, not a compounding instrument. Realised daily vol ≈ 6.8%.

---

## 4. Downside Scenario Analysis

**A literal "–20% revenue" shock is undefined (revenue = $0).** I therefore substitute the two shocks that actually matter:

### Scenario A — 20% adverse cash-flow shock (the direct analogue)
| | Base | Stress |
|---|---|---|
| Annual cash burn | –$527M | **–$633M** (+20%) |
| Quarterly burn | –$132M avg / –$160M latest | –$158M / **–$192M** |
| Liquidity | $629.8M | $629.8M |
| **Runway** | **3.9 qtrs (~12 mo)** to ~Q4'27 | **3.0 qtrs (~9 mo)** to ~Q3'27 |
| Action required | ATM ($380M shelf) / follow-on | Accelerated raise or trial deferral |

*Historical stress evidence:* quarterly operating burn has already gone **–$61.2M (Q1'25) → –$159.8M (Q3'26), +161% in 6 quarters**. A further 20% step-up is **well within the observed trend**, not a tail case.

### Scenario B — Asset impairment (the dominant risk)
Since net cash of $609.8M equals only **$0.76/share — 2.9% of the $26.42 price** — ~97% of equity value is ivonescimab NPV.

| Outcome | Implied value | Downside |
|---|---|---|
| 20% haircut to peak-sales NPV | ~$16–17/share | **–35%** |
| 50% haircut (PFS unconfirmed on OS) | ~$10–11/share | **–60%** |
| FDA CRL / HARMONi-3 OS failure / class safety issue | **$1.00–2.50/share** (cash + residual optionality) | **–91% to –96%** |
| Orderly liquidation | ~$0.76/share net cash | **–97%** |

Note the **current price ($26.42) already sits 34% above the 52-week closing high of $26.38 (21-Apr-26) and 167% above the 20-Nov-26 trough** — i.e., the market has already paid forward for the HARMONi-3 win. There is no valuation cushion.

### Scenario C — Financing window closure
If biotech risk appetite shuts, the company faces a **~3-quarter funding wall**. Mitigants: $380M ATM established 23-Jul-26, a ~$500M public offering (Jun-2026), and a stock now trading at a 167% premium to its recent low — **equity is currently a very cheap currency** (each $500M raised at $26 = only 1.8% dilution; at $10 it would be 4.7%). Probability of true going-concern distress: **low** while the window is open.

---

## 5. Overall Financial Risk Rating

# **HIGH**

**Not "Critical"** because: no debt, no covenants, no maturity wall, $629.8M of genuine liquidity, 6.0x current ratio, 0.88 equity/assets, and demonstrated capital-market access (~$300M+ net raised in H1–H2 2026 per balance-sheet reconstruction; $500M offering + $380M ATM in place).

**Not "Moderate"** because of the aggressiveness of: (i) **burn acceleration at 2.5x YoY**, (ii) **~4-quarter standalone runway**, (iii) **~14% share count growth in six quarters** (699.0M → 798.2M), (iv) **108% annualised volatility and a 73% three-year drawdown**, (v) **~97% of equity value contingent on a single molecule**, and (vi) a near-term **binary FDA decision (target 14-Nov-26)** plus six concurrent Phase III readouts.

**Decomposition:**
- **Credit/default risk: LOW** (net cash, no funded debt, zero interest expense)
- **Liquidity risk: MODERATE** (strong ratios, but 12-month standalone runway)
- **Dilution risk: HIGH** (~2.2%/quarter and structurally rising with burn)
- **Market/price risk: CRITICAL** (108% vol, 5 tail events >15% in 25 months, –73% max DD)
- **Business-model/concentration risk: CRITICAL** (zero revenue, single asset, in-licensed from Akeso with associated milestone/royalty obligations)

---

## 6. Key Red Flags

1. **Cash burn inflecting sharply upward:** quarterly operating cash burn +161% in six quarters (–$61M → –$160M) as six Phase III trials and pre-commercial build scale. TTM FCF –$527M vs. FY25 –$324M.
2. **~12-month standalone runway** ($629.8M ÷ $160M/qtr = 3.9 quarters from 30-Sep-26). Cash actually *fell* $84M in Q3'26 despite a ~$95M raise — the underlying drain is worse than the headline balance.
3. **Persistent dilution, and it is the funding model:** shares +14.2% (699.0M → 798.2M) in six quarters; Piotroski F7 = 0 confirms net issuance. Expect 8–15%/yr dilution at current burn absent a partnership or royalty monetisation.
4. **"Investment grade" balance sheet is a facade of low information:** 97% of the $21.1B market cap is a clinical-stage NPV; net cash is $0.76/share. Equity is a levered bet on one molecule, not a going concern with cash flows.
5. **Altman Z (–3.70) and Piotroski (2/9) are being mechanically triggered by the zero-revenue structure** — flagging as a *methodological* red flag so downstream readers do not double-count them as independent evidence of distress.
6. **Severe tail risk with no valuation cushion:** –73% drawdown (Apr-25 → Nov-26), then +167% in eight sessions to $26.42 — a price above the prior 52-week high. Asymmetric downside into the 14-Nov-26 FDA action date and multiple Phase III readouts.
7. **Governance/key-man dependence:** CEO Robert W. Duggan; only 265 employees managing a six-trial global Phase III program — execution and cost-scaling risk is structural.

**Bottom line:** SMMT will **not** fail on credit — it has no debt and $630M of cash. It can absolutely fail on **equity**: a 12-month funding wall, ~10%+ annual dilution, a single-asset dependency, and a 108%-volatility/binary-outcome share profile that has already erased 73% of value once in the past 18 months. **Treat this as an event-risk position, not a solvency question — size it accordingly.**
