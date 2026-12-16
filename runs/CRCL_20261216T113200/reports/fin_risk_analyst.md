# Fin Risk Analyst

- Symbol: CRCL
- Elapsed: 51.9s

---
## CRCL — Circle Internet Group | Complete Financial Risk Assessment

**Data note up front:** FY2025 (period end 2025-12-31, filed 2026-03-09) is the latest full audited period available from the statement tools. Summary-level Q2/Q3 2026 figures are drawn from press/web sources and are flagged as such. Two material data defects I had to correct for: (1) the profile's reported beta of **0.229** is a thin-history artifact (IPO 2025-06-04) and is contradicted by computed betas of 2.30–2.52; (2) market cap is reported as **$10.46bn** but 158.7m basic shares × $40.77 = **$6.47bn**. I present both throughout.

---

### 1. Credit Risk Assessment — **INVESTMENT GRADE (corporate entity)**

Circle is, at the corporate level, effectively **unlevered**. Total debt is **$36.8m**, entirely short-term, against **$1,526.6m of cash** — a **net cash position of $1,489.8m**. There is **no refinancing cliff, no revolving-line dependency, and no covenant architecture of consequence.** Debt service is not a risk factor: interest expense was **$1.2m** for the full year.

The alarming headline metrics are **artifacts of stablecoin pass-through accounting**, not distress signals — Circle consolidates ~$75bn of USDC reserve assets against the matching redeemable USDC liability:

| Reported metric | Value | Why it is misleading |
|---|---|---|
| Altman Z-Score | **0.072 "Distress"** | X1/X4/X5 are crushed by $78.7bn total assets (equity/assets 4.2%; asset turnover 0.035x). Banks/stablecoin issuers are structurally mis-scored by Altman. |
| Net debt / EBITDA | **59.5x** | Numerator is net *cash* (−$1.49bn); denominator EBITDA is −$25.0m. The ratio is mathematically meaningless. |
| Interest coverage | **−74.3x** | EBIT −$101.7m against $1.2m interest. Signature is negative on a barely-existent debt load. |
| Current ratio / cash ratio | **1.03x / 0.02x** | Reserves (assets) vs. USDC redemption claims (liabilities). The 0.02x "cash ratio" excludes restricted reserve assets and says nothing about corporate liquidity. |

**The genuine credit risk is not leverage — it is reserve backing and redeemability.** Equity/assets of 4.2% and a $1,292.7m accumulated deficit mean the buffer absorbing a reserve shortfall is thin relative to $75bn of redeemable claims. A USDC de-peg or reserve impairment is a tail event that conventional leverage ratios do not capture, and it would be a liability-side event, not an asset-side one.

**Solvency-relevant corporate test: cash $1,527m / total debt $37m = 41x.** Tangible equity (ex-$677m goodwill/intangibles) is **$2,654m**.

---

### 2. Key Financial Risk Metrics

| Metric | FY2023 | FY2024 | FY2025 | Read |
|---|---|---|---|---|
| Revenue ($m) | 1,450.5 | 1,676.3 | **2,746.6** | +63.8% YoY |
| Gross profit ($m) | 426.7 | 395.5 | **238.1** | **Falling on rising revenue** |
| **Gross margin** | 29.4% | 23.6% | **8.7%** | ⚠️ Severe structural compression |
| Operating income ($m) | 269.5 | 167.2 | **−91.1** | Turned negative |
| Operating margin | 18.6% | 10.0% | **−3.3%** | ⚠️ |
| Net income ($m) | 267.6 | 155.7 | **−69.5** | ⚠️ |
| EBITDA ($m) | 355.7 | 274.3 | **−25.0** | ⚠️ |
| Stock-based comp ($m) | 108.0 | 50.1 | **566.2** | ⚠️ 11x YoY |
| Operating cash flow ($m) | 139.6 | 344.6 | 542.1 | |
| **FCF ($m)** | 106.7 | 305.5 | 529.7 | |
| **FCF ex-SBC ($m)** | −1.4 | 255.3 | **−36.5** | ⚠️ **All FCF is an SBC add-back** |
| Debt/equity | 0.17x | 0.07x | **0.01x** | ✅ |
| Net debt/EBITDA | net cash | net cash | **net cash $1.49bn** | ✅ |
| Current ratio | 1.04x | 1.03x | 1.03x | Pass-through artifact |
| Altman Z | — | — | 0.072 (Distress) | Artifact |
| **Piotroski F** | — | — | **4/9 (Weak)** | Genuine signal |
| Diluted shares (m) | 67.5 | 73.0 | **158.7** | ⚠️ +117% YoY |

