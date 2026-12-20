# Fin Risk Analyst

- Symbol: QNT
- Elapsed: 58.9s

---
I have what I need. Here is the complete financial risk assessment.

---

# QNT — Quantinuum Inc. | Financial Risk Assessment
**As of:** 18 Dec 2026 (last close $67.70) | **Sector:** Technology / Computer Hardware (Quantum Computing)
**Reporting currency:** USD | **IPO:** 4 Jun 2026 (Nasdaq) | **Latest filing:** Q3 FY2026 10-Q (period ended 30 Sep 2026)

## 1. Credit Risk Assessment

**Rating: Sub-Investment-Grade (crossover) — "Net-Cash, No-Earnings" profile**
*No formal agency rating or CDS spread available (unrated, no public debt).*

This is an unusual credit: **solvency risk is minimal, but there is zero debt-service capacity.** Total debt is $32.0M against $2,919.8M of equity — leverage of 1.1%. Interest expense is $0 in every period reported. Against that, Q3'26 EBIT was –$132.8M and TTM GAAP operating loss is roughly –$700M. **Interest coverage is not computable (no interest expense, negative EBIT)** — the metric is undefined and I flag it as a data gap rather than a passing grade. Any future debt issuance would be sized off the $1.9B cash pile, not off cash flow.

What supports the credit is the balance sheet post-IPO: **$1,936.1M cash and short-term investments, $1,904.1M net cash**, and equity/assets of 94.6%. The IPO raised ~$1.68B (28M shares at $60).

**The Z-score and F-score are both structurally distorted here and should not be relied on:**
- **Altman Z = 5.33 ("Safe")** — but read the components: x3 (EBIT/TA) = **–0.308**, x2 (retained earnings/TA) = **–0.404**, x5 (asset turnover) = **0.017**. The entire "safe" reading comes from x4 (book equity/liabilities) = 10.68, an artefact of carrying almost no liabilities. On Q3'26 data the score would be even higher (~10.8) purely for the same reason. **The Z-score is telling us the company has no debt, not that it is financially healthy.**
- **Piotroski F = 4 ("Weak")** — the fails are the ones that matter: F1 (positive ROA) = 0, F2 (positive operating cash flow) = 0, F4 (accruals quality) = 0, F5 (lower leverage) = 0, F9 (asset turnover improvement) = 0. Note F4 failed because Q4'25 net income was *positive* ($67.9M) while operating cash flow was negative — a non-operating gain, not earnings quality.

## 2. Key Financial Risk Metrics

| Metric | FY2025 (audited) | Q3'26 (latest) | Assessment |
|---|---|---|---|
| Total debt | $10.5M | $32.0M | Negligible |
| Debt / Equity | 0.01x | **0.011x** | No leverage risk |
| Net debt / EBITDA | 1.41x *(reported on negative EBITDA — sign-meaningless)* | –$1,904M net cash | Net-cash |
| Interest coverage | n/a (interest expense = $0) | n/a | **Data gap — undefined** |
| Current ratio | 14.25x | **24.9x** | Exceptional |
| Quick ratio | 14.25x | 24.8x | Exceptional |
| Cash ratio | 13.66x | 24.2x | Exceptional |
| Working capital | $745.6M | $1,913.5M | — |
| Equity / Assets | 91.4% | 94.6% | — |
| Altman Z | 5.33 (Safe) | ~10.8 (est.) | **Not meaningful — zero-debt artefact** |
| Piotroski F | 4 / 9 (Weak) | — | Weak, as expected pre-profit |
| Revenue (TTM) | $30.93M (FY25) | **$29.31M** | Flat-to-down TTM |
| Gross margin | 62.2% | 64.7% GAAP / **74.6% non-GAAP** | Improving |
| Adjusted EBITDA | — | **–$80.5M** (vs –$45.3M yr ago) | Deteriorating |
| FCF (TTM) | –$235.4M (FY25) | **–$372.1M** | **Burn accelerating +58%** |
| Goodwill & intangibles | $900.4M | $872.5M | **30% of equity** |

