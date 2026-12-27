# Fin Risk Analyst

- Symbol: NVDA
- Elapsed: 60.1s

---
## NVIDIA Corporation (NVDA) — Financial Risk Assessment
**Data as of FY2026 10-K (period ended 2026-01-25, filed 2026-02-25); market data through 2026-02-20.**

---

### 1. Credit Risk Assessment — **INVESTMENT GRADE (high)**

| Item | Value | Read |
|---|---|---|
| Debt/Equity (book) | **0.07x** | Essentially unlevered |
| Net debt / EBITDA | **−0.35x** (net cash **$51.1B**) | Debt $11.4B vs cash+ST inv $62.6B |
| Interest coverage (EBIT/Int.) | **503x** ($130.4B / $259M) | Nominal |
| Altman Z-Score | **6.75 (Safe)**, X4=3.18 on *book* equity | With market equity the score would be far higher |
| Piotroski F-Score | **5/9 (Moderate)** | Deceleration, not distress — see §2 |
| Ratings | **S&P AA- (negative outlook, cut from AA, Dec-2026)**, **Moody's Aa1 (stable)** | Downgrade driven by *governance/management oversight*, not balance-sheet deterioration |

**Verdict:** Probability of bankruptcy or covenant stress is negligible. There is no refinancing cliff: $1.0B short-term + $7.5B long-term debt against $62.6B cash and $96.7B annual FCF. Interest expense is a rounding error. Credit risk is **not** the binding constraint on this name — equity/market risk is.

---

### 2. Key Financial Risk Metrics

| Metric | FY2026 | FY2025 | Trend |
|---|---|---|---|
| Revenue | $215.9B | $130.5B | +65.5% (but decelerating from +114%) |
| Gross margin | **71.1%** | 75.0% | ▼ −3.9pt |
| Operating margin | 60.4% | 62.4% | ▼ |
| Net margin | 55.6% | 55.8% | flat |
| ROA | **58.1%** | 65.3% | ▼ |
| Asset turnover | 1.04x | 1.17x | ▼ |
| Current ratio | **3.91x** | 4.44x | strong |
| Quick ratio | 3.24x | — | strong |
| Cash ratio | 1.94x | — | strong |
| Working capital | **$93.4B** | $62.1B | ▲ |
| Liabilities / assets | 23.9% | 28.9% | ▲ improving |
| FCF | **$96.7B** | $60.9B | ▲ |
| FCF margin | 44.8% | 46.6% | ▼ slightly |
| FCF yield (mkt cap $4.61T) | **2.10%** | — | low absolute |
| Capex | $6.0B | $3.2B | ▲ (still only 2.8% of revenue) |

**F-Score decomposition (why 5/9):** points earned for positive ROA, positive operating cash flow, lower leverage, positive equity change, no dilution (shares 24.56B → 24.36B). Points **lost** for ROA improvement (0), accruals quality (0), gross margin improvement (0), asset turnover improvement (0) — i.e., every metric is still *excellent in absolute terms* but *decelerating year-over-year*. This is a "peak-growth" signature, not a solvency signal.

**Liquidity:** Cash runway is not a meaningful constraint — the company generates +$96.7B FCF annually and holds $62.6B cash. Even with a 40% revenue collapse, FCF stays positive (see §4). Undrawn revolving capacity is not disclosed by the tools (**data gap**).

---

### 3. Market Risk Profile

| Metric | Value | Comment |
|---|---|---|
| Annualised volatility (252d) | **59.9%** | ~3.5x market |
| Beta vs SPY | **2.58** (profile: 2.32) | A 10% index drawdown ≈ 25% NVDA drawdown |
| Max drawdown (tool, 3yr) | **−50.1%** | In-window peak-to-trough observed: $153.13→$93.92 = −38.7%; 50% is conservative/longer-history |
| Sharpe (tool) | **−0.138** | ⚠️ **Inconsistent** — adj. close rose 139.52→189.07 (+35.5%) over the trailing 252 sessions. Treat Sharpe as unreliable |
| Sortino | **Not available** | Data gap |
| Trailing 12m return | **+35.5%** | |
| Current vs. 2025-10-29 peak ($206.22) | **−8.3%** | Drawdown to $171.21 (2026-02-05) = −17.0%, fully retraced |

Market risk is **where the risk actually lives**: a 60%-vol, 2.6-beta stock with a 2.1% FCF yield is priced for sustained hyper-growth. Multiple compression, not default, is the plausible loss mechanism.

---

### 4. Downside Scenario Analysis — Revenue −20%

**Baseline cost structure:** COGS 28.9% of revenue (variable), operating expenses $23.1B (10.7% of revenue — largely R&D, semi-fixed), D&A $2.8B, interest $0.26B.

