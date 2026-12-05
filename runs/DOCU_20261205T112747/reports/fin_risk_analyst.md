# Fin Risk Analyst

- Symbol: DOCU
- Elapsed: 76.9s

---
# DOCU — Financial Risk Assessment

**As of:** latest reported quarter FY27-Q3 (period end 2026-10-31, filed 2026-12-04) · Price $88.28 · Market cap $16.50B · US Treasury curve as of 2026-12-05 (2Y 4.68% / 10Y 4.97%, 2s10s +29bp, not inverted)

---

## 1. Credit Risk Assessment

**Rating: INVESTMENT GRADE (strong)** — net cash, negligible debt service, no refinancing exposure.

DocuSign carries essentially no financial leverage. Total debt of $185.1M against $867.0M cash and short-term investments produces **net cash of ~$682M** (leverage tool) and net debt/EBITDA of **−1.51x**. Critically, the balance sheet reports **$0 short-term debt and $0 long-term debt** — the $185M in "total debt" is therefore almost certainly operating lease liabilities, not funded borrowing. Interest expense is $2.3M TTM against $456M TTM EBIT, an **interest coverage of ~117x**.

There is **no refinancing cliff**: nothing matures, no revolver is drawn, and no covenant structure is at risk because there is no funded debt. I found **no public credit rating**, which is consistent with the absence of rated debt rather than a signal of weakness.

The one structural caution: **equity is thin relative to the balance sheet** ($1.92B book equity on $4.23B assets) because of **accumulated retained earnings of −$1.86B** from historical losses. This is an artifact of GAAP loss history plus stock-based compensation, not of debt-funded expansion. Equity/assets of 0.45 and assets/liabilities of 1.83 are adequate, not strong.

---

## 2. Key Financial Risk Metrics

| Metric | Value | Assessment |
|---|---|---|
| Debt/Equity | 0.10 | Very low |
| Net debt/EBITDA | **−1.51x** (net cash ~$682M) | Net cash |
| Interest coverage | 117x | No constraint |
| Debt/Assets | 0.04 | Minimal |
| Current ratio | **0.73** | Below 1 — see note |
| Quick ratio | 0.73 | No inventory |
| Cash ratio | 0.43 | Adequate |
| Working capital | **−$548.6M** | Negative |
| Cash | $867.0M | Net cash positive |
| Altman Z-Score | **0.75 "Distress"** | **False signal — see below** |
| Altman Z (market-cap X4) | **≈4.5 "Safe"** | Corrected reading |
| Piotroski F-Score | **6 / 9** (Moderate) | Artifact-depressed |
| FCF yield (FY26, tool) | 5.86% | |
| **FCF yield (TTM, current mcap)** | **7.67%** | Strong |
| **FCF yield ex-SBC (TTM)** | **4.07%** | Still healthy |

**Two metrics require interpretation, and misreading either would invert the conclusion:**

**Altman Z of 0.75 is not a distress signal.** Its X4 term uses *book* equity ($1.92B / $2.31B liabilities = 0.83) instead of market capitalization ($16.50B). Substituting market cap gives X4 = 7.14 and a **Z of ≈4.5 — comfortably in the safe zone**. The X2 term (retained earnings/assets = −0.44) and X1 term (working capital/assets = −0.13) are both penalties for the same benign feature: large deferred revenue sits in current liabilities while historical losses and SBC suppress retained earnings. Z-score has no predictive validity for a net-cash, 79%-gross-margin subscription business.

**Current ratio of 0.73 reflects deferred revenue, not illiquidity.** DocuSign bills customers annually in advance; that cash is collected upfront and the obligation sits in current liabilities. The company converts revenue to cash at a 36% operating cash flow margin — the opposite of a liquidity problem. *(Data gap: the balance sheet feed does not itemize deferred revenue, so I cannot give a precise ex-deferred-revenue current ratio. On a typical ~$1.3–1.4B current deferred revenue balance, the adjusted ratio would be roughly 2.0–2.2x — an estimate, not a reported figure.)*

