# Esg Analyst

- Symbol: RBRK
- Elapsed: 79.6s

---
# ESG Analysis — Rubrik, Inc. (NYSE: RBRK)

**Sector:** Technology / Software–Infrastructure (data security, backup, cyber recovery) | **HQ:** Palo Alto, CA | **IPO:** 25-Apr-2024 | **Market cap:** ~$20.1bn | **Employees:** ~3,797 | **CEO/Chairman:** Bipul Sinha (co-founder) | **Scale:** Subscription ARR $1.78bn (31-Oct-26); FQ3 FY27 revenue $461.5m (+32% y/y); ~$1.2bn FY26 revenue base (FYE 31-Jan-26)

**Evidence note:** RBRK's 10-K/10-Q/DEF 14A were not retrievable through the filing tools, and sec.gov, rubrik.com blog and Cybersecurity Dive fetches returned 403s. Findings below rely on company IR/press releases, Reuters/secondary coverage and web sources. Items I could not verify are explicitly labelled as gaps rather than asserted.

---

## 1. ESG Materiality Map

For a trust-dependent cybersecurity SaaS vendor, materiality is inverted versus a typical tech company: **Governance and Social dominate; Environmental is largely immaterial to cash flows.**

| Factor | Materiality | Transmission to cash flows / valuation |
|---|---|---|
| **G – Voting control & board accountability** | **High** | Dual-class super-voting + founder CEO/Chair → entrenched management, weaker M&A/activist discipline, discount rate |
| **S – Product security & data integrity** | **High** | Rubrik *is* the backup. A customer data-loss event ⇒ churn, indemnity, brand damage, sales-cycle elongation |
| **S – Talent retention (SBC-heavy)** | Medium-High | Stock-based comp drives dilution and GAAP losses; attrition raises opex |
| **G – Disclosure/controls maturity** | Medium | First-year public company; SOX/ICFR maturity curve |
| **G – Executive comp alignment** | Medium | Founder economics vs public shareholder economics |
| **E – Scope 2/3 (cloud + appliance supply chain)** | Low | Customer ESG questionnaires, EU value-chain data requests; no carbon cost exposure |
| **E – Physical climate** | Low | Offices + colocation; no water/heat-intensive assets |
| **S – Supply-chain labour (hardware)** | Low-Medium | Contract-manufactured appliances in Asia; low brand salience but headline risk |
| **Regulatory – DORA / NIS2 supplier status** | Medium | Contractual audit rights demanded by EU financial-services customers |

---

## 2. Environmental Risk Assessment: **LOW**

- **Carbon intensity:** No published GHG inventory could be verified via available tools (no sustainability report surfaced in search). Estimated Scope 1+2 of roughly a few thousand tCO2e on ~3,800 headcount — implying **<10 tCO2e per $m revenue**, i.e. low absolute and intensity carbon exposure. Label this an estimate, not disclosure.
- **Structure of footprint:** predominantly **Scope 3** — AWS/Azure hosting, hardware appliances (embodied carbon, aluminium/steel content), e-waste, business travel. No owned data centres ⇒ limited direct energy-price and grid-transition exposure.
- **Transition risk:** negligible carbon-tax/CBAM liability at the entity level; CBAM is not applicable to software. Residual CBAM exposure is indirect via aluminium/steel content in appliances — immaterial.
- **Physical climate risk:** low; distributed offices, cloud-hosted delivery, no water stress or agricultural/coastal-asset concentration.
- **Key E risk is commercial, not physical:** increasingly, Rubrik's F1000 customers and EU prospects issue procurement ESG questionnaires and value-chain data requests (CSRD-derived). Failure to produce a GHG inventory or report is a **sales-cycle friction**, not a regulatory fine.

---

## 3. Social Risk Assessment: **MEDIUM**

- **Product security & data integrity — the single most material social factor.** Two incidents:
  - **March 2025:** Rubrik disclosed anomalous activity on a server containing log files, with compromise of "access information"; company stated it found no evidence of misuse. For a vendor whose product is the last line of defence, this is a reputational event disproportionate to its technical severity.
  - **March 2026:** Rubrik published an Information Security Update acknowledging a threat actor **claiming to have deleted a large volume of data at a specific Rubrik customer**. Unverified claim, unclear attribution; Rubrik's public, prompt response is a governance positive. But a deletion event at a *data-protection* vendor goes to the core value proposition and carries **contractual indemnity/settlement and churn risk**.
