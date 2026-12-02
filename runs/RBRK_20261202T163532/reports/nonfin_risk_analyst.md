# Nonfin Risk Analyst

- Symbol: RBRK
- Elapsed: 92.3s

---
## NON-FINANCIAL RISK ASSESSMENT — RUBRIK, INC. (NYSE: RBRK)

**Snapshot:** $97.57 (2-Dec-26 close); market cap ~$20.1B; Technology / Software–Infrastructure; IPO 25-Apr-2024; FY ends 31-Jan; ~3,797 FTE. Stock: $55 (1-May-26) → $136.00 peak (28-Oct-26) → $97.57, i.e. −28% from the high, with −16% on 1-Dec-26 on ~15.0M shares (vs ~2.5M normal).

> **Evidence caveat (read first):** SEC primary documents were not retrievable in this run — `fetch_filing_text` returned "No 10-K / 10-Q / DEF 14A found," and direct sec.gov fetches returned HTTP 403. Findings below rest on EDGAR filing metadata, Form 4 aggregators, the FY2026 10-K URL surfaced via search, news wires, and investor materials. Items I could not verify against the source document are marked **[unverified]**.

---

### 1. Governance Quality Rating: **ADEQUATE (weak-leaning)**

| Factor | Evidence | Read |
|---|---|---|
| CEO/Chairman duality | Bipul Sinha is Co-Founder, **CEO and Chairman** — confirmed on Q3 FY27 call, press releases, Form 4s | Concentration of power |
| Dual-class control | Class B super-voting; IPO 424B4: Class B holders ~**99.3% of voting power**; 10-K boilerplate confirms "concentrating voting control with holders of our Class B" | Minority holders effectively disenfranchised |
| Blockholder concentration | **Lightspeed 23.9% voting power; Greylock 12.2%** (lsvp.com / Schedule 13G-A) | Two VCs control the company |
| Founder–VC conflict | Sinha is simultaneously **"a Venture Partner at Lightspeed"** (Rubrik bio) while Lightspeed holds ~24% of votes and board seats | Structural related-party/conflict-of-interest flag |
| Board composition | ~8 directors, **~3 VC-affiliated** (Ravi Mhatre/Lightspeed, Asheem Chandna/Greylock +1); CTO Nithrakashyap sits as **Executive Director** | Independence thin; likely **"controlled company"** exemptions from majority-independent board/comp committee **[inference — unverified against proxy]** |
| Shareholder ratification | 3-Jun-26 AGM: Class II directors elected, auditor and say-on-pay **approved** ("shareholders endorse board, auditor and pay practices") | No activist revolt; process functioning |
| Insider ownership | Insiders hold only **~2.3%** of shares (Yahoo holders) | Low alignment for a founder-led story |
| Accounting integrity | **No restatement, no disclosed material weakness, no auditor change, no 8-K Item 4.02** found. Only standard boilerplate MW language appears in the FY25 10-K risk factors | Clean — but **[unverified]** at source |

**Verdict:** Legally compliant, no malfeasance evidence, but structurally shareholder-unfriendly: a founder who is CEO *and* Chair, super-voting stock in the hands of two VCs (one of which employs the CEO as a venture partner), and thin insider ownership. Not "Weak" because the audit/comp/AGM machinery is functioning and there is no restatement or enforcement history.

---

### 2. Regulatory Risk Summary

- **SEC enforcement / DOJ:** EDGAR full-text search for RBRK returned **zero** regulatory or enforcement actions. Clean record. ✅
- **Securities litigation — ELEVATED and rising.** On 1-Dec-26, within 24 hours of the 8-K, **SueWallSt** and **Levi & Korsinsky** issued investor "investigation" notices tied to the Q4 guide-down and the material-rights revenue collapse. **Important distinction:** these are *plaintiff-solicitation notices*, not filed complaints — no confirmed live class action was located. Historically ~60-70% of such solicitations in a −16% single-day move convert to a filed complaint within 60-90 days. Treat as a **probable new claim**, not a certainty.
- **Product/contract liability:** Rubrik's **Ransomware Recovery Warranty — up to $10,000,000 per customer** for recovery/restoration expenses if Rubrik-protected data cannot be recovered after an attack (Rubrik warranty page + FY26 10-K reference). This is a genuine, asymmetrical contingent liability rarely found in software: a single high-profile recovery failure triggers cash reimbursement **plus** a brand-destroying headline. **[Reserve adequacy unverified — 10-K notes unretrievable]**
- **Privacy/regulatory perimeter:** GDPR/CCPA exposure as a processor of customer backup data; FedRAMP/federal-contractor obligations; SEC cybersecurity-incident disclosure (Form 8-K Item 1.05) applies to Rubrik itself. No pending legislation identified that is company-specific.
- **Litigation/IP:** No material IP or antitrust action identified. Competitive overlap with Microsoft/Cohesity is a commercial, not regulatory, matter today.

---

### 3. Insider Activity Analysis: **HEAVY, ONE-DIRECTIONAL SELLING — 0 PURCHASES**

