# Fin Risk Analyst

- Symbol: NVDA
- Elapsed: 37.9s

---
## NVIDIA Corporation (NVDA) — Financial Risk Assessment
*Data as of FY2026 annual results (period end 2026-01-25, filed 2026-02-25) unless noted*

---

### 1. Credit Risk Assessment: **INVESTMENT GRADE (High Quality — AA tier)**

NVDA is a **net-cash, essentially debt-free** balance sheet with extraordinary coverage. Total debt of $11.4B sits against $62.6B of cash and short-term investments — a **net cash position of ~$51.1B** (~25% of total assets). Interest expense of $259M against EBIT of $141.7B yields **interest coverage of 503x**.

External ratings corroborate the internal metrics: **Moody's upgraded NVDA to Aa1** (from Aa2, January 2026, positive outlook) and **S&P carries AA- with a positive outlook**. There is no CDS spread data available in the toolset, but at these ratings the market-implied default probability is negligible.

**Data conflict flagged:** The balance sheet reports `net_debt = $807M` while total debt ($11.412B) less cash & ST investments ($62.556B) = **–$51.1B**. The leverage module uses the latter. I treat NVDA as net-cash and note the $807M figure likely nets in a narrower cash definition. Either way, the conclusion is unchanged. Also note total debt ($11.412B) exceeds ST+LT debt line items ($0.999B + $7.469B = $8.468B); the ~$2.9B difference is likely finance leases.

---

### 2. Key Financial Risk Metrics

| Metric | FY2026 | FY2025 | FY2024 | Assessment |
|---|---|---|---|---|
| Revenue ($B) | 215.94 | 130.50 | 60.92 | +65% YoY |
| Gross margin | 71.1% | 75.0% | 72.7% | **–390bps YoY** ⚠ |
| Operating margin | 60.4% | 62.4% | 54.1% | High but peaking |
| EBITDA ($B) | 144.55 | 86.14 | 35.58 | |
| **Debt / Equity** | **0.07** | 0.13 | 0.26 | Very low |
| **Net debt / EBITDA** | **–0.35x (net cash)** | –0.02x | 0.11x | Excellent |
| **Interest coverage (EBIT/int.)** | **503x** | 341x | 133x | Exceptional |
| Debt / Assets | 0.06 | 0.09 | 0.17 | |
| **Current ratio** | **3.91** | 4.44 | 4.17 | Strong |
| **Quick ratio** | **3.24** | 3.88 | 3.67 | Strong |
| Cash ratio | 1.94 | 2.39 | 2.44 | |
| Working capital ($B) | 93.44 | 62.08 | 33.71 | |
| **Altman Z-Score** | **6.75 (Safe)** | — | — | Well above 2.99 |
| **Piotroski F-Score** | **5 / 9 (Moderate)** | — | — | ⚠ See red flags |
| **FCF ($B)** | **96.68** | 60.85 | 27.02 | |
| FCF margin | 44.8% | 46.6% | 44.4% | Stable |
| **FCF yield** | **3.09%** (or **2.04%** — see note) | — | — | Thin |
| Capex / revenue | 2.8% | 2.5% | 1.8% | Asset-light |

**Peer comparison (latest annual, leverage module):**

| | NVDA | AVGO | TSM |
|---|---|---|---|
| Debt/Equity | 0.07 | 0.51 | 0.20 |
| Net debt/EBITDA | –0.35x | 0.45x | –0.75x |
| Interest coverage | 503x | 18.2x | 156.5x |
| Operating margin | 60.4% | 51.4% | 50.8% |

NVDA has the strongest balance sheet in its semiconductor peer group on every leverage and coverage dimension.

**FCF yield note:** The tool uses a ~$3.13T market cap, implying a price of ~$127.53 which is **stale** relative to the price history (close $194.79 on 2026-02-25). On that newer price the market cap is ~$4.74T and FCF yield falls to **~2.04%**. Both figures are low — the market is capitalizing FCF at 32–49x.

---

### 3. Market Risk Profile — **the dominant risk axis**

| Metric | Value | Interpretation |
|---|---|---|
| Annualised volatility (504d) | **47.9%** | ~3x a broad index; extreme |
| Beta vs SPY | **2.31** (profile beta 2.32) | Amplifies market moves >2x |
| Max drawdown (504d) | **–47.5%** | A near-halving occurred in the window |
| Sharpe ratio (0% rf) | **–0.07** | ⚠ Poor risk-adjusted return over window |
| Price range (12m, closes) | $93.92 → $206.22 | Current $194.79, ~5.6% off high |

The realised path confirms the profile: NVDA fell from $133.87 (21-Feb-2025) to $93.92 (4-Apr-2025) — **–29.8% in six weeks** — and again from $206.22 (29-Oct-2025) to $171.21 (5-Feb-2026), **–17.0%**. Both were recovered, but the amplitude is the point: this is an equity with **structural drawdown risk of 40–50% in any market-wide risk-off event** (beta 2.3 × a 20% market decline ≈ –46%).

