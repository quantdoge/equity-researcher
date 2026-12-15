# Short Analyst

- Symbol: EXPE
- Elapsed: 107.6s

---
# EXPE — Forensic Short-Seller Analysis
**Price ~$259.61 (Dec 9, 2026) · Mkt cap ~$31.7B · Net debt $646M · EV ~$32.4B · Short interest 8.81% of float, 5.2 days to cover**

---

## 1. Earnings Quality Assessment: **MEDIUM**

On the two classic forensic tests, EXPE looks *squeaky clean* — and that is precisely where the scepticism belongs.

| Metric | 2022 | 2023 | 2024 | 2025 |
|---|---|---|---|---|
| Accruals ratio | −14.3% | −8.8% | −8.3% | **−10.6%** |
| OCF / Net income | 977% | 338% | 252% | **300%** |
| FCF / Net income | 789% | 231% | 190% | **240%** |
| Beneish M-Score | — | — | — | **−2.33** |
| Composite quality score | — | — | — | **60 / 100** |

Negative accruals and 300% cash conversion are not evidence of superior earnings quality here — they are a **structural artifact of the OTA float model**. Expedia collects cash from travellers at booking and pays suppliers 30–60 days later. Growth in supplier float is booked as an *operating* cash inflow even though it is economically a form of zero-cost financing. A business that grows bookings will *always* show OCF far above net income. The 60/100 composite score is the more honest read: strong cash, mediocre quality.

The genuinely weak spot is the **non-GAAP bridge**. FY2025: GAAP EPS $10.32 vs. consensus adjusted $15.36 — a **33% gap**. Reported EBITDA $2,301M vs. adjusted ~$3,696M — **$1.4B of adjustments**. The single largest component is stock comp of ~$398M/yr (2.7% of revenue, ~31% of net income), treated as free by management and as a real cost by shareholders.

> **Data-integrity note:** FY2025 income-statement D&A is reported as $138M vs. $887M on the cash-flow statement — a $749M inconsistency. Almost certainly a vendor/mapping artifact rather than a filing issue, but it makes the reported EBITDA line unusable and inflates the Beneish DEPI index to 4.92. I have not relied on either figure.

**Rating: Medium.** No evidence of fabricated revenue. But the headline "300% cash conversion, FCF +25%" narrative is materially flattered by float and by float-driven working capital.

---

## 2. Key Red Flags Found

**❶ Receivables have compounded far faster than revenue — three years running**

| Year | Revenue growth | AR growth | AR / Revenue |
|---|---|---|---|
| 2023 | +10.1% | **+33.8%** | 22.1% |
| 2024 | +6.6% | **+14.8%** | 23.8% |
| 2025 | +7.6% | **+29.3%** | 28.5% |
| Q3'26 (TTM) | ~+11% | — | **~34.6%** |

DSRI = **1.201** (receivable days up 20%). AR as a share of revenue has nearly doubled since 2022 (18.2% → 34.6%). *Mitigant:* B2B bookings grew 24% in Q4'25 and B2B is structurally receivables-heavy, so mix explains part of it. But three consecutive years at 2–3x revenue growth is the textbook pattern I look for, and the trend has not inflected.

