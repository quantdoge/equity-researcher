# Short Analyst

- Symbol: JKHY
- Elapsed: 73.6s

---
## Forensic Short-Seller Analysis: Jack Henry & Associates (JKHY)

**Price $177.16 (11/30/26) | Mkt cap ~$12.3B | EV ~$12.4B | FY26 rev $2.50B | Net debt $28M**

---

### 1. Earnings Quality Assessment: **HIGH** (no manipulation risk detected)

This is an unusually clean set of books — and that is the most important finding, because it dismantles most of the classic short thesis.

| Metric | FY24 | FY25 | FY26 | Read |
|---|---|---|---|---|
| Cash conversion (OCF/NI) | 1.49x | 1.41x | **1.52x** | Top-decile |
| FCF conversion (FCF/NI) | 1.34x | 1.29x | **1.38x** | Top-decile |
| Accruals ratio | −0.061 | −0.061 | **−0.082** | Negative = conservative |
| Beneish M-Score | — | — | **−2.81** | Well below −2.22 warning |
| Altman Z | — | — | **4.24** | Deep safe zone |
| Piotroski F | — | — | **7/9** | Solid |

Nine consecutive years of negative accruals is the signature of a business that *understates* rather than manufactures earnings. Revenue is collected, not booked.

**One honest caveat on quality:** the composite Earnings Quality score returned 40/100 despite every underlying component being excellent (1.52x cash conversion, −0.082 accruals, 1.38x FCF conversion). That is an internal inconsistency/normalization artifact in the scoring model, not evidence of deterioration. I am weighting the raw components, and they say high quality.

**A second, legitimate caveat:** D&A ($213M) runs 3.2x capex ($67M), and this gap has persisted and widened (capex $35M→$39M→$58M→$53M→$67M). FCF is therefore flattered by a depleting capitalized-software base. Normalizing capex toward the amortization run-rate (~$150–200M) would cut FCF from ~$695M to ~$560–610M and FCF conversion from 138% to ~115%. Still high quality — but not as spectacular as headline. FCF yield normalizes to ~4.6%, not 5.6%.

---

### 2. Key Red Flags Found

**A. Receivables growing 12.0% vs revenue 5.1% — FLAG IS A FALSE POSITIVE.**
The screening tool flags channel stuffing. The DSO series refutes it:

| | FY23 | FY24 | FY25 | FY26 |
|---|---|---|---|---|
| DSO | 59.6 | 52.4 | 48.9 | **52.1** |

FY26 DSO of 52.1 days is *below* FY24's 52.4 and far below FY23's 59.6. The 12% AR growth is measured off an abnormally low FY25 base. **No channel stuffing.** (Note: the FY24 and FY25 balance-sheet rows in the data feed are byte-identical — a feed duplication artifact. This is precisely why the flag overstates. I treat the FY25 AR base as unreliable and lean on DSO, which is directionally intact.)

