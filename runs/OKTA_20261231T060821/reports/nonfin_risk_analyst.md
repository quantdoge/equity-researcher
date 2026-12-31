# Nonfin Risk Analyst

- Symbol: OKTA
- Elapsed: 48.6s

---
## OKTA, Inc. (NASDAQ: OKTA) — Non-Financial Risk Assessment
**As of:** late December 2026 | Price $254.05 | Market cap ~$42.5B | Sector: Technology / Software–Infrastructure (Identity & Access Management)

---

### 1. Governance Quality Rating: **ADEQUATE (with material churn caveats)**

**Positives:**
- **Board independence is strong:** 6 of 8 directors independent (75%). Only CEO Todd McKinnon and co-founder Frederic Kerrest are non-independent. Okta maintains **both** an independent board chair and a separate lead independent director — the CEO does **not** hold the chair. No CEO/chair duality.
- **Shareholder alignment:** FY2026 say-on-pay passed with **94.6% support**; equity plan changes and the full board slate were approved at the June 18, 2026 AGM — no activist campaign or withhold-vote revolt on record.
- **Pay design is performance-weighted:** CEO long-term incentive is 60% PSUs / 40% time-based (50/50 for other NEOs), which is a genuinely shareholder-aligned structure rather than option-recycling.

**Red flags:**
- **Board has been substantially rebuilt in 12 months.** Size went from 11 (after Rob Bernshteyn and Paul Sagan joined Dec 19, 2025) → **7** by the May 7, 2026 proxy/AGM → **8** (Padmanabhan Srinivasan added Dec 17, 2026). Departures in 2026 include **Michael Stankey (Mar 5)**, **Jeff Epstein**, and **Emilie Choi (Sept 14)**; Helen Riley was added in September. That is roughly a board overhaul in one year — loss of institutional memory at exactly the moment oversight intensity is highest.
- **Litigated oversight track record.** Okta settled **stockholder derivative actions in August 2025 that expressly imposed corporate governance reforms** — a court-sanctioned finding that board-level oversight needed fixing. This follows a **$60M securities class settlement** (Auth0 integration disclosure) finalized in 2024 and an earlier breach-related securities case (final judgment Nov 2024).
- **Classified (staggered) board** limits shareholders' ability to refresh directors quickly — an aggravating structure given the turnover above.
- **Senior management churn:** Chief Legal Officer **Larissa Schwartz departed July 31, 2026**; Chief Revenue Officer **Steve Rowland exited following a reported disagreement with the CEO** over sales strategy (The Information). Simultaneous GC and CRO turnover inside 12 months is a control-environment and key-person concern.
- **Key-person concentration:** founder-CEO McKinnon (since 2009) is the strategic and public face; co-founder Kerrest sits on the board. Succession depth is unproven.

---

### 2. Regulatory & Legal Risk Summary

| Item | Status | Assessment |
|---|---|---|
| Derivative suits (breach-related oversight) | **Settled Aug 2025**, governance reforms imposed | Resolved, but oversight finding stands |
| Securities class action (Auth0 integration) | **$60M settlement** finalized 2024 | Resolved |
| Earlier securities class action (2022 LAPSUS$) | Settled; final judgment ~Nov 2024 | Resolved |
| **SEC enforcement — insider trading, ex-employees** | **Settled Sept 15, 2026** — Neller & Alexander, ~$934K combined | See §7 |
| SEC/DOJ investigation of Okta itself | **None identified** | See data gaps |
| Antitrust / FTC / privacy (GDPR, CCPA) | No Okta-specific action identified | Low current salience |
| Cybersecurity disclosure (Reg S-K Item 1.05) | Applies to any material Okta system incident | Ongoing obligation |

**Pattern to note:** Okta's legal exposure is not commercial litigation — it is *recurring securities and oversight litigation stemming from security incidents*. Each new incident resets the class-action and reputational clock. **My usual EDGAR full-text enforcement search returned "unavailable" in this environment**, so absence of an open SEC/DOJ file is an information gap, not a confirmed clean bill of health.

---

### 3. Insider Activity Analysis — **Heavy net selling, zero open-market buying**

- **CEO Todd McKinnon:** ~**$21.5M sold across 4 Form 4 filings** between Dec 2025 and Dec 2026, including **48,822 shares for $9.45M on Sept 22, 2026** and **10,338 shares for $2.30M on Dec 22, 2026**. Sales executed under **Rule 10b5-1 plans** (reduces — but does not eliminate — the signal).
- **Broader pattern:** 13+ Form 4 filings clustered between Dec 14–23, 2026 (McKinnon, CFO Brett Tighe, CRO-adjacent executives, and multiple directors). The clustering is consistent with a scheduled open window plus vest-and-sell mechanics, not panic selling.
- **Buys:** **No open-market insider purchases identified in the trailing 12 months.**
- **Interpretation:** Net **strongly negative**. Diversification selling by a founder-CEO into a stock up ~180% YTD is rational and largely pre-scheduled, but the complete absence of any insider buy — at a company whose entire bull case rests on management's visibility into demand — removes a corroborating signal. **Not a fraud red flag; a confidence red flag.** Watch for any 10b5-1 plan adoption or modification shortly before a quarter-close disclosure event.

