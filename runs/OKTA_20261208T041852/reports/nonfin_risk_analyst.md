# Nonfin Risk Analyst

- Symbol: OKTA
- Elapsed: 82.9s

---
## OKTA — Non-Financial Risk Assessment
*As of December 2026 | Price $208.74 | Market cap ~$34.9B | Fiscal Q3 FY27 reported Dec 1, 2026*

---

### 1. Governance Quality Rating: **ADEQUATE (with specific flags)**

**Positives**
- **Strong shareholder support:** FY2026 say-on-pay received **94.6% approval**; all proposals (director elections, auditor ratification, equity plan amendment) passed at the June 18, 2026 AGM — no activist or proxy-contest pressure.
- **Board refresh and expertise:** 14 directors, ~12 independent. Recent additions are high-caliber: **Helen Riley** (sitting finance/ops chief at Alphabet's X, audit-chair experience) appointed 2026, **Rob Bernshteyn** (ex-CEO/Chair of Coupa) chairs the Audit Committee, **Anthony Bates** (Genesys CEO) and **Emilie Choi** (Coinbase President/COO) add operating depth. **A dedicated Cybersecurity Risk Committee was created effective Dec 19, 2025** — a meaningful, appropriate response to Okta's risk profile.
- **Orderly CLO transition:** Larissa Schwartz stepped down July 31, 2026 but remains a senior advisor through Jan 31, 2027; replaced by **Scott Morgan** (ex-Splunk, Autodesk) — a planned, well-telegraphed succession, not an abrupt exit.

**Flags**
- **CEO/Chairman duality:** Co-founder **Todd McKinnon has been Chair *and* CEO since February 2017** — no independent chair, no lead-independent-director disclosure surfaced. For a company whose product *is* trust and whose history includes two breaches and securities litigation, this concentrates accountability in the person most exposed to those failures.
- **Founder concentration:** **Frederic Kerrest** (co-founder, Vice Chair) now runs **Windproof Partners**, an enterprise-software growth investor (founded May 2025), while remaining on the board — potential attention/conflict questions, though not a related-party transaction red flag.
- **Oversight churn:** **Jeff Epstein resigned as a director March 19, 2026** (a senior, financially-credentialed independent voice), alongside the CLO exit and second CLO transition since 2023. Three senior oversight changes in ~18 months is notable.
- **MNPI controls failed in the past:** On **Sept 15, 2026 the SEC settled insider-trading charges against two former Okta employees** (Andrew Neller, Jack Alexander) who traded put options ahead of the **Aug 31, 2022 guidance cut** — MNPI obtained at a *company-wide meeting* (Aug 4, 2022) disclosing a deteriorating outlook, sales-turnover and Auth0 integration problems. Penalties: ~$99K/$230K disgorgement plus penalties up to $329K. No action against the company, but it evidences a historical gap in how market-sensitive information was handled at all-hands level.

---

### 2. Regulatory Risk Summary — **Moderate, trending favorable**

| Item | Status |
|---|---|
| SEC/DOJ enforcement vs. **Okta the company** | **None found** (EDGAR full-text search returned no actions) |
| SEC insider-trading action vs. former employees | **Resolved** Sept 15, 2026, settled, no admission; no company sanction |
| Securities class action (**In re Okta**, 2022 disclosures/Auth0 integration) | **Resolved — $60M settlement** (final 2024) |
| Stockholder derivative litigation (breach oversight) | **Settled June 26, 2025**, with governance reforms |
| Consumer/support-user data-breach class action | **None as of Dec 2026** (no settlement fund or administrator exists) |
| Legacy breach-related regulator alerts | FINRA cyber alert (Nov 2023) on the support-system compromise — advisory, not enforcement |

**Forward regulatory exposure:** as identity infrastructure for financial services and government (FedRAMP/public sector), Okta sits inside **DORA, NIS2, GDPR/CCPA and SEC cyber-disclosure** obligations; its customers' regulators effectively audit Okta by proxy. The NSA's post-quantum push (CNSA 2.0) is a compliance-driven tailwind but also a forced R&D spend. **No pending approvals (FDA/FCC/EU merger review) identified.**

---

### 3. Insider Activity Analysis — **Heavily net selling (bearish signal)**

**Trailing 12 months to Dec 7, 2026:**
- **Open-market sales: $58.1M across 26 filings by 7 insiders — 100% under Rule 10b5-1 plans**
- **Open-market purchases: $267.4K — a single buy by director David Schellhase (April 16, 2026 @ $72.04)**
- **Sell:buy ratio ≈ 217:1**

| Insider | Net activity |
|---|---|
| Todd McKinnon (CEO/Chair) | **$21.5M sold** (4 filings); last sale 48,822 sh @ $193.48 on Sept 22, 2026; **only ~7,912 shares held directly after** |
| Brett Tighe (CFO) | **$21.4M sold**; 80,000 sh @ $160.97 on Sept 2, 2026 ($12.9M single trade) |
| Larissa Schwartz (CLO) | $5.2M sold (8 filings — heavy cadence into her departure) |
| Eric Kelleher (Pres/COO) | $4.6M sold |
| Shibu Ninan (CAO) | $3.3M sold; **last sale Oct 7, 2026 @ $217.80 — near the 52-week high** |
| Jon Addison (CRO) | $1.8M sold |
| Shellye Archambeau (Director) | $212.5K sold |

**Read-through:** All sales are pre-arranged and cluster around RSU vesting, so they are not per se informed trading. But the *direction and consistency* matter: **zero executive open-market buying while the stock ran from ~$63 to ~$232**, sales continuing into strength (CAO selling at $217.80 in October), and the founder-CEO's direct holding reduced to a token level. Selling into a 146% YTD rally is rational diversification; it is also the opposite of the insider-conviction signal a bull case would want. Note also **American Century cut its position 39.6%** in the latest quarter.

---

### 4. Top Operational Risks

1. **Okta is a systemic single point of failure — and has already been breached twice.** The **March 2022 Lapsus$ compromise** (via third-party support contractor Sitel) and the **Oct 2023 support case-management breach** (attacker access Sept 28–Oct 17, 2023; all customer-support-system users' names/emails exposed; HAR files usable for impersonation) established a pattern of **third-party/sub-processor-mediated compromise**. Root cause in both cases was support/vendor workflow, not core auth. **No material cybersecurity incident disclosed in 2026**, and Okta now publishes threat research on AI-agent attacks (one case study: 57,000 records exfiltrated in 42 minutes), but the architectural exposure — privileged support tooling, HAR files, contractor access — is structural, and repeat failure would be reputationally existential rather than merely costly.
2. **Key-person and leadership-bench dependency.** McKinnon is co-founder, Chair and CEO 17 years in, and is the public face of the AI-agent identity narrative. Simultaneously the CLO seat turned over, the audit chair resigned, and the CRO role has a history of instability (Steve Rowland out in 2023, Jon Addison in). Bench depth below CEO is thinner than at peers of comparable scale.
3. **Integration and execution risk from an aggressive M&A/AI pivot.** The Auth0 acquisition's integration problems were central to the 2022 guidance cut that spawned both the $60M class action and the SEC insider case. Okta continues bolt-on M&A — **Axiom Security (2025), Permiso Security (2026)** — into a rapidly re-architecting product set (agentic identity), while simultaneously **raising sales and R&D spend** (Q4 FY27 EPS guide $0.97–$0.99 vs. $1.03 consensus triggered an 8.6% after-hours drop). Higher spend + integration + new-product mix is a classic margin-disappointment setup.

---

### 5. Reputational Risk Assessment — **Moderate, improving but with asymmetric downside**

- **Recovery is real:** FY27 Q3 revenue +12% to $834M, adjusted EPS $1.04 vs. $0.93 consensus, **RPO >$5B (+17%)**, two largest deals in company history, customers >$1M ARR +20%, Gartner Peer Insights 4.6/5 (262 reviews). Press tone in late 2026 is favorable ("winning the agentic AI security race," analyst upgrades, 52-week high).
- **But trust is the inventory.** Okta's brand took a multi-year hit from 2022–2023, with named customers publicly disclosing downstream compromise. Any new incident would be the **third strike**, and reputational damage in identity is non-linear — churn in a "who can log in" vendor is slow then sudden.
- **Secondary reputational vectors:** perception of commoditization at the hands of **Microsoft Entra** and **CrowdStrike** entering identity; pricing/reliability complaints in peer reviews; and the optics of executives monetizing a 146% rally while the CEO publicly tells the industry "everyone has to upgrade."
- **ESG:** the "S" and "G" here are essentially cyber hygiene and board oversight. No environmental or labor controversy identified. No controversy scores available from the tools used.

---

### 6. Overall Non-Financial Risk Rating: **MODERATE (upper end of the band)**

**Justification:** No live regulatory enforcement, no material 2026 security incident, no consumer breach litigation, settled legacy litigation, strong shareholder support (94.6% say-on-pay), a purpose-built Cybersecurity Risk Committee, and an orderly CLO succession. Offsetting: combined Chair/CEO at a trust-dependent company, board and legal-department churn, a documented historical MNPI leak that produced an SEC case, and $58M of insider sales against a single $267K director buy. This is a company that is **one incident away from High/Critical**, and whose governance structure concentrates rather than distributes that exposure.

---

### 7. Red Flags Requiring Escalation

1. **SEC insider-trading settlement (Sept 15, 2026)** confirming MNPI leaked from a company-wide meeting ahead of the Aug 2022 guidance cut — request disclosure of the remediation to information-handling controls and whether any current officer was involved (none named).
2. **CEO/Chairman duality plus founder-CEO's direct holdings reduced to ~7,912 shares** after a $21.5M sale — alignment signal worth pressing management on at the next NDR.
3. **$58.1M insider selling vs. $0.27M buying (217:1)** with sales continuing at $217.80 in October 2026, plus a 39.6% institutional position cut by American Century — monitor Form 4 velocity for any non-10b5-1 or accelerated-plan activity.
4. **Cluster of senior oversight exits in 2026:** Audit-committee director Jeff Epstein (March), CLO Schwartz (July), second CLO transition since 2023 — verify no disagreement was disclosed (none was reported), but the pattern warrants a governance deep-dive.
5. **Q4 FY27 EPS guide below consensus alongside planned spend increases** — if margin guidance is cut again, expect renewed scrutiny of SBC/comp structure and the credibility of guidance (a live issue given the 2022 history).

---

**Data gaps (honest limitations):** The 10-K risk-factor section and DEF 14A could not be retrieved — `fetch_filing_text` returned "No 10-K found for OKTA" and the proxy PDF was returned as unparsed binary, and SEC archive/index pages returned 403. Board independence percentages, exact CEO pay mix ($36.8M total 2026 per third-party proxy summary, unverified against the primary document), and any 2026 cybersecurity 8-K details are therefore sourced from secondary aggregators and should be verified against the FY2026 10-K and 2026 proxy before publication. No material cybersecurity incident disclosure for 2026 was located, but absence of evidence in the sources searched is not proof of absence.
