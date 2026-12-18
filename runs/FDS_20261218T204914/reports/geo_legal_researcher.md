# Geo Legal Researcher

- Symbol: FDS
- Elapsed: 71.1s

---
## FDS — Geopolitical & Legal Risk Assessment
**FactSet Research Systems Inc.** | Financial Data & Stock Exchanges | HQ Norwalk, CT | Mkt cap ~$10.8B | 12,444 FTE
*Source basis: FY2026 Form 10-K (filed 20-Oct-2026), Q3 FY2026 10-Q, 10-K risk-factor diff (gloom.sh), court dockets, and trade press. Note: SEC EDGAR direct fetches returned HTTP 403, so Item 1A/Item 3 verbatim text was reconstructed from search excerpts and a risk-factor comparison — flagged where material.*

---

### 1. Geographic Risk Map

FY2026 segment mix (10-K): **Americas 65%, EMEA 24%, Asia Pacific 11%.** Q3 FY2026 actuals: Americas $407.2M / EMEA $151.9M / APAC $63.7M (total $622.9M).

| Region / country | Rev. exposure | Key ops | Risk level | Drivers |
|---|---|---|---|---|
| **United States** | ~62–65% (Americas incl. Canada/LatAm) | HQ, largest data-center & content footprint | **Low** | Single-provider cloud concentration; US antitrust/IP venue (CUSIP case) |
| **United Kingdom** | Part of EMEA 24% | Major EMEA hub | **Low** | FCA/PRA client regime; UK-EU data divergence |
| **EU (DE/FR/IT/ES/NL)** | Part of EMEA 24% | Regional offices | **Low–Med** | GDPR, **DORA**, EU AI Act, MiFID/MiFIR market-data rules |
| **Middle East (UAE/Gulf)** | Small, within EMEA | Dubai presence | **Medium** | Regional conflict spillover; sanctions-screening of clients |
| **Japan** | Part of APAC 11% | Tokyo | **Low** | Mature, stable; yen FX translation |
| **Hong Kong / China** | Small, within APAC 11% | HK, mainland China offices | **Medium** | US-China tech/data tensions, cross-border data rules, client de-risking |
| **India** | Low direct revenue; **labor** | Large delivery center | **Medium** | 81% of employees outside US, "including India and the Philippines" — key-person/geo-concentration in one country |
| **Philippines** | Negligible revenue; **labor** | Large delivery center | **Medium** | Typhoon/natural-catastrophe, power, same concentration theme |
| **Singapore / Australia** | Part of APAC 11% | Regional hubs | **Low** | — |
| **Russia** | ~Nil | Exited/curtailed | **Low** | Residual sanctions & reputational tail; conflict-escalation language retained in 10-K |

**Structural read:** this is a *developed-market, dollar-earning* revenue base with *emerging-market cost base*. That combination produces FX translation risk and a labor-concentration risk (India/Philippines) rather than EM sovereign/currency-repatriation risk. Only ~11% of revenue sits in APAC, so a Taiwan/China shock is a sentiment event, not an earnings event.

---

### 2. Top 3 Geopolitical Risks

