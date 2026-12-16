# Nonfin Risk Analyst

- Symbol: RBRK
- Elapsed: 164.9s

---
## RBRK — Non-Financial Risk Assessment
**Rubrik, Inc. | NYSE: RBRK | Technology / Software–Infrastructure | Mkt cap ~$22.3B | Price $106.78 | ~3,797 FTE | IPO 4/25/2024**
*Assessment date: mid-December 2026. FY ends Jan 31; latest reported quarter = Q3 FY2027 (ended 10/31/2026, reported 11/30/2026).*

---

### 1. Governance Quality Rating: **ADEQUATE (trending toward weak on disclosure discipline)**

**Structural negatives**
- **Dual-class share structure.** CEO Bipul Sinha holds ~10.68M Class B super-voting shares following his Sept 2026 conversion; Class B converts 1:1 on sale/transfer. Founder-controlled vote = minority shareholders cannot discipline management.
- **CEO/Chairman duality.** Sinha is Co-Founder, CEO **and** Chairman — full concentration of agenda-setting power.
- **Board has heavy sponsor representation.** Asheem Chandna (Greylock) sits on **both** the Audit and Compensation committees — an independence/overlap concern at a company where a VC-designated director remains on the audit committee.
- **Comp committee overlap** with Chandna + Mark McLaughlin; no evidence of clawback/performance-metric rigidification was verifiable (proxy text inaccessible — see gaps).

**Structural mitigants (why not "Weak")**
- **John Thompson is Lead Independent Director** (ex-Symantec CEO) — an explicit, disclosed counterweight to CEO/Chairman duality.
- **Dedicated Cybersecurity Committee** of the board — unusual and credit-positive for a company whose product *is* cyber resilience; directly relevant to the firm's #1 operational risk.
- **KPMG** ratified as auditor at the June 2026 annual meeting; **no auditor change, no restatement, no NT filings** in the filing history.
- Audit chair R. Scott Herren (ex-Cisco CFO) has been in seat since Oct 2021 → continuity and financial-markets credibility.
- No related-party transactions, no insider-control abuse indicators, no 10% owner other than founder/VC.

**Assessment:** governance architecture is conventional and defensible; the deficiency is **not** board design but **disclosure/governance of guidance** — see §2.

---

### 2. Regulatory & Legal Risk Summary: **ELEVATED — live securities-fraud investigation**

**Confirmed negative: multi-firm securities investigation (no complaint filed as of data cut)**

Trigger: the **Nov 30, 2026** Q3 FY27 release/8-K. Q3 was a genuine beat — revenue **$461.5M (+32% y/y)**, subscription ARR **$1.78B (+32%)**, 3,206 customers ≥$100k ARR, FY27 guidance *raised* to $1.73B, adj. EPS guide raised to $0.70–0.72 vs ~$0.50 consensus. **Yet Q4 revenue guidance of $456–458M implies a sequential revenue decline.** Stock fell ~13%.

Three plaintiffs' firms have publicly opened investigations: **Levi & Korsinsky (Dec 1)**, **Schall, Brown & Schwartz (Dec 4)**, **SueWallSt**. The stated theory is failure to adequately disclose **decelerating recurring-revenue growth** ahead of the Q4 outlook. Specifically flagged from the 8-K:
- Net new **Subscription ARR growth of 25%** vs. **adjusted net new Cloud ARR growth of 17%** — a sharp internal divergence.
- **"Material rights" revenue of $5.1M vs. $24.5M in the prior-year quarter** — an **ASC 606 judgment area** (material rights) swinging an order of magnitude y/y. This is the most likely hook for an accounting-based claim.

**Second leg down:** Dec 9, 2026, −8.5% after management flagged **increased operational spending and slower revenue growth** at the Barclays conference.

**What is NOT present (important, and limits the rating):**
- **Zero SEC enforcement actions** on EDGAR full-text search.
- **No DOJ action, no subpoena disclosure, no restatement, no auditor resignation, no whistleblower suit** located.
- The matter is at the **"investigation"** stage — no class action complaint confirmed yet. Most such letters never become complaints.

**Other regulatory exposure (ordinary-course):** GDPR/CCPA and SEC cybersecurity-disclosure rules (Item 1.05) — which Rubrik itself had to invoke in 2025 (§5); **FedRAMP authorization / GovRAMP certification** underpin public-sector sales, creating procurement and compliance-dependency risk; government entities are a named customer segment.

---

### 3. Insider Activity Analysis: **NET SELLING — materially one-way**

