# Fin Risk Analyst

- Symbol: CBRS
- Elapsed: 98.1s

---
# CBRS — Cerebras Systems Inc. | Financial Risk Assessment

**Price $118.77 | Market cap $26.9B | Semiconductors | IPO 14-May-2026**
**Data as of: Q3 FY2026 (period ended 30-Sep-2026), filed 12-Nov-2026; price through 2-Dec-2026**

> **Framing note:** CBRS is a ~7-month-old IPO. FY2025 statements are *pre-IPO private-company accounts* (negative book equity, preferred stock in liabilities); Q1–Q3 FY2026 are post-IPO. The two regimes are not comparable, and several vendor fields are internally inconsistent (flagged in §7). I have rebuilt the key metrics from raw statements rather than relying on the pre-computed ratios.

---

## 1. Credit Risk Assessment

**Rating: Sub-Investment Grade (est. BB-/B+ equivalent) — but with an Investment-Grade *balance sheet*.**

The paradox: the balance sheet is fortress-like, the P&L is not. Post-IPO the company holds **$7.36B cash & short-term investments against $1.45B total debt = $5.91B net cash**. Debt/equity is 0.16x, debt/assets 12.1%. There is no refinancing cliff and no covenant stress visible. Near-term default probability is genuinely **low**.

But credit quality is not set by cash alone. Trailing-twelve-month **adjusted EBITDA is −$651M** and **FCF is −$1.39B**. The company cannot service obligations from operations — it services them from the IPO cheque. That is a funding model, not a business model, and it is why this cannot be Investment Grade despite the net cash.

**No public credit rating and no CDS spread available — data gap.** My rating is a synthetic, fundamentals-based estimate.

---

## 2. Key Financial Risk Metrics

| Metric | Q3 FY26 / TTM | FY2025 | Read |
|---|---|---|---|
| Total debt | $1,450M | $262M | 5.5x increase; new term debt |
| Cash & ST inv. | $7,361M | $1,109M | IPO gross proceeds $6.38B |
| **Net cash / (debt)** | **+$5,911M** | +$846M | Strong |
| Debt / equity | 0.16x | NM (neg. equity) | Post-IPO repair |
| Debt / assets | 12.1% | 11.3% | Low |
| **Adj. EBITDA (TTM)** | **−$651M** | −$111M | Negative → ND/EBITDA **NM** |
| Interest expense | $18.6M/qtr (~$74M ann.) | $0 | Coverage **−12.0x (NM)** |
| Current ratio | 5.27x | 2.15x | Very strong |
| Quick ratio | 5.19x | 2.06x | Very strong |
| Cash ratio | 4.38x | 1.54x | Very strong |
| Working capital | $7,185M | $824M | — |
| **Altman Z (book equity)** | **2.38 — Grey** | 0.33 — Distress | Rebuilt by me |
| Altman Z (market cap) | 6.21 — Safe | — | Market's view |
| Piotroski F-Score | 5 (FY25, stale) | 5 | Moderate; contaminated |
| Retained earnings | −$1,531M | −$905M | Cumulative losses |

**Reconciliation of EBITDA:** the vendor reports FY2025 EBITDA of +$279M and EBIT of +$245M. Both are wrong — they were derived from *net income* (+$238M), which itself was inflated by a **$309.5M non-operating gain booked in Q2 FY2025**. Operating income was **−$145M**. Correct FY2025 adjusted EBITDA = −$145M + $34.5M D&A = **−$111M**. Any leverage multiple built on the vendor EBITDA is meaningless.

**Cash runway:** $7.36B ÷ Q3 FY26 FCF burn of $839M = **~8.8 quarters (~2.2 years)**. On the smoother TTM burn of $1.39B, **~5.3 years**. The truth is in between and depends on capex discipline. Cash fell $1.25B in Q3 alone.

---

## 3. Market Risk Profile

| Metric | Value |
|---|---|
| Annualised volatility | **117.5%** |
| Beta vs SPY | **3.02** |
| Max drawdown (close-close) | **−73.7%** ($311.07 → $81.71) |
| Peak-to-trough (intraday) | **−79.9%** ($386.34 → $77.84) |
| Sharpe ratio | **−0.91** |
| Current vs. peak | **−69.2%** |
| 1-day 95% VaR | ~12.1% |
| 1-month 95% VaR | ~55.6% |

A beta of 3.0 means a 20% market drawdown implies a ~60% drawdown here, before idiosyncratic risk. Volatility of 117% is roughly 6–7x the index. Risk-adjusted return is negative on every measure — this has been a wealth-destroying holding since IPO despite a 53% rebound off the November low.