**① CUSIP antitrust litigation overhang (legal, not geopolitical — but the #1 risk overall)**
- **Probability of adverse outcome: 30–40%** | **Impact: Medium** (est. low-hundreds-of-millions if class-wide; FactSet states unresolved matters are not expected to be material)
- *Dinosaur Financial Group LLC, Hildene Capital Management, Swiss Life et al. v. S&P Global Inc., American Bankers Association, and FactSet Research Systems Inc.*, No. 1:22-cv-01860-KPF (S.D.N.Y., Judge Katherine Polk Failla), filed 4-Mar-2022; consolidated amended complaint and subsequent amended complaints allege monopolization/boycott in CUSIP identifier licensing.
- Critically, this attacks **the asset FactSet bought**: CUSIP Global Services, acquired for **$1,925,000,000 in cash** from the ABA (S&P as seller), which sits at the center of FactSet's reference-data franchise and its leverage profile.
- FY2026 10-K **reworded this risk factor 88%**, now specifying filing date, court and defendants and adding "possible future regulatory inquiries" — a signal of increased management attention, not resolution.
- A class-action settlement process appears to be running in the parallel CUSIP matter (No. 1:22-cv-10292-VEC, S.D.N.Y.; settlement-administration declaration filed 16-Oct-2026). **Gap:** I could not confirm settlement size, approval status, or FactSet's share of any payment.

**② EU digital-regulation stack (DORA, AI Act, MiFIR market-data reform)**
- **Probability: High (near-certain cost/complexity)** | **Impact: Low–Medium**
- FactSet is a critical ICT third-party provider to EU banks and asset managers under **DORA** — contractual, audit, incident-reporting and exit-plan obligations flow through to it, and its clients are pushing "additional contractual protections that may create additional liabilities" (10-K risk factor #14).
- EU **AI Act** fines reach €35M or 7% of global turnover; the FY2026 10-K newly added **two AI governance risk factors** (internal AI use governance; client-built AI alternatives) and reworded the AI-compliance factor — the fastest-growing risk cluster in the filing.
- MiFIR/market-data access reform and the EU's market-data pricing scrutiny (see Souty, *Le Diplomate*, 15-Nov-2026, on Art. 102 TFEU/DMA applied to market data) create a **European antitrust/pricing narrative that parallels the US CUSIP theory** — the main path by which the CUSIP problem becomes a global one.

**③ US–China / cross-border data and client de-risking in APAC**
- **Probability: Medium** | **Impact: Low**
- APAC is 11% of revenue with China/HK a small slice; the exposure is to *client* retrenchment (Western banks shrinking China desks reduces seat counts) and to cross-border data-transfer restrictions on content redistribution, rather than to direct regulatory action against FactSet.
- Escalation tail: export-control or data-localization measures that impair FactSet's ability to serve a globally integrated workflow.

*Runners-up:* Russia/Ukraine and Middle East escalation (explicitly retained in the FY2026 annual report's forward-looking language — "current conflicts in Ukraine and Russia and in the Middle East expand in a way that impacts our business"); international tax reform / global minimum tax (new FY2026 risk factor, relevant given 81% non-US headcount and transfer-pricing exposure).

---

### 3. Legal & Regulatory Highlights

- **No disclosed DOJ/SEC/FTC investigation** into FactSet itself. The litigation risk factor was reworded to *anticipate* "possible future regulatory inquiries" — forward-looking, not a current disclosed probe.
- **IP risk:** standard infringement risk factor retained (third-party claims that FactSet infringes, or that others infringe FactSet). Elevated sector-wide by AI training-data copyright litigation; **no FactSet-specific AI copyright suit identified** in my searches.
- **Internal controls:** the **FY2025 10-K disclosed a material weakness in IT controls** affecting revenue, receivables and deferred revenue processes. The related FY2026 risk factor was reworded (33%) but not dropped — worth confirming remediation language in the FY2026 filing before relying on clean-controls assumptions.
- **Client contract liability creep:** new/explicit risk that clients demand additional contractual protections (indemnities, SLAs, data-liability caps) — a slow-burn margin and tail-risk item typical of DORA-era vendor contracts.
- **Tax:** FY2026 added a new tax risk factor covering audits, geographic earnings mix and international minimum-tax rules.
- **Sanctions/AML:** FactSet is a data and software provider, not a broker-dealer or money-transmitter; sanctions exposure is **indirect** (client screening, content on sanctioned issuers, Russia residual). No OFAC enforcement action identified. **No FCPA/AML red flags surfaced.**

---

### 4. Compliance Red Flags

| Flag | Severity | Comment |
|---|---|---|
| CUSIP antitrust — single-asset concentration of legal risk | 🟡 Moderate | Largest identifiable contingent liability; tied to a $1.925B acquisition |
| EU AI Act / DORA third-party obligations | 🟡 Moderate | Rising compliance cost; client contracts shifting liability to FactSet |
| Prior material weakness in IT controls (FY2025) | 🟡 Watch | Confirm remediation in FY2026 10-K |
| Data privacy (GDPR + evolving global regimes) | 🟢 Low | Standard for sector; no known enforcement action |
| Sanctions / FCPA / AML | 🟢 Low | No findings; indirect exposure only |
| Single cloud provider concentration | 🟡 Operational | New FY2026 risk factor; concentration in "one provider for most cloud computing" — resilience/regulatory-continuity risk under DORA |

---

### 5. Overall Geopolitical / Legal Risk Rating

# **LOW–MEDIUM**

**Composition:**
- **Geopolitical risk: LOW.** ~89% of revenue in the US, UK, EU, Japan and other developed markets. No meaningful Russia exposure, no material China revenue, no nationalization/currency-control exposure, no sanctions designation risk.
- **Legal/regulatory risk: MEDIUM.** Almost entirely one matter — the CUSIP antitrust litigation — plus a broadening EU regulatory-compliance load (DORA, AI Act, MiFIR) and the residual internal-controls question.
- **Key mitigants:** diversified developed-market client base; recurring subscription revenue; management's stated view that unresolved legal matters are not material; no active government investigation.
- **Key swing factor to monitor:** any ruling on class certification, summary judgment, or a disclosed settlement figure in *Dinosaur* / the related S.D.N.Y. CUSIP actions. A class-wide damages theory reaching non-CUSIP-licensee users would move this rating to **High** and would also re-open the 2022 CGS acquisition thesis.

---

**Evidence gaps (honest disclosure):** (i) SEC EDGAR blocked direct retrieval, so Item 3 *Legal Proceedings* and full Item 1A were not read verbatim; (ii) no confirmed dollar amount or approval status for the apparent CUSIP class settlement; (iii) no country-level (vs. segment-level) revenue breakdown was obtainable — US is inferred at ~62–65% of total; (iv) no peer-relative legal-reserve benchmarking performed.
