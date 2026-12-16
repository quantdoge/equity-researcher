# Short Analyst

- Symbol: JKHY
- Elapsed: 72.6s

---
I have what I need. Writing the report now.

---

# JKHY — Forensic Short-Seller Analysis
**Jack Henry & Associates | $145.03 | Mkt cap ~$10.1B | EV ~$10.13B | FY26 (Jun-26) revenue $2.496B**

---

## 1. Earnings Quality Assessment

### **Rating: HIGH**

This is a genuinely clean set of accounts. I tried to break them and could not.

| Metric | FY23 | FY24 | FY25 | FY26 | Read |
|---|---|---|---|---|---|
| Operating CF / Net income | 1.04x | 1.49x | 1.41x | **1.52x** | Cash confirms earnings |
| FCF / Net income | 0.93x | 1.34x | 1.29x | **1.38x** | FCF > NI every year |
| Accruals ratio | −0.5% | −6.1% | −6.1% | **−8.2%** | Negative & *improving* |
| GAAP operating margin | 23.1% | 22.1% | 23.9% | **24.3%** | Stable |
| Gross margin | 41.3% | 41.4% | 42.7% | **43.1%** | **Expanding** |
| Altman Z | — | — | — | **4.24 (Safe)** | Fortress |
| Piotroski F | — | — | — | **7/9** | Strong |

**Piotroski 7/9** — the two misses are *not* quality failures: F5 (leverage rose, because they drew $40M of debt for the first time since FY23) and F6 (equity fell, because buybacks + dividends exceeded net income). Both are capital-allocation choices, not accounting.

**Note on the composite score:** the tool returned `earnings_quality_score = 40/100`, which directly contradicts its own three inputs (cash conversion 1.52x, FCF conversion 1.38x, accruals −10.4% of revenue — all top-decile). I treat the 40 as a model artifact/scaling bug, not evidence. The sub-metrics are what matter, and they are uniformly excellent.

**Verdict: Not a fraud. Not even close.** Cash conversion above 150% with negative accruals and expanding gross margin is the signature of a business with real pricing power and no revenue-recognition games.

---

## 2. Key Red Flags Found

Ranked by whether they actually matter.

**RED FLAG 1 — Growth quality: the Q1 "beat" was part-funded by churn fees. ⚠️ Most important finding.**
- Q1 FY27 deconversion revenue = **$17.9M**, i.e. **2.6% of the $701.5M quarter**.
- Full-year FY27 deconversion estimate is **only $30M** → **60% of the year's break-fees landed in Q1.**
- GAAP revenue +8.8% vs. **non-GAAP +7.0%** — the ~180bp gap *is* deconversion.
- Strip it: **organic growth ≈ 6.0%**. And the remaining three quarters get only ~$12M of deconversion, so **reported growth must decelerate mechanically through FY27.**
- 10-K/8-K language: *"The majority of deconversion revenue is generated when one of Jack Henry's clients agrees to be acquired by another financial institution."* It is literally **monetised attrition** — high-margin, non-recurring, and it flatters the growth rate at exactly the point where the bulls are pointing at "record Q1, guidance raised."

**RED FLAG 2 — The Q4 FY26 stall, and the death of the margin-expansion flywheel.**
- Q4 FY26: revenue **+2.9%** (vs. +8.7% in Q3), operating income **−14.8%**, net income **−12.8%**, **operating margin 21.0% vs. 25.3%** — a **430bp** compression. SG&A +16.5%.
- FY26 non-GAAP operating margin hit 24.0% (+92bp, *third consecutive year* of expansion). But FY27 guides **only +20–40bp** even after *raising* revenue guidance to 6.6–7.4%.
- On **Dec 8, 2026**, management's margin commentary alone took **~7% off the stock**; it has since fallen a further ~10% to $145.
- Explicit, multi-year drags: **EC2030** data-centre consolidation (owned → co-location/public cloud), normalising medical costs, infrastructure investment.
- **This is the crux of the bear case**: the multiple was built on margin expansion; margin expansion is now ~0. Revenue growth is increasingly price-driven.

