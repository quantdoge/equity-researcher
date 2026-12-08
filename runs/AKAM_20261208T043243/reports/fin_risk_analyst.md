# Fin Risk Analyst

- Symbol: AKAM
- Elapsed: 58.9s

---
## AKAM — Financial Risk Assessment
*Data as of latest available: FY2025 audited (period end 2025-12-31) and Q3 2026 (period end 2026-09-30). Market data ~Dec 2026. Price $107.22, market cap $15.46B.*

---

### 1. Credit Risk Assessment

**Rating: Investment Grade — but deteriorating (effectively borderline Baa3)**

Akamai is rated **Baa2 by Moody's**, which affirmed the issuer rating in Nov 2026 but **revised the outlook from stable to NEGATIVE**, explicitly citing increased debt to fund capital expenditure. That is the single most important credit signal in this analysis. No default risk is proximate (coverage ~14x, $3.5B cash, 2.1x current ratio), but the *trajectory* is clearly negative: the company is releveraging while free cash flow collapses toward zero.

Note that Baa2 sits only one notch above the IG/Sub-IG boundary (Baa3), so a one-notch downgrade would put AKAM on the cliff edge.

---

### 2. Key Financial Risk Metrics

| Metric | FY2025 (audited) | Q3'26 LTM (current) | Assessment |
|---|---|---|---|
| Revenue | $4,208M | $4,390M | +4.3% growth, decelerating |
| EBITDA | $1,342M | $1,227M | **Declining** |
| Total debt | $6,909M | $9,448M | **+37% in 9 months** |
| Cash & ST inv. | $1,187M | $3,519M | Raised via converts |
| Net debt (debt − cash) | $5,722M | $5,929M | Grows to ~$8.3B+ post-Nov issuance |
| **Debt/equity** | 1.39x | **1.83x** | Rising fast |
| **Debt/assets** | 0.60x | 0.61x | Elevated |
| **Net debt/EBITDA** | 4.26x | **4.8x** (~6.8x on vendor's broader net-debt def.) | Releveraging |
| **Interest coverage (EBIT/int.)** | 20.6x | ~14.0x | Still strong, trending down |
| Current ratio | 2.29x | 2.13x | Adequate |
| Quick / cash ratio | 2.29 / 1.23 | ~2.1 / **1.56** | Strong |
| **Gross margin** | 59.0% | **55.0%** | **−400bp compression** |
| **FCF** | $699M | **~$49M (9M'26 cumulative)** | **Collapse** |
| FCF margin | 16.6% | ~1% | Severe deterioration |
| FCF yield | 4.44% | ~1.3% est. | Worsening |
| Altman Z | 1.56 ("distress") | — | **See caveat below** |
| Piotroski F | 5 / 9 (moderate) | — | Mediocre |

**Altman Z caveat — do not take at face value.** The tool's 1.56 "distress zone" score uses *book* equity for X4, which is badly distorted because goodwill + intangibles = $3.94B, or **77% of book equity**. Re-computing X4 with market cap ($15.5B / $6.5B liabilities ≈ 2.38) lifts the Z-score to **~6.4 (safe zone)** at FY25 and **~5.0–5.4 (safe)** at Q3'26. The bankruptcy signal is an artifact, not a real reading. The genuine risk revealed here is the **thin tangible equity of ~$1.2B** supporting $9.4B of debt.

**Piotroski 5/9** flags exactly the right weaknesses: no ROA improvement, rising leverage, no gross-margin improvement, no asset-turnover improvement — offset only by positive ROA, positive operating cash flow, and decent accrual quality.

---

### 3. Market Risk Profile

| Measure | Value |
|---|---|
| Annualised volatility (252d) | **67.1%** — very high |
| Beta vs SPY (252d) | **1.52** |
| Beta (company profile, 5-yr) | 0.65 |
| Max drawdown (3-yr window) | **−51.7%** |
| Sharpe (0% rf) | 0.51 |
| Sortino | Not available — data gap |

The two beta readings conflict sharply (0.65 vs 1.52). I weight the **1.52 (trailing 252-day)** as the relevant current measure: the historical beta reflects a lower-volatility regulated-ish CDN business, while the recent regime reflects an AI/capex-driven re-rating. Daily price action corroborates the high-vol reading: AKAM fell **−15.7% in five sessions** (Feb 13→20, 2026) and then rebounded ~+5% on the 2025 results print (Feb 20 filing). A 67% vol / 1.52 beta / 52% drawdown profile means this equity offers **poor downside protection** — an investor is taking roughly 1.5x market drawdown risk on a name whose credit metrics are deteriorating.

*Caveat:* the tool does not disclose the drawdown measurement window; treat −51.7% as indicative of a >50% peak-to-trough decline at some point in the lookback.

---

### 4. Downside Scenario: Revenue −20%

Base: LTM revenue $4,390M, gross margin 55.0%, LTM EBITDA $1,227M, LTM EBIT $484M, opex (SGA alone) ~$1,340M annualised, net debt $5,929M (rising to ~$8B+ post-issuance).

| Scenario | Revenue | EBITDA | Net debt/EBITDA | Coverage | FCF |
|---|---|---|---|---|---|
| Base | $4,390M | $1,227M | 4.8x | 14x | ~$0 |
| **−10%** | $3,951M | ~$986M | **6.0x** | ~6x | Negative |
| **−20%** | $3,512M | **~$744M** | **8.0x** (11x+ on broader def.) | **~0–1x** | **−$400M to −$700M** |

A 20% revenue decline destroys ~$483M of gross profit — which is **roughly equal to all of LTM EBIT**. Operating income goes to approximately zero. With capex running at $1.0B+/9M and D&A of ~$190M/quarter, EBITDA would fall to ~$744M, pushing leverage to ~8x and wiping out interest coverage.

**Mitigants:** $3.5B cash provides roughly **5 years of runway** at a —$700M/yr burn *if* capex is slashed; management has already demonstrated willingness to cut buybacks (repurchases were $0 in Q3'26 vs $410M in Q2'26). Covenants on IG convertibles/senior notes are typically minimal (no maintenance tests), so a covenant breach is unlikely — the risk is **rating migration, not technical default**.

**Aggravating factor — refinancing:** ~$1.15B (0.375% converts) was due Sept 2027 and sat in short-term debt at Q3'26; it was addressed via the Nov 2026 $1.25B+ 1.00% converts due 2028. But this pushed the problem out only ~1 year and **added debt while FCF was collapsing**. Remaining stack includes $1.1B senior notes due 2033. Cost of debt is resetting upward into a 5%+ curve (10Y at 4.97%, 2Y-10Y +29bp, no inversion).

---

### 5. Overall Financial Risk Rating: **HIGH**

Not because of imminent insolvency — liquidity is genuinely strong and the rating is IG — but because **every trajectory metric is pointed the wrong way simultaneously**: leverage up 37% in nine months, FCF from $699M to ~$49M, gross margin down 400bp, capex up 25%+, interest coverage halved, outlook negative. This is a classic "credit quality eroding faster than the rating reflects" setup.

---

### 6. Key Red Flags

1. **Moody's outlook cut to negative (Nov 2026)** citing debt-funded capex — one notch from sub-investment grade.
2. **$3B convertible issuance (Nov 2026)** executed while FCF was near zero — leveraging into a capex super-cycle.
3. **FCF collapse:** 9M'26 FCF of **+$49M** vs FY25 $699M; **Q3'26 FCF was −$172M**. After $407M of 9M'26 SBC (9.3% of revenue), cash-based FCF is deeply negative.
4. **Capex blowout:** Q3'26 capex alone $605M; 9M'26 $1,023M already exceeds all of FY25 ($820M).
5. **Debt-funded buybacks:** $616M repurchased in 9M'26 despite collapsing FCF — value-destructive capital allocation at a leveraged balance sheet.
6. **Gross margin compression** 59.0% → 55.0% — mix shift is diluting profitability even before capex.
7. **77% of book equity is goodwill/intangibles;** tangible equity only ~$1.2B against $9.4B debt.
8. **Altman Z "distress" reading is a book-equity artifact** (market-cap Z ≈ 5–6, safe) — but it usefully highlights the intangible-heavy, thin-equity structure.
9. **Market risk is elevated:** 67% vol, 1.52 trailing beta, −52% max drawdown, Sharpe 0.51 — poor risk-adjusted return with high tail exposure.

### Data Gaps (explicit)
- **S&P / Fitch ratings and CDS spreads not retrieved** — only Moody's Baa2/negative confirmed.
- **FY2026 not complete;** Q3'26 balance sheet **pre-dates the Nov 2026 $2.5B convert close**, so current leverage is understated.
- **Vendor net-debt figure ($8,299M) does not reconcile** to debt-minus-cash ($5,929M); likely includes lease/other obligations — I have presented both and flagged the range (4.8x–6.8x).
- **No covenant terms or debt maturity-by-year schedule** obtained; refinancing analysis is inferred from press releases only.
- **Peer comparison unavailable:** the sector-peers tool returned only mega-caps (AAPL, MSFT, NVDA, TSM, AVGO) that are not meaningful leverage comparables for a $15B infrastructure-software name.
