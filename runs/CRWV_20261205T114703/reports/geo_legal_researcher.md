# Geo Legal Researcher

- Symbol: CRWV
- Elapsed: 57.0s

---
## CRWV — Geographic, Geopolitical & Legal/Regulatory Risk Assessment

**Company:** CoreWeave, Inc. (Nasdaq: CRWV) · CIK 0001769628 · HQ Livingston, NJ · IPO 28 Mar 2025 · Market cap ≈ $26.7B · 2,189 FTE
**Business:** GPU/"neocloud" AI infrastructure (Nvidia-centric), ~$13.3B FY26 revenue guidance, $37–39B FY26 capex, $132.5B backlog, ~$47B debt.

---

### 1. Geographic Risk Map

CoreWeave is an overwhelmingly **single-country revenue story**. FY25 10-K language: *"We generate a small portion of our revenue outside of the United States."*

| Jurisdiction | Revenue exposure | Nature of exposure | Risk level |
|---|---|---|---|
| **United States** | **~93.6%** ($4.80B of FY25 revenue) | All material customers, all debt/capital-markets access, most capacity | **Low–Medium** (country risk low; *policy/regulatory* risk high — see §2) |
| **All other countries combined** | **~6.4%** (~$330M) | UK, EU customers | Low |
| **United Kingdom** | Immaterial direct revenue | 2 live sites (Crawley, London Docklands/Global Switch); total UK commitment ~£2.5B (£1.5B expansion) | Low |
| **Denmark** | Immaterial | atNorth DEN01, Copenhagen (~22.5MW); Oct-2026 capacity expansion | Low |
| **Sweden** | Immaterial | Stockholm — Conapto partnership, two campuses (~$2.2B European programme) | Low |
| **Norway, Spain** | Immaterial | Announced EU build-out; nine EU data centres across five geographies | Low |
| **UAE, India, Indonesia, Singapore, Australia, Korea, Japan** | Nil today | Q4-2026 network **points of presence** (400Gbps AI backbone) — connectivity, not yet compute/serve revenue | Low–Medium (future export-control/sanctions-screening surface) |

**Key point:** geography is *not* the risk driver — 93.6% US revenue means minimal EM/currency/nationalisation exposure. The exposure that matters is that **the product itself (advanced AI compute) is now the object of US national-security policy**, and that ~$37–39B of capex sits inside a US state/local permitting and power regime that is tightening.

*Sources: CoreWeave FY25 10-K (q4cdn); quiverquant/mlq.ai/TrendNalysis geographic breakouts; CoreWeave newsroom (UK £1.5bn → £2.5bn total; Denmark/APAC/ME 27-Oct-2026 release); datacentre.solutions.*

---

### 2. Top 3 Geopolitical / Policy Risks

**Risk 1 — Expansion of US AI export controls to *remote access* of GPU capacity (probability: High that regime tightens; impact: Medium)**
The single most structurally relevant policy risk. Congress passed the **Remote Access Security Act (H.R. 2683) 369–22 on 12 Jan 2026**, extending Export Control Reform Act authority to cloud/network access rather than physical chip shipment. Commerce implemented via an **interim final rule effective 19 Nov 2026**: cloud operators need a **licence to provide services above 12 million aggregate TPP** to Country Group D:5 and Macau. Comments close 19 Jan 2027; **BIS statutory authority is contested by practitioners** (Baker McKenzie), so the regime is unsettled in both directions.
CoreWeave's CFO states the Act **"won't affect its business"** because it has **no Chinese customers** and customers are "primarily major US institutions and allied entities." That is credible but not a moat: the licence threshold, the definition of "customer," and the country list are all live variables, and CoreWeave's new **UAE/India/Indonesia/Singapore** PoPs sit on the exact frontier where future restrictions (AI-diffusion-style, third-country re-export, end-use screening) are most likely to land. Compliance cost and customer-onboarding friction rise regardless of outcome.

**Risk 2 — US state/local data-centre siting, power and disclosure rules against a 93.6% US revenue base (probability: High; impact: Medium)**
The 2026 state cycle turned hostile to data-centre proliferation: **California enacted seven data-centre bills on 21 Sep 2026**; Arizona passed HB 2756; local-government oversight of siting has become a "flashpoint in state capitols" (MultiState). For a company adding ~$37–39B of capacity, siting/permit/grid-interconnect delay is a direct revenue-timing risk — and it is precisely the risk that already triggered the securities litigation (below). Federal AI/energy policy and tariff treatment of imported hardware are additional swing factors.

**Risk 3 — European sovereignty, permitting and AI-regulation friction (probability: Medium; impact: Low–Medium)**
CoreWeave's EU/UK build (UK, Denmark, Sweden, Norway, Spain) exposes it to: EU AI Act obligations on customers and downstream uses; GDPR/data-sovereignty demands from EU customers; planning/grid-connection delays in Sweden/Norway; and possible national-security/foreign-investment screening of US-owned critical compute. Mitigant: Europe is <7% of revenue, so this is an optionality/backlog risk, not an existential one. Watch items: UK CMA/MSFT cloud-licensing remedies setting sector-wide precedent, and FTC scrutiny of AI/cloud bundling (directed at hyperscalers, not CRWV).