**Cash runway (cash $1,936.1M):**
- vs. TTM FCF burn of $372.1M → **5.2 years**
- vs. Q3'26 annualised adj. EBITDA burn of $322M → **6.0 years**
- vs. Q3'26 annualised FCF burn of $505M → **3.8 years**

**Runway ≈ 4–5 years — no near-term refinancing cliff and no debt maturities (short-term and long-term debt lines both $0 on the balance sheet; only $32M of operating-type debt).** Note the $100M CHIPS R&D award is an **equity contract that does not touch the P&L and had not yet reached the cash line at Q3** — it should not be counted as revenue or as liquidity.

> **Data correction:** `calculate_fcf_yield` returned –10.47% using an inferred market cap of **$2.25B**. That is wrong — it appears to use the ~33–37M Class A weighted-average share count only. Total shares outstanding are **~265.7M (43.3M Class A + 222.3M Class B)**, giving a market cap of **~$18.0B** at $67.70 (consistent with the $17.83B in the company profile). On the correct figure, **TTM FCF yield is –2.1%**, not –10.5%.

## 3. Market Risk Profile — the dominant risk

| Metric | Value |
|---|---|
| Annualised volatility (180d) | **113.1%** (~7.1% daily σ; a 2σ day = ±14%) |
| Beta vs SPY | **2.32** (tool) / 2.08 (profile) |
| Max drawdown | **–66.65%** — from $83.17 (6 Jul) to $27.74 (20 Nov) |
| Sharpe (0% rf, per tool) | 0.719 |
| **Sharpe at actual 10Y rf of 4.97%** | **≈0.16** |
| Buy-and-hold since IPO (4 Jun → 18 Dec) | **+12.1%** |

The 0.719 Sharpe is an artefact of the 0%-risk-free assumption. The 10Y Treasury is at **4.97%** (2Y 4.68%, 30Y 5.34%, 2s10s **+29bp, no inversion**). Using the risk-free rate the tool omitted, the 6.5-month return of +12.1% annualises to ~23%, giving an excess Sharpe of **~0.16** — mediocre risk-adjusted return for triple-digit volatility. An investor who held through the drawdown was down 67% at the low and is only modestly above water now, despite the +144% rebound from the 20 Nov trough.

**Cost-of-equity implication:** at a 4.97% risk-free rate and 2.32 beta, cost of equity is roughly **17–18%**. That is a punishing discount rate for an asset whose cash flows are all post-2030. A 200bp rise in the long end would compress the valuation multiple materially — this is a pure duration asset.

## 4. Downside Scenario — Revenue –20%

Assuming FY2027 revenue of ~$65M (management guides >100% growth off the raised FY2026 range of $31–34M) is cut 20% to ~$52M:

| | Base | Revenue –20% |
|---|---|---|
| Revenue | $65M | $52M |
| Gross profit (74.6% GM) | $48.5M | $38.8M |
| Adjusted EBITDA | –$322M | **≈ –$332M** |
| Net cash | $1,904M | $1,904M |
| Cash runway | ~5.9 yrs | **~5.7 yrs** |
| EV/Revenue | ~247x | ~309x |

**The critical finding: a 20% revenue shortfall is nearly irrelevant to the company's financial survival.** The cost base is R&D and opex, not cost of revenue, so gross margin of 74.6% means a $13M revenue miss translates to only ~$10M of EBITDA — 3% of the annual burn. **Solvency is not the downside case.**

The real downside is valuation and funding: at the current $18.0B market cap / $16.1B EV, QNT trades at **~495x FY2026E revenue and ~247x FY2027E revenue**. A growth stumble that re-rated the equity to 20x forward revenue would imply roughly $1.0B EV, or **~$2.9B market cap including net cash — an ~84% decline** — even though the company would remain solvent with ~6 years of cash. A severe stress case combined with a burn increase (capex is ramping: $78.8M TTM, with Q3 alone at $25.5M for Helios systems plus a second system in Singapore) would compress runway toward ~3.5 years and force a heavily dilutive equity raise.

## 5. Overall Financial Risk Rating: **HIGH**

Breakdown by dimension, because a single label hides the real profile:

