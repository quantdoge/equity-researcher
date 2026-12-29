# Fin Risk Analyst

- Symbol: ASTS
- Elapsed: 69.2s

---
I have sufficient data. Writing the assessment now.

---

# AST SpaceMobile (ASTS) — Financial Risk Assessment

**Data as of Q3 FY2026 (period ended 2026-09-30); price $26.02 (2026-11-25)**

## 1. Credit Risk Assessment

**Rating: Sub-Investment Grade (unrated, speculative) — deteriorating, NOT distress**

This is a **pre-revenue-scale, capital-intensive satellite buildout** financed almost entirely with equity and convertible debt. The critical distinction: leverage is rising fast and cash burn is enormous, but **there is no near-term maturity wall** (earliest convert maturity 2032) and the company holds ~$2.8B of unrestricted cash. This is a *funding-access risk*, not a *solvency-today risk*.

**The central fact:** total debt went from **$173M (FY2024) → $2,239M (FY2025) → $4,119M (Q3'26)** — a **24x increase in 21 months**. Debt/equity went 0.26x → 1.90x. Net debt flipped from **–$392M (net cash)** to **+$1,320M (net debt)** in six quarters.

| Leverage & coverage | FY2024 | FY2025 | Q3 FY2026 |
|---|---|---|---|
| Total debt ($M) | 173 | 2,239 | **4,119** |
| Net debt ($M) | –392 | –97 | **+1,320** |
| Debt/equity | 0.26x | 0.94x | **1.90x** |
| Debt/assets | 18.1% | 44.7% | **60.8%** |
| Equity/assets | 70.1% | 47.7% | **31.9%** |

**Interest coverage is negative and worsening materially.** TTM EBIT –$688.0M / TTM interest $83.3M = **–8.25x**. Quarterly interest expense has gone from **$2.7M (Q4'25) → $30.3M (Q3'26)**, an 11x increase in three quarters. Annualised interest is now **~$121M**, or **85% of TTM revenue ($142.9M)**. The converts carry low coupons (2.00%–4.25%), which masks the burden today — but see red flag #4.

**Altman Z-Score: 0.19 (Distress zone)** — recomputed on the Q3'26 balance sheet (the tool's 0.605 is on stale FY2025 data). Components: X1 0.421, X2 –0.205, X3 –0.102, X4 0.469, X5 0.021.
> **Caveat:** the Z-score is structurally inappropriate here. X3 (EBIT/TA) and X2 (RE/TA) mechanically penalise any pre-profit capex company, and X4 uses book equity (understating market equity). **I treat the Z-score as a directional signal only, not a bankruptcy probability.**

**Piotroski F-Score: 5/9 (Moderate).** Detail: ROA improvement ✓, accrual quality ✓, equity issuance ✓, gross margin improvement ✓, asset turnover ✓; failed on positive ROA ✗, positive operating cash flow ✗, lower leverge ✗, **no dilution ✗**. The score is flattered by asset-turnover and margin improvement off a near-zero revenue base.

**No credit rating or CDS spread exists** (unrated issuer) — **explicit data gap**.

## 2. Key Financial Risk Metrics (Q3 FY2026 / TTM)

| Metric | Value | Read |
|---|---|
| Revenue (TTM) | $142.9M | Inflecting (Q3 $42.3M, +187% YoY) |
| Gross margin (TTM) | **–5.8%** | Improving: Q3 alone **+40.2%** |
| EBITDA (TTM) | **–$655.4M** | Negative → net-debt/EBITDA **NM** |
| Net income (TTM) | –$628.3M | Retained earnings –$1,386M |
| **Current ratio** | **13.65x** | Exceptionally strong |
| Quick ratio | 13.30x | — |
| Cash ratio | 12.42x | — |
| Working capital | **+$2,851M** | — |
| **Cash & ST inv.** | **$2,799M** | +$435M restricted held separately |
| Operating cash flow (TTM) | –$249.5M | Burn mostly capex, not opex |
| **Capex (TTM)** | **–$1,549.9M** | The whole story |
| **FCF (TTM)** | **–$1,799.4M** | — |
| FCF yield | **–23.0%** (at $7.81B mkt cap) | –15.3% on vendor mkt cap |
| SBC (TTM) | $186.3M | **= 130% of revenue** |
| Altman Z | 0.19 | Distress (indicative only) |
| P. F-Score | 5/9 | Moderate |
| Interest coverage | **–8.25x** | Fails |

**Liquidity runways — the key number:** average quarterly FCF burn over the last four quarters = **–$489.7M**. Against $2,799M cash → **5.7 quarters ≈ 17 months**, i.e. cash exhaustion around **Q1 CY2028**. Using Q4'26 capex guidance of $400–500M plus ~$170M opex burn (~–$620M FCF), runways compress to **~15 months (≈ Dec 2027)**.

**Maturity profile is benign near-term.** Earliest convert maturities are **March 2032 (4.25%)**, plus 2032 2.375% and **2036 2.00%** tranches. Short-term debt is only **$8.8M** vs $4,084M long-term. **No refinancing cliff before 2032.** This is the single strongest credit positive.

## 3. Market Risk Profile

| Metric | Value |
|---|---|
| Annualised volatility (3y) | **102.9%** |
| Beta vs SPY (computed, 756d) | **2.63x** (vendor: 2.94x) |
| Max drawdown (3y) | **–82.7%** |
| Sharpe ratio | 0.574 |
| Recent drawdown | **–64.8%** (close $66.12 on 9/8/26 → $23.27 on 11/20/26) |