*Watch item (not top-3):* Nvidia/Taiwan concentration and semiconductor tariffs feed directly into $37–39B capex — a supply-chain-geopolitics risk that hits the balance sheet, not the revenue line.

---

### 3. Legal & Regulatory Highlights

| Matter | Status | Assessment |
|---|---|---|
| **Federal securities class action** (D.N.J., filed 12 Jan 2026) | **Pending**; class period **28 Mar 2025 – 15 Dec 2025**; lead-plaintiff deadline **13 Mar 2026**; no settlement as of Nov 2026 | Allegations: overstated ability to meet "unprecedented" demand and **concealed construction delays at a third-party data-centre developer (Denton, TX)**; shares fell from **$72.35 (15 Dec 2025)**. Credibility raised by the **$452M Q4 loss** and soft guidance. This is the **primary legal overhang**. |
| **Follow-on securities investigations** | Multiple firm investigations (Pomerantz, Bragar Eagel & Squire, SueWallSt, Shareholders Foundation) | Second theory: failure to disclose **borrowing-cost risk** in the debt-funded build-out — triggered by **13 Oct 2026 reports of 15% yields on CoreWeave unsecured bonds**. Expands the disclosure-risk perimeter beyond data-centre delays. |
| **Core Scientific merger** | **Terminated 30 Oct 2025** after Core Scientific stockholders rejected the ~$9B all-stock deal (signed 7 Jul 2025) | Removes change-of-control and merger-litigation risk. **Residual risk is structural:** CoreWeave remains a **tenant of third-party landlords** — the exact dependency the class action attacks. Commercial relationship continues. |
| **Regulatory investigations (SEC/DOJ/FTC/EU)** | **None confirmed** in the sources reviewed | No disclosed enforcement action, subpoena, or FCPA/AML/sanctions matter. Absence of evidence, not evidence of absence — treat as a **data gap** to re-check in the next 10-Q "Legal Proceedings." |
| **Export-control licensing** | New regime live (19 Nov 2026 interim final rule) | No violation alleged; management asserts non-applicability. |

---

### 4. Compliance Red Flags

1. **Multi-tenant GPU cloud = structural export-control blind spot.** Licence obligations now attach to *who consumes compute remotely*, not just who receives chips. A pure-play GPU lessor must run end-use/end-user and "deemed re-export" screening per tenancy, and must police sub-tenants. The 12M-TPP threshold makes large allocations licensable. **Highest-severity compliance issue for the business model.**
2. **New Middle East / APAC PoPs (UAE, India, Indonesia, Singapore, Malaysia-adjacent).** UAE is a documented re-export and Iran-sanctions-evasion corridor; India/Indonesia/Singapore are the exact jurisdictions covered by US remote-access licensing actions against Chinese-linked entities. Expect enhanced KYC, beneficial-ownership vetting, and audit rights to be imposed as a condition of doing business there.
3. **Disclosure controls.** Two consecutive disclosure theories (capacity/delays; borrowing cost) plus a 15% bond yield suggest the risk is *disclosure discipline under a levered, fast-scaling model* — a governance flag for the legal reserve line, not a compliance-breach flag.
4. **EU/UK data protection.** GDPR/data-residency representations to European customers in a US-controlled infrastructure stack carry contractual and (potentially) regulatory exposure; sub-processor disclosure and Schrems-style transfer risk.
5. **No FCPA/UK Bribery Act, AML, or sanctions violations identified.** Middle East entry raises counterparty-diligence expectations but no red flag found.

---

### 5. Overall Geopolitical / Legal Risk Rating: **HIGH**

**Composition:** *Country/geopolitical* risk is **Low–Medium** (93.6% US revenue; UK/Nordics/Western Europe plus allied APAC PoPs; no Russia, no China, no EM currency or expropriation exposure). *Legal and regulatory* risk is **High**: a live federal securities class action on the company's core growth narrative, a broadening disclosure-investigation perimeter tied to borrowing costs, and a **brand-new US export-control regime aimed squarely at the remote-rental-of-AI-compute business model**, layered over a tightening state-level data-centre and power regime that governs $37–39B of capex.

**Net:** the risk does not come from *where* CoreWeave operates — it comes from *what* it sells and *how it discloses it*. Geopolitics enters through Washington (export controls, energy/AI policy, tariffs), not through emerging-market instability.

**What would change the rating:**
- **Upgrade to Medium:** class action dismissed or settled at immaterial cost; the interim final rule confirmed as inapplicable (final rule / no D:5 customer exposure); CoreWeave lands contracted, permitted power in US states with settled rules.
- **Downgrade to Very High:** any BIS licence denial, CBP/BIS enforcement inquiry, or evidence of restricted-jurisdiction end-use at a Middle East/APAC PoP; class certification plus an adverse reserve; or state-level moratoria halting named capacity.

**Gaps to close in the next filing cycle:** geographic revenue footnote for FY26 (post-Denmark/APAC), the 10-Q legal-proceedings update on the class action, any disclosed SEC comment letters on non-GAAP/SPV or landlord-lease disclosure, and confirmation of whether the reported ~$10B Israel data-centre programme involves CRWV (media attribution is ambiguous — currently credited by some outlets to Crusoe, and I could not verify a CoreWeave–Israel commitment; treat as **unconfirmed**).