**RED FLAG 3 — Insider selling is one-directional.**
- Exec Chair / former CEO **David Foss**: ~$4.28M proposed (Aug-26), ~$1.20M (Jul-26), ~$3.50M (Dec-25), ~$0.97M (Aug-25), ~$3.7M+ (May-25). Persistent, sizeable, at $160–181.
- CAO **Renee Swearingen**: ~$0.93M sold + **$4.27M proposed sale** (Nov-26).
- General Counsel Craig Morgan: $900K (May-25).
- The only "buying" in 18 months is CEO Adelson (2,000 sh, $267K) and CFO Carsley (375 sh, $50K) in **May 2026** at $133–134 — **$317K combined**, i.e. optics money against ~$15M+ of sales.
- 13 sales vs. 4 purchases in the last 17 filings.
- **Fair counterweight:** these appear to be pre-set 10b5-1 diversification by a long-tenured, equity-heavy chair. It is a *sentiment* signal, not a legal one. But there is **zero insider conviction** being expressed at $145 after a 25% drawdown — that tells you insiders don't think the stock is cheap yet.

**RED FLAG 4 — Unexplained buyback inefficiency / quiet releveraging.**
- FY26: **$448.2M** of repurchases, yet diluted weighted shares fell only **1.002M** (73.045M → 72.043M) = **1.37%**.
- $448.2M ÷ 1.002M = **~$447 per net share retired** at an average price near $170. Stock comp was only $32.5M (~0.19M shares). **~1.6M shares appear to have been issued against a 2.6M-share buyback, unexplained by comp.** This needs a management question (possible unsettled ASR).
- Cash fell **$102M → $12.1M**; they drew **$40M** of debt. Net debt flipped from **−$102M to +$28M**. They borrowed to buy back stock near the highs.
- Payout: dividends $170.4M + buybacks $448.2M = **$618.6M vs. FCF $694.9M = 89%**. Book equity *fell* $79M despite earning $503M.

**RED FLAG 5 — Goodwill/intangibles and the D&A–capex gap.**
- Goodwill + intangibles **$1.544B = 49% of total assets and 75% of book equity.**
- D&A **$213.2M** vs. capex **only $67.1M** — a **$146M gap**. FCF adds back *all* D&A. If a material slice of that D&A is amortisation of **capitalised software development** rather than acquired intangibles, reported FCF is flattered by up to ~20% (worst case: FCF $695M → ~$550M, still a 5.4% yield). This is the one place the "follow the cash" test genuinely wobbles. It does not change the conclusion.

**RED FLAG THAT ISN'T — Receivables.** The `receivables_growth_vs_revenue` tool flagged AR +11.96% vs. revenue +5.1%. In isolation it looks like channel stuffing. **It isn't.**
- DSO: **FY22 69.3 days → FY23 59.6 → FY25 48.9 → FY26 52.1.**
- FY26 DSO is **7 days *better* than FY23.** The "spike" is a normalisation off an unusually low FY25 base, not a deteriorating trend. This is what a real forensic check looks like — the naive screen gives a false positive.

---

## 3. Beneish M-Score and Accruals Analysis

**Beneish M-Score: −2.809 → "Low risk"** (threshold −1.78; softer warning −2.22). This is a **full 1.0 below** the manipulation threshold — a wide, unambiguous margin.

| Index | Value | Interpretation |
|---|---|---|
| DSRI | 1.065 | Slight receivables build — benign (see DSO trend above) |
| GMI | 0.991 | **<1 → gross margin improving.** No pricing-power decay |
| AQI | 1.028 | Asset quality stable |
| **SGI** | **1.051** | **~5% growth — the single most abused manipulation lever, and it is way below the 1.13+ danger zone** |
| DEPI | 0.978 | Depreciation rate slightly *faster* — conservative |
| SGAI | 1.006 | Flat |
| LVGI | 1.159 | Leverage up — the only flag, and it's $40M of debt |
| **TATA** | **−0.082** | **Negative total accruals to assets = cash earnings exceed accounting earnings** |