**Piotroski 6/9 understates strength.** Two of the three failed tests are artifacts: F3 (ROA improvement) fails only because FY25 ROA was inflated by a ~$900M one-time tax valuation-allowance release, and F6 (positive equity change) fails because buybacks reduce equity. Adjusted for these, the underlying score is ~8/9.

---

## 3. Market Risk Profile

| Metric | DOCU | Context |
|---|---|---|
| Annualised volatility (3Y) | **51.9%** | ~3.5x a typical large-cap |
| Beta vs SPY (3Y daily) | 0.931 | Profile beta 0.793 (5Y monthly) |
| Max drawdown (3Y) | **−61.0%** | Severe |
| Sharpe ratio | 0.474 | Mediocre |
| Sortino ratio | **Not available** | Data gap |

**The key market-risk insight is the divergence between beta and volatility.** Beta of 0.79–0.93 suggests DOCU is *less* sensitive than the market to broad drawdowns — but 51.9% annualised volatility and a 61% peak-to-trough loss say otherwise. The risk here is **idiosyncratic, not systematic**: DOCU does not track the index down, it gets repriced on company-specific news (growth deceleration, AI disruption to e-signature, guidance). A market-hedged position does **not** protect you. Position sizing must be driven by the 52% vol number, not the sub-1.0 beta.

A Sharpe of 0.474 on a 0% risk-free assumption is weak — and with the actual 2Y at 4.68%, the **excess-return Sharpe is roughly 0.15**, meaning DOCU has delivered barely any return per unit of risk over three years. Sortino is unavailable, so downside-deviation risk-adjusted quality cannot be formally assessed.

---

## 4. Downside Scenario Analysis — Revenue −20%

Applied to TTM revenue of **$3,440M** (FY26 $3,220M + 8.9% TTM growth). TTM gross margin 79.8%; TTM operating income $456M (13.3%); TTM FCF $1,266M; TTM SBC $595M.

| Line item | Base (TTM) | −20% Revenue (moderate) | −30% (severe stress) |
|---|---|---|---|
| Revenue | $3,440M | $2,752M | $2,408M |
| Gross margin | 79.8% | 77.5% (cloud cost deleverage) | 76.0% |
| Gross profit | $2,746M | $2,133M | $1,830M |
| Opex (incl. SBC) | $2,290M | $2,061M (−10% cut) | $1,950M (−15% cut) |
| **Operating income** | **$456M** | **+$72M** | **−$120M** |
| Operating margin | 13.3% | 2.6% | −5.0% |
| Interest coverage | 117x | ~35x | ~negative EBIT |
| **FCF** | **$1,266M** | **~$550–650M** | **~$250–350M** |
| FCF ex-SBC | $671M | ~$100–200M | ~−$150M |
| Net cash | $682M | $682M + FCF | $682M + FCF |

**Verdict on the downside: no solvency event, no covenant breach, no refinancing risk.** Even in the severe −30% case the company remains net cash, generates positive reported FCF, and has **multi-year runway with zero debt to service**. Cash runway is effectively infinite in both scenarios — the constraint is never liquidity, it is equity valuation.

**The real downside transmission channel is equity repricing, not credit.** With 52% volatility, a −20% revenue scenario would plausibly compress the multiple far more than it damages the balance sheet — a repeat of the 61% drawdown already observed. Note also that **TTM buybacks of $1,168M equal 92% of TTM FCF** (and 174% of FCF ex-SBC), which has already drawn cash down from $963.5M to $867.0M. That is affordable but leaves less cushion than the headline net-cash figure implies; management would need to suspend buybacks in a downturn, which they have shown willingness to do.

**Historical evidence supports the cost-flexibility assumption:** FY23 operating margin was −3.5%, and management restored it to +1.2% in FY24 and +9.3% in FY26 without sacrificing growth. This is a demonstrated cost-discipline track record, which materially de-risks the scenario above.

