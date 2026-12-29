# Fin Risk Analyst

- Symbol: QNT
- Elapsed: 60.7s

---
# Financial Risk Assessment — Quantinuum Inc. (QNT)

**Sector:** Technology / Computer Hardware (quantum computing) | **Price:** $60.84 | **Market cap:** $16.02bn | **IPO:** 4 June 2026 (priced $60/sh, raised $1.7bn)

> **Critical framing:** QNT is a pre-profit, post-IPO growth company. Conventional credit metrics (leverage, coverage, Z-score) return *flattering* readings because the balance sheet was just stuffed with $1.7bn of equity. The actual risk is **not default** — it is **equity value destruction and dilution**. This report separates those two.

---

## 1. Credit Risk Assessment — **Investment Grade quality (effectively AAA-like balance sheet)**

Adjusted for the fact that there is essentially no debt:

| Item | Latest (Q3-26) | Assessment |
|---|---|---|
| Total debt | $32.0M | Finance leases only; ST/LT debt both $0 |
| Cash & ST investments | $1,936.1M | Net cash **$1,904.1M** |
| Debt/Equity | 1.1% | Effectively debt-free |
| Debt/Assets | 1.0% | — |
| Interest expense | **$0 in every period** | Interest coverage = **N/A (undefined, not weak)** |
| Total liabilities | $165.0M vs equity $2,920M | Liabilities = 5.4% of assets |

**No refinancing cliff. No covenant exposure. No credit rating and no CDS** — QNT has no rated debt, so both are genuine data gaps rather than signals of weakness. Default probability over any horizon < 3 years is negligible.

⚠️ **The tool's "Net debt/EBITDA = 1.41" is mathematically meaningless.** Both numerator and denominator are negative (net debt −$752M, EBITDA −$538M). A negative-EBITDA company has no EBITDA-based leverage. Read it as "large net cash position," nothing more.

---

## 2. Key Financial Risk Metrics

| Metric | Value | Period | Read |
|---|---|---|---|
| Revenue | $30.9M | FY25 | FY26 guidance $31–34M → only **+0 to +10% YoY** |
| Gross margin | **62.2%** | FY25 (53.0% FY24) | Genuine improvement; 64.7% in Q3-26 |
| Operating income | −$530.1M (−1,713.7% margin) | FY25 | Implied R&D ≈ $416.6M = **13.5x revenue** |
| Net loss | **−$192.6M** | FY25 | Per cash-flow stmt; see data conflict §7 |
| OCF / Capex / **FCF** | −$160.3M / −$75.1M / **−$235.4M** | FY25 | Burn +74% vs FY24 (−$134.9M) |
| TTM FCF (Q4-25→Q3-26) | **−$372.2M** | TTM | Deteriorating: −$85.6 / −$82.7 / **−$126.4M** |
| **FCF yield** | **−1.47%** | TTM | FCF −$235.4M ÷ $16.02bn. **Tool's −11.69% is wrong** — it used a stale $2.01bn cap (Class A only) |
| FCF margin | **−761%** FY25 / −1,270% TTM | | Cash consumed far exceeds cash generated |
| Current / Quick / Cash ratio | 24.9x / 24.8x / 24.2x | Q3-26 | Exceptional; FY25 was 14.25x |
| Working capital | $1,913.5M | Q3-26 | vs $745.6M FY25 |
| **Altman Z-Score** | **5.33 — "Safe"** | FY25 | ⚠️ **Do not rely on this** (see below) |
| **Piotroski F-Score** | **4 / 9 — "Weak"** | FY25 | F1, F2, F4, F5, F9 all fail |
| EV / Sales | **434x** (on FY26 guide mid) | | 481x on TTM revenue |
| Price / Tangible book | 7.8x | Q3-26 | Tangible equity $2,047M |

**Why the Z-Score of 5.33 is a trap:** it is entirely a balance-sheet-shelter artifact. The two components that measure operating reality are **negative** — x2 (retained earnings/TA) = −0.40 and x3 (EBIT/TA) = −0.31. The score is rescued only by x4 (equity/liabilities = 10.7, or ~97x if market cap were used). Altman's model detects *balance-sheet insolvency*; it cannot detect an **equity-funded cash-burn death spiral**, where every loss is financed by new equity that simultaneously *raises* the score. QNT is the textbook case.

**Why F-Score 4 is also imperfect:** it is computed on FY2025 data, pre-IPO. Its one "pass" on dilution (F7 = 1) is badly misleading — share count went from **34.7M to 263.3M (+659%)**.

---

## 3. Market Risk Profile — **the dominant risk**

| Metric | Value | Caveat |
|---|---|---|
| Annualised volatility | **111.6%** | ⚠️ Only ~145 trading days of history |
| Beta (vs SPY) | **2.32** (tool) / 2.08 (profile) | ~2.3x market drawdowns |
| **Max drawdown** | **−66.65%** | $83.17 (6 Jul 26) → $27.74 (20 Nov 26) in ~4.5 months |
| Intraday peak-to-trough | −68.8% ($86.79 → $27.11) | |
| Sharpe ratio | 0.532 (rf = 0% per tool) | **With the actual 2Y yield of 4.68%, Sharpe ≈ 0.0 or negative** |
| Sortino | **Not tool-computed — data gap** | Implied low: −69% drawdown for a roughly flat full-period return |
| Price vs IPO | +0.8% ($60.38 → $60.84) | A full 69% round trip for zero net return |

