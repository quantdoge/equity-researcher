# Geo Legal Researcher

- Symbol: CBRS
- Elapsed: 61.2s

---
# CBRS — Cerebras Systems Inc.
## Geopolitical, Regulatory & Legal Risk Assessment
*Prepared from SEC filings, BIS/agency records and press reporting; data as of early December 2026*

---

## 1. Geographic Risk Map

Cerebras discloses revenue in three buckets only (US / EMEA / Other), so the EMEA line must be read as a proxy for Abu Dhabi sovereign-linked demand.

| Geography | Revenue exposure | Risk level | Comment |
|---|---|---|---|
| **United States** | Q3 FY26: **$130.8M / 62.0%**; FY25: $187.7M / ~37% | **Low** | Domestic cloud (Cerebras Cloud), OpenAI 750MW / >$10B contract, AWS, Microsoft, Nvidia partnership (Dec 1, 2026). |
| **EMEA — dominated by UAE (Abu Dhabi)** | Q3 FY26: **$79.8M / 37.9%**; FY25: ~$322M / **~63%** | **High** | FY25: MBZUAI 62% + G42 24% of total revenue (both treated as **related parties**); Q2 FY26 MBZUAI 34%, G42 9%; Q3 FY26 OpenAI + the two Abu Dhabi entities = ~79% of revenue. |
| **Europe (France, Norway, Finland)** | <1% today | **Low–Medium** | 200MW European build-out; Mikkeli, Finland 165MW with Compute Nordic; first capacity end-2026. Adds permitting/energy and EU AI Act exposure, but diversifies geography. |
| **Other international** | Q3 FY26: $0.25M / **0.1%** | Low | Negligible; no disclosed mainland-China revenue (a consequence of prior export controls). |

**Key point:** the geographic risk is not spread across "EMEA" — it is concentrated in two Abu Dhabi entities that are simultaneously large customers, prepayment financiers and (historically) shareholders. That is a sovereign-counterparty risk, not a broad international-diversification story.

---

## 2. Top 3 Geopolitical Risks

### Risk 1 — US export-control policy toward the UAE is now favorable but politically reversible (Probability: 25–35% for material tightening/re-licensing within 24 months; Impact: High)
- The binding constraint on Cerebras's largest market was BIS licensing. On **July 10, 2026** BIS published a final rule granting the UAE **enhanced favorable treatment under the EAR**, moving it to **Country Group A:5** and removing the license requirement for advanced AI chip exports to the UAE and **G42** (published July 14; see Greenberg Traurig and Baker McKenzie alerts; Reuters, "US makes it easier to export Nvidia AI chips… to the UAE," July 10, 2026).
- That rule is the single most important regulatory event in the company's history — and it is **executive-branch policy, not statute**. It drew immediate political attack (Sen. Elizabeth Warren statement on removing AI chip export controls to the UAE, banking.senate.gov, July 2026) and criticism from export-control specialists (C. McGuire) that G42 was granted "license-free access." A future administration or a congressional reversal (NDAA riders, AI-diffusion-style rulemaking) could reinstate licensing.
- **Compounding item:** Amendment No. 1 to the MBZUAI purchase order (filed as **Ex-10.1 to the 10-Q on Nov 12, 2026**, effective Sept 18, 2026) restructures part of the order into a training+inference cluster that is expressly **"not intended to be supplied… shipped through, imported into, or made available for use… in the United Arab Emirates,"** with delivery to a **redacted storage facility** and **Cerebras serving as exporter of record**. This is a live end-use/end-destination compliance exposure (third-country diversion risk) layered on top of the A:5 relief.

### Risk 2 — Sovereign customer/geographic concentration in Abu Dhabi (Probability of a revenue air-pocket or renegotiation: 35–45%; Impact: High)
- Two UAE related parties produced **86% of FY2025 revenue** and G42 alone was **85% of FY2024** (SEC filings; Reuters/CNBC). Q2 FY26 concentration was still 43% (MBZUAI 34%, G42 9%); Q3 FY26 the three largest customers (OpenAI + the two Abu Dhabi entities) were ~79%.
- The counterparties are **state-linked** (G42, MGX ecosystem, MBZUAI), and the relationship is entangled with ownership history, prepayments used to fund operations, and a US national-security mitigation agreement. That gives the counterparty structural leverage and makes revenue sensitive to **UAE–US diplomatic weather**, not just commercial performance.
- Mitigants: OpenAI ($10B+/750MW), Microsoft (signed as cloud customer Q3 FY26), AWS, Nvidia alliance. Q3 FY26 US revenue +229% YoY shows genuine diversification — the risk is decaying, but from an extreme base.

### Risk 3 — Taiwan / TSMC single-source manufacturing (Probability of disruption over 24 months: 5–10%; Impact: Very High)
- The Wafer-Scale Engine is fabricated by **TSMC**; the product cannot be made without leading-edge Taiwanese capacity, and wafer-scale yield depends on proprietary defect-tolerance design (Cerebras disclosures; company history). A China–Taiwan escalation, blockade, or TSMC allocation squeeze would be an existential supply shock with no near-term second source. Management has not disclosed a qualified alternative foundry.
- Secondary exposure: any tightening of US–China tech controls that captures advanced packaging/HBM or TSMC capacity would raise cost or delay the CS-5 ramp (targeted summer 2027).