| Metric (trailing ~12 mo.) | Value |
|---|---|
| Open-market **sales** | **48 trades, ≈$85.7M** |
| Open-market **purchases** | **1 trade, ≈$0.50M** |
| Sell/buy ratio | **~170:1** |

- **Bipul Sinha (Chairman & CEO): ~$128M sold** on the open market cumulatively since IPO.
- **Sept 24–25, 2026 (no 10b5-1 plan reported):** converted 555,000 Class B→A; moved **500,000 shares into an SPV** which entered a **prepaid variable forward (PVF)** over up to 500,000 shares, settling **9/26/2028**, floor **$93.14** / cap **$165.58**, receiving **~$42.05M** on 9/28/2026; gifted 55,000 shares. A PVF is an economic monetization that preserves voting/optics while capping upside — treat as a **soft sale of ~5% of his position**, executed **weeks before** the Nov 30 guidance episode.
- **Brian McCarthy (former CRO): ~$50.5M sold** (~$37M under Rule 144). He was succeeded by **Jesse Green in Feb 2026** — i.e., the revenue organization changed hands at the top while the growth deceleration was developing. Green's promotion is orderly (internal), but combined with McCarthy's selling it is a *watch item*.
- **CFO Kiran Choudary:** sold 20,000 shares (~$1.08M at ~$54 avg) and 23,995 shares (~$2.5M) under 10b5-1 — **retains ~$100M** of stock. Retained-alignment mitigant.
- Dec 9, 2026: 8 further sales (~$1.87M), including co-founder/CTO **Arvind Nithrakashyap**.

**Interpretation:** much of this is mechanical (post-IPO lockup expiry, RSU vesting, 10b5-1/144). But **there is no meaningful insider buying into a 13% drawdown** — no cluster buy, no CEO open-market purchase after the Nov 30 collapse. Absence of insider buying at a these-levels discount is the single cleanest negative signal in this section.

---

### 4. Top Operational Risks

1. **Rubrik is its own threat model — and has been breached twice.** In **2023**, Rubrik was among the victims of the **Fortra GoAnywhere MFT zero-day (CVE-2023-0669)**. In **January 2025**, Rubrik disclosed **anomalous activity on a server containing log files**, stating a small number of log files contained **"access information"** and rotating **authentication keys** out of caution, while asserting no evidence of customer-data access. For a vendor selling *immutable cyber recovery*, two own-network incidents are a **compounding credibility risk** — every future breach of a customer will invite the question "why not Rubrik?"
2. **Competitive structure has deteriorated through consolidation.** **Cohesity + Veritas now holds the #1 position in data protection, with Rubrik tied for second with Veeam**; **Commvault** and **Druva** are credible and **Dell PowerProtect** competes on bundling. Rubrik is also cited by customers as **appliance-dependent, costly, and weaker in cloud-native workloads** (Gartner Peer Insights 4.5 vs **Cohesity 4.7**). Rubrik's own pricing/licensing friction is the most consistent customer complaint — a margin-vs-share squeeze risk precisely as growth decelerates.
3. **Key-person concentration + hyperscaler dependency.** Sinha is founder/CEO/Chairman and controls the vote — the company's strategy (the **"Security and AI Operations"** repositioning; **Rubrik Agent Cloud**, Feb 2026) is one person's thesis. Separately, the product architecture leans on **"Microsoft-first"** delivery plus **Google Cloud** partnerships (incl. BigQuery/GCS protection) — revenue and gross-margin exposure to a small number of hyperscaler counterparties, each of whom has competing native tools.

---

### 5. Reputational Risk Assessment: **MODERATE, with a rising trend**

- **Actively damaging:** "**Fraud Investigation**" headlines from SBS Law, Levi & Korsinsky and SueWallSt are circulating in the same news cycle as the product PR. For a **trust-based security vendor selling to CISOs, banks and governments**, association with the words "fraud" and "misleading statements" is asymmetric damage — it lands on the exact buying committee Rubrik sells to.
- **Product reception remains strong:** positioned as a leader in Forrester's data-resilience evaluation; consistent Gartner Peer Insights scores; continued product cadence (**Virtual Vault** expansion Dec 8, 2026; Agent Cloud Feb 2026). Brand equity is intact for now.
- **Recurring customer friction:** cost, licensing and cloud-native limitations — reputational in a price-sensitive renewal cycle.
- **ESG controversy:** no material controversies identified; no environmental/labor/social flags surfaced. **No governance-ESG catastrophe beyond §1–§3.**
- Sentiment is positive on the narrative (stock nearly **quadrupled since IPO**, ~55x forward FCF) — which is itself the risk: **expectations are priced for perfection**, and two consecutive negative reactions (Nov 30, Dec 9) show how little cushion exists.