- **Labour:** tight competition for AI/cloud security talent in the Bay Area; material SBC reliance creates retention sensitivity and dilution. No union exposure; no reported safety incidents of note given an office/software footprint.
- **Supply chain labour:** low salience but non-zero via appliance contract manufacturing.
- **D&I / community:** no strong negative signal found; also no verified quantitative D&I disclosure (gap). Positives on social licence: substantial public-sector and healthcare customer base, cyber-resilience advocacy, and a £375m/$500m five-year UK commitment with London as EMEA HQ (July 2026) supporting local hiring.

**Verdict:** Medium, and *concentrated* — a single severe customer data-loss case would be far more financially damaging than any plausible E or labour issue.

---

## 4. Governance Quality Score: **4 / 10** (below average)

**Rationale:**

- **CEO/Chairman duality (−):** Bipul Sinha is simultaneously **co-founder, CEO and Chairman**. Combined with founder super-voting, this removes the principal check on management.
- **Dual-class super-voting (−, material):** Rubrik has Class A (1 vote) and Class B super-voting shares (reported at up to **20 votes per share**), concentrating voting control with founders on a minority economic stake. Public holders have limited ability to influence board composition or block related-party actions. The company itself flags in filings that the structure "has the effect of concentrating voting control with the holders of our Class B common stock."
- **Short public-market track record (−):** IPO April 2024; first-cycle proxy, ICFR/SOX maturation ongoing, limited evidence on capital-allocation discipline and guidance credibility.
- **VC-affiliated board contingent (neutral/−):** Sponsors (Greylock, Lightspeed) hold seats; standard for the cohort but skews board toward growth-era rather than public-market oversight.
- **Mitigants (+):** majority-independent board with a designated **Lead Independent Director**; independent Audit, Compensation and Nominating/Governance committees with published charters; annual advisory say-on-pay and a say-on-frequency vote; Big-4 audit; one-share-one-economic-right (only voting rights are asymmetrical).
- **Unverified (gap):** exact board size and independence ratio, director diversity, CEO pay ratio, SBC as % of revenue, insider ownership and any 10b5-1/pledge activity. These could move the score ±1 point; I could not pull the FY2026 proxy (403 from sec.gov).

**Score: 4/10** — structurally sound committees cannot offset founder-controlled voting plus CEO/Chair concentration in a company only two years into public ownership.

---

## 5. ESG Controversies (recent, with financial-impact estimate)

| Incident | Date | Type | Estimated financial impact |
|---|---|---|---|
| **Own server breach** — anomalous activity on log-file server; "access information" compromised; no evidence of misuse | Mar-2025 | Data security (own operations) | **Not material/quantified.** Direct cost immaterial; reputational/trust cost real. Would trigger SEC Item 1.05 8-K obligations if repeated at higher severity |
| **Customer data-deletion claim** — threat actor claims large-scale deletion at a named Rubrik customer; Rubrik issued public update | Mar-2026 | Product/reliability, customer harm | **Unquantified, potentially material.** Range: low single-digit $m (remediation/credits) to a nine-figure tail if it becomes a reference case in enterprise procurement, litigation or indemnity claims. Watch for 10-Q legal-proceedings disclosure |
| **Commvault patent litigation** — Delaware suit alleging infringement of 7 patents; sought injunction + damages (filed against Rubrik and Cohesity) | Apr-2020 | IP/legal | Pre-IPO overhang; sought injunction was the key risk. Outcome/settlement not verified in this review — **gap.** Core IP risk, not classic ESG, but affects license to operate |
| **Governance controversy (structural, not an "event")** — super-voting control + CEO/Chair | Ongoing | Governance | Manifests as valuation discount and reduced activist/M&A optionality, not as a fine |

No environmental enforcement actions, no consumer-protection or bribery/anti-corruption matters identified.

---

## 6. Regulatory ESG Exposure

