# Esg Analyst

- Symbol: SAIL
- Elapsed: 67.5s

---
# ESG Analysis — SailPoint, Inc. (NASDAQ: SAIL)

**Sector:** Technology / Software–Infrastructure (identity security SaaS) · **HQ:** Austin, TX · **Employees:** 3,229 · **Mkt cap:** $13.5B · **Price:** $23.57 (7-Dec-2026) · **FY ends 31-Jan**

> ⚠️ **Ticker-integrity note (read first).** The ESG controversy feed for "SAIL" returned whistleblower/Lokpal/CBI corruption allegations against **Steel Authority of India Limited** — a different company entirely. **No Steel Authority of India controversy is attributed to SailPoint anywhere in this report.** This is a real risk in the memo: an unresearched ingestion of that feed would wrongly brand an identity-security SaaS vendor with a state-owned steelmaker's bribery scandal. Flagging explicitly so it is not carried forward.

**Ownership context that drives this entire analysis:** SailPoint IPO'd in 2017, was taken private by **Thoma Bravo in 2022 at $65.25/share ($6.9B)**, and re-IPO'd **13-Feb-2025 at $21**. Thoma Bravo still holds **~84% (~480M shares, ~$11.3B)**. This is a *sponsor-controlled public company*, not a dispersed-ownership public company, and that fact dominates G.

---

## 1. ESG Materiality Map — Software / Identity Security

| Rank | Factor | Financial transmission channel | Materiality |
|---|---|---|---|
| 1 | **G — Control & shareholder rights** (84% sponsor, designation rights, classified board) | Minority value capture, float, index eligibility, takeover premium forfeiture | **Critical** |
| 2 | **S — Product trust / cybersecurity of the vendor itself** | Churn, disclosure costs, litigation, brand as "identity backbone" | **High** |
| 3 | **S — Data privacy & AI governance (as data processor)** | GDPR/CCPA/AI Act exposure, enterprise procurement gating | **High** |
| 4 | **G — Related-party dealings** (monitoring fees) | Direct cash leakage, alignment signal | **Medium-High** |
| 5 | **S — Human capital** (PE-style retention, key-person) | R&D velocity, attrition cost | **Medium** |
| 6 | **E — Scope 3 / data-centre energy** | Immaterial direct cost; customer supply-chain ESG screens | **Low** |
| 7 | **E — Own operations carbon** | Trivial | **Low** |
| 8 | **E — Physical climate risk** | Immaterial (office-based) | **Low** |

Software is a low-environmental-intensity sector: E is a *reporting* issue, not a cash-flow issue. The material ESG content here is **G (structural) and S (product trust)**.

## 2. Environmental Risk Assessment: **LOW**

- No manufacturing, no owned fleet, no material water or waste footprint. Hosting is on third-party cloud, so **the vast majority of the footprint is Scope 3** (purchased cloud/compute), which SailPoint does not control and which is largely unmeasured by the company.
- SailPoint publishes a voluntary ESG report (2025 edition; earlier 2023 edition), but **I could not retrieve verified Scope 1/2/3 figures** — the investor-relations PDF returned HTTP 403 and SEC.gov is blocked from this environment. This is a **disclosure gap, not evidence of a bad footprint**. Best estimate: Scope 1+2 well under ~5,000 tCO₂e for a 3,200-person, asset-light software firm.
- Climate transition risk: negligible — no carbon-tax or stranded-asset exposure, no CBAM relevance.
- Verdict: **Low**, with the caveat that the E side is *unverified* rather than *verified-good*.

## 3. Social Risk Assessment: **MEDIUM**

**The dominant S risk is reflexive: SailPoint sells identity security, so a breach of SailPoint is a breach of the trust it sells.**

- **May 2026 GitHub incident.** Per an **8-K filed 8-May-2026**: unauthorised access to a subset of GitHub repositories, **detected 20-Apr-2026**, exploited via a **vulnerability in a third-party application** (since remediated). Company states no evidence that customer production/staging data was accessed and no service interruption. Security-industry response was sceptical and should be taken seriously: source code, integration logic and CI/CD secrets in those repos are reconnaissance-grade material, and the Okta/Lapsus$, LastPass and CircleCI precedents all involved **disclosure escalation over subsequent months**. That is the tail: a second, worse disclosure.
- **Mitigant — market verdict.** The stock closed **$12.23 on 8-May-2026** and **$13.50 by 15-May-2026**; it is **$23.57 today**. Investors priced the incident as immaterial. Materiality today is reputational-option-value, not realised loss.
- **Positive structural signal:** the board maintains a **standing Cybersecurity committee** — unusual and appropriate for this business model.
- **Data privacy / AI governance:** SailPoint processes identity and access data for large enterprises as a processor → GDPR, UK GDPR, CCPA/CPRA, and increasingly **EU AI Act** obligations for its new agentic-AI identity features. Contractual and procurement-gated rather than fine-driven so far.
- **Human capital:** PE-owned, cost-disciplined, Austin-based, 3,229 FTE. No company-specific EEOC charge, discrimination suit, union action or restructuring event surfaced in search — **no evidence found ≠ clean**, and I did not obtain attrition or gender/ethnicity pay data. **Diversity metrics: not verified (gap).**
- Verdict: **Medium** — contained today, fat left tail.

## 4. Governance Quality Score: **4 / 10**

