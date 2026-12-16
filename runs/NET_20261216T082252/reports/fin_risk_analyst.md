# Fin Risk Analyst

- Symbol: NET
- Elapsed: 58.7s

---
## Cloudflare, Inc. (NET) — Financial Risk Assessment
**Data as of Q3 FY2026 (period end 2026-09-30; filed 2026-11-05), LTM basis.** All ratios computed from income statement / balance sheet / cash flow tools unless noted; derived LTM = Q4'25 + Q1'26 + Q2'26 + Q3'26.

---

## 1. Credit Risk Assessment

**Rating: Investment Grade on a balance-sheet basis — but formally unrated.**
NET has **no conventional bonds**; the entire debt stack is zero-coupon convertible notes. There is therefore no public senior unsecured rating and no CDS to reference (data gap). On fundamentals the solvency profile is strong and *materially better than FY2025 annual data suggests*:

| Item | FY2025 (12/31/25) | Q3 FY2026 (9/30/26) |
|---|---|---|
| Cash + ST investments | $4,101M | **$5,129M** |
| Total debt | $3,518M | **$4,707M** |
| Net cash / (net debt) | **+$583M net cash** | **+$421M net cash** |
| Short-term debt | $1,291M | **$0** |
| Current ratio | 1.98x | **3.80x** |
| Debt / equity | 2.41x | 3.21x |

The critical de-risking event in the last twelve months: the **$1.29B 0% converts due 2026 were retired/refinanced** (short-term debt went $1,291M → $1,367M → $1,293M → **$0**), removing the only near-term refinancing cliff. The residual stack is:

- **$1.75B 0% converts due June 2030** — conversion price ≈ **$247.67** (4.0376 sh/$1,000)
- **$2.50B 0% converts due Aug 2031** — conversion price ≈ **$496.94** (+60% premium to $310.59)
- **No maturities before mid-2030.** No amortization. **Cash coupon = 0%.**

This changes the credit math fundamentally: **interest expense ($12.1M LTM) is almost entirely non-cash issuance-cost amortization, not cash interest.** Debt service is not a cash constraint.

**Coverage is the weak spot, but is distorted.** LTM EBIT is **–$384.9M** → coverage **–31.9x** (negative). However Q2 FY2026 contains an anomalous GAAP operating loss of **–$205.7M (29.6% of revenue)** vs. –$67.3M in the prior-year quarter, while that same quarter generated **+$117.6M operating cash flow** — i.e. the charge is substantially non-cash. Normalizing Q2'26 to the ~–$62M run rate of Q1'26/Q3'26 gives normalized EBIT ≈ –$241M and normalized EBITDA ≈ **$172M → EBITDA/interest ≈ 14x**. Reported EBITDA/interest on unadjusted LTM is only **2.3x**. *(I could not itemize the Q2'26 charge: SEC and Cloudflare IR pages returned 403. **Data gap.**)*