| Jurisdiction / rule | Applies? | Notes |
|---|---|---|
| **SEC climate disclosure rule** | Effectively **no** near-term | Rule adopted Mar-2024, stayed Apr-2024; SEC moved to withdraw/cease defending in 2025. Minimal compliance burden. **But SEC cybersecurity incident disclosure (Item 1.05, 4 business days) is live and binding** — the real US regulatory exposure |
| **California SB 253 / SB 261** | **Likely yes** (HQ in Palo Alto; revenue >$1bn threshold) | Scope 1/2 reporting from FY2026, Scope 3 from FY2027; climate risk report biennially. This is Rubrik's most concrete mandatory climate obligation |
| **EU CSRD / ESRS** | Currently **below mandatory threshold**; indirect exposure | Non-EU group thresholds (EU turnover >€150m) unlikely met; Omnibus "stop-the-clock" delayed waves 2–3. Practical exposure arrives as **value-chain data requests** from CSRD-reporting customers |
| **DORA (EU financial services)** | **Yes, as ICT third-party provider** | Rubrik's bank/insurer customers must impose contractual audit rights, exit plans, incident SLAs. Raises compliance cost and contract friction; potential "critical ICT provider" designation risk |
| **NIS2 (EU)** | Indirect — supplier to essential entities | Security-supply-chain obligations flow down contractually |
| **UK operational resilience (FCA/PRA) + UK expansion** | Yes | London EMEA HQ and £375m/$500m five-year UK commitment raise UK regulatory, tax and disclosure surface |
| **GDPR / CCPA + data privacy** | Yes | Backup metadata and "access information" handling; breach-notification exposure (72h GDPR) |
| **CBAM** | **No** | Not a CBAM-goods producer |
| **ESG-linked debt covenants** | None identified | — |

---

## 7. Overall ESG Rating: **AVERAGE** (with a governance tilt toward Laggard)

- **Environmental:** Low risk, but **disclosure laggard** — no verified GHG inventory, TCFD/ISSB-aligned report or net-zero commitment. Low-stakes today; a growing procurement irritant.
- **Social:** Medium risk, high consequence in the tail (product security). Genuine positive social contribution — cyber resilience for hospitals, governments, critical infrastructure.
- **Governance:** Weak. Founder control (up to 20:1 votes) + CEO/Chairman duality + 2024 IPO cohort maturity = **structural minority-shareholder discount.**

I would not classify RBRK as an "ESG Risk" name on environmental or human-rights grounds — the carbon, waste and labour-safety profile is genuinely benign. The classification weakness is **governance control and security-incident track record**.

---

## 8. ESG Investment Implication: **NEUTRAL** (slightly negative tilt)

- **ESG is not the thesis driver, and it will not re-rate the stock.** No carbon-cost, stranded-asset or forced-transition exposure; no material environmental liabilities; no revelations of forced labour or safety failures.
- **What *is* financially live is the Social tail:** Rubrik sells trust as the product. A confirmed, large-scale customer data deletion — as opposed to the currently unverified March 2026 claim — is a **license-to-operate event** with churn, indemnity and multiple-compression consequences that dwarf any compliance fine. Position sizing should treat this as the dominant ESG-linked downside vector, and the 10-Q legal-proceedings and risk-factor language should be monitored each quarter.
- **Governance is a persistent, slow-burn discount, not a catalyst.** Super-voting control plus CEO/Chair duality means public holders cannot force change, and capital allocation will follow founder conviction. For an activist- or stewardship-constrained mandate, RBRK screens out on governance; for a growth mandate, it is a known and priced structural feature.
- **Watch items:** (1) any 8-K/10-Q disclosure on the March 2026 customer incident; (2) first publication of a GHG inventory / CSRD-ready data pack (a positive disclosure inflection would be cheap to achieve and would help EU/UK enterprise sales); (3) board declassification, sunset of the dual-class structure, or appointment of an independent Chair — any of which would be a meaningful governance upgrade signal; (4) DORA contractual terms in financial-services renewals.

**Bottom line:** ESG factors are **not a reason to avoid RBRK**, and marginally a reason to demand a governance discount. Rating **Average**; implication **Neutral**, with the caveat that the single largest ESG-linked risk sits on the *product-security* axis and is currently unresolvable from public disclosure.

---

*Disclosure of gaps: FY2026 proxy (board independence, CEO pay ratio, SBC ratios, insider/voting percentages), 10-K risk factors, and the resolution of the Commvault patent litigation could not be retrieved — sec.gov, rubrik.com and Cybersecurity Dive blocked automated access and the filing tools returned no RBRK filings. These gaps cap confidence on the Governance score at roughly ±1 point.*
