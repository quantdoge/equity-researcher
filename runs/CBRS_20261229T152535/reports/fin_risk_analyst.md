# Fin Risk Analyst

- Symbol: CBRS
- Elapsed: 43.9s

---
# CBRS — Cerebras Systems Inc. | Financial Risk Assessment

**As of:** latest close 2026-12-29 ($123.20) · Market cap ~$29.4B · Sector: Technology / Semiconductors · IPO 2026-05-14

---

## 1. Credit Risk Assessment

**Rating: Sub-Investment Grade (indicative BB-equivalent) — UNRATED**

Cerebras is a **net-cash, no-near-term-maturity** borrower, which is unusual for a company with negative EBITDA. It has **$7.36B cash & short-term investments** against **$1.45B total debt** → **net cash of $1.62B**. There is **no refinancing cliff**: the $850M syndicated revolver matures **2031-04-14** and the OpenAI note matures **2032-12-31**.

However, the credit is **structurally weak on cash generation**: TTM operating income of **–$750M** on **$756M** of revenue, TTM FCF of **–$1.39B**, and **negative retained earnings of –$1.53B**. The debt is also **related-party**: OpenAI is simultaneously the **lender** ($1,004.6M note, 6%) and **34% of revenue** — debt service and revenue flow through the same counterparty.

| Instrument | Size | Rate | Maturity | Status 9/30/26 |
|---|---|---|---|---|
| Syndicated revolver | $850M | SOFR + 2.25% | 2031-04-14 | **Undrawn** |
| OpenAI Working Capital Loan | $1,005M | 6.00% | 2032-12-31 | **$829.1M o/s** ($706.5M current) |

**Key mitigant:** the OpenAI note is repayable in **cash *or* service credits/compute/hardware**. $175.5M was already extinguished non-cash. The $706.5M "current" portion is largely **non-cash debt service**, so it does not consume liquidity.
**Key covenant:** unrestricted cash + undrawn commitments ≥ **$150M** at each quarter-end. Actual: ~**$8.2B**. Headroom is ~55x — no plausible breach.

---

## 2. Key Financial Risk Metrics

*Note: the annual (FY2025) balance sheet is **pre-IPO** and carries redeemable preferred in liabilities (equity –$579M). Tool-computed ratios on that basis are distorted. Post-IPO 9/30/26 figures below are the economically correct ones.*

| Metric | 9/30/26 (post-IPO) | Tool output (FY2025 pre-IPO) | Read |
|---|---|---|---|
| Debt / Equity | **0.16x** | –0.45x (negative equity) | Low leverage |
| Debt / Assets | **0.12x** | 0.11x | Low |
| Net Debt / EBITDA | **Net cash $1.62B** | –3.03x | NM (negative EBITDA) |
| Interest coverage (EBIT/int.) | **–20x** (TTM EBIT –$750M / int. ~$38M) | null | **Fails** — no organic coverage |
| Current ratio | **5.27x** | 2.15x | Strong |
| Quick ratio | **5.19x** | 2.06x | Strong |
| Cash ratio | **4.38x** | 1.54x | Strong |
| Altman Z-Score | **2.38 (grey zone)** — book equity; **6.75** on market cap | 0.33 (Distress) | Grey zone; market-cap version flatters |
| Piotroski F-Score | n/a post-IPO | **5 / 9 (Moderate)** | Mediocre |
| Equity / Assets | **76.7%** | –25% | Post-IPO recapitalized |
| FCF yield | **–4.7%** (TTM FCF –$1.39B) | –1.48% | Cash-consuming |

**TTM (Q4'25–Q3'26):** Revenue $755.8M · Gross profit $224.1M (29.6%) · Operating income **–$750.2M** · Net income **–$651.4M** · SBC **$557.7M** (74% of revenue) · OCF –$264.7M · Capex –$1,127.7M · **FCF –$1,392.4M**

---

## 3. Market Risk Profile

| Metric | Value |
|---|---|
| Annualised volatility (365d) | **118.6%** |
| Beta vs SPY (365d) | **3.08** (profile beta 1.85) |
| Max drawdown (close basis) | **–73.7%** |
| Max drawdown (intraday) | **–79.9%** ($386.34 → $77.84) |
| Sharpe ratio | **–0.669** (negative) |
| Return since IPO open ($350) | **–64.8%** |

