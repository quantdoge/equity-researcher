# Short Analyst

- Symbol: LVS
- Elapsed: 68.5s

---
I have enough to write. One note before the report: I could not retrieve the 10-K text (only the SOX certification from the 10-Q), so the asset-quality anomaly is flagged as **unverified**.

---

# LAS VEGAS SANDS CORP (LVS) — Forensic Short-Seller Analysis

**Reference price $36.61 | Market cap ~$22.95B | Net debt $12.3B | EV ~$35.3B**
*Price data conflict: platform quote $36.61; my last OHLC print is $55.58 (27-Feb-2026); third-party sources cite $34–44 during 2026. Directionally identical — LVS is down ~45–51% from its Dec-2025 high of ~$67.74.*

---

## 1. Earnings Quality Assessment: **MEDIUM** (deteriorating)

**Not a fraud. A peak-cycle earnings story on a levered balance sheet.** LVS's accruals are *negative* three years running (−6.4%, −8.5%, −9.2% of assets) and cash conversion is 186%. Genuine cash-backed earnings. But the FY2025 trend lines broke in a way that matters:

| FY2025 | Change |
|---|---|
| Revenue | **+15.2%** |
| Net income (attrib.) | **+12.5%** |
| Operating cash flow | **−5.6%** |
| Working capital change | +$19M → **−$784M** (an $803M swing) |

That is the core forensic finding: **reported earnings grew while operating cash flow contracted.** It was masked by capex falling $1,580M→$1,243M, which propped FCF up to $1,780M. In 2026, revenue has rolled over (see §3), so the working-capital reversal now hits *reported* earnings too.

Earnings quality score 47/100. Piotroski F 7/9 — failing only F5 and F6, both leverage/equity items, both caused by buybacks.

---

## 2. Key Red Flags

1. **Receivables outrunning revenue.** AR +77.9% vs revenue +15.2% in FY2025. DSO 13.5 → **20.8 days**. DSRI 1.544. Macau credit receivables are a historically proven loss zone for LVS — and this build happened into a top that has since reversed.
2. **Asset-quality index blowout.** AQI **2.144**. PPE fell $2,322M while capex was +$1,243M and D&A $1,540M — implying ~$2.0B of unexplained PPE reduction offset by a ~$3.0B increase in *other* non-current assets. **Unverified** — 10-K text was unavailable and this may be a vendor mapping artifact. Demands a look at the 10-K before acting on it. *(Do not treat as proven.)*
3. **Capital allocation is destroying value.** FY2025: dividends $833M + buybacks $2,217M = **$3,050M, or 171% of $1,780M FCF**, funded with $2,386M of new debt. Shares 735M→693M implies an average repurchase price near **$50**; the stock is now ~$36.61 — ~27% below the buyback average. Implied current share count (~627M) suggests they kept buying the decline. Equity collapsed $3,160M→$1,934M.
4. **No balance-sheet cushion.** Total liabilities/assets **91.2%**; equity/assets 8.8%. **Altman Z 1.41 (distress zone)**; ~2.04 using market cap instead of book — still grey zone. Net debt/EBITDA ~2.7x on FY2025's $4.50B, but EBITDA is now falling, so the ratio is mechanically rising. Interest expense ~$750M/yr, coverage ~4.0x and compressing.
5. **Margins eroding = pricing power loss.** Macau *reinvestment* (promotional spend) rose from 19.7% (2023) to **24.0% (2026)** — 430bps of margin handed back to defend share. Sands China Q3'26 EBITDA $601M→**$529M**, margin **−420bps to 27.3%**. This is the textbook signature of an oligopoly transitioning into a share fight.
6. **Insider selling, zero insider buying.** ~$3.9–4.0M of open-market sales in the 12 months to Dec-2026, no open-market purchases (Forman 11,400 @ $54.09 Apr-26; Chafetz 30,000 @ $69.76 Dec-25). **Immaterial in dollars (<0.02% of cap)** — I will not oversell this. The signal is the absence of *any* insider bid at a 50% drawdown.
7. **Consensus is stale and too high.** 2026E EPS $2.769; 9M-2026 actual = **$1.86** ($0.85 + $0.53 + $0.48). Hitting consensus needs ~$0.91 in Q4 against a $0.59 comp with revenue decelerating. My estimate: **$2.25–2.45**. Consensus is ~15–20% too high.

*Data-quality caveats:* (a) Q2-2026 income statement shows COGS $2,536M with gross profit = operating income = $618M and SG&A = $0 — a vendor mapping error, not a company issue. (b) FY2025 income-statement NI $1,627M vs cash-flow NI $1,866M is simply Sands China's ~30% noncontrolling interest — **not** a red flag.

---

## 3. Beneish M-Score & Accruals

**M-Score = −1.723 → "likely manipulator"** (threshold −1.78). Barely over the line, and I want to be precise about *why*: it is a **two-variable flag, not a manipulation pattern.**

| Index | Value | Read |
|---|---|---|
| DSRI | **1.544** | Receivables flag — real, worsening |
| AQI | **2.144** | Asset-quality flag — **unverified** |
| GMI | 0.981 | Gross margin *improved* (benign) |
| SGI | 1.152 | Growth (benign) |
| DEPI | 0.764 | Depreciation rate rising (benign) |
| SGAI | 0.897 | SG&A leverage improving (benign) |
| LVGI | 1.076 | Mild leverage increase |
| TATA | **−0.0637** | **Negative total accruals — the opposite of manipulation** |

Sensitivity: neutralize AQI to 1.0 → M = **−2.185** (softer warning). Neutralize AQI *and* DSRI → M = **−2.686** (clean). The entire flag rests on receivables and one unexplained asset reclassification. **TATA being strongly negative is the single best exculpatory datapoint in this whole file.**

