# Short Analyst

- Symbol: QNT
- Elapsed: 75.1s

---
## FORENSIC SHORT ANALYSIS — QNT (Quantinuum Inc.)

**Critical context first:** QNT is not an operating public company with a history — it IPO'd **June 4, 2026** (opened $68, closed day one $60.38). Every forensic score below is computed on **pre-IPO private financials** from the Cayman entity formed in 2021 from Honeywell Quantum Solutions + Cambridge Quantum. Model outputs must be interpreted with that in mind, and two of them (Beneish, Earnings Quality) are outright misleading here — I explain why rather than quoting them at face value.

Today: $67.70, market cap **$17.83B**, ~263M shares, beta 2.08, 700 employees.

---

### 1. Earnings Quality Assessment — **LOW**

| Metric | FY2025 | FY2024 |
|---|---|---|
| Revenue | $30.9M | $23.0M |
| Gross profit | $19.2M (62.2%) | $12.2M (53.0%) |
| Operating income | **−$530.1M** | −$152.8M |
| Net income (reported) | **−$71.5M** | −$144.1M |
| Operating cash flow | **−$160.3M** | −$120.9M |
| Capex | −$75.1M | −$14.0M |
| **Free cash flow** | **−$235.4M** | −$134.9M |

The arithmetic that matters: **operating income −$530M vs net income −$71.5M = a $458.6M gap.** Through 9M 2026 the gap widens to **$726M** (operating −$825.5M vs net −$99.1M). This is not "other income" hiding a healthy business — the S-1 pro forma discloses the mechanism: **$453.2M of FY25 losses were attributed to noncontrolling interest (Honeywell), leaving only $62.4M attributable to Quantinuum Inc.** The reported loss per share is a post-NCI-attribution figure that makes a ~$530M/yr operating loss look like a $71M/yr loss. **Economic burn is ~7x the headline loss.**

I am flagging this as a disclosure-quality issue, not fraud: the NCI attribution is legal and disclosed. But any investor anchoring on "-$2.15 EPS" is mispricing the business by nearly an order of magnitude.

Quarterly instability is worse than the annual numbers suggest:

- **Q4 2025: revenue $7.0M, gross profit −$0.95M (negative GM), operating loss −$396.2M — yet reported net income of +$67.9M, EPS +$2.00.** A profitable headline EPS inside a $396M operating loss quarter.
- **Q2 2026: gross profit −$2.3M on $8.0M revenue (COGS $10.3M — systems sold below cost). SG&A $181.2M**, versus **$9.3M in Q3 2026** and $9.3M in Q3 2025 — a **19x quarter-over-quarter swing in a core expense line**.
- Q1 2025 revenue was **$19.1M — 62% of the entire fiscal year in one quarter** (Q2'25 ~$2.1M, Q3'25 $2.7M). Revenue is lumpy, contract-timed system sales, not a recurring platform.

### 2. Key Red Flags