Beta of ~3x means a 20% market drawdown implies a **~60%** CBRS decline. Realised vol of 119% is roughly 6–8x the index. This is a **high-tail-risk, momentum-driven equity** with no valuation floor: at ~**31x EV/TTM revenue** and ~**39x P/S**, the multiple is entirely dependent on RPO conversion.

**Positive:** RPO of **$26.1B** as of 9/30/26 (+$700M QoQ) = ~34x TTM revenue — but conversion requires the capex program that is currently burning $500M/quarter.

---

## 4. Downside Scenario: Revenue –20%

TTM revenue $756M → **$605M**. Holding GAAP gross margin at the Q3'26 level of ~20% (already down from 44.6% in Q1'26):

| Line | Base (TTM) | –20% Revenue |
|---|---|---|
| Revenue | $756M | $605M |
| Gross profit (20% GM) | $224M (29.6%) | **$121M** |
| Opex (annualised run-rate) | ~$1,060M | ~$1,060M (sticky) |
| Operating income | –$750M | **~–$940M** |
| FCF (capex held ~$1.1B) | –$1,392M | **~–$1.6 to –1.8B** |
| Cash + revolver | $8.21B | $8.21B |
| **Runway at stressed burn** | ~9.8 qtrs | **~4.5–5 years** |

**Conclusion:** a 20% revenue decline does **not** create a solvency event — liquidity covers it comfortably. The damage is to the **equity**, not the balance sheet: further operating losses erode the $9.16B equity base, Z-score falls toward distress, and a dilutive raise becomes likely (SBC already 74% of revenue).

**Worse case worth flagging:** the –20% scenario is *smaller than a single-customer loss*. MBZUAI (38%) and OpenAI (34%) were **72% of Q3'26 revenue**. Losing either is a **–34% to –38%** revenue event, and losing OpenAI removes revenue *and* the lender relationship simultaneously.

---

## 5. Overall Financial Risk Rating: **HIGH**

Split assessment:
- **Solvency / liquidity risk: LOW** — net cash $1.62B, current ratio 5.27x, no maturities before 2031, covenant headroom ~55x.
- **Business-model / cash-flow risk: HIGH** — negative EBITDA, –$1.39B TTM FCF, gross margin collapse, 72% customer concentration, related-party financing.
- **Market / equity risk: CRITICAL** — 119% vol, 3.08 beta, –74% drawdown, negative Sharpe.

The balance sheet buys time; it does not buy a business model.

---

## 6. Key Red Flags

1. **Gross margin collapse:** 44.6% (Q1'26) → 14.2% (Q2'26) → 20.0% (Q3'26) GAAP, versus **47–49% "core" gross margin** guided for Q4. The GAAP/non-GAAP gap is enormous — scrutinise what "core" excludes.
2. **Customer concentration:** MBZUAI 38% + OpenAI 34% = **72% of Q3'26 revenue**; G42 a further 7%. Effectively a three-counterparty business.
3. **Circular financing:** OpenAI lends $1.0B *and* buys 34% of revenue; the loan is secured on a lockbox of those same customer receipts. Counterparty risk is not diversified — it is doubled.
4. **Accelerating cash burn:** FCF –$839M in Q3'26 alone; capex –$497M/quarter and rising (PP&E $2.08B vs $0.69B a year earlier).
5. **Losing ~$1 per $1 of revenue** on a GAAP operating basis (–$750M on $756M).
6. **SBC of $558M TTM (74% of revenue)** — persistent dilution pressure; Q2'26 included a $377M SBC charge.
7. **Negative retained earnings –$1.53B**; no accumulated profitability in company history.
8. **Equity down 68% from IPO high** with 3x market beta — financing window may close exactly when capital is needed.

**Data gaps flagged:** (a) no public credit rating or CDS spread found — CBRS appears **unrated**; (b) issuer press release PDF returned 403, so Q4 guidance and RPO composition are sourced from secondary summaries; (c) the $1.45B "total debt" exceeds the $829.1M OpenAI note by ~$621M — the residual is most likely lease obligations but is **not confirmed**; (d) quarterly interest expense was reported as $0 in Q2'26, so TTM interest coverage is approximate.