**Accruals:** −0.0637 (2025), −0.0851 (2024), −0.0921 (2023). Consistently negative. This business converts earnings to cash because D&A ($1.54B) is enormous relative to net income. **This is not an Enron.**

---

## 4. Competitive Threat Assessment: **genuinely worsening, but from a legally protected base**

**The bear case (what the market mispriced):**
- Macau GGR turned: FY2025 **+9.1%** (MOP247.4B) → government FY2026 forecast MOP236B (**−4.6%**) → actual Oct-2026 **−10%**, Nov-2026 **−11%**, **six consecutive monthly declines**. H2 is running well below the full-year forecast — consensus is still behind the curve on Macau.
- High-end/rolling softness in *both* Macau and Singapore — LVS's most profitable customer segment.
- **Singapore is capacity-capped until ~2031.** MBS is ~half of property EBITDA and has "little room left to grow" on volume. Growth now requires the multi-billion-dollar IR2 expansion — which consumes precisely the FCF that the bull FCF-yield argument depends on.
- Macau reinvestment intensity 19.7%→24.0% proves LVS is paying more for the same revenue.

**The bull side, stated plainly:** LVS's moat is not technological — it is a **regulatory licence wall**. Macau concessions run to 2032; Singapore is a two-operator duopoly with no new licences. You cannot build a competing Cotai or Marina Bay Sands. That is a far more durable moat than most "eroding" short theses. New entrants are not taking share; the *incumbent duopoly is simply competing harder with itself* as the luxury cycle cools.

---

## 5. Management & Governance: **mixed, no fraud indicators**

- **No auditor change** evidence; SOX certifications clean (I reviewed the Q3-2026 Ex-31.1 — standard, unqualified).
- **No related-party or self-dealing signals** found.
- Capital allocation is the governance problem: **$3.05B returned against $1.78B FCF at ~$50/share**, financed with debt, with equity now 8.8% of assets. That is a defensible accusation of poor judgement, not of bad faith.
- The **20% dividend hike** into three straight quarters of falling MBS profit is a promotional tell — paying shareholders with borrowed money to project confidence.
- Insider activity: routine compensation grants (the Feb and May-2026 multi-CIK Form 4 clusters are annual equity awards), plus modest open-market sales, zero purchases.

---

## 6. Short Thesis Summary — is there a credible bear case?

**Yes, and it is well-evidenced — but it is largely *already paid*.**

The credible bear case: *peak-cycle 2025 earnings + capacity-capped Singapore + structurally rising Macau promotional spend + 91% liabilities/assets + value-destructive buybacks at $50 = earnings that must fall.* That thesis has been validated: revenue YoY collapsed from **+26.0% (Q4'25) to −0.66% (Q2'26) to −3.45% (Q3'26)**; MBS EBITDA **−21%** in Q3'26; the stock fell ~45–51%.

**What's left is arithmetic, not revelation:**

| Scenario | 2027 EPS | Multiple | Value | vs $36.61 |
|---|---|---|---|---|
| Macau keeps declining | $2.10 | 11x | ~$23 | **−37%** |
| Base: flat cycle, consensus cut | $2.40 | 13x | ~$31 | **−15%** |
| China stimulus, luxury re-rates | $3.00 | 15x | ~$45 | **+23%** |

Roughly symmetric, with fat tails in both directions. Note that **consensus 2027 EPS of $2.98 already embeds a recovery** — that's the cleanest remaining catalyst (estimate cuts), not a structural collapse.

**And the bull case is real:** EV/EBITDA ~7.8x trailing / ~8.7x on depressed 2026E is not a bubble multiple. FCF yield 7.8%. **BBB investment-grade** (Fitch reaffirmed Sands China, Oct-2026) — refinancing risk is low, not acute. Negative accruals. No Las Vegas exposure. Record MBS EBITDA of $2.9B in FY2025 with Q1-2026 MBS EBITDA **+30.2% to $788M** proving the operating leverage is intact when volumes return.

---

## 7. Contrarian Rating: **NO EDGE** *(tactical short only, not a structural short)*

**I am rejecting the structural short thesis. Honesty requires it.**

This is not a Hindenburg situation. There is no accounting fraud — negative accruals, 186% cash conversion, and a clean TATA are decisive against it. There is no moat collapse — there is a regulatory wall through 2032 and a duopoly with no new entrants. There is no valuation bubble — 7.8x EV/EBITDA on IG credit.

The two flags that *would* have justified a short (DSRI 1.544 and AQI 2.144) are (a) too small to move a $23B cap, and (b) one of them is unverified. The Beneish "likely manipulator" call is an artifact of exactly those two inputs and collapses to −2.686 without them.

**The correct short entry was December 2025 at ~$67.75. It is gone.** Shorting a levered, IG-rated, licence-protected duopolist after a 50% decline, into a possible Chinese stimulus, at 7.8x EV/EBITDA, is where contrarian shorts go to die — the reflexivity now cuts *against* the short seller.

**What I would actually do:**
- **No structural short.** No borrow cost is worth this risk/reward.
- **Tactical short window** around the Q4-2026 print, targeting the ~$0.91 Q4 consensus that cannot be earned — small size, defined stop, catalyst-bounded.
- **Monitor these three, in order:** (1) Macau monthly GGR — a break below −10% sustained into Q1-2027 turns this into a genuine short again; (2) the **unverified $3.0B non-current asset build** — if the 10-K shows aggressive capitalisation rather than a reclassification, my rating changes materially; (3) any further debt-funded buyback above $40 — that would signal management is defending the stock rather than the balance sheet, and would be the strongest incremental bear signal available.

**Net: Earnings quality Medium. Fraud risk Low. Moat intact but rent-extraction power eroding. Balance sheet the real vulnerability, not the P&L. Rating: No Edge.**
