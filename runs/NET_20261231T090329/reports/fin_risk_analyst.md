# Fin Risk Analyst

- Symbol: NET
- Elapsed: 38.8s

---
## Cloudflare, Inc. (NET) — Financial Risk Assessment
*Software – Infrastructure | US | Market cap ~$135.5B | Price $416.78 | Data through FY2025 (12/31/2025), filed 2026-02-26*

---

### 1. Credit Risk Assessment — **Investment Grade (net-cash balance sheet)**

Cloudflare carries **$3.52B gross debt against $4.10B cash + short-term investments**. On the leverage tool's definition, that is a **net cash position of −$583M (−5.5x EBITDA)**. The balance-sheet `net_debt` field of $2.57B reconciles only if ~$3.16B of the $4.10B is classified as marketable securities rather than cash — **I use the net-cash reading as primary, but flag the discrepancy as a definitional gap, not a solvency issue.**

Critically, the debt is **contingent-convertible in nature**: interest expense is just $8.8M on $3.52B of debt (≈0.25% effective coupon). Book D/E of 2.41x and debt/assets of 58% look alarming but are artifacts of a thin $1.46B book equity base against a $135.5B market cap — **market-based D/E is 2.6%**. Interest coverage of −23.6x is *not* a distress signal; EBIT is negative by design (growth investment), and cash interest is immaterial.

**Altman Z-Score of 0.68 ("Distress") is a false signal and must not be read literally.** The tool uses book equity for X4. Recomputing with market cap ($135,493M / $4,577M = 29.60):
> Z ≈ 1.2(0.380) + 1.4(−0.200) + 3.3(−0.014) + 0.6(29.60) + 1.0(0.359) = **≈18.3 (safe zone)**

**Piotroski F-Score of 4/9 ("Weak") is likewise mechanically penalized**: F5 fails on the convertible raise, F7 on ongoing dilution, F8 on gross margin, F9 on asset turnover (assets grew 83% as cash was raised). Only F1 (negative ROA) is a genuine weakness.

---

### 2. Key Financial Risk Metrics

| Metric | FY2025 | FY2024 | FY2023 | Risk Read |
|---|---|---|---|---|
| Revenue | $2,167.9M | $1,669.6M | $1,296.7M | +29.8% / +28.8% / +33.0% |
| Gross margin | **74.5%** | 77.3% | 76.3% | ⚠️ −280bp compression |
| Operating margin | −9.6% | −9.3% | −14.3% | Improving but negative |
| Net income | −$102.3M | −$78.8M | −$183.9M | Persistent losses |
| EBITDA | $105.8M | $62.0M | −$36.2M | Thin |
| **EBITDA ex-SBC** | **−$345.7M** | −$276.5M | −$310.2M | ⚠️ Negative |
| Debt / Equity (book) | 2.41x | 1.40x | 1.88x | Overstated (see above) |
| Debt / Equity (market) | **0.03x** | — | — | Negligible |
| Net debt / EBITDA | **−5.51x** | −21.2x | n.m. | Net cash |
| Interest coverage | n.m. (EBIT −$83.9M) | n.m. | n.m. | Coupon 0.25% — immaterial |
| Current ratio / Quick | 1.98 / 1.98 | 2.86 | 3.50 | Strong, declining |
| Cash ratio | 1.74 | 2.34 | 2.95 | Ample |
| Working capital | $2,294M | $1,475M | $1,416M | Positive |
| Cash + ST investments | $4,101M | $1,860M | $1,674M | 3.2x near-term debt |
| FCF | $260.6M | $195.4M | $119.5M | Improving |
| FCF margin | 12.0% | 11.7% | 9.2% | Improving |
| **FCF ex-SBC** | **−$190.9M** | −$143.1M | −$154.5M | ⚠️ Structurally negative |
| Capex / revenue | **15.8%** | 11.1% | 10.4% | ⚠️ Rising fast |
| SBC / revenue | **20.8%** | 20.3% | 21.1% | ⚠️ Chronic dilution |
| FCF yield | **0.18%** | — | — | ⚠️ ~520x FCF |
| Altman Z (book / market) | 0.68 / ≈18.3 | — | — | Artifact vs. reality |
| Piotroski F | 4/9 | — | — | Mechanically penalized |

**Maturity ladder:** short-term debt **$1,291M** (vs. $0 in FY2024/FY2023) — a convertible tranche now inside 12 months — plus $1,974M long-term. Cash alone covers near-term maturities **3.2x**. With the stock at $416, these converts are almost certainly deep in-the-money and would **equity-convert rather than require cash settlement**, further reducing cliff risk.

---