**Honest reading:** round-tripping from $60 to $27 and back to $60 in eleven months, with zero net gain, is a **pure volatility tax**. The tool's 0.532 Sharpe flatters the stock by assuming a 0% risk-free rate; against the actual 4.68% cash yield, an investor was paid nothing for bearing 112% vol. The historical-vol sample is statistically thin (post-IPO only) and structurally inflated by IPO mechanics — treat 111.6% as an upper bound, but the observed 69% drawdown is *realised fact*, not a model.

**Event risk:** 3 Dec 2026 saw a +28% single-day move on 12.2M shares (~6x average volume). The standard 180-day IPO lockup would expire early December 2026 — the supply overhang and this unexplained spike sit in the same window. Both are unconfirmed inferences, but they add tail risk.

---

## 4. Downside Scenario Analysis — Revenue −20%

Base: FY26 guidance midpoint $32.5M. Stressed: **$26.0M**.

| Line | Base | −20% Revenue | Δ |
|---|---|---|---|
| Revenue | $32.5M | $26.0M | −$6.5M |
| Gross profit @ 62% | $20.2M | $16.1M | **−$4.1M** |
| Opex (largely fixed R&D) | ~$550M | ~$550M | ~0 |
| Operating loss | −$530M | −$534M | −$4.1M |
| Annual FCF burn | ~−$420M | ~−$424M | −1% |
| **Cash runway** | 4.6 yrs | **4.6 yrs** | **~0** |

**Conclusion: a 20% revenue decline is immaterial to solvency.** Revenue covers only ~6% of the cost base — even a **100% revenue loss** removes only ~$20M of gross profit against a $420M burn. The company is funded by its balance sheet, not its customers.

**The downside that actually matters is the equity:**

| Scenario | Market cap | Per share | Return |
|---|---|---|---|
| Current (434x EV/S) | $16.02bn | $60.84 | — |
| Re-rate to 150x EV/S | $6.4bn | ~$24 | **−60%** |
| Re-rate to 100x EV/S | $4.7bn | ~$18 | **−70%** |
| Realised drawdown repeat (Jul→Nov 26) | — | $27.74 | **−54%** |
| Net cash floor (liquidation value) | ~$2.4bn | ~$9 | **−85%** |

Every one of those outcomes occurs **with the balance sheet entirely unimpaired**. This is a valuation-duration problem, not a credit problem.

**Dilution runway:** $1,936M cash ÷ $126.4M latest-quarter burn = **15.3 quarters (3.8 years)**; at the TTM average of $93.1M/quarter = **20.8 quarters (5.2 years)**. Interest income on the $1.9bn at ~4.5% adds roughly **$87M/yr**, offsetting ~21% of the burn — a material, underappreciated support. **Next capital raise likely not required before 2029–2030.** That is the single most reassuring number in this report.

---

## 5. Overall Financial Risk Rating: **HIGH**

Split explicitly, because the single label hides the story:

| Risk bucket | Rating | Driver |
|---|---|---|
| Credit / default / liquidity | **LOW** | Net cash $1.9bn, $32M debt, zero interest expense, 3.8–5.2 yr runway |
| Market / equity | **CRITICAL** | 111.6% vol, beta 2.32, −66.65% realised drawdown, ~0 risk-adjusted return |
| Business model / earnings | **HIGH** | −1,714% op margin, 434x EV/S, revenue growth only ~5–10% |
| Dilution / capital structure | **MODERATE–HIGH** | +659% shares in 12 months; further raises probable |
| **Composite** | **HIGH** | Solvent, but un-investable on risk-adjusted terms |

---

## 6. Key Red Flags

1. **Growth narrative is weaker than the headlines.** Q2-26 "+279% YoY" and Q3-26 "+233% YoY" are measured against a near-empty 2025 base. Full-year revenue growth is only **+0–10%** ($30.9M → $31–34M guided). Do not underwrite 200%+ growth off these comps.
2. **Valuation is option pricing, not cash-flow discounting.** 434x EV/Sales and 7.8x tangible book against a −$372M TTM FCF. The equity is a leveraged bet on quantum commercialization; a 50–70% drawdown requires no deterioration in fundamentals.
3. **Massive dilution already banked.** Shares 34.7M → 263.3M (**+659%**) in twelve months. The F-Score's "no dilution" pass is false.
4. **Burn is accelerating, not converging.** FCF: −$134.9M (FY24) → −$235.4M (FY25, +74%) → −$126.4M in Q3-26 alone (worst quarter on record). FCF margin −1,270% TTM.
5. **Quality of earnings is opaque.** A single quarter shows a **$484.7M stock-based-compensation add-back** (Q3-26) while SG&A was only $9.3M — internally inconsistent. Equity comp is clearly enormous and is masking underlying cash economics.
6. **Possible $223M of buybacks while burning cash.** Q2-26 (−$92.0M) and Q3-26 (−$130.8M) `share_repurchase` line items imply repurchases during a cash
