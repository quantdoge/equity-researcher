# Short Analyst

- Symbol: ACN
- Elapsed: 66.0s

---
I have enough to conclude. Two confirmations matter: the June-2026 crash was a genuine guidance cut citing **softer bookings and delayed client decisions** (gapped −18.9%, closed −18.0%), and the stock has since round-tripped from $125 back to $265 before settling at $223.

---

# FORENSIC SHORT ANALYSIS — ACCENTURE plc (ACN)

**Price $223.31 | Mkt cap $131.7B | EV $132.3B | FY26 rev $74.18B | Net debt $0.57B**
Context: peak $378.59 (Feb-25) → trough $123.76 (Jun-26, −67%) → $265 (Nov-26) → $223. Down 41% from peak, but **+80% off the low.**

---

## 1. Earnings Quality Assessment: **HIGH**

This is the uncomfortable finding: I went looking for manipulation and did not find it.

| Metric | FY23 | FY24 | FY25 | FY26 |
|---|---|---|---|---|
| Accruals ratio | −5.18% | −3.34% | −5.80% | −5.43% |
| Cash conversion (OCF/NI) | 139% | 126% | 149% | 148% |
| FCF conversion (FCF/NI) | — | 116% | 142% | 139% |

Four consecutive years of **negative accruals**. Book earnings understate cash earnings every single year. Cash conversion >125% throughout. Revenue is not outrunning collections at the aggregate level. There is no fraud signature here.

**One honest caveat on that 148%:** OCF of $12.36B includes $2.36B D&A and $2.10B SBC add-backs — $4.46B of non-cash charges against an $3.99B OCF-over-NI gap. Adjusting OCF for SBC as a real economic cost: $10.26B / $8.37B NI = **123% cash conversion, not 148%.** Still genuinely high quality, but ~25pts of the headline is an artifact of large non-cash charges, one of which (SBC, $2.10B = 25% of net income) is a real cost to owners.

*Data gap/flag: the composite `earnings_quality_score` returned **40/100**, which is inconsistent with its own components (accruals −5.4%, cash conversion 1.478, FCF conversion 1.389 — all passing). I weight the components over the composite and treat the 40 as a scoring artifact, but flag it rather than hide it.*

---

## 2. Key Red Flags Found

**#1 — Receivables outgrowing revenue for three straight years; DSO +10.7 days.**
AR growth vs revenue growth: FY24 +11.8% vs +1.2% (**flagged**), FY25 +9.7% vs +7.4%, FY26 +9.0% vs +6.5%. Cumulative effect on days sales outstanding: **69.6 → 76.9 → 78.5 → 80.3 days (FY23→FY26).** On FY26 revenue that drift represents roughly **$2.2B of incremental receivables** — cash that has been recognised as revenue but not collected. This is the cleanest accounting flag in the file. Benign explanation (mix shift to larger enterprise and public-sector deals) is plausible, which is why this is a *watch item*, not a *proof*.

**#2 — Balance sheet compounding 2.5× faster than the revenue it supports.**
Asset turnover (revenue / avg assets): **1.302 → 1.211 → 1.148 → 1.067** (FY23→FY26), −18% in three years. Total assets grew at an ~11.7% CAGR since FY22 vs revenue at ~4.75%. Growth is increasingly *bought* rather than *earned*. This is confirmed independently by the Piotroski F-Score, which failed on exactly this component (F9 asset turnover = 0) alongside F3 (ROA declined 12.68% → 12.04%) and F5 (leverage rose).

**#3 — Goodwill and intangibles are 89% of book equity; tangible equity is 2.7% of market cap.**
Goodwill+intangibles $29.73B vs total equity $33.26B → **tangible book equity of just $3.53B.** Goodwill grew from $15.06B (FY22) to $29.73B (FY26), **+97% / ~18.5% CAGR — roughly 4× the revenue CAGR.** ACN nearly doubled its acquired-asset base to deliver 20% cumulative revenue growth. Each incremental dollar of acquired revenue is getting more expensive. If AI compresses the value of acquired digital/creative/consulting capabilities, the impairment runway is large and lands directly on a thin tangible equity base.

**#4 — FY27 EPS growth is being manufactured by the buyback while EBITDA declines.**
Consensus FY27: revenue **+2.8%**, EBITDA **−0.8%** ($13.92B vs $14.03B actual), yet EPS **+6.6%** ($14.456 vs $13.56) and net income +4.4%. The 6.6% EPS growth is *entirely* share-count and below-the-line (diluted shares 617.5M → ~600M, Q1-FY27 already printed 601.6M vs 626.0M, −3.9%). Same pattern in FY26 actuals: revenue +6.5%, net income +9.0%, **EPS +11.6%.** The buyback is doing ~2–4 points of annual EPS work. Owners are being shown earnings growth that the operating business is not producing.