**Caveat on Sharpe:** the –0.07 reading is highly window-sensitive and appears to capture a period of sideways-to-lower drift after earlier gains. I would not read it as evidence of poor long-run returns, but it does confirm that the recent risk-adjusted reward has been poor relative to the volatility borne.

---

### 4. Downside Scenario Analysis — revenue decline scenarios

Model holds opex (R&D + SG&A = $23.1B) largely fixed in year one, with tax at the implied ~15–16% rate, and models working capital release as revenue falls.

| Scenario | Revenue | Gross margin | EBIT | Net income | EPS | Interest cov. | FCF | Net debt/EBITDA |
|---|---|---|---|---|---|---|---|---|
| **Base FY26** | $215.9B | 71.1% | $130.4B | $120.1B | $4.90 | 503x | $96.7B | –0.35x |
| **–20% (moderate downturn)** | $172.8B | 67% | $92.7B | ~$77.6B | ~$3.18 | ~358x | ~$82B | net cash |
| **–35% (AI capex digestion)** | $140.4B | 60% | ~$63.2B | ~$52.9B | ~$2.17 | ~244x | ~$57B | net cash |
| **–50% (severe AI capex bust)** | $108.0B | 50% | ~$36.0B | ~$30.2B | ~$1.24 | ~139x | ~$35B | net cash |

**Conclusion:** Even a **50% revenue collapse** leaves NVDA solidly profitable, with $139x interest coverage, positive FCF, and a net-cash balance sheet. **There is no plausible operating scenario in which NVDA breaches a covenant, faces a refinancing cliff, or approaches distress.** Solvency risk is effectively nil.

**The real transmission mechanism is valuation, not credit.** At ~39x trailing earnings (on the current ~$4.7T market cap), a –20% revenue outcome with gross margin compression and multiple de-rating to 20x would imply an equity value near $1.55T — a **~67% drawdown from current levels**. This is the scenario a portfolio risk framework should be sized against, not default risk.

**Quality-of-earnings caveat:** Implied pretax income is ~$141B versus EBIT of $130.4B, meaning ~$11B of non-operating income sits above the tax line (interest income on the cash pile plus investment gains). That income is **not durable in a downturn** — a further ~$2–3B headwind to net income (not EBIT) beyond the model above. The precise composition is not itemizable from available data — **data gap**.

---

### 5. Overall Financial Risk Rating: **LOW**

Split by risk type:
- **Credit / solvency risk: LOW** (net cash, 503x coverage, AA-tier ratings, Z-score 6.75)
- **Liquidity risk: LOW** (current 3.91, cash ratio 1.94, $93.4B working capital, cash covers total debt 5.5x)
- **FCF sustainability: LOW-MODERATE** (44.8% FCF margin, stable; but 2.0–3.1% yield offers thin cash-return cushion and the F-score shows deteriorating conversion)
- **Equity market risk: HIGH** (48% vol, 2.31 beta, 47.5% historical max drawdown)

Composite: **Low financial/credit risk, High market risk.** The company cannot be killed by its balance sheet; it can be repriced violently by its equity multiple.

---

### 6. Key Red Flags

1. **Piotroski F-Score of only 5/9 despite record profits** — the signal is deterioration from a high base, not weakness: accruals quality failed (CFO $102.7B / NI $120.1B = **0.86 < 1**), ROA declined, gross margin declined, asset turnover declined. Earnings are outrunning cash conversion.
2. **Working capital absorption of –$15.9B** (vs –$9.4B prior year). Inventory **+112% YoY** ($10.1B → $21.4B) and receivables **+67%** ($23.1B → $38.5B). Inventory days stretched from ~86 to ~95. If AI demand inflects, this is the primary write-down exposure. DSO is flat at ~65 days, so receivables growth is volume-consistent rather than a collection problem.
3. **Gross margin compression** of 390bps (75.0% → 71.1%). Mix shift and pricing pressure are already visible at the top of the cycle.
4. **Valuation-dependent capital returns:** $40.1B buyback + $1.0B dividends in FY26 executed near peak multiples (~39x earnings). Fully FCF-funded (no credit risk), but this is a **capital-allocation risk at the equity level** — repurchases at high multiples destroy value if the multiple compresses.
5. **Concentration / cyclicality:** revenue is dominated by hyperscaler AI capex, which is discretionary and lumpy. Customer-concentration disclosure is **not available in the provided data** — flagged as a data gap, but it is the single largest driver of the –35%/–50% scenarios.
6. **Extreme equity volatility** (47.9% annualised, beta 2.31). Any position sizing should assume a 40%+ drawdown is a routine, not tail, event.

**Explicit data gaps:** no debt maturity schedule (refinancing risk assessed as negligible given net cash, but not schedule-verified); no CDS spreads; no quantifiable customer-concentration data; no peer cost-of-capital/EV-EBITDA multiples; the profile `price` field ($127.53) is stale versus the price history ($194.79), which shifts FCF yield between 2.0% and 3.1%; and one low-reliability source referenced an S&P CreditWatch-negative action that I could **not verify** and therefore do not incorporate.
