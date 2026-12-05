# Fin Risk Analyst

- Symbol: NVDA
- Elapsed: 92.8s

---
## NVIDIA Corporation (NVDA) — Financial Risk Assessment
*Data as of 2026-12-04 (price) / FY2026 10-K balance sheet (period end 2026-01-25) / quarterly through Q3 FY2027 (2026-10-25). All figures USD.*

---

### 1. Credit Risk Assessment — **INVESTMENT GRADE (highest tier)**

NVDA is, on a solvency basis, one of the strongest balance sheets in the S&P 500 and effectively has **no credit risk**. Total debt of $11.4B against $62.6B of cash and short-term investments = **net cash of ~$51.1B**. Interest expense was $259M in FY2026 and **$0 in Q3 FY2027** — the company is a net interest *earner*, so interest coverage is not a meaningful constraint (503x per tool; economically infinite). Gross debt/EBITDA is **0.08x on FY2026 and 0.04x on trailing-twelve-month (TTM) EBITDA of $275.4B**. There is no refinancing cliff (short-term debt $999M vs. $62.6B cash), no covenant pressure plausible at any operating scenario, and shareholders were returned $75.6B in the first nine months of FY2027 (buybacks $63.3B, dividends $12.3B) against $113.8B of FCF — a 66% payout with full internal funding.

The genuine credit-adjacent risk here is **counterparty, not balance-sheet**: FY2026 10-K disclosure shows two direct customers at 22% and 14% of revenue (36% combined), with third-party analyses citing 44% across three customers and up to 61% across four (unverified — see gaps). Receivables of $38.5B plus a reported practice of supporting customer financing means NVDA's receivable quality is levered to its customers' ability to raise capital. That is the transmission channel for an AI-capex shock, and it hits the *equity*, not the bond.

### 2. Key Financial Risk Metrics

| Metric | Value | Read |
|---|---|---|
| Debt / Equity | 0.07x | Trivial |
| Debt / Assets | 0.06x | Trivial |
| Net debt / EBITDA | **-0.35x (FY26)** / -0.19x (TTM) | Net cash |
| Gross debt / EBITDA | 0.08x / 0.04x TTM | Trivial |
| Interest coverage (EBIT/int.) | 503x (FY26); 0 in Q3 FY27 | Not a constraint |
| Current ratio | 3.91x | Very strong |
| Quick ratio | 3.24x | Very strong |
| Cash ratio | 1.94x | Very strong |
| Working capital | $93.4B | — |
| Cash / total liabilities | 1.26x | Cash alone covers all liabilities |
| Altman Z-Score | **6.75 — Safe** (book-equity basis; ~21x higher on market equity) | No distress signal |
| Piotroski F-Score | **5 / 9 — Moderate** | Growth-quality flags, see below |
| FCF (FY26 / TTM) | $96.7B / $148.7B | — |
| FCF yield | 2.84% (tool, FY26 basis) / **4.45% TTM** | Tool basis is 3 quarters stale |
| FCF / net income (TTM) | 65.7% | Adequate, but deteriorating |
| SBC / revenue (FY26) | 3.0% | Low, not a red flag |

**Why F-Score is only 5** — all four failures are symptoms of hyper-growth, not weakness: ROA did not improve (asset base doubled, $111.6B → $206.8B), accruals quality failed (net income exceeded operating cash flow), gross margin fell at the annual level (75.0% → 71.1%), and asset turnover fell. Quarterly gross margin has since stabilized at **~74.8–75.0%**, so the annual margin decline reflects the H1 FY2026 H100 ramp, not structural erosion.

### 3. Market Risk Profile — **HIGH (the binding constraint)**

| Metric | Value |
|---|---|
| Annualised volatility (756d) | **50.5%** |
| Beta vs SPY | 2.06 (tool) / 2.25 (profile) |
| Max drawdown, 3yr | **-47.53%** |
| Sharpe ratio | 0.277 *(see caveat)* |
| Sortino ratio | Not returned by tool — **gap** |
| 3yr price CAGR | +44.0%/yr ($46.56 → $138.81) |
| 52-week range | $124.30 – $242.98 |
| Current vs. 2026 peak | **-41.9%** (from $238.86 close, 2026-10-06) |

A live, realized stress event: NVDA peaked at $242.98 intraday on **2026-10-06** and fell to $125.33 on **2026-11-20 (−47.5%)**, rebounded +31% to $164.79, and now sits at $138.81. Volume spiked to 748M shares on 2026-11-12 and 633M on 2026-11-20. A 2.06 beta means a 20% index drawdown maps to roughly a **41% NVDA drawdown** — and that is not hypothetical, it just happened.

**Caveat:** the reported Sharpe of 0.277 is internally inconsistent with a 44%/yr three-year CAGR at 50.5% vol (implied ~0.87). I treat the Sharpe figure as unreliable rather than as evidence of poor risk-adjusted returns; the drawdown and volatility figures are corroborated directly by the price series and are the ones to rely on.

Critically, the drawdown was **pure multiple compression, not fundamental deterioration**. Sequential revenue: $57.1B → $68.1B → $81.6B → $96.2B → $115.8B (+19.5%, +19.8%, +17.9%, +20.4%). Operating margin expanded to 66.9%. The de-rating from ~29x to **14.8x TTM earnings** (−50%) is a discount-rate/sentiment event, consistent with a 10Y at 4.97% and 30Y at 5.34% (2Y-10Y +29bp, not inverted): higher-for-longer rates are the active valuation headwind.