**#5 — 99% of FCF returned while flipping from net cash to net debt.**
FY26: buybacks $7.52B + dividends $3.99B = **$11.51B vs FCF $11.62B (99%).** Simultaneously total debt rose **$8.18B → $13.40B (+$5.21B)**, swinging the balance sheet from **$3.30B net cash to $0.57B net debt.** Levering up to repurchase equity in a decelerating business is a capital-allocation yellow flag, not yet red — leverage is 0.04× EBITDA.

**#6 — Historical buyback capital destruction.**
FY24 + FY25 repurchases of **$9.14B** were executed at average prices of roughly $315 / $300 (approximate, from average closes). Those same shares are worth ~$6.6B at $223. Call it **~$2.5B of value transferred away from continuing holders.** Management's buyback timing has been reliably procyclical. (In fairness: FY26's $7.52B was deployed at *lower* prices than FY25's $4.62B — discipline is improving.)

**#7 — D&A up 118% in two years vs capex up 44%.**
D&A: $1.08B (FY24) → $1.71B (FY25) → $2.36B (FY26). Capex: $517M → $600M → $743M. D&A now runs **3.2× capex.** Most likely acquisition-intangible amortisation (consistent with goodwill growth) — **and if so, the accounting is conservative, not aggressive**, so I do not score this as manipulation. But it warrants a 10-K disclosure review I could not complete within budget.

**#8 — Margin expansion *during* deceleration = harvesting, not compounding.**
Operating margin: 14.79% → 14.68% → 15.38% → **16.80% (Q1-FY27)**. Gross margin flat-to-up (32.6% → 31.9% → 32.1% → 33.1%). Pricing power is *intact in the accounts* — but margins expanding while revenue growth halves from 8.3% to 3.7% YoY is the classic signature of a firm managing for margin because growth is unavailable. It protects near-term EPS and it caps the terminal growth rate.

---

## 3. Beneish M-Score & Accruals

**M-Score = −2.69 → "Low risk."** Comfortably below both thresholds (−2.22 soft, −1.78 hard). Component detail confirms the read:

| Index | Value | Read |
|---|---|---|
| DSRI | 1.023 | Negligible receivables-vs-sales divergence *this year* |
| GMI | 0.996 | Gross margin marginally **improving** — no pricing-power loss |
| AQI | 1.022 | Asset quality stable |
| SGI | 1.065 | Modest growth |
| DEPI | 0.853 | Depreciation rate rising (the D&A jump) — conservative |
| SGAI | 0.994 | Overhead controlled |
| LVGI | 1.081 | Leverage rising (matches the $5.2B debt add) |
| **TATA** | **−0.0543** | **Negative total accruals — the opposite of manipulation** |

Only two indices move in the "wrong" direction (DEPI 0.853, LVGI 1.081) and both are explained by disclosed, non-sinister events (acquisition amortisation; debt-funded buyback).

**Accruals: −5.4% of assets.** Consistently negative across four years. There is no accruals-based short case at ACN.

**Verdict: the forensic accounting case for a short does not exist.** I say that as the bear.

---

## 4. Competitive Threat Assessment: **SEVERE — but already repriced**

The threat is structural and I take it seriously.

- **The model is a headcount function.** 814,000 employees; revenue ≈ seats × rate × utilisation. FY26 revenue per employee ≈ **$91k.** There is no software moat, no licence, no switching cost that survives a productivity shock — the moat *was complexity and implementation labour*, and generative AI attacks precisely that.
- **The mechanism of harm is price deflation, not demand loss.** Clients keep buying transformation; they buy fewer billable hours to get it. ACN captures the productivity gain only if it can hold rate cards while shrinking hours — historically it cannot, because delivery is competitive and the client knows the hours fell.
- **The June-2026 evidence is real.** ACN cut FY26 revenue guidance, guided Q4 below consensus, and cited **softer bookings, delayed client decisions, and a Middle East impact.** Bookings are the leading indicator for a services firm — softer bookings is the single most damning datapoint in this file. The stock gapped −18.9% and closed −18.0%: the market's worst single-day reaction in ACN's history, and the shock spilled into IT-services peers globally.
- **Obsolescence risk on $29.7B of goodwill** acquired to buy capabilities (digital, creative, cloud implementation) that AI is commoditising.

**Counter-threat (what the bears keep getting wrong):** ACN is simultaneously the largest *distributor* of enterprise AI. AI transformation work is currently a revenue tailwind offsetting legacy deflation — Q1-FY27 still grew +3.7% and gross margin *expanded* to 33.1%. The disruption is showing up as **deceleration, not contraction.** ACN has grown revenue every single year of the data series, including FY24 at +1.2% which was the supposed AI-disruption nadir. The "death spiral" framing has been wrong for three years running.

---

## 5. Management & Governance Red Flags: **NONE CONFIRMED**