**Altman Z-Score: 0.68 (FY2025, tool) → ~0.54 (recomputed on Q3'26 LTM) — "Distress zone."** This must be **discounted heavily**: the tool's X4 uses *book* equity (X4 = 0.235). Substituting market capitalization (≈$112B / $6.23B liabilities = 17.9) produces **Z ≈ 8.0 — deep in the safe zone**. The low score is a mechanical artifact of a **$1.43B accumulated deficit** and asset-heavy growth capex — normal for a high-growth SaaS, not evidence of default risk. Treat as *not decision-relevant*.

**Piotroski F-Score: 4/9 (Weak).** Points lost on: negative ROA, rising leverage, **dilution**, gross-margin deterioration, and flat asset turnover. Points earned on positive OCF, ROA improvement, accrual quality, and equity growth. The F-score is the most honest single summary of NET: *cash-generative operations, deteriorating unit economics and balance-sheet quality.*

---

## 2. Key Financial Risk Metrics

| Metric | Value | Assessment |
|---|---|---|
| Debt / equity | 3.21x | High optically; converts, not bank debt |
| Debt / assets | 0.61 | High |
| Net debt / EBITDA | **–15.0x (net cash)** | Net cash position |
| Interest coverage (EBIT, LTM) | **–31.9x** | Negative — GAAP unprofitable |
| Interest coverage (EBITDA, LTM) | 2.3x reported / **~14x normalized** | Adequate once Q2'26 charge excluded |
| Cash interest burden | ≈ 0% coupon | **Negligible** |
| Current ratio | **3.80x** | Very strong |
| Quick ratio | 3.80x | No inventory |
| Cash ratio | 3.33x | Very strong |
| Working capital | $4,304M | Ample |
| Cash / total debt | **1.09x** | Debt fully cash-covered |
| Altman Z | 0.54 (book) / ~8.0 (market cap) | Artifact — see above |
| Piotroski F | 4/9 | Weak |
| FCF yield (LTM) | **0.22–0.29%** | Extremely low |
| Cash runway | **Not applicable — FCF positive** | Effectively unlimited |

**FCF sustainability — the real fault line.**

| Period | FCF | FCF margin | SBC | SBC-adj. FCF |
|---|---|---|---|---|
| FY2022 | –$39.8M | –4.1% | $202.8M | –$242.6M |
| FY2023 | $119.5M | 9.2% | $274.0M | –$154.5M |
| FY2024 | $195.4M | 11.7% | $338.5M | –$143.1M |
| FY2025 | $260.6M | 12.0% | $451.5M | –$190.9M |
| **LTM Q3'26** | **$322.0M** | **11.8%** | **$565.4M** | **–$243.4M** |

Headline FCF is improving and stable at ~12% margin — but **SBC has grown faster than FCF every year**, and **stock-compensation-adjusted FCF is *more negative today* (–$243M) than in FY2023 (–$155M).** The company is not self-funding on a fully-loaded economic basis; it is funding compensation with equity and calling the residue "free cash flow."

**Gross margin compression (most under-priced red flag):** 77.3% (FY24) → 74.5% (FY25) → **71.9% (LTM) → 71.2% (Q3'26)**. Cost of revenue grew **+46% in FY25 vs. +30% revenue**, and +14.7% q/q in Q3'26 vs. +12.4% revenue. Roughly **550bp of gross-margin erosion in ~24 months**, consistent with AI inference/infrastructure cost mix. If this continues, the 12% FCF margin does not survive.

---

## 3. Market Risk Profile

| Metric | Value |
|---|---|
| Annualised volatility (756d) | **61.6%** |
| Beta vs SPY | **1.64** (profile: 1.645) |
| Max drawdown (3y) | **–45.0%** |
| Sharpe (rf=0%) | 1.32 |
| Price / book | **~76x** ($111.7B / $1.46B equity) |
| EV / LTM revenue | **~41x** |
| EV / LTM FCF | **~346x** |

Market risk is the **dominant risk in this name, not credit risk.** A 61.6% vol / 1.64 beta stock with a 76x book multiple and a sub-0.3% FCF yield is priced for sustained 35%+ growth *and* eventual margin expansion — the opposite of the current margin trajectory. Sortino was not separately available (data gap), but a 1.32 Sharpe against 45% peak-to-trough drawdown indicates returns have been earned with severe path dependency. In a market-wide drawdown, a 1.64 beta implies roughly **1.6x the index decline**, and the 45% historical max drawdown is a realistic, not worst-case, reference.

*Note an internal inconsistency in the data: profile price $343.69 × 357.1M shares = ~$122.7B, vs. tool-supplied market cap $111.7B. I use the more conservative $111.7B for yields; at $122.7B the FCF yield is 0.26%. Directionally identical.*

---

## 4. Downside Scenario Analysis — Revenue –20%

Applied to LTM revenue of $2,732.8M (–$546.6M), holding gross margin at 71.9% and assuming a 12% cut in cash operating expense (ex-SBC, ex-D&A):

| Line | Base (LTM) | –20% revenue |
|---|---|---|
| Revenue | $2,732.8M | $2,186.3M |
| Gross profit (71.9%) | $1,964.9M | $1,571.9M |
| Cash opex (est., ex-SBC/D&A) | ~$1,684M | ~$1,482M |
| FCF | +$322.0M | **+$131M (6.0% margin)** |
| Cash interest | ~$12M | ~$12M |
| Net cash | +$421M | **+$421M (no burn)** |
| SBC-adj. FCF | –$243M | **–$434M** |

**Findings:**
- **Solvency is not remotely threatened.** FCF remains *positive* at –20% revenue; with $5.13B cash against a $4.7B zero-coupon stack maturing in 2030/2031, NET could endure a multi-year 20%+ revenue decline with **zero refinancing or covenant pressure**. There are no financial maintenance covenants identified on the converts (covenant-light is standard for 0% converts; indentures not directly read — **data gap**).
- **The binding constraint is dilution, not default.** Under stress, SBC-adjusted FCF goes to ~–$434M, forcing either equity issuance or SBC reduction — both equity-negative.
- **Break-even tolerance:** FCF turns negative only around a **–30% revenue shock combined with gross margin falling to ~65%**; even then, cash runway exceeds a decade. **This is a valuation-risk story, not a survivability story.**
- **Equity downside far exceeds fundamental downside.** At 41x EV/revenue, a de-rating to 15x EV/S on the –20% revenue base implies ~$33B EV, or **~$90/share (–74%)** — a loss far larger than the cash-flow impact justifies.

---

## 5. Overall Financial Risk Rating: **MODERATE**

**Not Low**, because: SBC-adjusted FCF is negative and worsening (–$243M LTM, vs. –$155M in FY2023); gross margin has compressed ~550bp in two years with no inflection; F-score 4/9; headline FCF yield ~0.2% and EV/FCF ~346x leave no valuation cushion; 61.6% vol / 1.64 beta / 45% drawdown.
**Not High**, because: **net cash** (+$421M); debt fully covered by cash (1.09x); **current ratio 3.80x**; **zero cash coupon and no maturities before June 2030** — the refinancing cliff has been eliminated; FCF positive and growing ($119M → $195M → $261M → $322M LTM); revenue growth *accelerating* (+39% y/y Q3'26, guided +38% for Q4'26).

**Split rating for the memo:** Credit/solvency risk = **LOW-MODERATE**. Equity/valuation risk = **HIGH**.

---

## 6. Key Red Flags

1. **Negative SBC-adjusted FCF (–$243M LTM, worsening).** Headline 12% FCF margin is dependent on $565M/yr of equity-funded compensation. SBC = 20.7% of revenue and rising.
2. **Gross margin compression: 77.3% → 71.9%.** Cost of revenue +46% vs. revenue +30% in FY25; accelerating again in Q3'26. Left unchecked, this is the mechanism that eventually breaks the FCF story.
3. **Dilution.** Share count 348.4M → 357.1M (+2.5% y/y), F-score dilution test failed, plus **~12.1M shares (3.4%) of latent conversion dilution** from the 2030 notes — which are **already in the money** ($247.67 conversion vs. ~$311–344 spot).
4. **GAAP unprofitability and negative EBIT coverage (–31.9x).** Normalized ~14x EBITDA coverage is adequate but thin for a 61.6%-vol equity.
5. **Unexplained Q2 FY2026 –$205.7M GAAP operating loss** (29.6% of revenue, vs. –13.1% a year earlier) with simultaneously positive operating cash flow. Non-cash, but **unquantified and unverified — a genuine disclosure gap I could not close**.
6. **Valuation as a risk factor:** 76x book, 41x EV/revenue, 346x EV/FCF. The equity, not the company, is the fragile instrument.
7. **Liquidity/financing is genuinely *not* a red flag** — and the market may be mis-modelling NET as a levered growth company when it is a net-cash, zero-coupon issuer.

**Explicit data gaps:** (a) Q2 FY2026 one-off charge not itemized — SEC EDGAR and Cloudflare IR both returned HTTP 403; (b) no credit rating or CDS (no conventional debt outstanding); (c) convert indentures/covenants not read directly — maturity and conversion terms inferred from press releases, with $4.71B carrying value vs. ~$4.25B identified principal (difference = issuance costs/premium); (d) Sortino ratio unavailable; (e) market-cap/price inconsistency noted above.