| Dimension | Rating | Driver |
|---|---|---|
| Credit / solvency | **Low** | No debt, $1.9B net cash, 94.6% equity/assets |
| Liquidity | **Low** | 24.9x current ratio, 4–5 yr runway, no maturities |
| Market / price risk | **Critical** | 113% vol, 2.32 beta, –67% max DD |
| Valuation / duration risk | **Critical** | ~495x 2026E EV/Sales, ~17–18% cost of equity |
| Earnings / business risk | **High** | Negative EBITDA, negative FCF, accelerating burn |
| Governance / overhang | **High** | 47.4% shareholder registered for resale |

**Bottom line: QNT will not go bust on this balance sheet. The risk is entirely to the equity.** This is a well-funded, unloved-volatility, pre-revenue option on a quantum roadmap, priced for near-perfection.

## 6. Key Red Flags

1. **Cash burn is accelerating, not converging.** TTM FCF –$372.1M vs FY2025 –$235.4M (**+58%**). Q3'26 FCF alone –$126.4M, an annualised –$505M. Adjusted EBITDA loss widened to –$80.5M from –$45.3M a year ago. Cash fell $170.6M sequentially in Q3.
2. **Stock-based compensation is enormous.** Q3'26 SBC of **$484.7M — over 5,300% of the $9.1M quarterly revenue.** At ~$50/share that run-rate implies ~9–10M new shares per quarter, or **~3.7% dilution per quarter (~15% annualised)**. If SBC persists at this level it is the single largest consumer of shareholder value.
3. **47.4% shareholder overhang.** Honeywell holds 124.6M shares (~$6.45B) **registered for potential resale**, and the IPO lock-up expired around 10 Dec 2026. Supply overhang is structural, and the December rally occurred immediately around that expiry.
4. **Altman Z (5.33) and Piotroski F (4) are both misleading** — the Z-score is a zero-debt artefact (x3 = –0.31, x2 = –0.40), and the F-score's failures correctly flag negative operating cash flow and poor accruals quality. Do not present the 5.33 as a strength.
5. **Revenue quality is lumpy and concentrated.** Government is the majority of revenue. Q3's +233% YoY growth is measured off a ~$2.7M base; TTM revenue of $29.3M is actually *below* FY2025's $30.9M. Bookings ($98M in Q3, ~$104M YTD) are the better leading indicator, but bookings ≠ revenue and the conversion lag is unquantified.
6. **$872.5M of goodwill and intangibles = 30% of equity.** On a business whose enterprise value rests on an unproven technology roadmap, this is real impairment risk that would hit book equity (and any future leverage test).
7. **$130.8M of cash "share repurchase" in Q3'26** — likely net share settlement/tax withholding on vesting equity awards. A cash-burning company paying $130M to settle comp while raising no new equity is a use of cash that competes directly with R&D.
8. **The $100M CHIPS award is an equity contract, off P&L and off the Q3 cash line.** Do not let it be counted as revenue or as available liquidity.

## Data Gaps (explicitly flagged)
- **No credit rating or CDS spread** — unrated, no public debt; not obtainable.
- **Interest coverage not computable** — zero interest expense, negative EBIT.
- **Peer multiples unavailable** — `get_sector_peers` returned mega-caps (AAPL, NVDA, MSFT, AVGO, TSM), which are not meaningful comparables for a pre-revenue quantum pure-play. No credible peer-relative valuation was possible.
- **Market-cap / share-count inconsistency across sources** — profile $17.83B, tipranks $14.36B on 45.6M shares, FCF tool $2.25B. I used the 265.7M total share count (43.3M Class A + 222.3M Class B) which reconciles to the profile's $17.83B.
- **Altman Z and Piotroski F are computed on FY2025 pre-IPO data** and are structurally distorted (see above); my Q3'26 Z of ~10.8 is my own estimate from the quarterly balance sheet, not a tool output.
- **No debt maturity schedule or revolver details** available in the returned data; balance sheet shows zero short- and long-term debt lines, so no refinancing cliff is evident, but full commitment disclosures were not retrievable.
- **Price history covers only ~140 trading