**Valuation on current TTM (computed from tool data, not the stale FY26 tool output):** market cap $3,345B ÷ TTM net income $226.3B = **14.8x P/E**; EV $3,294B ÷ TTM EBITDA $275.4B = **12.0x EV/EBITDA**; FCF yield **4.45%**. The stock is no longer expensive on trailing numbers.

### 4. Downside Scenario Analysis — Revenue −20%

Base: TTM revenue $361.8B, gross margin 74.9%, TTM operating income $239.1B (66.1% margin), operating expense ~$32.0B, D&A $4.2B, ETR ~8%.

| | Base (TTM) | Case A: −20% rev, GM 74%, opex flat | Case B: −20% rev, GM 62%, opex flat | Severe: −40% rev, GM 70% |
|---|---|---|---|---|
| Revenue | 361.8 | 289.4 | 289.4 | 217.1 |
| Gross profit | 271.1 | 214.2 | 179.4 | 152.0 |
| Operating income | 239.1 | 182.2 | 147.4 | 120.0 |
| EBITDA | 275.4 | 186.4 | 151.6 | 124.2 |
| Gross debt/EBITDA | 0.04x | 0.06x | 0.08x | 0.09x |
| Net debt/EBITDA | Net cash | Net cash | Net cash | Net cash |
| Interest coverage | >500x | >500x | >500x | ~460x |
| Est. FCF | 148.7 | ~110 | ~89 | ~72 |
| **Equity downside at constant 14.8x** | — | **−24% → $106** | **−36% → $89** | **−46% → $75** |
| **Equity downside at 12x** | — | **−40% → $83** | **−51% → $68** | **−59% → $57** |

**The critical read: revenue can fall 40% and the balance sheet does not move a letter grade.** There is no scenario in which leverage, coverage, or liquidity becomes a risk. The entire downside transmits through the *equity multiple and earnings*, not through solvency. Conversely, at 14.8x trailing with net cash and 4.45% FCF yield, a meaningful amount of AI-capex disappointment already appears discounted — the −47.5% drawdown was the scenario, largely delivered.

### 5. Overall Financial Risk Rating: **LOW** (financial/credit) — **HIGH** (market/valuation)

Splitting the verdict is the honest answer: **solvency and liquidity risk are LOW (effectively nil)**, but **market risk is HIGH** (50.5% vol, 2.06 beta, a −47.5% drawdown delivered in seven weeks). Any investor sizing this position should size it to the volatility, not to the balance sheet. The balance sheet is not the risk; the price is.

### 6. Key Red Flags

1. **Customer concentration (the #1 risk).** 22% + 14% = 36% of FY2026 revenue from two direct customers; third-party sources allege 44% (top 3) to 61% (top 4), and that NVDA has agreed to backstop ~25% of customer loans (both **unverified**). Circular vendor-financing structure = counterparty credit risk concentrated in AI-startup and hyperscaler balance sheets, not NVDA's.
2. **Working-capital absorption / cash conversion.** Nine months FY2027 cumulative working capital drag of **−$46.8B**: Q1 +$3.5B, Q2 **−$30.7B**, Q3 −$19.6B. FCF/net income conversion fell to **36% in Q2 FY2027** (FCF $21.4B vs. NI $59.7B) and 67% in Q3. TTM conversion is 65.7%. Inventory grew +112% (to $21.4B) vs. revenue +65%; days inventory 125 vs. 113, and receivables +67% (in line with revenue). If demand pauses, this reverses into write-down risk on inventory and receivables — the FY2023 analogue saw gross margin fall from 64.9% to 56.9%.
3. **Non-operating earnings component.** TTM "EBIT" of $271.2B exceeds TTM operating income of $239.1B by **$32.1B (13%)**, well beyond plausible interest income on ~$60B cash. Likely unrealized gains on equity stakes; this income is not durable and would reverse in a downturn. I use operating income as the scenario base for this reason.
4. **Capital allocation at peak prices.** $63.3B of buybacks in nine months of FY2027 while the stock fell ~40% — average repurchase price is likely above the current $138.81. Not a solvency issue (funded from FCF) but a real value-destruction risk if the de-rating persists.
5. **Balance-sheet data is 10 months stale.** Leverage/liquidity ratios are computed on the FY2026 (2026-01-25) balance sheet, before $113.8B of FY2027 FCF and $75.6B of shareholder returns.
6. **Rate/duration sensitivity.** 50.5% vol with 2.06 beta in a 4.97%/5.34% long-yield environment. The observed multiple halving was the discount rate asserting itself.

### Data Gaps (explicitly flagged)

- **Credit rating and CDS spreads: not available** from any tool. I have not asserted a rating; the Investment Grade conclusion is derived from the stated ratios only.
- **Debt maturity schedule not itemized.** Total debt $11,412M vs. short-term $999M + long-term $7,469M = $8,468M; **~$2.9B is unexplained** (likely current lease/other obligations). Refinancing risk is immaterial regardless.
- **Net debt conflict between sources:** balance sheet shows $807M net debt; the leverage tool shows **−$51,144M** (= cash $62,556M − total debt $11,412M).