| Scenario | Revenue | Gross profit | EBIT | Op. margin | Interest cov. | Net income | FCF | Net cash |
|---|---|---|---|---|---|---|---|---|
| **Base FY2026** | $215.9B | $153.5B | $130.4B | 60.4% | 503x | $120.1B | $96.7B | +$51.1B |
| **−20% revenue** | $172.8B | $122.8B | **$99.7B** | 57.7% | **385x** | ~$91.8B | **~$74B** | +$51.1B |
| **−40% revenue** | $129.6B | $92.1B | **$69.0B** | 53.2% | **266x** | ~$63.5B | ~$51B | +$51.1B |
| **−60% revenue** | $86.4B | $61.4B | **$38.3B** | 44.3% | 148x | ~$35.3B | ~$28B | +$51.1B |

**Break-even revenue ≈ $32.5B (−85%)** at the current cost base. Z-Score would remain in the safe zone (>6) in every scenario above; debt of $11.4B is ~7x covered by *one year* of −20% scenario FCF.

**The real downside is not the P&L — it is the off-balance-sheet commitment book.** Per the FY2026 10-K, outstanding inventory purchase plus long-term supply and capacity obligations total **$95.2B** (= 44% of revenue, 1.52x cash, 61% of book equity). In a demand shock these convert from "variable" to "take-or-pay": each 10% of commitments that must be honoured with no matching revenue is a ~$9.5B cash call — roughly 10% of one year's FCF and 15% of cash. Two consecutive bad years would begin to impair the fortress balance sheet. Additionally, a 15% inventory write-down on the $21.4B balance = $3.2B (immaterial to earnings, material to *credibility* of the margin).

**Receivables stress:** $38.5B receivables (DSO 65 days) against a concentrated, partly leveraged customer base — a counterparty failure cascades directly.

---

### 5. Overall Financial Risk Rating: **MODERATE**

Split rating, stated explicitly:
- **Balance-sheet / credit risk: LOW.** AA-/Aa1, net cash, 503x coverage, $93.4B working capital, near-zero refinancing risk, positive FCF under an −85% revenue shock.
- **Equity market risk: HIGH.** 60% vol, 2.58 beta, 2.1% FCF yield, 50% historical max drawdown, fully priced for continuation of a +65% growth year.
- **Business-model concentration risk: ELEVATED.** Customer concentration and the $95.2B commitment book are the two channels through which an AI-capex pause becomes a *financial* (not just a *price*) event.

---

### 6. Key Red Flags

1. **$95.2B supply/capacity commitments** — 1.5x cash, 44% of revenue. Largest single risk factor; not captured in Z-Score, D/E, or any tool metric. Converts fixed-cost structure in a downturn.
2. **Customer concentration: top 2 customers = 36% of FY2026 revenue, top 3 = 44%** (and a later 10-Q, outside this data window, reportedly shows top-5 receivables at 70%). Revenue and receivables risk are correlated to a handful of hyperscalers/neoclouds.
3. **Inventory +112% YoY ($10.1B→$21.4B) vs revenue +65%**; inventory days 125 vs 113. Precedent: $4.5B H20 excess-inventory charge in FY2026 Q1. Obsolescence risk is real and recurring.
4. **Negative accruals quality**: net income $120.1B exceeds operating cash flow $102.7B by **$17.3B**, with a $15.9B working-capital drag. Earnings are running ahead of cash — the classic late-cycle signature.
5. **S&P negative outlook (AA-, cut from AA)** on governance/management oversight — a non-financial trigger that can re-rate the credit regardless of fundamentals.
6. **Margin and efficiency compression**: gross margin −3.9pt, ROA 65%→58%, asset turnover 1.17→1.04. Growth is now costing more.
7. **Valuation-driven downside asymmetry**: beta 2.58 with a 2.1% FCF yield means the loss distribution is dominated by multiple compression, not credit events.

---

### Data Gaps & Methodology Notes (explicit)
- **Market cap inconsistency:** profile shows price $141.83 / cap $3.40T (stale); last close in price history is **$189.07**, implying ~$4.61T cap on 24.36B shares. FCF yield is therefore **2.10%** on current price vs. the tool's **2.78%** on stale cap. Both shown.
- **Net debt inconsistency:** balance-sheet field reports net debt $807M, but total debt $11.41B less cash $62.56B = **−$51.1B net cash**; leverage tool confirms net cash. Net cash figure used; the $807M field appears to exclude short-term investments.
- **Debt components** ($1.0B ST + $7.5B LT = $8.5B) do not reconcile to total debt $11.4B — residual likely leases/finance obligations. Immaterial at this scale.
- **Missing:** CDS spreads, Sortino ratio, undrawn revolver capacity, peer leverage multiples (peer set not retrieved), quarterly granularity for cash-burn trend. Sharpe ratio internally inconsistent and excluded from conclusions.
- **Price history** starts 2023-01-03 (3.1 years), so the reported 50.09% max drawdown cannot be fully verified in-window (in-window max was −38.7%).