### 3. Market Risk Profile — **the dominant risk**

| Window | Ann. Vol | Beta vs SPY | Max Drawdown | Sharpe (0% rf) |
|---|---|---|---|---|
| 3Y (756d) | 61.9% | 1.64 | **−45.0%** | 1.49 |
| 1Y (252d) | **74.5%** | 1.60 | −32.3% | 1.55 |
| 6M (126d) | 73.8% | **1.83** | −32.3% | 1.81 |

Volatility of **62–74%** is roughly 3–4x the broad market, and **beta is rising (1.60 → 1.83)** — the stock is becoming *more* correlated to the market as it scales, not less. A 45% peak-to-trough drawdown over three years is the realistic downside template. Sharpe ratios look healthy only because a 0% risk-free rate is assumed and the trailing period captured a violent re-rating; **the return stream is beta-and-multiple driven, not cash-flow driven**, so it is not repeatable on fundamentals.

---

### 4. Downside Scenario: Revenue −20%

Revenue $2,167.9M → **$1,734.3M** (−$433.6M).

| Line | Base | −20% Rev (opex −10%) | −20% Rev (opex flat, growth defended) |
|---|---|---|---|
| Gross profit (74.5%) | $1,615.4M | $1,292.1M | $1,292.1M |
| Opex | $1,822.6M | $1,640.3M | $1,822.6M |
| Operating income | −$207.2M | −$348.2M | −$530.5M |
| EBITDA | $105.8M | −$158.5M | −$340.8M |
| FCF | $260.6M | ≈ +$100M to +$150M | ≈ −$100M to −$200M |
| Net cash | $583M | ~$450M | ~$400M |
| **Liquidity runway** | — | **>20 years** | **~8–10 years** |

**Conclusion: a 20% revenue shock is a P&L and valuation event, not a solvency event.** With $4.1B of liquid assets, negligible coupon, and no dividend or buyback obligation, NET cannot breach a covenant or run out of cash in any realistic demand scenario. The damage channel is **equity valuation**: at 520x FCF, a growth deceleration to single digits would compress the multiple far more than it compresses cash flow — consistent with the 45% historical drawdown. A true "survival" stress case would need revenue to fall >50% *and* the convertibles to go out-of-the-money simultaneously.

---

### 5. Overall Financial Risk Rating: **MODERATE**
*(Solvency/liquidity: **LOW** | Cash-generation quality: **HIGH** | Equity market risk: **HIGH**)*

Balance-sheet risk is genuinely low — net cash, $4.1B liquidity, 0.25% coupons, low goodwill (4.4% of assets, 18% of equity). But this is a **valuation-levered equity, not a credit story**, and the cash-flow quality underneath the headline FCF is weak.

### 6. Key Red Flags

1. **SBC is 20.8% of revenue and 75% of operating cash flow.** GAAP FCF of +$260.6M becomes **−$190.9M** once stock compensation is treated as the real economic cost it is. Headline FCF is effectively a financing inflow reclassified as operations.
2. **FCF yield 0.18% (520x FCF); SBC-adjusted FCF yield −0.14%.** Zero margin of safety on cash generation.
3. **Gross margin fell 280bp (77.3% → 74.5%)** — the first meaningful compression, driven by network/AI infrastructure cost. If this is structural rather than mix, the entire FCF trajectory breaks.
4. **Capex intensity jumped to 15.8% of revenue** (from 11.1%), and FCF conversion is only 43% of OCF. Capital intensity is rising into a demand environment that is decelerating (+33% → +29%).
5. **$1.29B of debt inside 12 months** — fully covered by cash, but a refinancing event requiring execution.
6. **74% annualized vol, beta 1.83 and rising, 45% 3-year max drawdown.** A 20% market decline implies a ~33–37% decline in NET plus idiosyncratic risk.
7. **Dilution is structural**, not episodic — shares outstanding up ~2% in FY2025 and ~7% since FY2022, with F7 failing every year.

### Data Gaps (explicit)
- **Treasury yield curve feed returned nulls** (2Y/5Y/10Y/30Y, as-of 2026-12-31) — no discount-rate or inversion signal; risk-free rate sensitivity unquantified.
- **No credit rating or CDS spread available** — rating assessment is inferred from balance-sheet data only.
- **Maturity ladder is only split ST/LT** — no year-by-year schedule or covenant detail (convertible indentures not accessible).
- **Net debt definition conflict** between the leverage tool (−$583M) and balance-sheet field ($2.57B); I used the net-cash reading and noted the $3.16B marketable-securities assumption.
- R&D expense was **derived** (total opex − SGA = ~$512M), not reported directly. No peer comparables pulled.