---

### 4. Top Operational Risks

1. **Okta is a single point of failure for ~20,000 customers, and attackers target it *because* of that.** The January 2026 **ShinyHunters vishing campaign** harvested Okta SSO credentials via voice phishing, with leaked data from **Crunchbase, Betterment and SoundCloud** (20M+, 2M, and 30M+ records respectively); ShinyHunters claimed "a lot more" Okta-linked victims and Okta **declined to comment**. The affiliated cluster **O-UNC-053 rebranded its leak site to "INCEPTION" in November 2026**, indicating a persistent, industrialized campaign against Okta's installed base. Even where Okta's own platform is not breached, Okta is the named vector — and customers increasingly treat MFA-bypass via helpdesk/vishing as an *Okta* problem.
2. **Repeat compromise of Okta-operated systems.** LAPSUS$ (March 2022, ~2.5% of customers) and the **support case-management breach (Sept 28–Oct 17, 2023; 134 customers initially disclosed, later all support-system users)**. A three-plus-year cadence of materially disclosed incidents at a security vendor is the core operational weakness. Root-cause reporting has been criticized (Okta itself disclosed a **gap in logs** covering the final hours of attacker access in 2023).
3. **Threat-surface expansion into AI agents and Auth0.** Okta Threat Intelligence is tracking **agentic attack tooling driving large-scale reconnaissance and fraudulent registrations across hundreds of Auth0 tenants**. Okta is simultaneously marketing AI-agent identity governance — meaning the product roadmap is expanding the attack surface faster than the security model has been proven. Add execution risk from the CRO and CLO departures. *(Note: I could not retrieve the 10-K or 10-Q text through the filings tool — "No 10-K/10-Q found" — so supplier/infrastructure concentration and contractual risk-factor language are unverified.)*

---

### 5. Reputational Risk Assessment — **Elevated, structurally asymmetric**

- Okta's brand equity *is* customer trust, and the name now appears in breach headlines as the entry point even when Okta is not the compromised party. The Feb 2026 "134 clients impacted" analysis resurfaced alongside the January ShinyHunters leaks, refreshing the 2023 narrative.
- **The reputational risk is one-directional:** Okta's stock has *rallied* on peers' breaches (Google Gemini intrusion, state-level cyber emergencies drove OKTA to a four-year high). Demand benefits from fear; brand does not survive being the punchline. Each incident is a pure downside event.
- Governance controversies (derivative settlement and reforms, executive exits) keep Okta in the governance-risk coverage universe of plaintiff firms — **Robbins LLP and others maintain active "investigation" landing pages on Okta**, which is a reliable precursor to event-driven securities filings.
- Consumer/social backlash risk is low (B2B enterprise base); **enterprise procurement and renewal risk is the real channel**, where CISOs now formally evaluate breach history.

---

### 6. Overall Non-Financial Risk Rating: **MODERATE** (cyber-operational sub-risk: **HIGH**)

Composition: Governance **Adequate** · Regulatory/Legal **Moderate** · Operational/Cyber **High** · Reputational **Elevated**.

Balancing factors that keep this out of "High": independent board leadership, 94.6% say-on-pay, performance-weighted comp, no identified open regulatory action against the company, all material litigation settled, and an improving commercial position (11% revenue growth, RPO acceleration) that suggests customers are not yet voting with their wallets.

---

### 7. Red Flags Requiring Escalation

1. **SEC insider-trading settlement against two former Okta sales managers (Sept 15, 2026).** Neller and Alexander bought **put options on Aug 30, 2022**, ahead of a **34% stock decline** — combined ~$934K in disgorgement and penalties. This is the **second episode** of Okta personnel trading on non-public security-incident information. It implies persistently weak information barriers and incident-related access controls around sensitive breach knowledge. Escalate to the compliance/forensic team: **does the same vulnerability exist today ahead of the next incident?**
2. **Board and C-suite turnover simultaneous with post-settlement governance reforms** — 3+ director exits, a GC exit, and a CRO exit within 12 months. Escalate as an oversight-capacity question.
3. **Persistent targeting of Okta's installed base (INCEPTION / O-UNC-053) with no public Okta disclosure of impact or remediation.** Okta's refusal to characterize the January 2026 campaign is a disclosure-quality flag under both Reg S-K Item 1.05 and reputational-management standards.
4. **Net insider selling of ~$21.5M by the CEO with zero offsetting purchases** into a 180% rally, on decelerating ~10–11% growth guidance. Escalate for monitoring of plan modifications.

---

### Data Gaps (disclosed for transparency)
- `fetch_filing_text` returned **"No 10-K found"** and **"No 10-Q found"** for OKTA — risk-factor language, legal-proceedings footnotes, and supplier concentration could not be read from primary filings.
- EDGAR full-text **enforcement search was unavailable** — open SEC/DOJ matters cannot be ruled out.
- Board committee assignments (audit/comp membership by name) could not be resolved from the governance page markup; chair-vs-lead-independent-director role mapping is inferred from Okta's own governance legend and should be confirmed against the filed proxy.
- No whistleblower, cybersecurity-incident-log, or internal-control (ICFR) adverse-opinion data retrieved.
