# Fin Risk Analyst

- Symbol: MSTR
- Elapsed: 54.1s

---
## MSTR (Strategy Inc.) — Financial Risk Assessment

**Reference date:** price data through 2026-02-25 ($135.65/share). Capital-structure disclosures retrieved run later (Q1 2026 10-Q; May 2026 press release) — flagged where relevant.

---

### 1. Credit Risk Assessment — **Sub-Investment Grade**

MSTR is not an operating company with a leverage problem; it is a **levered closed-end Bitcoin fund with a small software business attached**. That distinction drives everything below.

**Convertible debt layer is well-collateralised.** Total debt $8.28B (LT $8.21B / ST $31M) against $58.85B of goodwill & intangibles (essentially the Bitcoin book) and $51.0B of book equity. Debt/assets = 0.13, D/E = 0.16. Bitcoin could fall ~86% before the convert stack alone breaches book solvency. Convert holders are structurally safe.

**The problem is above the converts.** Preferred stock carries a **$10.0B aggregate liquidation preference** (98.9M preferred shares, Q1 2026 10-Q), with a subsequent company update indicating ~$15.5B aggregate preferred. Preferred ranks *junior* to the converts but *senior* to common, and it is a **cash-pay** obligation. Barron's reports preferred yields in the 10–15% band. At $10B × 10–15%, the forward cash dividend run-rate is **~$1.0–1.5B/yr**, versus only $381M actually paid in FY2025 (preferred was smaller during the year). That is a 3–4x step-up in fixed cash charges that has not yet shown up in reported ratios.

**Fixed-charge coverage is the true tell.** Reported interest coverage of **–83.8x** is meaningless (EBIT is –$5.46B, driven by Bitcoin mark-to-market). Stripping out the Bitcoin marks, the software business is modestly profitable: revenue $477.2M, gross profit $327.8M (68.7% margin), SG&A $274.9M → implied software EBIT **≈ +$53M**, plus $25.5M D&A → software EBITDA **≈ +$78M**. Against $65.0M interest, coverage ≈ **1.2x**. Against interest + the forward preferred dividend (~$1.27B mid-point), coverage ≈ **0.06x**. The operating business funds roughly 6% of fixed charges.

**Altman Z-Score: 2.79 (Grey zone)** — but structurally unreliable here. x4 (4.82) is book equity/assets, which is itself the Bitcoin mark; x3 is –0.089 and x5 is 0.008 (asset turnover near zero). The score is being propped up by an asset whose value *is* the risk factor. **Piotroski F-Score: 3/9 (Weak)** — fails on negative ROA, negative operating cash flow, ROA deterioration, dilution (F7 fail is decisive: 136.7M → 192.5M → 277.7M weighted shares, +44% in FY2025 alone) and margin/turnover trends. It passes only accruals quality, lower leverage, and positive equity change.

---

### 2. Key Financial Risk Metrics (FY2025, period end 2025-12-31)