**Accruals:** (NI − OCF)/avg assets = **−8.24%**, and the four-year trajectory is **−0.5% → −6.1% → −6.1% → −8.2%** — *monotonically improving*. Genuine high-quality earnings are supposed to look like this; manipulators show positive, rising accruals because the gap between reported profit and cash is widening. JKHY's gap is **widening in the other direction**.

**There is no accounting case here.** Not a single Beneish index is in the manipulation zone. Anyone shorting JKHY on "earnings quality" is shorting the wrong stock.

---

## 4. Competitive Threat Assessment

**The bear thesis: legacy on-prem core, shrinking TAM, losing to cloud-native.**

**Why most of it fails:**

| Bear claim | Evidence |
|---|---|
| "Bank consolidation shrinks the customer base" | True at industry level (~3.5%/yr net bank decline) — but **JKHY core clients have declined only ~0.5%/yr since FY2019.** They are *gaining* net share; consolidation is a **share-gain tailwind**, not a headwind. Management calls it "neutral to slightly positive." |
| "Losing to fintechs / cloud-native cores" | **Core wins doubled YoY to 9 in Q1 FY27**; FY27 target **58–65 wins**; **63% are "trifecta"** (core+digital+card) deals; pipeline "significantly larger than six months ago," with wins coming from *long-time clients of legacy competitors*. Recent wins: First American Bank & Trust, CorTrust, Prevail Bank. |
| "Commoditisation erodes pricing power" | **Gross margin: 41.9% → 41.3% → 41.4% → 42.7% → 43.1% (FY26)**. Q1 FY27 **46.4%**. Structurally **expanding.** A commoditising business does not print this. |
| "Cloud transition is a threat" | Cloud is now **31% of revenue, growing 11%** — the fastest-growing slice. The **Jack Henry Platform** lets clients adopt cloud-native modules (wires, ledgers) *incrementally* without a rip-and-replace; **100+ clients already live on at least one component**, and it is now bundled into *every* new core deal. This is the strategically correct, and bear-thesis-neutralising, answer. |
| "Tech advantage is being commoditised" | The moat isn't tech — it's **switching cost**. 10-K: core outsourcing contracts run **six years with per-account fees and minimums**. A core rip-out is 18–36 months of a community-bank CIO's career. That is why attrition is 0.5% in an industry shrinking 3.5%. |

**Where the competitive threat is real (and the bears are directionally right for the wrong reasons):**
1. **Payments disintermediation** — the fastest-growing, highest-multiple segment is contestable by Fiserv/Clover, Stripe, Adyen, Block, Toast. And real-time rails (FedNow, RTP) plus any Durbin-style debit/ interchange action compress the per-swipe economics of JKHY's card processing.
2. **AI collapsing the cost of building software** — over a 5–10 year horizon this erodes the value of JKHY's integration-heavy, labour-intensive implementation layer. Management's own boast that internal AI use drove "up to 90% increase in development output" is a *future competitive threat* dressed as a productivity win — if JKHY can do it, so can a well-funded entrant, and so can a large bank insourcing.
3. **Regional/community bank economics** — high rates and CRE stress reduce client IT budgets. "Over 80% of banks reporting increased tech budgets" is management's survey; a credit cycle would break the price-increase engine, which is now the primary growth driver.

**Net: the moat is eroding at the margin, not collapsing.** The bear case is a 5-year slow-grind, not a 12-month break.

---

## 5. Management Red Flags