---

## 5. Overall Financial Risk Rating

# LOW

**Rationale:** Net cash of ~$682M, 117x interest coverage, no funded debt, no maturities, 7.7% TTM FCF yield, and 79.8% gross margins make balance-sheet failure a remote scenario. Even a −30% revenue shock leaves the company solvent and cash-generative.

**Important qualifier:** "Low financial risk" is **not** "low investment risk." The equity is high-risk (52% vol, −61% max drawdown, Sharpe ~0.47, excess-return Sharpe ~0.15). This is a **strong balance sheet attached to a volatile, sentiment-driven equity** — the risk is entirely in the multiple, not the liabilities.

---

## 6. Key Red Flags

1. **Stock-based compensation is 19.3% of FY26 revenue ($622M) — the single largest quality issue.** Reported FCF of $1,266M TTM overstates distributable cash by ~$595M. FCF ex-SBC is **$671M (19.5% margin)**, and the FCF yield falls from 7.67% to **4.07%**. Any valuation or coverage model built on headline FCF is ~47% too optimistic. This is real dilution risk transferred to shareholders rather than a cash cost.

2. **Buybacks of $1,168M TTM = 92% of FCF, 174% of FCF ex-SBC.** Cash has declined from $963.5M to $867.0M. Sustainable only while FCF holds; it consumes the very cushion that makes the downside benign. Buybacks are the mechanism by which the net-cash position erodes.

3. **Altman Z-Score of 0.75 flags "Distress" and will trip automated screens.** It is a false positive (market-cap-adjusted Z ≈4.5). Any quant screen using the raw Z will systematically misclassify DOCU as a distressed credit — worth flagging to the desk.

4. **Negative retained earnings of −$1.86B and thin book equity ($1.92B, equity/assets 0.45).** No near-term consequence given zero debt, but it removes the equity buffer that would matter if leverage were ever added.

5. **FY25 net income of $1,069M is not repeatable** — it includes a ~$900M one-time tax valuation-allowance release against only $200M of operating income. Growth-rate and ROA trend analyses anchored on FY25 will be wrong in both directions (this is what depressed the F-score).

6. **Structural negative working capital (−$548.6M) and current ratio of 0.73** are deferred-revenue artifacts, benign for a subscription model — but they mean traditional liquidity screens will also misclassify DOCU.

7. **Idiosyncratic equity risk is not hedgeable via index shorts.** Beta of 0.79–0.93 badly understates 51.9% realised volatility. Risk limits should be set off volatility, not beta.

**Qualitative risk not quantifiable from these tools:** concentration of the core e-signature franchise and its exposure to AI-native contract tooling. Growth has decelerated from 20%+ historically to ~9.5% (FY27-Q3 revenue $896.9M, +9.6% YoY), though it has **modestly re-accelerated** across the last four quarters (+7.8% → +8.7% → +9.4% → +9.6%) alongside a sharp margin expansion (operating margin 10.4% → 15.6% YoY). This trajectory argues against imminent disruption, but it is the thesis-level risk, not a balance-sheet one.

---

### Data Gaps — Explicitly Flagged
- **Peer comparables unavailable.** The sector-peers tool returned mega-cap Technology names (AAPL, NVDA, MSFT, AVGO) rather than application-software comparables. No relative leverage/multiple benchmarking was possible; all conclusions above are absolute, not relative.
- **Sortino ratio not provided** by the volatility tool.
- **Deferred revenue not itemized** in the balance sheet feed, so the ex-deferred-revenue current ratio is an estimate.
- **No credit rating or CDS spread available** — consistent with the absence of rated debt.
- **Market cap discrepancy:** the FCF-yield tool used $18.07B; current market cap is $16.50B. I report both (5.86% tool vs. 7.67% TTM on current market cap) and treat the tool figure as stale.