| Metric | Value | Read |
|---|---|---|
| Debt / Equity (book) | 0.16x | Low — but book equity is a BTC mark |
| Debt / Assets | 0.13x | Low |
| Net Debt | $5.98B | Cash $2.30B |
| Net Debt / EBITDA | –1.1x | **n.m.** (EBITDA –$5.44B) |
| Interest Coverage (EBIT/int.) | –83.8x | **n.m.** — negative EBIT |
| Software-only interest coverage | ~1.2x | Derived; thin |
| Fixed-charge coverage (int. + pref div.) | ~0.06–0.2x | **Severe structural shortfall** |
| Operating Margin | –1,140.8% | Distorted by BTC fair-value marks |
| Current Ratio | 5.62x | Strong (cash-dominated) |
| Quick Ratio | 5.62x | Strong |
| Cash Ratio | 5.05x | Strong |
| Working Capital | $2.11B | Positive |
| Assets / Liabilities | 5.82x | Solvent on book |
| Equity / Assets | 0.83 | 95.5% of assets are intangibles |
| Altman Z-Score | 2.79 | Grey (indicative only) |
| Piotroski F-Score | 3 / 9 | Weak |
| FCF (FY2025) | –$112.5M | OCF –$67.2M, capex $45.2M |
| FCF Yield | –0.61% (tool) / ~–0.2% (current cap) | Negative either way |
| Preferred dividends paid FY2025 | $381.4M | Forward run-rate materially higher |
| Convertible notes (latest) | $6.7B principal | Post $1.5B repurchase |
| Preferred liquidation preference | $10.0B (Q1'26); ~$15.5B per later update | Senior to common |

---

### 3. Market Risk Profile

| Metric | Value |
|---|---|
| Annualised volatility (756d) | **86.2%** |
| Beta vs SPY (2Y, computed) | **2.45** |
| Beta (5Y, profile field) | **3.71** |
| Max drawdown (tool, 756d) | **–88.7%** |
| Max drawdown (my calc, close-to-close) | –77.4% (peak $473.83 on 2024-11-20 → trough $106.99 on 2026-02-05) |
| Sharpe ratio (rf=0) | **–0.256** |
| Current price / 52-wk range | $135.65; low $106.99 (Feb'26), high ~$456 (Jul'25) |

This is among the highest-beta large-cap equity risk profiles in the market: ~86% annualised vol and a beta of 2.5–3.7 means a 20% S&P drawdown plausibly translates into a 50–75% MSTR drawdown. The realized max drawdown (77–89% depending on measurement window) is not a tail scenario — **it already happened**. Negative Sharpe means holders have been paid nothing for that volatility.

---

### 4. Downside Scenario Analysis

**(a) Revenue –20% (software business shock).** Revenue $477M → $382M; at a 68.7% gross margin, gross profit → $262M; SG&A is 58% of revenue and largely fixed at $275M → software EBIT **–$13M**, EBITDA ≈ +$12M. Interest coverage collapses from ~1.2x to **~0.2x**. **Conclusion: the operating business cannot survive a revenue shock on its own** — but it is only ~1% of the balance sheet, so this alone is not existential. It removes the last vestige of organic cash generation.

**(b) Bitcoin –20%.** Intangibles $58.85B → $47.1B; assets → $49.9B; book equity → **$39.3B**. Equity/liabilities still 3.7x. Converts covered 5.7x by BTC. **Survivable; mNAV premium likely inverts to a discount, shutting the ATM equity engine.**

**(c) Bitcoin –50%.** Assets → $32.2B; book equity → **$21.6B** (2.0x liabilities). Debt still covered 3.6x by BTC; but debt + $10B preferred ($18.3B) now equals ~57% of BTC value. Preferred dividend coverage goes to zero. **Common equity falls ~58%; refinancing of the 2027–29 converts becomes impossible in the equity market.**

**(d) Bitcoin –80%.** Assets → $14.5B vs liabilities $10.6B → book equity **~$3.9B**. Converts ($6.7B) still covered; **preferred ($10.0B+) is impaired**; common equity is effectively wiped. Book solvency break-even is a **~87% Bitcoin decline**.

**(e) The refinancing cliff (the most probable failure mode).** Per company and press disclosures, MSTR faces **up to $6.7B of early cash repayment demands (noteholder puts) between September 2027 and June 2028**, and roughly **$10.6B of convertible obligations across 2027–2029**. Critically, the converts were struck at conversion prices set when the stock traded at $300–500+; at $135.65 they are **deeply out of the money**, so holders will rationally put them back for cash rather than convert. Against that, the company held **$2.30B of cash** at 12/31/2025. Cash / forward fixed charges (interest $65M + preferred dividends ~$1.27B) ≈ **1.8 years of runway** before any capital-markets access. The funding sources are: (i) ATM equity issuance — which requires a NAV premium that is currently thin/negative; (ii) Bitcoin sales — which is self-reinforcing downside; (iii) new preferred issuance at 10–15% — which is how the $10B → $15.5B preferred build happened. **This is a classic reflexive funding structure: it works only while the stock trades at a premium to NAV.**

---

### 5. Overall Financial Risk Rating: **HIGH**

Not "Critical," because the convertible debt is genuinely over-collateralised and there is $2.3B of cash plus 843,738 BTC of saleable liquidity. But **High** is warranted because: (i) fixed charges are ~15x the operating business's cash generation; (ii) a $6.7–10.6B cash put/refinancing wall sits in 2027–2029 against $2.3B of cash; (iii) the funding model is reflexive and dependent on a NAV premium that has compressed to roughly flat; and (iv) equity holders bear 100% of the residual volatility after a $10B+ preferred layer that did not exist two years ago.

---

### 6. Key Red Flags

1. **Fixed-charge coverage ≈ 0.06–0.2x.** Software EBITDA ~$78M vs interest $65M + preferred dividends ~$1.27B. The dividend obligation is being funded by asset sales and security issuance, not operations.
2. **$6.7B of noteholder puts due Sept 2027–June 2028**, ~$10.6B of converts maturing 2027–2029, against $2.30B cash. Converts are far out of the money at $135.65 → expect cash puts, not conversion.
3. **Preferred layer ballooned to $10.0B (later ~$15.5B) liquidation preference** at 10–15% yields — a senior claim that ranks ahead of common and is cash-pay.
4. **44% share dilution in one year** (136.7M → 277.7M weighted average shares, and ~400M by early 2026). Piotroski F7 fails. Per-share Bitcoin accretion depends entirely on issuing above NAV.
5. **95.5% of assets are intangibles** (Bitcoin). Equity/Assets of 0.83 is not a cushion — it is the risk factor stated as a ratio.
6. **88.7% peak-to-trough drawdown and –0.26 Sharpe.** Realized, not hypothetical.
7. **Negative FCF in 2 of 3 years** (–$56.0M, –$112.5M), with FY2025 FCF worsening 2x y/y as capex tripled to $45.2M.
8. **No agency credit rating** on the converts; secondary preferred yields of 10–15% imply the market prices this in high-yield/distressed territory.

---

### Data Gaps & Caveats (explicitly flagged)

- **Market capitalisation is inconsistent across sources.** Profile field shows $26.54B at a $65.90 price; the FCF-yield tool used $18.30B; at the actual 2026-02-25 close of $135.65 with ~400M shares, market cap is **≈$54B**. I used ~$54B for NAV/mNAV math. Treat all per-share premium figures as approximate.
- **Max drawdown discrepancy:** tool reports –88.7%; my close-to-close calc from the supplied series gives –77.4%. Directionally identical, methodologically different.
- **Preferred stock is not captured in total debt** ($8.28B balance-sheet figure). The $10.0B+ preferred sits outside every computed leverage ratio, so the tool-generated D/E of 0.16x **materially understates total senior claims** (~$18.3B, or ~2.2x reported debt).
- **Debt maturity schedule by year was not available from the data tools** — the 2027–2029 ladder above comes from company press releases and secondary reporting, not a retrieved filing exhibit. Verify against the 10-K footnote before relying on it.
- **Bitcoin holdings mark:** $58.85B intangibles / 843,738 BTC implies ~$69.8k/BTC at 12/31/2025. Current BTC spot was not retrieved, so live mNAV is estimated, not observed.
- No CDS spread data available (MSTR has no single-name CDS market of consequence).