**Piotroski breakdown — the honest one.** Fails on positive ROA (F1), ROA improvement (F3), no-dilution (F7), gross-margin improvement (F8), and asset-turnover improvement (F9). Passes only on positive operating cash flow (F4), accruals quality (F5), lower leverage (F6), and positive equity change (F7→F6). **F-Score 4 is the single most trustworthy metric in this dataset** — it correctly identifies margin collapse plus dilution, which is precisely the CRCL problem.

**FCF sustainability — the critical finding.** Reported FCF of $530m and an 8.2% headline FCF yield are **entirely manufactured by the $566m SBC add-back**. Strip SBC and FY2025 free cash flow is **−$36.5m** — a swing from +$255m in FY2024. FCF margin: reported 19.3%; **SBC-adjusted −1.3%** (vs. +15.2% in FY2024). The company is not generating cash after paying its people; it is paying them in stock and adding it back to "cash flow."

**Valuation of that FCF:** EV = $10,460m − $1,490m net cash = **$8.97bn** → EV/reported FCF **16.9x**, EV/adjusted EBITDA (SBC added back, $541m) **16.6x**, but EV/SBC-adjusted FCF **negative**.

---

### 3. Market Risk Profile — **EXTREME**

| Metric | 365-day | 180-day |
|---|---|---|
| Annualised volatility | **94.0%** | 82.7% |
| Beta vs SPY | **2.52** | 2.30 |
| Max drawdown (tool) | **−69.3%** | −64.5% |
| Sharpe (0% rf) | −0.17 | −1.71 |

**Price history — verified from the series:** IPO $31.00 (2025-06-04) → all-time high **$263.45** (2025-06-23) → trough **$49.90** (2026-02-06) → $132.84 (2026-03-18) → **$40.77 current** (profile). That is a **peak-to-trough decline of −81.1%** on the observed series, and **−84.5% from the all-time high to the current $40.77**. Note the 365-day max drawdown of 69.31% reconciles precisely to $132.84 × (1 − 0.6931) = $40.77, confirming the current price and a further ~57% decline after the last dated observation (2026-03-31, $95.41).

**Interpretation:** a 94% annualised vol with beta 2.5 and Sharpe near zero means CRCL delivers no risk-adjusted compensation for its drawdown exposure — it amplifies market beta by 2.3–2.5x while independently falling 85%. This is a **high-beta, high-idiosyncratic-risk instrument** where risk management, not return-seeking, should govern position size. The −84.5% drawdown from an IPO-pop high is characteristic of a de-rating from a valuation narrative, not an operational failure — which is exactly how it should be read.

---

### 4. Downside Scenario Analysis

**Structural context (validated by Q3 2026 disclosure):** reserve income *is* the business — **$658m in Q3'26, down 8% YoY despite 8% growth in average USDC circulation to $73.3bn, purely from a 61bp decline in reserve return rate (4.20% → 3.50%).** Distribution costs consumed **$409.2m, or 62% of reserve income ($331.3m to Coinbase)**. This empirically confirms revenue is a **rate derivative with a largely variable cost base** — the worst combination for downside convexity. Total revenue + reserve income was $865m in Q3'26 (+17% YoY) with net income of $226m, so FY2026 is tracking materially better than FY2025; the scenarios below are stress tests, not forecasts.

| Scenario | Revenue | Gross profit | Operating income | Cash burn (ex-SBC) | Runway on $1.53bn |
|---|---|---|---|---|---|
| **Base FY2025** | $2,746.6m | $238.1m | **−$91.1m** | −$36.5m | ~42 years |
| **Revenue −20%** (CoR 85% variable) | $2,197.3m | $115.2m | **−$214.0m** | −$214m | **~7.1 years** |
| **Rate shock: −150bp on $74bn reserve base** (−40% revenue) | $1,648m | $142.9m | **−$186.3m** | −$186m | ~8.2 years |
| **Combined −150bp + 20% USDC supply loss** (−52% revenue) | $1,318m | ~$115m | **−$250m to −$450m** | −$250m to −$450m | **2.5–6 years** |