**B. Capital allocation has become fully distributed — genuine flag.**
FY26 buybacks exploded from $35M to $448M, funded partly by draining cash from $102M to $12M and adding $40M of debt (first debt since FY23's $150M).

- FCF $695M; dividends $170M + buybacks $448M = **$618M = 89% of FCF**
- Equity *fell* from $2,131M to $2,052M despite $503M of net income
- Result: Piotroski F5 (leverage) and F6 (equity change) both score 0

Buying back ~3% of shares at a ~23x multiple while growth decelerates to mid-single digits, and leaving $12M of cash on the balance sheet, is a soft governance concern. It removes the buffer needed if product investment must step up against cloud-native cores. Management is optimizing the EPS line, not the moat.

**C. Consensus sits above the top of guidance — the real short lever.**
FY27 guidance was *raised* to 6.0–6.8% GAAP revenue growth and EPS of $7.33–$7.38. Sell-side consensus in my data is **$7.485 EPS (+1.5% above the high end)** on revenue of $2.705B (+8.4% vs guided 6.0–6.8%). Buy-side expectations already embed a beat-and-raise. This is the most actionable bearish datapoint in the file. *(Caveat: vendor definitions of GAAP vs non-GAAP/deconversion revenue differ; verify before sizing.)*

**D. "Deconversion revenue" — revenue booked when customers leave.**
JKHY separately reports deconversion (termination fee) revenue and guides it explicitly. It is small, but it means reported growth is partly subsidized by customer attrition. Low-quality revenue that should be stripped from the organic growth rate.

**E. Revenue deceleration, partially reversing.** FY24 +6.6% → FY25 +7.2% → FY26 +5.1%. Q4 FY26 printed only +2.9% — then Q1 FY27 rebounded to +8.8%. The trend is genuinely ambiguous, which cuts both ways.

---

### 3. Beneish M-Score and Accruals Analysis

M-Score **−2.81**, driven by TATA of −0.082 (the largest single contributor to a low score) and modest DSRI of 1.065. No GMI deterioration (0.991 — gross margin improving), no AQI signal (1.028), no SGAI creep (1.006). The only mildly adverse index is LVGI at 1.159, which simply reflects the $40M borrowing and cash drawdown — consistent with the buyback flag in 2B, not with balance-sheet stress at 28% debt-to-equity.

M-Score, accruals, cash conversion, and FCF conversion all independently corroborate each other. **There is no accounting manipulation case here.**

---

### 4. Competitive Threat Assessment

The moat is real and the erosion thesis is weak — I will not pretend otherwise.

**Supporting the moat:** 90%+ recurring revenue; core deposit/loan systems that require multi-year, high-risk migrations to replace (typically 18–36 months, with real operational failure risk); beta 0.5; gross margin *expanding* 41.4% → 43.1% and operating margin 22.1% → 24.3% over two years. Expanding margins are the opposite of pricing-power loss. A company losing ground to new entrants does not post +180bp of gross margin expansion.

**The genuine structural bears:**
- **TAM shrinkage.** The US bank/credit union population consolidates ~3–4% annually; every merger removes a client. Management conceded on the Q2 FY26 call that they've outgrown the market "even as the overall number of financial institutions has declined." Growth must come from share gains, cross-sell, and payment volume — not from a growing base. This is a slow, durable headwind, not a cliff.
- **Cloud-native cores** (Thought Machine, Finxact/Fiserv, Mambu, Nymbus) compete for *de novo* and digitally-native charters, not for JKHY's installed base. This caps new-logo growth; it does not dislodge the base.
- **Payments cyclicality.** Payments and card processing carry transaction-volume leverage. A consumer recession hits this segment faster than the recurring core, and the stock's 0.5 beta does not reflect that operating leverage.

Net: moat intact, TAM slowly shrinking, growth structurally capped in the mid-single digits. That is consistent with the actual results.

---

### 5. Management / Governance Red Flags

- **Insider filings: a dense cluster, direction unverified.** 30 Form 4s in the data, concentrated in late Nov 2026 (Nov 24: 8 filings; Nov 18: 9; Nov 10: 2) — immediately after a +10% two-session earnings gap on Nov 4. Also 6 filings on Aug 31. This pattern is consistent with plan-based sales into strength, but Form 4 metadata does not disclose buy/sell direction and I could not retrieve the transaction detail within budget. **Treat as "needs verification," not as evidence.** JKHY insiders have historically been routine, plan-driven sellers; there is no related-party, auditor-change, or restatement history in what I reviewed. (The 10-K fetch returned no document in this feed — an honest gap.)
- **Promotional language: absent.** Management language is notably plain and reconciled to guidance ranges. No red flags on delivery vs. promises; Q1 FY27 was a genuine beat with record revenue.
- **Capital allocation:** see 2B — the one substantive management criticism.

---

### 6. Short Thesis Summary

**Is there a credible bear case? Yes — but it is a valuation trade, not a fraud or deterioration call.**

The forensic work comes back clean: no manipulation, no accrual manipulation, no receivables fraud, no governance scandal, margins expanding, negative net debt. Anyone shorting JKHY as a "melting ice cube" or an accounting story is wrong.

The defensible bear case rests entirely on price and expectations:

- **24x forward earnings** ($177 vs. $7.33–7.38 guided / $7.485 consensus) for a business compounding revenue at ~6.5% and EPS at ~9%. PEG ~2.7.
- That is a **30–60% premium to Fiserv, FIS, and Global Payments** (indicatively ~12–18x), on comparable or slower growth. The premium buys balance-sheet quality and recurring revenue — real, but already paid for.
- **Consensus is above the top of guidance.** Expectations must be beaten, twice yearly, forever.
- **89% of FCF is distributed** with $12M of cash, leaving no cushion.
- **Technical setup:** the stock round-tripped −37% (Jan high $190 → Jun low $120) and has since rallied **+47% off the June low** to $177, back to within 7% of the old high. Longs are near the top of the range with no catalyst.

**Downside math:** de-rating to 18x FY27 ($132) = −25%. Upside to 26x ($192) = +8%. Skew favors the short, but only modestly.

**The other side — and it is stronger than the bear case:** Q1 FY27 delivered record revenue, +8.8% growth, +12.5% operating income, a beat, and a raised guide. Cash conversion is 152%. Beneish is −2.81. Altman is 4.24. ROE is 24%. Net debt is $28M against $2B of equity. This is the highest-quality small-cap fintech franchise in the US, and quality compounders at 24x have a habit of grinding higher rather than de-rating on schedule — especially with a 0.5 beta that makes shorting it expensive and slow.

---

### 7. Contrarian Rating: **NO EDGE**

*(Reject the short thesis on forensic grounds; acknowledge a weak tactical valuation short at the top of the range.)*

**Rationale:** Every forensic test I would use to justify a short — manipulation probability, accruals, cash conversion, receivables integrity, margin trajectory, solvency, governance — comes back clean or better. The single accounting red flag the screener produced (receivables) dissolves under DSO analysis. Margins are *expanding*, which is disqualifying for a moat-erosion thesis. There is no catalyst: no restatement risk, no leverage stress, no departing management, no credible disruptor at the door of the installed base.

The bear case reduces to "it's a 24x stock that should be 19x." That is a legitimate view, but it requires a multiple-compression catalyst that does not currently exist, against a company that just beat and raised.

**Actionable framing:**
- **Do not short here.** A 0.5-beta, clean-books, 24% ROE franchise with 90% recurring revenue is the wrong instrument for a valuation short.
- **If forced to express the view:** only on a re-test of **$185–190** (26x+), sized small, with a stop on a decisive break above $192 (the January 2026 high). Target $140–150 (18–19x) — a ~20% move that could take two to three quarters to realize.
- **Monitor as short-side tripwires:** (1) DSO pushing above 56–58 days — that would make the receivables flag real; (2) GAAP revenue growth printing below 5% for two consecutive quarters while consensus holds 8%+; (3) buybacks continuing above 60% of FCF with cash below $50M; (4) any deterioration in the Payments segment margin, which would signal the transaction-volume leverage cutting the wrong way.

**Honest gaps:** 10-K risk-factor text was unavailable in this feed; insider Form 4 transaction direction could not be verified; peer multiples are indicative rather than pulled from a normalized comp set.