*Note: domestic US political risk is low; European build-out risk is executional (permitting/energy) rather than geopolitical.*

---

## 3. Legal & Regulatory Highlights

**CFIUS / national security**
- G42's **$335M investment** triggered a CFIUS national security review that delayed the IPO from 2024 into 2025. Clearance was obtained **March 31, 2025** only after the agreement was amended to limit G42 to **non-voting shares** (CNBC; Bloomberg; The Register). G42 was subsequently **not listed among investors** in the refiled registration statement.
- Consequence: Cerebras operates under a **CFIUS mitigation/national-security framework** — an ongoing compliance obligation with board/visitor and information-protection covenants, not a one-time approval. Any change in G42's role reopens review.

**Export controls / trade compliance**
- Pre-July 2026: shipments to MBZUAI and G42 required **BIS licenses** with strict conditions (per S-1/10-Q risk factors; okara.ai summary of filings).
- Post-July 2026: license-free for UAE, but EAR end-use/end-user conditions, deemed-export rules for the Cerebras software stack, and the redacted-destination MBZUAI structure keep compliance intensity high.

**Securities litigation (active and escalating)**
- **Oct 28, 2026:** Culper Research published a short report alleging severe defects in Cerebras's silicon wafers, misleading claims about proprietary technology, and inflated gross margins (reportedly referencing a "Paricon" material claim). Shares fell on the report (short interest ~12.6% pre-Q3).
- **Nov 17–19, 2026:** **Pomerantz**, **Block & Leviton**, **Kaplan Fox** and **B&G** each announced investor investigations into potential securities-law violations, referencing the May 14, 2026 IPO, the June 23, 2026 Q1 print (‑$0.22 EPS) and margin guidance cuts. A consolidated securities class action is the probable next step.
- No DOJ, SEC enforcement, or patent-infringement suit has surfaced in the period reviewed — an honest gap, since 10-Q Part II legal-proceedings text was not retrievable within budget.

**Other regulatory**
- **EU:** AI Act and national data-centre/energy permitting across France, Norway and Finland (Mikkeli 165MW) as European capacity comes online end-2026.
- **Gross-margin trajectory** (47% → 36–38% core guidance) is the disclosure issue most likely to be litigated; it is a financial-reporting risk, not a regulatory one, but it feeds the securities claims.

---

## 4. Compliance Red Flags

1. **End-use / end-destination opacity** in the Sept 2026 MBZUAI amendment — redacted delivery site, explicit exclusion of UAE and US use, Cerebras as exporter of record. Highest-priority diversion-risk item; a single adverse BIS finding would be material.
2. **Related-party sovereign customers** (G42/MBZUAI) that were also investors and prepayment providers — related-party-transaction disclosure quality and potential FCPA/anti-bribery exposure inherent to Gulf sovereign procurement.
3. **Policy dependence as a business model input** — revenue concentration in a jurisdiction whose access depends on an executive-branch rule that senior legislators are actively attacking.
4. **Short-seller allegations + margin collapse + IPO within six months** — elevated probability of securities litigation and SEC informal inquiry; disclosure-controls scrutiny.
5. **No disclosed second-source foundry** — a supply-chain concentration that governance-focused investors increasingly treat as a board-level risk.

---

## 5. Overall Geopolitical / Legal Risk Rating: **HIGH**

**Rationale:** Two structural facts drive the rating — (i) roughly two-thirds of historical revenue came from two UAE sovereign-linked related parties whose access to Cerebras product depends on a **reversible executive-branch export-control decision** (BIS final rule, July 2026), and (ii) the company faces an **active, multi-firm securities-litigation campaign** five months post-IPO. Both are improving at the margin (US revenue 62% of Q3, OpenAI/Microsoft/Nvidia wins, UAE in Country Group A:5), which is why this is High and not Very High. A downgrade to Medium would require US revenue sustaining >60% for two more quarters with no escalation in the UAE-policy debate; an upgrade to Very High would follow any BIS license reinstatement, a reported BIS/DOJ inquiry into the MBZUAI destination, or TSMC supply disruption.

---

**Sources:** Cerebras Systems SEC filings (CIK 0002021728; Form 10-Q filed Nov 12, 2026 incl. Ex-10.1 MBZUAI Amendment No. 1); Reuters ("Cerebras IPO further delayed as US national security review drags on," Mar 25, 2025; "US makes it easier to export Nvidia AI chips… to the UAE," July 10, 2026; "OpenAI signs US$10 bil deal with Cerebras"); CNBC (CFIUS clearance, Mar 31, 2025; Nvidia partnership, Dec 1, 2026); Bloomberg (UAE export curbs eased, July 10, 2026); Greenberg Traurig / Baker McKenzie alerts on the July 2026 BIS UAE final rule; Sen. Warren statement (banking.senate.gov); GlobeNewswire (Pomerantz investor alert, Nov 17, 2026); Block & Leviton and B&G case pages (Culper Research report, Oct 28, 2026); company Q3 FY26 geographic revenue data compiled from filings (detailed-charts.com); Yahoo Finance/Zacks on Q2/Q3 2026 customer concentration.