**Credits:** separated Chair/CEO; 9-member board, majority independent with the CEO the principal non-independent; three staggered classes with three Class I directors up for election (4-Jun-2026); **Audit, Compensation, Nominating and Cybersecurity committees**; Ernst & Young as auditor; annual say-on-pay recommended by the board; no evidence of accounting restatement or SEC enforcement.

**Debits — and they are structural, not stylistic:**
1. **84% sponsor control + a Director Designation Agreement.** Thoma Bravo names directors by contract. Minority holders have **no practical voice**; the "say-on-pay" vote is advisory theatre under these maths.
2. **"Controlled company" under Nasdaq rules** → exempt from majority-independent board and independent compensation/nominating committee requirements. The exemptions are *available*, so the current good hygiene is **discretionary and revocable**, not contractual.
3. **Classified board** = entrenched, staggered, and a genuine takeover premium is structurally unreachable without sponsor consent.
4. **Related-party monitoring fees to Thoma Bravo** appear as a recurring add-back in adjusted G&A (~$1.6–2.2M per period in FY26 disclosures). Small in dollars, but it is sponsor cash extraction from a company that is still GAAP-unprofitable.
5. **Board churn is sponsor-directed, not organic.** Chair **Kristin Weston resigned 31-Oct-2025**; Thoma Bravo designee **Nabil Hamade** joined, then **resigned 12-Jun-2026**, with Thoma Bravo designating **Collin Gallagher** to fill the vacancy. Three changes in eight months at the chair/board level of a newly public company.
6. **Ownership-history risk:** 2017 IPO → 2022 take-private at $65.25 → 2025 re-IPO at $21. The sponsor has already demonstrated willingness to transact at prices retail holders cannot access.

**Score rationale:** genuinely decent board mechanics undermined by contractual control and repeated related-party extraction. 4/10 = "well-run board, poorly governed shareholder base."

## 5. ESG Controversies (with financial impact)

| Incident | Date | Financial impact |
|---|---|---|
| GitHub repository unauthorised access (8-K; third-party app vuln) | Disclosed 8-May-2026 | **No quantified cost.** Equity impact ≈ **0** (price +10% over the following week, $12.23 → $13.50). Tail risk: customer notification, class action, contract renegotiation if scope escalates |
| Thoma Bravo monitoring fees (related-party) | Recurring | ~$1.6–2.2M per disclosed period; ongoing cash leakage to sponsor |
| Chair/board resignations & sponsor-designee rotation | Oct-2025, Jun-2026 | None |
| *Steel Authority of India corruption allegations* | — | **Not applicable — different company (ticker collision)** |

No environmental fines, spills, product-safety recalls, bribery charges, or sanctions exposure identified.

## 6. Regulatory ESG Exposure

- **EU CSRD:** likely *out of scope* on own-entity thresholds, but SailPoint's large EU enterprise customers are in scope and will push Scope 3 and vendor-questionnaire demands down the chain. **Customer-driven, not statute-driven.**
- **EU AI Act:** relevant to the agentic-AI identity products — provider/deployer obligations and documentation requirements. Real product-engineering cost, modest.
- **GDPR / UK GDPR / US state privacy:** highest-frequency regulatory risk, as a processor of identity data.
- **SEC Item 1.05 cyber disclosure:** already exercised (May 2026 8-K) — SailPoint now has a disclosure track record regulators and plaintiffs can read.
- **CBAM:** none. **ESG-linked debt covenants:** none identified.
- **Nasdaq controlled-company / board-diversity disclosure:** applies.

## 7. Overall ESG Rating: **AVERAGE**

E **Low** · S **Medium** · G **4/10 (weak)**. The environmental profile is genuinely benign and product trust is backed by a dedicated board committee, but a 4/10 governance structure with 84% sponsor control and recurring related-party fees caps the rating. Not a Laggard — no realised environmental or social harm, clean audit, real board hygiene — but nowhere near Leader status while the sponsor holds designation rights.

## 8. ESG Investment Implication: **NEUTRAL (with a governance discount)**

- **The ESG issues do not move the thesis.** The bull case is ARR compounding — **$1.125B ARR +28% YoY, SaaS ARR $746M +38%** in FY26, and **$1.231B ARR +25%** in Q2 FY27. None of the E, S or G factors above plausibly shifts that trajectory in the next 12–24 months.
- **The governance structure does affect valuation mechanics, and that belongs in the model:** an **84% overhang** caps free float, suppresses index inclusion, and creates a perpetual supply overhang. Any future secondary, or a take-private at a price the sponsor controls on both sides, is a minority-shareholder risk not captured in a DCF.
- **Watch items, ranked:** (1) *escalation of the May-2026 GitHub incident* — the single credible path from "ESG non-event" to "ESG risk"; (2) further sponsor-designee board churn or a materially larger monitoring-fee arrangement; (3) AI Act obligations landing on agentic-AI features as real cost.
- **Bottom line for the memo:** treat SAIL as **ESG-neutral, governance-discounted**. Do not pay an ESG premium, do not apply an ESG exclusion, and **do not import the Steel Authority of India story** — it is a different company.

**Data gaps, stated honestly:** verified Scope 1/2/3 emissions (IR PDF 403; SEC.gov blocked), workforce diversity and attrition metrics, Thoma Bravo's exact current beneficial ownership (reported ~84–84.6% via secondary sources), and third-party ESG ratings (MSCI/Sustainalytics) were not obtainable within budget. Governance conclusions rest on the FY26 proxy summary, 8-Ks and board disclosures, which were retrievable and are the more reliable evidence base.