**Caveat:** ~140 trading sessions of history. Vol and beta are statistically fragile and likely *understate* true tail risk (IPO lockup dynamics, thin float early on).

---

## 4. Downside Scenario: Revenue −20%

TTM revenue $755.8M → **$604.6M (−$151M)**. Gross margin at the Q3 level of 20.0% → gross profit $121M, down $103M. Opex TTM is $974M (129% of revenue); assuming a 10% cost response → $877M.

- **Operating loss: ~−$756M** (from −$750M today — the loss barely improves because there is no cost structure to cut into)
- **FCF: ~−$1.2B to −$1.4B**; cash falls to ~$6.2B by end-2027
- **Runway remains >4 years.** No solvency event. Equity, however, is priced at 27.8x EV/TTM revenue — a −20% revenue scenario with negative EBITDA supports a materially lower multiple.

**The real tail is not −20%, it is −86%.** G42 and MBZUAI together were **~86% of 2025 revenue**, per the registration statement. A single-customer loss is not a revenue decline, it is a business-model event. The $5.9B net cash means the company survives it; shareholders likely do not. This is the dominant risk in the name and it is a *concentration* risk, not a leverage risk.

---

## 5. Overall Financial Risk Rating: **HIGH**

Split the rating explicitly, because a single word misleads here:

- **Solvency / default risk (12–24m): LOW.** $5.9B net cash, 5.3x current ratio, no maturity wall.
- **Credit quality / business risk: SUB-INVESTMENT GRADE.** Negative EBITDA, negative FCF, 86% customer concentration.
- **Equity / market risk: VERY HIGH.** 117% vol, beta 3.0, −74% max drawdown, negative Sharpe.

---

## 6. Key Red Flags

1. **86% revenue concentration** in G42 + MBZUAI (UAE), a related party and investor. Existential single-name dependency.
2. **Gross margin collapse: 44.6% (Q1'26) → 14.2% (Q2'26) → 20.0% (Q3'26).** Gross profit *fell* from $86M to $42M while revenue *grew* 9%. The growth is being bought with capital intensity, not earned with pricing power.
3. **FY2025 "profit" is an accounting artefact** — a $309.5M one-off non-operating gain in Q2 FY2025 turned a −$145M operating loss into +$238M net income. Screens that rank CBRS as profitable are wrong.
4. **FCF burn accelerating:** −$120M (Q1'26) → −$477M (Q2'26) → −$839M (Q3'26). TTM −$1.39B.
5. **Capex $1.13B TTM** (Q3 alone $497M) on owned compute. This is a capital-intensive cloud business wearing a chip-designer's multiple.
6. **SBC $558M TTM = 74% of revenue**; diluted shares 215.2M → 238.9M (~11% dilution in three quarters), plus $417M of Q2 buybacks that look like net-share-settlement of RSUs rather than genuine repurchase.
7. **New debt appeared in 2026** ($1.45B, $74M annualised interest) with no prior history — the first interest burden in the company's life, arriving alongside the burn.
8. **Negative retained earnings −$1.53B**; the equity base is IPO capital, not accumulated profit.

---

## 7. Data Gaps & Data Quality Warnings

- **No credit rating, no CDS spread** available — credit assessment is synthetic.
- **Vendor EBITDA/EBIT fields are unreliable** for FY2025 (derived from net income, not operating income). I rebuilt them.
- **`net_debt` field is internally inconsistent** across periods (Q3'26 reports −$1.62B; its own components imply −$5.91B). I use cash minus total debt.
- **Debt components don't sum:** Q3'26 ST $706.5M + LT $122.6M = $829M vs. reported total debt $1,450M; ~$621M unclassified (likely leases). True interest-bearing debt may be lower than $1.45B.
- **Q2 FY2026 interest expense reported as $0** while Q1 and Q3 show ~$19M — a gap in the series.
- **Altman Z and Piotroski F from the vendor are computed on FY2025 pre-IPO accounts** and are not meaningful for the current entity; my Z of 2.38 is a manual rebuild on Q3 FY2026.
- **Q3 FY2026 earnings release could not be retrieved (HTTP 403)** — forward guidance, capex plans, and any customer-concentration update are unverified.
- **Market risk statistics rest on ~140 trading days**, not the 504-day window requested.

**Bottom line:** CBRS is not a credit story — it is a liquidity-and-concentration story. The $5.9B net cash position buys roughly 2–5 years of runway and removes near-term refinancing risk entirely. What it does not buy is a viable unit economics profile: gross margin halved in two quarters, EBITDA is negative, and 86% of revenue sits with one counterparty. For a risk function, the correct posture is **no leverage concern, maximum equity-risk concern** — position sizing, not covenant monitoring, is the control that matters here.
