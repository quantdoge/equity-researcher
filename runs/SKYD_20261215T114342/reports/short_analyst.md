# Short Analyst

- Symbol: SKYD
- Elapsed: 77.7s

---
## FORENSIC SHORT-SELLER ANALYSIS — SKYD (Skydance Corporation / "Paramount Skydance")

**Critical framing before any number is used:** SKYD is not a normal company with a clean time series. Fiscal 2023–24 are **legacy Paramount Global**; FY2025 "annual" is a **4.5-month stub** (post-merger close Aug 7, 2025); Q4 2025 through Q3 2026 are the merged Paramount Skydance; and on **October 6, 2026** the company closed the ~$110–111B Warner Bros. Discovery acquisition. Three distinct accounting entities sit inside these statements. Any model that computes year-over-year ratios across them is measuring arithmetic, not the business. I flag this because it is precisely how the sell-side gets it wrong here.

Current price **$7.74**; implied shares ≈ **5.04B** (market cap $39.0B ÷ $7.74) versus **1.12B** diluted shares reported in Q3'26 — a **~4.5x dilution step** at the WBD close. Reported stock high was $19.37 (Sept 2025); the equity is down ~60% and ~27% in 2026 alone.

---

### 1. Earnings Quality Assessment: **LOW** (but *not* Fraudulent Risk)

Composite earnings-quality score: **0/100**. Piotroski F-Score **5/9**. Altman Z-Score **0.54 — Distress zone** (pre-WBD, i.e., before debt roughly quintupled).

| Metric | Value | Read |
|---|---|---|
| FY25 stub accruals ratio | **−2.47%** | Conservative ("ok") |
| FY24 accruals ratio | −15.0% | Distorted by impairment |
| Cash conversion (OCF/NI) | **−82.8%** | Meaningless — NI negative |
| FCF conversion (FCF/NI) | −55.1% | Meaningless — NI negative |
| TTM OCF (Q4'25–Q3'26) | ~$844M | **2.8% of ~$30B revenue** |
| TTM FCF | ~$486M | **1.6% of revenue** |

**The important, differentiated finding:** the accruals data says these are *conservative*, not aggressive, financials. Operating cash flow exceeds net income by ~$1.1B over the trailing year because non-cash impairments are enormous. This is **not** a revenue-recognition fraud and I will not pretend it is. The quality problem is the *opposite*: repeated "big bath" write-downs that depress today's reported earnings and will artificially flatter tomorrow's — paired with an "Adjusted EBITDA" narrative that bears no relation to GAAP.

**The big-bath trail (this is the core forensic finding):**