**What the −20% revenue scenario tells us:** gross profit halves, the operating loss more than doubles to −$214m, and the SBC-driven "adjusted EBITDA" story deteriorates sharply. But **the balance sheet survives** — $1.53bn of net-cash-rich liquidity funds roughly seven years of that burn. **Solvency is not the failure mode; equity value compression is.**

**The true tail is the rate/scale mis-model.** Every 100bp of reserve-return-rate decline costs roughly **$740m of revenue (~27% of FY2025)** on today's reserve base. With a 2Y at 4.68% and 10Y at 4.97% (yield curve as_of 2026-12-16, positively sloped at +29bp), the current rate level is *propping up* revenue. A normalization toward 2% would remove roughly **$1.1bn**, and Q3'26 already demonstrates the mechanism (−8% reserve income on +8% volume). The **combination of rate compression plus any USDC supply contraction** is the scenario that would force a dilutive capital raise — and the company has already shown a willingness to dilute (+117% diluted shares in FY2025).

**Missing from these scenarios:** any reserve impairment / de-peg event. A hypothetical 1% reserve shortfall on ~$75bn would be **$750m**, against tangible equity of $2,654m — a solvency-threatening but not fatal outcome. I cannot size the probability of this from available data.

---

### 5. Overall Financial Risk Rating: **HIGH**

Split into its components, because a single label understates the divergence:

- **Credit / solvency risk: LOW.** Net cash $1.49bn, debt $37m, 41x cash coverage, no maturities. Genuinely investment-grade balance sheet.
- **Earnings quality / margin risk: HIGH.** Gross margin 29.4% → 8.7% in two years; operating margin negative; all FCF is SBC add-back; heavy dilution.
- **Market risk: CRITICAL.** 94% vol, beta 2.5, −84.5% from ATH, Sharpe ≈ 0.

The **HIGH** overall rating is driven by earnings quality and revenue-model fragility, not by any risk of insolvency. CRCL will not default. It may well continue to destroy equity value.

---

### 6. Key Red Flags

1. **Gross margin collapse on record revenue growth** — 29.4% (2023) → 23.6% (2024) → **8.7%** (2025). Distribution costs (62% of reserve income in Q3'26, $331m/quarter to Coinbase) mean growth is *purchased*, not earned. The Coinbase revenue-share is a structural transfer of economics to a partner.
2. **FCF is an accounting illusion** — $529.7m reported, **−$36.5m ex-SBC**. SBC grew 11x to $566.2m in one year, exceeding the entire free cash flow. Any valuation anchored on the 8.2% FCF yield is anchored on a non-cash add-back.
3. **Severe dilution** — diluted shares 73.0m → 158.7m (+117%); Piotroski F7 fail. SBC of this magnitude is a real economic cost borne by shareholders.
4. **Revenue is a pure rate derivative with no volume offset** — Q3'26: reserve income −8% YoY *despite* +8% USDC circulation. The growth offset is failing: volume growth is no longer covering rate compression. ~$740m of revenue per 100bp.
5. **Extreme valuation/price risk** — −84.5% from ATH, 94% vol, beta 2.5, Sharpe ≈ 0. The Dec 3, 2026 "pause in rate cuts" −9.5% move shows the stock trades on Fed expectations, not company execution.
6. **Thin equity buffer against $75bn of redeemable claims** — equity/assets 4.2%, accumulated deficit $1,292.7m. The reserve/redemption structure is the un-modellable tail risk.
7. **Very short operating history** — IPO 2025-06-04; one year of public financials. FY2025 loss of $69.5m followed a FY2024 profit of $155.7m; FY2026 appears profitable (Q3'26 net income $226m) but is unaudited in my dataset.

**Explicit data gaps:** (a) no quarterly statements from the tools — Q1–Q3 2026 figures are from secondary press sources and unreconciled to the FY2025 model; (b) no debt maturity schedule or credit facility detail (immaterial given $37m total debt); (c) no reserve-composition/attestation detail, so USDC reserve credit quality and redemption risk cannot be quantified; (d) no CDS or corporate credit rating available; (e) market cap ambiguous between $6.47bn basic and $10.46bn diluted — all yield metrics shown both ways; (f) profile beta (0.229) contradicts computed beta (2.3–2.5); I used the computed values.