| Item | Assessment |
|---|---|
| Insider selling, one-directional, ~$15M+ over 18 months vs. $317K of token buying | **Negative.** No insider conviction near $145. |
| Dec 8 margin commentary → −7% in one session | **Negative.** Guidance posture turned cautious; sentiment is now fragile. |
| Promotional framing: "record Q1," "guidance raised" while organic growth is 6% and 60% of the year's churn fees are already booked | **Yellow.** Not deceptive, but the headline overstates the underlying. |
| Buyback: $448M for 1.37% net share reduction, ~$447/share effective | **Yellow.** Capital misallocation or an unexplained share issuance. **Ask management directly.** |
| Borrowed $40M and drained cash from $102M → $12M to fund buybacks near highs | **Yellow.** Poorly timed releveraging. |
| Auditor changes / related-party transactions / aggressive capitalisation | **None found.** No auditor churn, no related-party red flags in the data. |
| Capital allocation discipline | **Positive.** ROIC ≈ 23% (verified: NOPAT ~$479M on ~$2.08B invested capital). Management's own 23% claim checks out. |

**Management is credible and not promotional to the point of deception.** The red flags are about *timing and price*, not integrity.

---

## 6. Short Thesis Summary: Is there a credible bear case?

**A credible bear case exists — but it is a value trap thesis, not a short thesis.**

**The bear case, stated at its strongest:**
1. Revenue growth is structurally converging to 5–6%, and FY27's reported growth is flattered by front-loaded deconversion that mathematically must fade through the year.
2. Margin expansion — the engine that justified a 30–45x multiple for a decade — is now **+20–40bp guided**, with EC2030 as an explicit multi-year drag. Q4 FY26 already showed −430bp.
3. Growth therefore depends increasingly on **annual price increases to a shrinking, rate-stressed customer base** — the classic late-cycle setup where price eventually triggers the attrition it was meant to outrun.
4. The stock broke its 52-week high of $193 and is in a technical downtrend; insider selling offers no floor.

**And here is why you should not short it:**

| | |
|---|---|
| **Valuation has already de-rated hard** | 20.8x FY26 EPS ($6.98); **19.4x FY27E** ($7.49); **17.8x FY28E** ($8.15). Was 30–45x. The multiple-compression trade has already paid ~2/3 of its money. |
| **FCF yield 6.9%** | EV/FCF **6.8%**; EV/EBITDA **12.4x**. You are shorting a 7% FCF yield with a fortress balance sheet. |
| **Guidance was just RAISED** | Non-GAAP revenue 6.6–7.4%; Q1 FY27 delivered revenue +8.8%, operating income +12.5%, **EPS $2.28 (+16%)**. |
| **Balance sheet has no crack** | Altman Z 4.24; net debt $28M vs. $695M FCF; total debt $40M. There is no solvency catalyst to force the de-rating. |
| **Bear-case math is thin** | Model a 100bp margin *contraction* instead of +30bp: EPS ≈ $7.49 − (1.3% × $2.70B ÷ 70.3M) ≈ **$6.99** → at 19x = **$133 (−8%)**. Full bear (4% growth, flat margins, 15x) → **~$108 (−26%)** over 2–3 years, at which point the FCF yield is >9% and value buyers show up. |
| **Asymmetry is wrong for a short** | Upside to 22–24x on FY28E $8.15 = **$180–196 (+25–35%)**. Downside −8% to −26% over years. **Negatively skewed.** |
| **Piotroski 7, Beneish −2.81, cash conversion 1.52x, gross margin expanding** | Every quantitative integrity test says quality, not decay. |

**Where the bull case is simply stronger:** share gain against a consolidating industry (0.5% vs. 3.5% attrition), expanding gross margin, 31% cloud mix growing 11%, the Platform solving the "no rip-and-replace" objection, and ROIC of 23%. The one thing a short seller must never do is short a high-ROIC, cash-generative, share-gaining incumbent at 20x with a 7% FCF yield — that is a *long* setup with bad sentiment, not a short.

---

## 7. Contrarian Rating

# **NO EDGE — Reject Short Thesis**

**Confidence: High.** This is not a Hindenburg name. There is no fraud, no accounting manipulation, no solvency risk