---

### 6. Overall Non-Financial Risk Rating: **HIGH** *(borderline Moderate; 1–2 quarters of clean disclosure would justify a downgrade)*

| Factor | Weight | Direction |
|---|---|---|
| Live securities investigation into revenue-guidance disclosure | High | **Negative** |
| Net insider selling ~$85.7M vs ~$0.5M buying; CEO PVF | High | **Negative** |
| Dual-class control + CEO/Chairman duality | Medium | **Negative** |
| Own-platform breach history (2023, 2025) | Medium | **Negative** |
| Competitive consolidation (Cohesity+Veritas) + growth deceleration | Medium | **Negative** |
| Lead Independent Director + Cybersecurity Committee + KPMG + no SEC action/restatement | Medium | **Positive** |
| No SEC/DOJ enforcement; no whistleblower suit; CFO retains ~$100M | Medium | **Positive** |

The financial-risk narrative (decelerating net new ARR, material-rights wind-down, sequential revenue decline, step-up in opex) is **already being litigated in public**. The non-financial overlay converts a growth scare into a **credibility event** — and credibility is the asset that compounds for a security vendor.

### 7. Red Flags Requiring Escalation

1. **🔴 LIVE SECURITIES-FRAUD INVESTIGATION (multiple firms) tied directly to revenue-guidance disclosure.** Escalate to compliance/legal. Confirm whether any firm has filed a complaint, and whether the company has received an **SEC informal inquiry or subpoena**. Any 8-K disclosing a formal order or internal audit-committee inquiry → immediate re-rating to **Critical**.
2. **🔴 ASC 606 "material rights" revenue collapse: $24.5M → $5.1M y/y.** This is an **accounting-judgment** line item, not an operating metric. It requires explicit reconciliation, or it becomes the plaintiffs' exhibit A. **Demand the segment/accounting detail behind this line.** This is the closest thing to a fraud *indicator* in the file — currently unproven.
3. **🔴 CEO prepaid variable forward over 500,000 shares (~$42M) executed Sept 2026 with NO 10b5-1 plan reported, ~10 weeks before the guidance event.** Hedging/monetization without a plan, immediately pre-announcement, is the pattern most likely to attract scrutiny. Confirm the PVF's disclosure in the proxy and whether other insiders have pledged or hedged.
4. **🟠 Zero insider buying into a 13% post-earnings drawdown.** No CEO or CFO open-market purchase. Absent a cluster buy after Q4 results, treat insider conviction as **negative**.
5. **🟠 CRO transition (McCarthy → Green, Feb 2026) + $50.5M of CRO selling ahead of the growth deceleration.** Establish whether the transition was performance-related and whether quota-carrying headcount/quota attainment deteriorated in H2 FY27.
6. **🟠 Two own-network security incidents (2023 GoAnywhere zero-day; Jan 2025 log-server breach).** A third incident, or any customer-class-action attributing loss to Rubrik, is a brand-defining event.
7. **🟡 Dual-class control + sponsor directors on the audit committee** — no near-term remedy; relevant mainly if a shareholder proposal or proxy contest emerges.

**Recommended escalation owner:** GC/Risk Committee. **Monitoring triggers for re-rating:** (a) a filed securities complaint or SEC inquiry → **Critical**; (b) an insider open-market purchase cluster, or withdrawal/non-filing of all investigations → **Moderate**; (c) net new Subscription ARR re-acceleration with the material-rights base normalized → **Moderate**.

---

### Data Gaps (disclosed, not papered over)
- **DEF 14A and FY2026 10-K full text could not be retrieved** (tool returned "no 10-K found"; SEC Archives returned HTTP 403). Board composition, director count, independence determinations, and the exact compensation metrics are drawn from **proxy search snippets and the IR committee-composition page**, not the primary filing. **CEO pay ratio, exact equity-mix and any clawback policy are unverified.**
- **EDGAR full-text enforcement search returned zero hits** — used as a (weak) positive signal; it is not proof that no inquiry exists (informal SEC inquiries are not indexed publicly).
- **Insider aggregates are third-party** (Cavalry, secform4, quantisnow, stocktitan), not recomputed from raw Form 4 XML. The 48-sale/$85.7M figure excludes the §16 conversion and gift entries and **may exclude exercised-option sales**.
- **Short interest, options/put positioning, and any short-seller report were not retrieved** — a notable gap given the litigation overhang; worth a dedicated check.
- No EU/UK regulatory or privacy-proceeding check was performed.