Volatility of **~103%** implies a ~6.5% average daily move. With a **2.63 beta**, a plain **–20% S&P drawdown translates to roughly –53% in ASTS** — this is a high-beta, tail-heavy instrument where the drawdown is the *base case*, not the stress case. The 82.7% three-year max drawdown confirms the equity has already demonstrated capacity for near-total capital impairment.

**The 0.574 Sharpe is misleading** — at 103% vol it mathematically implies ~59% annualised excess return, i.e. it is entirely a residue of the 2024–25 rally. It says nothing about forward risk-adjusted quality. **Sortino ratio was not computed by the tool — data gap.**

## 4. Downside Scenario Analysis — Revenue –20%

**TTM revenue $142.9M → $114.3M (–$28.6M).**

| Line | Base | –20% Revenue | Delta |
|---|---|---|---|
| Revenue | 142.9 | 114.3 | –28.6 |
| Gross profit (@40.2% Q3 margin) | 57.5 | 46.0 | –11.5 |
| EBITDA | –655.4 | **–666.9** | –11.5 |
| FCF | –1,799.4 | **–1,811.0** | –11.5 |
| Runway (months) | 17.2 | **17.1** | ~0 |

**Conclusion: a 20% revenue shock is financialically immaterial.** Revenue is only **9.2% of annual capex**. The company's solvency is not revenue-sensitive — it is **funding-sensitive**. This is the most important analytical point in this report: standard revenue-stress testing *understates* the risk here.

**The binding downside scenario is a capital-markets closure, not a revenue decline:**
- If equity issuance is unavailable and converts price below conversion, FY2027 spend (~$1.3–1.7B for the remaining 33 of 45 satellites at $21–23M each plus launch) must be debt-funded or deferred.
- Funding $2.0B of FY2027 burn at $26/sh = **+77M shares (+26% dilution)**; at $15/sh = **+133M shares (+44%)**.
- Debt-funding instead pushes debt/equity from **1.90x → ~2.8x** and annualised interest from $121M → **~$200M+** against revenue that may still be <$400M.
- A deferred buildout **caps the constellation at 12 satellites**, which caps the revenue ceiling and converts the model from "growth" to "subscale" — the true tail scenario, and one the –61% move since September suggests the market is beginning to price.

## 5. Overall Financial Risk Rating: **HIGH**

Justification: **Low near-term liguidity risk** (13.6x current ratio, $2.8B cash, no maturities before 2032) offsets against **high leverage trajectory, deeply negative coverage, and a ~15–17 month cash runways that mandates a capital raise in a market that has just repriced the stock –61%.** Moderate-to-high credit risk, extreme market risk, and a funding dependency that is structural rather than cyclical.

## 6. Key Red Flags

1. **Debt up 24x in 21 months** ($173M → $4,119M). Debt/assets 61%. Equity/assets down to 32%.
2. **FCF –$1.80B TTM vs $143M revenue** — a 12.6:1 burn-to-revenue ratio; capex $1.55B TTM and *accelerating* (Q2'26 capex alone $598M).
3. **Runway ~15–17 months** (to late 2027 / Q1 2028) on current burn; a raise is required, not optional.
4. **Converts are deeply out of the money and therefore behave as hard debt, not equity.** The $1.075B Feb-2026 issue converts at 13.875 sh/$1,000 = **~$72.07 effective** vs $26.02 spot (**–64%**). Equity-linked "debt" that cannot convert is refinancing risk deferred to 2032–2036.
5. **Interest expense +11x in three quarters** ($2.7M → $30.3M/qtr); annualised ~$121M ≈ 85% of TTM revenue. Coverage –8.25x.
6. **Dilution is extreme**: shares 154.5M (FY24) → 300.1M (Q3'26) = **+94% in 21 months**. SBC $186M TTM = **130% of revenue**. P. F-Score dilution test fails.
7. **Schedule slip:** 45-satellite target moved from late 2026 → **mid-2027**, pushing cash burn rightward while revenue recognition waits — the worst combination for runways.
8. **Altman Z 0.19**; retaine earnings –$1,386M and worsening ~$190M/quarter.
9. **Market risk is extreme**: 103% vol, 2.63 beta, –82.7% 3y max drawdown, –64.8% in 10 weeks.

**Offsetting strengths (do not dismiss):** $2,799M unrestricted cash; **no debt maturity before 2032**; blended coupon ~2–3% (well below ASTS's cost of equity); revenue inflecting (+187% YoY, Q3 GM +40.2%); net debt only $1.32B vs $7.8–11.7B market cap.

## Data Gaps (explicit)
- **No credit rating / CDS spread** — unrated issuer.
- **Market cap inconsistent**: profile $11.74B (implies ~423M FD shares) vs $7.81B at 300.1M basic shares × $26.02; the FCF-yield tool used a stale $7.10B (FY2025 weighted shares). FCF yield therefore ranges **–15.3% to –23.0%** depending on denominator. Treat as ~–20%.
- **Sortino ratio not available** from tooling.
- **Year-by-year debt maturity schedule not directly retrievable** (SEC 403-blocked); maturity dates inferred from filing press releases. Total debt reported as $4.16B in SEC-filing commentary vs $4.119B on the balance sheet.
- FY2027 capex guidance not yet issued; runways scenario uses management's $21–23M/satellite Block 2 unit cost and the 45-satellite mid-2027 target as proxies.