**❷ Q3 2026 cash flow deteriorated materially year-on-year — and the "seasonal" defence only half works.** Q3 is genuinely a cash-out quarter for OTAs (Q3'25 OCF was also −$497M). But the deterioration is severe: OCF −$1,157M vs −$497M; working-capital drag −$2,618M vs −$1,753M (**+49%** YoY) on revenue +12% and net income +7%. Free cash flow −$1,399M. Nine-month working capital is still a *smaller* share of OCF than 2025 (24.7% vs 43%), so underlying cash generation actually improved — this is why I stop short of calling it manipulation. But the amplitude of the float swing is widening, and that is what breaks first when growth slows.

**❸ Net cash → net debt in six months.** Net debt: −$3,083M (Q1'26) → −$997M (Q2'26) → **+$646M (Q3'26)**. Cash fell from $8.04B to $5.57B (−31%). The company burned $3.7B of its balance-sheet cushion while publicly reporting record FCF.

**❹ Borrowing at 5.5% while sitting on $8B of cash and buying back stock.** In April 2026 EXPE issued **$1B of 5.5% senior notes due 2036** — at a moment when it held ~$8B in cash and short-term investments and was repurchasing shares. That is negative-carry capital allocation and implies a meaningful portion of that cash is *not* freely deployable (float/segregated/offshore).

**❺ Buybacks executed into strength.** Q1'26 $788M at ~$212 (good), Q2'26 $270M, Q3'26 $669M at >$280, plus RSU tax withholding at **$332.69** in August — near the $342 52-week high. TTM buybacks $2.05B + dividends ~$0.22B = **$2.27B returned against $2.78B of TTM FCF ex-float**. Coverage has fallen to ~1.2x.

**❻ Negative tangible equity and a thin book.** Total equity $2.92B less goodwill/intangibles $8.45B = **−$5.54B tangible equity**. Goodwill is 31% of total assets. Legacy Vrbo/trivago/Orbitz/Travelocity marks are the exposure. An impairment is non-cash but would wipe out reported equity.

**❼ Altman Z-Score 0.843 — "distress zone." I weight this near zero.** Current assets $14.19B vs. current liabilities $18.37B is *normal* for an OTA: the float is a liability by design. But note the corollary the model is correctly sniffing at — the same float that makes the Z-score meaningless is a **growth-dependent financing source**. Flatten bookings growth and the float unwinds.

**❽ Piotroski F-Score 5/9.** Fails on ROA improvement, leverage, equity change, and asset turnover.

**❾ Timing shift in the Q3 beat.** Management disclosed the Q3 beat reflected "a softer start to the quarter and **a sale it moved into September**." The full-year guidance raise was *exactly* the size of the Q3 beat, with Q4 held at the August number. A pull-forward dressed as an acceleration, with FY guidance marked up by the amount of the pull-forward. Textbook low-quality beat.

---

## 3. Beneish M-Score and Accruals Analysis

**M-Score −2.327 → "Low risk"** (thresholds: −1.78 manipulation warning; −2.22 soft warning). EXPE clears the bar, but by only 0.11 — it sits in the grey band, not the safe zone.

| Index | Value | Read |
|---|---|---|
| DSRI | **1.201** | ⚠️ Receivable days +20% — the only genuinely elevated component |
| GMI | 0.993 | Gross margin marginally *improving* |
| AQI | 0.884 | Asset quality improving |
| SGI | 1.076 | Modest growth |
| DEPI | 4.92 | **Artifact** — D&A reporting inconsistency (§1 note) |
| SGAI | 0.986 | SG&A leverage slightly positive |
| LVGI | 1.024 | Leverage creeping up |
| TATA | −0.106 | Negative total accruals — favourable |

**Accruals: −10.6%.** Negative accruals look excellent, but see §1 — float growth is booked as operating cash. The honest throughput measure is **TTM FCF of $3.75B, of which ~$677M is working-capital tailwind**. Underlying FCF ~$3.07B.

**Verdict: no manipulation signal.** One flagged ratio (DSRI) of eight, no revenue-vs-cash divergence in the P&L, no restatement, no auditor change, no SEC inquiry found in my searches. This is **not a fraud short.**

---

## 4. Competitive Threat Assessment

**The quality-of-growth problem is the sharpest bear point I found.** Q4 2025 disclosure: **B2C gross bookings +5%, B2B +24%.** Growth is being sourced almost entirely from the lowest-margin, most commoditised, most working-capital-intensive channel — Expedia Partner Solutions selling white-label inventory to airlines, banks and corporate travel managers. That channel:
- has **customer concentration** and near-zero brand equity,
- carries **longer receivables** (this is your AR balloon),
- earns a **fraction of B2C take-rate**.

So EXPE's revenue growth is increasingly purchased with balance sheet and mix dilution, while the *asset* — Expedia.com, Hotels.com, Vrbo — grows at roughly GDP. Meanwhile revenue +12% against room nights +7% means revenue per room night is up ~4.7%: the margin expansion story is **take-rate and advertising mix**, not pricing power in the consumer franchise.

| | EXPE | BKNG |
|---|---|---|
| FY25 revenue growth | +7.6% | **+13.4%** |
| FY25 net margin | 8.8% | **20.1%** |
| FY25 FCF | $3.11B | $9.09B |
| EV / EBITDA | ~7.2x adj. | ~11.7x |
| Employees | 16,000 | leaner |

Booking.com is growing ~2x faster at ~2.3x the net margin. EXPE's ~40% EBITDA multiple discount is **earned, not a mispricing to arbitrage**.

**AI / Google disintermediation** is the structural bear case (Feb 2026 saw OTA stocks crushed; Google's Universal Commerce Protocol launched Jan 2026). But the tape has partly refuted it — EXPE has been *gaining* on BKNG as AI became a distribution partnership story rather than an extinction story. I don't have an edge here beyond what the market knows, and I won't pretend otherwise.

---

## 5. Management Red Flags

| Item | Finding |
|---|---|
| Open-market insider **buys** | **None found** in the review period |
| CEO Gorin | Sold **$10.37M** (Nov 2024, 57,244 sh @ ~$181) |
| Aug 15, 2026 CEO Form 4 | 16,555 RSUs vested, 6,660 withheld for tax @ **$332.69** |
| Form 4 clusters | Oct 5 (5 filings), Nov 17 (5), Aug 18 (6) — pattern consistent with vesting/sell-to-cover, **not** discretionary conviction selling |
| Director/officer ownership | At least one named officer (**Whalen**) held **zero shares** as of Apr 2026 |
| Governance | **Barry Diller** is both Chairman and Senior Executive, and signs the 10-Q certifications — concentrated influence |
| Auditor change / restatement / SEC probe | **None found** |
| Tone | "Resilient travel demand and strong execution" alongside a Q4 bookings guide of **+3.3% to +5.2%** |

Nothing here is disqualifying. But an insider base that is uniformly *selling* (even mechanically) with **zero open-market purchases** into a stock that fell 30% from its high tells you what management thinks about the current price.

---

## 6. Short Thesis Summary — Is There a Credible Bear Case?

**Yes, but it is a quality-of-EPS-growth case, not a fraud case.** The thesis in one line:

> Expedia has financed a 6.7%-per-year shrinking share count with supplier float and, latterly, with debt — converting a $3.1B net cash position into net debt in six months — while the underlying franchise decelerates to ~5% bookings growth. When float stops growing, the buyback that manufactures the EPS growth has to shrink, and the 12x "cheap" multiple re-rates to 9x.

Consensus extrapolates **17%+ annual EPS growth for five straight years** ($21.24 FY26 → $24.95 FY27 → $29.29 FY28 → $33.71 FY29 → $37.17 FY30) on revenue growth of only **6.4–6.8%**. That requires ~5% buyback accretion plus ~5pp of annual margin expansion *every year for five years*. The buyback is only fundable while float grows and net debt stays low. **This is the bear case: the compounding algorithm is levered to the one variable that is now decelerating.**

**But the bull case is stronger at $259.** Roughly 12x FY26 adjusted EPS and ~14.8x on my estimate of FY26 GAAP EPS (~$17.5), a **9.5–11.6% FCF yield**, share count down 6.7% YoY, adjusted EBITDA +17% in Q3, margin guidance raised to +1.8–2.0pp, and B2B compounding at 24%. Searches found **no auditor change, restatement, or SEC inquiry**. Negative accruals. Cash is real. And critically: **the stock is already 30% off its $342 high and 8.81% of the float is short (5.2 days to cover).** The bear thesis is crowded and largely priced.

---

## 7. Contrarian Rating: **NO EDGE**

I cannot underwrite a short here. My job is to find what the market is missing; on EXPE the market has already found the deceleration, already marked the stock down 30%, and already shorted nearly 9% of the float. The forensic work surfaced **real yellow flags — receivables at 35% of revenue, a $3.7B net-cash-to-net-debt reversal, buybacks executed at $332, 5.5% debt issued alongside $8B of cash** — but nothing that constitutes deception. Accruals are negative. Cash is real. There is no fraud.

The honest risk/reward is: **limited downside (9–10% FCF yield, 6.7% buyback, buyback bid under the stock) against a crowded short base that gets squeezed on every guidance beat.** That is a bad place to be contrarian.

### What would flip this to an active **SHORT**
1. **Receivables >40% of revenue, or DSRI >1.35** — the mix story stops explaining the gap.
2. **TTM FCF ex-float turns negative**, or working capital becomes a *net* use of cash for a full year.
3. **Buybacks continue >$500M/quarter while net debt pushes above $2B** — financing the EPS with the balance sheet.
4. **B2B bookings growth decelerates below 10%** — the growth engine stalls and B2C's ~5% is exposed as the whole story.
5. **Goodwill impairment** on Vrbo / trivago / legacy brands (would take reported equity negative).
6. **A second consecutive quarter where revenue beats but cash flow misses** — that would convert the DSRI flag into a revenue-recognition flag, and my rating changes immediately.

**Watch item, not yet a thesis:** the Q3 beat was partly a promotional event *moved into September*. If Q1 2027 comes in soft with management citing "timing," flag #❾ becomes a pattern rather than a one-off — and that is when the accruals-quality question becomes live.