- **Insider activity:** 30 Form 4s, clustered on two dates — **2026-11-17 (~20 filers)** and **2026-12-07 (8 filers).** Twenty insiders filing on the identical day is the signature of annual equity-award vesting and same-day tax withholding, **not discretionary dumping.** The Nov-17 batch priced around $239 (mid-range: stock was $265 on Nov-5 and $218 on Nov-19) — neither prescient nor distressed. *Data gap: the filing metadata does not expose buy/sell direction, so I cannot compute a net insider balance. I will not assert a red flag I cannot evidence.*
- **No auditor changes, no restatements, no related-party flags** appear in any data pulled. Beneish corroborates.
- **Real criticism is capital allocation, not integrity:** procyclical buybacks (#6 above), and 99% FCF payout plus new debt while growth decelerates (#5).
- **Communication:** the FY26 guide-down was disclosed directly rather than managed through "adjusted" gymnastics. GAAP and non-GAAP are reconcilable; there is no EBITDA-style fantasy metric being pushed.

**Governance is clean. This is not a Hindenburg situation and I want to be unambiguous about that — conflating a bad business model with a fraudulent one is how short-sellers destroy their own credibility.**

---

## 6. Short Thesis Summary: is there a credible bear case?

**Yes — a credible *structural* bear case. And it is a poor *trade* at $223.** Both things are true.

**The bear thesis, stated at its strongest:** Consensus is the vulnerability, not the current quarter. The sell-side models a V-shaped reacceleration off the FY27 trough:

| | FY26A | FY27E | FY28E | FY29E | FY30E |
|---|---|---|---|---|---|
| Revenue | $74.18B | $76.25B | $80.05B | $84.78B | $98.85B |
| Growth | +6.5% | **+2.8%** | +5.0% | +5.9% | **+16.6%** |
| EPS | $13.56 | $14.46 | $15.69 | $16.98 | $19.43 |

Consensus concedes FY27 stalls to +2.8% — *then* reaccelerates to +5-6% and a +16.6% hockey stick in FY30. For a business whose unit of production is being commoditised, that back-end reacceleration is the load-bearing assumption, and it is not credible. If FY28-30 come in at +3% instead of +5-6%, FY30 EPS lands near **$16, not $19.43.**

**The problem: being right doesn't pay.** At $223, ACN trades at **16.5× GAAP FY26 EPS, 15.4× FY27E, 9.4× EV/EBITDA, and an 8.8% FCF yield (7.2% ex-SBC).** If I'm *correct* that consensus is too optimistic and FY30 EPS is $16 at 12-13×, the stock is worth **$192–208 — downside of only −7% to −14%.** If AI transformation demand holds and FY28 consensus of $15.69 prints at 18× (still below ACN's historical trough multiple), the stock is **$282, +26%.**

**I would be risking 26% to make 12%.** That is the wrong side of the asymmetry, and it is the whole answer to this question. The 41% drawdown from $378 and the −67% trough already extracted the excess multiple. My forensic work finds clean accounting (Beneish −2.69, negative accruals, 123-148% cash conversion, stable-to-expanding margins, an Altman Z of **4.1 on market equity** — the "Grey 2.66" reading is purely an artifact of the model using *book* equity; leverage is 0.04× EBITDA and interest coverage is 38×).

**Where I'd be wrong to stay bearish:** if bookings stabilise and the AI-deflation theory proves to be a 2026 scare rather than a structural break, this re-rates to 20×+ on $16+ of EPS and I'm carried out at $320. That is a live and material risk.

**What would convert me to a genuine short:** (a) DSRI moving above ~1.10 — i.e. receivables divergence becoming acute rather than chronic; (b) bookings declining *again* on the next print, confirming softer bookings was a trend not a quarter; (c) asset turnover breaking below 1.00; (d) a goodwill impairment; (e) a re-rating back to 20-22× giving me a multiple to compress. **Or a break of the $125 June-2026 low, which would say the market is re-pricing the terminal growth rate rather than just the multiple.**

---

## 7. Contrarian Rating: **NO EDGE**

Not "Reject Short Thesis" — the structural bear case is real, the AI-deflation mechanism is sound, and the +16.6% FY30 consensus revenue assumption is genuinely attackable. But there is **no differentiated, un-priced insight** available at $223.31.

The forensic checklist that would normally arm a short — Beneish, accruals, cash conversion, receivables, inventory, auditor, governance — comes back **clean or explains itself.** The two flags with real teeth (DSO +10.7 days / ~$2.2B; asset turnover 1.30 → 1.07) are *early-warning* indicators, not confirmations, and they are visible to everyone with a spreadsheet. The thesis that remains is a well-known narrative already responsible for a 67% peak-to-trough decline, priced at a 15.4× forward multiple with an 8.8% FCF yield and no balance-sheet leverage to force the issue.

**The most contrarian thing I can tell this committee is that ACN is a clean-accounting, cash-generative, fortress-balance-sheet business trading at a discount to its own history — and that the popular AI-disruption short is crowded, late, and asymmetrically bad.** A short seller's discipline is knowing when the fraud isn't there.

**Position: no short. Monitor the four triggers above. Revisit as a short only on a re-rating toward 20-22× forward, or on a confirmed second consecutive bookings decline paired with DSRI > 1.10.**