1. **Valuation is a category error: 557x forward sales.** $17.83B ÷ FY26E revenue $32.0M. Even on FY27E consensus of $69.0M it is **258x**.
2. **A 27% larger market cap than IonQ on 1/16th the revenue.** IonQ guides FY26 revenue of **$505–515M** at a ~$14B cap ≈ **27x sales**. QNT at $17.8B on $32M ≈ **557x**. QNT trades at **~20x IonQ's multiple**. This is the single most damning fact in the file.
3. **Consensus expects 3.4% revenue growth in 2026** ($30.9M → $32.0M) *after* +34.6% in 2025. A $17.8B cap on 3% growth.
4. **Revenue collapsed −72.6% YoY in Q1 2026.** The "accelerating" trend flag (+233%, +279%) is an artifact of lapping that collapsed base — the detector is being fooled by lumpiness.
5. **Goodwill + intangibles $900.4M = 48.8% of $1,845.6M total assets.** Tangible book ~$787M. This is the residue of the Cambridge Quantum deal. Prime impairment candidate.
6. **Negative gross margin on hardware** (−28.9% in Q2'26). No demonstrated pricing power; the 62% FY25 GM is a blend masking a loss-making quarter.
7. **SG&A intensity exploded**: SGAI 3.146 — SG&A went from 136% of revenue to 429% of revenue.
8. **$8.6B of registered resale supply.** A **424B3 filed Dec 4, 2026 registers 126,998,257 Class A shares for resale** by Honeywell entities — **~48% of shares out**, ~$8.6B at today's price. This is the overhang.
9. **Tax Receivable Agreement** with "Honeywell Entities and Continuing Common Unitholders" — a structural siphoning of 85% of future tax savings to the controlling holder. Classic minority-shareholder value transfer.
10. **100% voting control retained by Honeywell at a ~48% stake.** QNT is a controlled company: no meaningful minority governance, no say on the board, and the controller is simultaneously the largest counterparty, the NCI absorbing losses, and the seller of 127M registered shares.

### 3. Beneish M-Score & Accruals — **both unreliable; here is the honest read**

- **M-Score −2.778 ("Low risk")** — **I reject this output.** Beneish is calibrated on profitable, mature manufacturers. Components tell the opposite story: **SGI 1.346, SGAI 3.146, LVGI 1.278, TATA 0.0481** all sit in the risk direction; the score is dragged below threshold by DSRI 0.758, AQI 0.669 and GMI 0.852, which behave perversely for a loss-making, capex-heavy, near-zero-revenue entity. Do not take comfort from −2.778.
- **Accruals ratio 0.0481 ("ok")** — also flattered, because the numerator (NI − OCF) uses an NCI-reduced net income. On a true cash basis **FCF of −$235M against a −$71.5M reported loss is 3.3x worse than headline.**
- **Earnings quality score 65/100 is spurious.** Cash conversion 2.241 and FCF conversion 3.29 are negative ÷ negative — the "good" ratios are sign artifacts. Genuine cash conversion is **negative and deteriorating**.
- **The one model that is honest: Piotroski F-Score 4/9 (weak).** Fails positive ROA, positive OCF, accruals quality, lower leverage, asset turnover.
- **One genuine pass:** receivables +2.0% vs revenue +34.6%, **no channel stuffing** (DSRI 0.758). AR is only $13.3M. Credit where due — revenue is being collected in cash, not booked. DSO ~157 days reflects large government/contract billing.
- **Altman Z 5.328 "Safe" is meaningless**: x4 = 10.68 because book equity ($1.69B) dwarfs liabilities ($158M) and the company has **$10.5M of debt and net cash**. I will not manufacture solvency risk that doesn't exist — see below.

### 4. Competitive Threat Assessment

- **Technology is genuinely good.** Trapped-ion QCCD architecture, industry-leading gate fidelity. This is the honest bull anchor and I won't dismiss it.
- **But the moat is not financial.** 700 employees, $31M revenue, and a commoditizing qubit landscape against IBM, Google, IonQ, PsiQuantum, Rigetti. IBM's roadmap and roadmap credibility dwarf QNT's balance-sheet-independent position.
- **Gross margin is contracting at the deal level** (negative GM in Q2'26) — the market is not paying a premium for the fidelity lead.
- **The $100M Department of Commerce OTA (Sept 4, 2026)** is validation and non-dilutive — but it is a **cost-reimbursement R&D award with milestones and a multi-year period of performance**, not $100M of high-margin revenue. If the market is capitalizing it as revenue, that is a misread.
- Quantum revenue remains overwhelmingly government/subsidy-funded, not commercial. The "quantum advantage" commercial inflection is repeatedly deferred.

### 5. Management & Governance Red Flags

- **Controlled company, 100% Honeywell voting control** — minority holders have no governance levers.
- **TRA obligation** to Honeywell Entities — structural cash leakage.
- **127M-share resale registration** — the controller's exit path is open while your short/long is your problem.
- **Extreme expense-line volatility** (SG&A $9.3M → $181.2M → $9.3M) and a **+$67.9M net income quarter inside a −$396.2M operating loss quarter** — presentation quality is poor in exactly the way that precedes restatements and "non-GAAP reconciliation" surprises.
- **Insider filings: 12 Form 4s on 2026-06-08 (IPO +4 trading days) plus one on 2026-07-21.** These are almost certainly IPO grants/awards, not discretionary sales, and the pre-Dec lockup restricted sales. **Gap: I could not resolve buy/sell direction from the filing metadata.** Post-lockup Form 4s are the key monitorable — but they are now legal sellers against a $8.6B shelf, which is the point.

### 6. Short Thesis Summary — is there a credible bear case?

**Yes — one of the cleanest valuation dislocations available.**

The bear case does not require fraud, restatement, or insolvency. It requires one thing: **the multiple converging toward the peer set.**

- QNT: $17.8B cap, $32M FY26E revenue, **557x sales**, 3.4% expected growth.
- IonQ: ~$14B cap, $510M FY26E revenue, **~27x sales**.
- To justify $17.8B at even 15x sales, QNT needs **~$1.19B of revenue — 37x the current base.** At a flawless 60% CAGR that takes ~10 years. The current price embeds a decade of perfect execution *and* a full terminal multiple, with zero margin for error.
- Catalyst stack: **48% of the shares registered for resale on Dec 4**, lockup already lapsed, trailing burn of $235M/yr accelerating (capex 5.4x'd to $75M), and a $900M goodwill impairment trigger if revenue disappoints.

**The bull case, stated fairly:** Quantinuum is arguably the technical leader in quantum hardware; it holds ~$2.3B of pro forma cash (post the $1.68B June raise plus $768M at YE25) against $10.5M of debt, so there is **no financing cliff** for roughly 6 years; a $100M Commerce Department award provides government validation and non-dilutive funding; and quantum is a genuine option on a step-change technology where the winner-take-most outcome would justify the market cap. That optionality is real, and it is why this is a valuation short, not an accounting-fraud short.

**Why NOT "Strong Short" despite the fundamentals:** the tape is hostile. The stock bottomed at **$27.74 on Nov 20** and rallied **+144% to $67.70 by Dec 18**, including +27.6% on Dec 3 (12.2M shares) and +16.2% on Dec 18 — *straight through* the lockup expiry. Float pre-resale is thin (~10–15% of 263M shares). Beta 2.08. This is a momentum/squeeze instrument where the obvious trade has already been crowded and punished. Sizing aggressively into a fresh 144% rally is how a correct thesis produces a wrong P&L.

### 7. Contrarian Rating: **SHORT**

*(Fundamentals justify Strong Short; the squeeze setup and thin float force one notch down. Stage entries — do not chase.)*

**Position discipline:** size at ~half a normal short; expect 30–50% adverse excursions. Hard stop on a close above ~$87 (the July high). Prefer put spreads over naked short to cap squeeze loss. Avoid the borrow if it prices above ~20% annualized.

**What would make me wrong (falsifiers to monitor):** (a) FY26 revenue materially exceeding $45M, breaking the "3% growth" consensus; (b) a commercial (non-government) contract above ~$50M with positive gross margin; (c) Honeywell publicly committing not to sell via the 424B3 shelf; (d) gross margin stabilizing above 55% for two consecutive quarters.

**Honest gaps:** peer multiples were derived from press reporting of IonQ guidance and market cap, not from a live screener — the ~20x multiple gap should be re-verified before sizing. Insider buy/sell direction could not be resolved from Form 4 metadata. No reliable comp set was available from the sector tool (it returned AAPL/NVDA/MSFT — not meaningful).