- Goodwill & intangibles: **$19.1B (2023) → $12.9B (2024) → $7.8B (2025) → $7.37B (Q3'26)**
- FY2024 booked a **$6.13B goodwill impairment**; Q4'25 alone booked an **operating loss of −$6.93B** (gross profit $3.14B, SG&A $1.77B ⇒ ~$8.3B of other charges)
- Cumulative write-downs ≈ **$14.4B in 24 months**
- Retained earnings: **+$13.8B (2023) → +$7.5B (2024) → −$1.75B (2025) → −$1.47B (Q3'26)** — a ~$15.3B accumulated deficit manufactured in two years

Write-down #1 landed in the final year of Redstone-era control, immediately before the change of control. Write-down #2 landed in the first quarter fully under Ellison control. That is textbook: reset the bar, blame the predecessor, and set up three years of "turnaround" comparisons. It is legal, it is common, and it is a genuine warning about the credibility of forward guidance — not evidence of fraud.

### 2. Key Red Flags Found

1. **Rising content inventory against stagnant revenue.** Inventory **$1.655B → $2.024B (+22.3%)** in one quarter while revenue rose **+1.6%** ($6.91B → $7.03B). Inventory days roughly **doubled** (~23 → ~40 days). Under-amortized content inflates near-term margins and defers cost recognition.
2. **Revenue base is shrinking where the cash is.** Q3'26: TV advertising **−12%**, TV distribution/affiliate fees **−7%**, total TV segment **−3%**. Total revenue growth of +4.8% is being carried by DTC and studios — the structurally *lower*-margin, higher-content-spend pieces.
3. **Interest expense accelerating pre-deal.** $223M → $260M per quarter (+17% YoY), annualizing ~$1.04B on $16.1B debt (~6.5% average cost) — *before* the WBD financing.
4. **Liquidity thinning before the deal.** Cash & ST investments **$1.63B → $1.38B**; total debt **$15.16B → $16.07B**; net debt **$13.53B → $14.70B** in a single quarter in which FCF was **$31M**. Current ratio ~1.10.
5. **Dividend is being debt-funded.** $57M/quarter (~$228M/yr) paid while net debt rises and the credit sits at BB. A cosmetic capital return, not an earned one.
6. **Erratic working-capital swings.** Change in WC: **−$533M (Q1'26) → +$533M (Q2'26) → $0 (Q3'26)**. A $1.07B round-trip with no disclosure-level explanation available in the data I pulled. Cash-flow presentation is not transparent.
7. **Segment-level data inconsistencies in the reported series** (e.g., Q2'26 gross profit $475M and operating income $475M despite $1.44B of SG&A; Q2'26 COGS at 93% of revenue vs 66% in Q3'26). I treat Q2'26 margin detail as unreliable rather than drawing conclusions from it — but note that a company whose own reported quarterly lines don't tie is a company where analysis is harder than it should be.
8. **The receivables flag in the toolset is a false positive.** The screener flagged revenue −58% vs AR −4.4%. That is the stub-period artifact, not channel stuffing. Reported receivables have actually *declined* every period: **$7.12B → $6.92B → $6.62B → $6.10B**. Collections are fine. I explicitly reject this bear point.

### 3. Beneish M-Score and Accruals Analysis

- **M-Score: −2.062** ("moderate risk," between the −1.78 and −2.22 thresholds)
- Components: **DSRI 2.276**, GMI 0.899, AQI 0.916, **SGI 0.42**, DEPI 0.875, SGAI 0.928, LVGI 1.104, TATA −0.0247

**I consider this score uninformative and I will not lean on it.** DSRI is mechanically inflated because the numerator (a point-in-time receivables balance) spans the full post-merger entity while the denominator (revenue) covers only a 4.5-month stub. SGI of 0.42 is nonsense for the same reason. TATA is −0.0247 (negative = conservative). The only genuinely durable signals are **LVGI 1.104** (leverage rising — now dramatically more so) and **GMI 0.899**, which says gross margin *improved*, contradicting a pricing-power-loss thesis.

**Accruals verdict: clean.** No evidence of earnings inflation, capitalization of operating expenses into receivables, or channel stuffing. The manipulation model fires on structure, not on behavior.

### 4. Competitive Threat Assessment — **Severe**

- **Linear TV is the cash engine and it is melting.** Advertising −12% and affiliate fees −7% simultaneously is the worst combination: it means both the ad market and the subscriber base are contracting at once. Affiliate-fee resets at contract renewal create cliff risk that consensus 2%/yr revenue growth does not model.
- **DTC is subscale relative to the arms race.** Paramount+ growing 17% off a ~$3B base competes against Netflix (~$45B+), YouTube, Amazon, and Disney+. Content spend required per incremental subscriber is structurally higher than the leaders'.
- **Studios are hit-driven and the box office has not normalized.** Library value — the centerpiece of the bull case — is being monetized by *selling to the very platforms* that are eroding the owned-and-operated business. Licensing is a melting asset priced at the buyer's option.
- **Sports rights inflation** is a permanent cost headwind; loss of NBA inventory at TNT damaged WBD's most defensible linear asset.
- **AI** cuts both ways: it deflates the replacement cost of the library (a valuation negative) and creates copyright/liability exposure across the whole catalog.

Gross margin is *not* contracting (GMI 0.899 improves) — so I cannot claim pricing-power loss. The threat is volume and terminal value, not margin rate.

### 5. Management & Governance Red Flags — **This is the strongest part of the bear case**

1. **Reverse takeover with no control premium.** A private company (Skydance, ~$1B revenue, Ellison-controlled) acquired control of a ~$29B-revenue public company. Public holders were diluted and received no premium. **Super-voting Class A shares** handed the Ellison family majority voting control of a public company with 17,600 employees.
2. **$1.75B to National Amusements** as part of the control transfer — a payment to the exiting controlling family, not to public shareholders.
3. **Serial empire-building at the top of the cycle.** Paid **$31.00/share for WBD (~$111B incl. debt) at 7.5x *synergized* 2026 EBITDA** — roughly 9–10x unsynergized — for a business with double-digit-declining cable networks, immediately after two years of writing off $14.4B from the *previous* deal. That is a ~$70-90B increase in the balance sheet to buy more of the asset class they just impaired.
4. **Credit market has already voted.** **Fitch downgraded PSKY and Warner Bros. to 'BB'** (from BB+) at close; **S&P to 'BB' from 'BB+'**. Moody's assigned Ba1 and noted debt rises **over $30B, ~67% above the combined 2025 pro forma level**. Fitch's *optimistic* path requires leverage of **6.2x in FY2027** falling to **4.5x in FY2028** — i.e., current leverage is well above 6.2x, and the entire deleveraging story rests on **~$6B of synergies** that have not been delivered by anyone, ever, in media.
5. **Political entanglement / regulatory capture.** The FCC's leverage over the CBS license transfer, the 60 Minutes settlement, and the pattern of regulatory accommodation around the deal create real brand and franchise risk at CBS News — a core, non-replaceable asset whose value *is* its independence.
6. **Insider filings.** 25 Form 4s between July and December 2026, with clusters on **Oct 8** (two days after close) and **Dec 9–14, 2026**. **I could not confirm transaction direction from the metadata returned** — and I will not allege selling I have not verified. The Oct 8 cluster timing strongly suggests RSU vesting/tax withholding at close rather than discretionary distribution. The controlling Ellison holder has been *buying* exposure, not exiting. **This is a point against the short thesis on alignment grounds.**

### 6. Short Thesis Summary

**The arithmetic problem, stated plainly (all figures pro forma / estimated, flagged as such):**

| Item | Estimate |
|---|---|
| Pro forma net debt (post-WBD) | **~$80–87B** |
| Pro forma Adj. EBITDA | ~$13–14B |
| Net leverage (current) | **~6.5–7.0x** |
| Annualized interest @ ~7% | **~$5.5–6.0B** |
| Interest coverage | **~2.2–2.5x** |
| Pro forma OCF (PSKY ~$0.8B + WBD ~$5–5.5B, est.) | ~$6–6.5B |
| Pro forma FCF after interest & capex | **≈ $0 to +$1B** |
| Equity market cap | **$39.0B** |
| EV / EBITDA | ~9x |

**The thesis in one line:** *this is a levered equity stub on a melting ice cube that is currently paying out more in dividends than it generates in free cash flow, being run by a controlling family that has responded to two years of write-downs by buying $90B more of the same asset at 7.5x synergized EBITDA.*

**The non-consensus, checkable points I'd put in a write-up:**

- **Consensus EPS is arithmetically stale.** 2027E net income of **$314M on $68.3B of revenue is a 0.46% net margin**. That $314M is then divided by ~1.1B shares to produce $0.285 "EPS" — but the share count is now **~5.04B**. On post-deal shares, 2027E EPS is roughly **$0.06**, i.e., **~124x** at $7.74, not the ~27x the headline estimate implies. Every "it's cheap on 2028 numbers" argument I can construct is a share-count error.
- **Consensus revenue assumes perpetual 2% growth** ($68.3B → $70.2B → $71.6B → $73.9B, 2027–2030) into a base where the largest cash-generating segment is declining at −12% on advertising. Growth must come *entirely* from DTC and studios plus synergies.
- **Goodwill/intangibles will reset toward $40B+** on purchase accounting — roughly **100%+ of the current market cap**. There is no tangible book floor. Expect write-down #3 within 24–36 months, on the same two-year cadence as #1 and #2.
- **The dividend is the tell.** $228M/yr against ~zero FCF and a BB rating is management signaling to the equity at the expense of the credit.

**The other side — and it is strong enough to demand respect:**

- The equity has **already fallen ~60%** from $19.37. This is not an undiscovered bear case; it's consensus. Linear-TV-decline shorts have been right for a decade and early for a decade.
- **$6B of synergies plus the deepest film/TV library outside Disney** is a real asset, and Ellison is 40-ish, personally exposed, and has Oracle-family capital behind him. He can inject equity. Shorts get run over by exactly that.
- **Squeeze risk is demonstrated, not theoretical:** on Aug 13, 2025 the stock ran from $10.92 to **$17.17 intraday (+57%, closed +37%)** on 134M shares. A BB credit with a controlling holder and a large short base is a bad place to be levered short.
- DTC is genuinely inflecting (DTC revenue +10%, Paramount+ +17%) and combined scale changes distributor negotiating leverage.
- Asset sales (BET, Showtime, studio real estate, cable-network divestitures) could delever faster than Fitch models.

**Honest gaps:** I could not retrieve the pro forma debt bridge (SEC and IR static files returned 403), so net debt and EBITDA are triangulated from credit-agency commentary and press reports, not from the filing itself. WBD's standalone OCF is an estimate. Segment-level quarterly figures contain internal inconsistencies I could not resolve. Share count is derived from market cap ÷ price, not from the cover of the 10-Q.

### 7. Contrarian Rating: **SHORT** (moderate conviction — better expressed in credit than equity)

- **Earnings quality: LOW.** Conservative, not fraudulent. No accounting manipulation, no channel stuffing, no receivables fraud. I explicitly reject those bear points.
- **Governance: POOR**, and this is where the real edge sits — control extraction, serial value-destructive M&A, a debt-funded dividend, and a credit now two notches into high yield.
- **Valuation: not cheap enough to be a layup.** ~9x EV/EBITDA, ~zero free cash flow, 2.2–2.5x interest coverage, and a stale consensus EPS that overstates earnings power by ~4.5x on a per-share basis. A further de-rating to 6–7x EV/EBITDA implies equity value of ~$20–25B, i.e., **−35% to −50%** — while a credit event implies −80% or worse. The asymmetry favors the short.
- **But:** the "Strong Short" case was at $15–19 in 2025. At $7.74, after a 60% decline and two rating downgrades, the incremental forensic edge is thin. I would **not** size this as a high-conviction short. The cleanest expression of the bear view is **short the unsecured debt / buy protection**, where the collateral and covenant package is weakest and the squeeze dynamic does not apply. If shorting the equity, do it as a defined-risk put structure sized for a 40%+ melt-up, not a naked short.