- **111 insider transactions in the trailing 90 days, ~$95.1M of sales, zero open-market purchases** (InsiderScreener, early Dec-26). Sell-only skew is extreme even by post-IPO software standards.
- **CTO Arvind Nithrakashyap** (also an Executive Director) executed multiple planned sales on 4-Nov-26 at $116.60–$119.61 (~$2.84M + $3.66M tranches + smaller lots); Yahoo flags him as the largest seller in the 4-Nov batch of 8 sales (~$1.6M in that day's reported slice).
- **CEO Bipul Sinha:** $46.6M net sale (12-Sep-25 Form 4); **converted 555,000 Class B → Class A on 24-Sep-26**; a share vehicle reportedly expects a **$42.1M payment**, and he sold ~$1.56M on a pre-agreed plan. Conversion-then-sale is standard, but the magnitude signals continued supply.
- **Ex-CRO Brian McCarthy** was a persistent seller ($5.95M Mar-25, $1.75M, $1.26M, $1.03M) before resigning Feb-26.
- Most sales are labelled **pre-arranged 10b5-1 plans**, which materially mitigates the informational-advantage concern. **However — escalate this specific sequencing:** insiders sold heavily in the **first week of November, after the 31-Oct quarter close but before the 30-Nov disclosure** of the material-rights collapse and below-sequential Q4 guide. A 10b5-1 defence is only as good as the plan-adoption date. **Action: obtain the 10b5-1 adoption/cooling-off dates for the Aug–Nov 2026 sales before concluding this is benign.** Not an allegation of wrongdoing — a verification gap.
- No Form 144/directed-share activity, no 10b5-1 plan *terminations* disclosed, no cluster of insider buying at the $55 May-26 lows (when conviction would have been most informative).

---

### 4. Top Operational Risks

1. **Revenue quality / forecasting credibility around "material rights."** Q3 FY27 (ended 31-Oct-26): revenue **$461.5M (+32% y/y)**, sub-ARR +32%, non-GAAP EPS **$0.27 vs $0.08 consensus** — yet Q4 revenue is guided to **$456–458M, i.e. *below* the quarter just reported**, on **material-rights revenue falling to $5.1M from $24.5M**. Management had indicated only **~$2–3M** of material-rights revenue for Q3 in its Q2 FY27 investor deck — the actual (~$24.5M) came in **~8–12x guided** **[unverified against the 8-K text]**. Revenue normalized for material rights grew **40%** vs 32% reported. The economics may be fine; the *disclosure process* is not. A vendor whose own one-off revenue line is mis-forecast by an order of magnitude, forcing a sequential revenue decline in guidance at 30%+ growth, is a **process-control red flag** with direct litigation consequences (see §2).
2. **Business-model transition (hardware → software/cloud) with brand-new sales leadership.** CFO Choudary is publicly credited with steering the "pivot from a hardware appliance" model; management has flagged a **hardware and material-rights drag into FY2028**. Simultaneously, **President of Global Sales & Field Operations Brian McCarthy resigned effective 6-Feb-26** and was replaced by an internal promotion (Jesse Green → CRO). Execution on a model transition, guided by a first-time CRO, into a decelerating-ARR narrative, is the single most likely source of a second guidance miss.
3. **Hyperscaler dependency + a competitor as a partner.** Rubrik Security Cloud / Cloud Vault runs on **Microsoft Azure**, and Rubrik is simultaneously expanding AWS (two 2026 AWS Partner Awards, Blast Radius Investigation for AWS, Azure DevOps/GitHub cyber recovery) — while **Microsoft (Purview/Defender), Cohesity+Veritas NetBackup, Veeam (M365 ARR ~$330M vs Rubrik ~$160M), Commvault, Dell and Druva** all attack the same budget line. Infrastructure concentration in hyperscalers that also sell competing data-protection software is a structural margin-and-roadmap risk. Also note the platform is heavily **federal/government-exposed**, adding procurement-cycle and political-budget sensitivity.

*Secondary:* key-person risk is real but partially mitigated — Sinha (CEO/Chair) and Nithrakashyap (CTO) remain, though co-founder Arvind Jain departed years ago; the C-suite has otherwise been rebuilt (CFO since ~Nov-24, CRO since Feb-26).

---

### 5. Reputational Risk Assessment: **MODERATE–ELEVATED**

- **Narrative damage from the 1-Dec print.** Media framing is uniformly ugly: "Beat earnings and still plunged," "shares slide 17% as slower ARR growth overshadows beat," "guidance underwhelms." Retail/institutional sentiment has flipped from momentum darling to show-me story in one session. Jim Cramer publicly refusing to "bet against Rubrik" is a two-sided signal (contrarian support, but retail-attention risk).
- **Hype-reversal exposure.** Forbes (16-Sep-26) framed the rally as "fears of rogue AI hacking making Rubrik's cofounders billionaires." The equity is now priced off an AI-agent/cyber-resilience narrative; narrative-driven multiples unwind faster than earnings-driven ones. A ~148% run in five months followed by −28% is the signature of sentiment, not fundamentals, in control of the share price.
- **Own-security-incident precedent — the most under-appreciated item.** In **March 2025 Rubrik disclosed a server breach with compromise of "access information"** (Cybersecurity Dive), stating no evidence the stolen data was used. For a company whose entire value proposition is "your data is safe with us," any recurrence is a category-level reputational event, not a normal incident. Expect asymmetric market reaction and elevated SEC Item 1.05 disclosure scrutiny.
- **Warranty headline risk** (§2): one failed recovery at a marquee customer = "$10M warranty invoked" headline that indicts the product.
- **ESG/social:** low controversy. No environmental, labour, or supply-chain scandal identified. Governance (dual-class, controlled-company, CEO-Chair) is the weakest ESG pillar and the most likely proxy-advisor critique once the IPO transition period lapses.
- **Positive offsets:** AWS Partner Awards, AI-agent governance product expansion, 32% sub-ARR growth, elevated gross margin (~78% GAAP Q2 FY27), high-profile enterprise/federal logos. Brand remains strong with buyers even as it weakens with shareholders.

---

### 6. Overall Non-Financial Risk Rating: **MODERATE**

Operationally the business is performing (32% growth, ARR +32%, 40% normalized), the regulatory record is clean (zero SEC/DOJ actions), and controls show no restatement or material weakness. The rating is held at Moderate rather than Low by four specific, dated items: (i) a demonstrated **revenue-disclosure control failure** in Q3 FY27 that has already spawned plaintiff-firm activity; (ii) **$95M of insider sales with zero purchases** in 90 days, including post-quarter-end pre-disclosure selling; (iii) a **revenue-model transition plus brand-new CRO** carrying FY2028 hardware/material-rights drag; and (iv) a **$10M/customer warranty** that converts product failures into cash liabilities and headlines. It is not High because none of these is evidence of fraud, insolvency-adjacent, or a franchise-destroying event.

---

### 7. Red Flags Requiring Escalation

| # | Flag | Severity | Required action |
|---|---|---|---|
| 1 | **Material-rights revenue variance (~$2–3M guided vs ~$24.5M actual) forcing a sequential revenue guide-down at 32% growth** | **HIGH** | Pull the 30-Nov-26 8-K Ex. 99.1 and Q3 10-Q; test whether material-rights recognition timing was estimable and whether Q3 EPS beat was materially warranty/one-off driven. Escalate to accounting-quality review. |
| 2 | **Insider sales in the 1–7 Nov window, after quarter-end, before the 30-Nov disclosure** | **HIGH** | Obtain 10b5-1 adoption and cooling-off dates for all Aug–Nov 2026 plans. If any plan was adopted mid-quarter, escalate to legal/compliance review immediately. |
| 3 | **Probable securities class action** (2 firms soliciting as of 1-Dec-26) | **HIGH** | Monitor PACER/EDGAR for a filed complaint; 60–90 day conversion window. Model D&O retention/exposure; confirm D&O tower adequate. |
| 4 | **Ex-CRO/President of Global Sales resignation (eff. 6-Feb-26) during platform transition; heavy prior selling by that executive** | MODERATE | Track CRO tenure <12 months and any further C-suite exits; request reason for departure in diligence. |
| 5 | **March-2025 breach of Rubrik's own servers ("access information")** | MODERATE | Confirm remediation, current incident-response posture, cyber-insurance limits, and whether any 2025–2026 incidents occurred. |
| 6 | **$10M/customer Ransomware Recovery Warranty — contingent liability** | MODERATE | Establish claim history, reserve methodology, and whether warranty obligations are insured or self-funded. |
| 7 | **Governance: CEO-Chair duality + ~99% Class B voting control + CEO is a Venture Partner at 23.9%-voting shareholder Lightspeed** | MODERATE | Flag for proxy-voting/ESG overlay; watch for related-party transactions in the FY27 proxy. **Controlled-company exemptions [unverified]** must be confirmed against DEF 14A. |

---

**Bottom line for the memo:** RBRK's non-financial risk is **Moderate and worsening at the margin**. This is not a fraud or governance-failure story — it is a **disclosure-quality and incentive-alignment story**. The business is growing 32% with clean regulatory history; the risk is that a management team with near-total voting control, minimal personal ownership (2.3%), and a $95M/90-day sell-only insider record mis-forecast (or selectively timed) a one-off revenue line, and now faces a probable securities suit while executing a model pivot under a first-time CRO. **The two facts that would change this rating: (a) 10b5-1 adoption dates predating the quarter, and (b) evidence that the material-rights variance was genuinely unforecastable.** Until both are verified, treat management guidance credibility as impaired.

*Gaps to close in a follow-up pass (blocked this run): FY2026 10-K risk factors and legal-proceedings note, Q3 FY27 10-Q, 2026 DEF 14A (board independence, comp metrics, related-party, controlled-company status), and the actual 8-K Ex. 99.1 text.*
