# Nonfin Risk Analyst

- Symbol: SAIL
- Elapsed: 180.2s

---
## Non-Financial Risk Assessment — SailPoint, Inc. (NASDAQ: SAIL)

**Company snapshot:** Enterprise identity security (SaaS Identity Security Cloud; on-prem IdentityIQ). Re-IPO'd Feb 13, 2025 after Thoma Bravo's $6.9B take-private (2022). Market cap ~$13.5B, ~3,229 FTE, beta 2.08. Stock at record highs (~$23.57–25) ahead of Q3 FY27 results on **Dec 8, 2026**. FY26 (ended 1/31/26): ARR $1.125B, +28% YoY.

---

### 1. Governance Quality Rating: **WEAK**

| Factor | Evidence |
|---|---|
| Controlled company | Qualifies as a "controlled company" under Nasdaq rules (per 8-K filed 2/19/2025 and S-1/A). **Exempt from majority-independent board and independent compensation/nominating committee requirements.** |
| PE designation rights | Thoma Bravo holds contractual **board designation rights** and exercised them twice in ~8 months: Nabil Hamade seated Oct 31, 2025 (replacing departing Chair **Kristin Weston**); **Collin Gallagher** designated to succeed Hamade effective June 12, 2026. Neither designee was assigned to **any committee**. Two sponsor seats rotating through non-committee roles in under a year signals director slots used for ownership representation, not oversight. |
| Concentration of power | Founder-era CEO **Mark McClain** has led since the pre-LBO era and retains ~7.87M shares (~$185M at current prices) — real alignment, but coupled with sponsor control there is no independent counterweight. |
| Pending governance allegations | **Halper Sadeh LLC (Nov 23, 2026)** publicly investigating whether "certain officers and directors… breached their fiduciary duties… in connection with potential self-dealing." No filed derivative complaint or specifics confirmed (firm's site unreachable). Directionally consistent with the sponsor-control/related-party structure. |
| Litigation posture | **Three securities-fraud investigations** (Pomerantz, Levi & Korsinsky, Johnson Fistel) commenced June 2026, probing whether guidance issued before the Mar 18, 2026 FY27 outlook cut was materially misleading on "growth trajectory." Trigger: FY27 guidance below consensus, implying deceleration. |

**Assessment:** Structural minority-shareholder vulnerability plus live fiduciary-duty and disclosure allegations. Governance is the weakest link in this name.

### 2. Regulatory Risk Summary: **MODERATE–HIGH**

- **SEC enforcement / DOJ:** No formal enforcement actions or fines found in EDGAR full-text search. Clean on that dimension.
- **Private securities litigation risk (elevated):** Multiple plaintiff firms soliciting lead plaintiffs over the March 2026 guidance reset. Note the aggravating fact pattern — FY26 ARR growth of 28% was strong, yet FY27 guidance disappointed, and independent commentary argues AI-native products are **replacing rather than adding to** growth (2029 plan of $2.1B ARR incl. $800M from AI requires meaningful reacceleration). A wide guidance-vs-outcome gap invites a §10(b) complaint.
- **Product/regulatory exposure:** Sells into regulated verticals (financial services → DORA; EU → NIS2, GDPR; US public sector → FedRAMP). Identity data is among the most sensitive employee PII categories processed in the cloud — GDPR/CCPA processor obligations.
- **Tailwind:** NSA's push toward NIST post-quantum cryptography and looming AI-agent governance baselines (SailPoint itself is lobbying for a "mandatory US legal governance standard for AI agents") create demand but also future compliance cost.

### 3. Insider Activity Analysis: **HEAVILY NET SELLING — $0 buys**

Form 4 activity, Oct 6 – Dec 4, 2026 (per SEC Form 4 data):

| Insider | Role | Total Sold | Approx. Value |
|---|---|---|---|
| Matt Mills | President | 360,944 sh | **$7.90M** |
| Mark McClain | CEO & Director | 219,249 sh | **$4.39M** |
| Brian Carolan | CFO | 141,361 sh | **$3.12M** |
| James M. Hagan | Director | 16,820 sh | $0.40M |
| Mitra Rezvan | Chief Accounting Officer | 14,834 sh | $0.32M |
| **Total** | | | **~$16.1M** |

- **Zero open-market purchases** in the window; a further ~14 Form 4s filed April–August 2026 (largely vesting/withholding-type activity).
- **Selling into strength:** Oct 6–7 sales cleared at $19.71–21.03; Dec 3 sales at **$24.92–27.00**, i.e. at/near all-time highs — and **three trading days before the Dec 8 earnings print**.
- **Mitigants:** Director Hagan's Dec 3 sale was explicitly under a **Rule 10b5-1 plan** (others likely scheduled too, though not confirmed for the C-suite); and executives retain large unsold positions (CEO ~7.87M shares). This is liquidity-taking by a post-IPO management team, not wholesale exit.
- **Signal:** Breadth (CEO + President + CFO + CAO + a director all selling) with no offsetting conviction buying is a soft negative on near-term management confidence, particularly into an event date.

### 4. Top Operational Risks

- **Product-security credibility (highest-severity operational issue).** On **Apr 20, 2026** SailPoint detected unauthorized access to a subset of its **GitHub repositories**, entered via a vulnerability in a **third-party application** (8-K/10-Q disclosure; third-party IR firm engaged; no customer production/staging data affected). Separately, IdentityIQ has a 2026 cluster of vulnerabilities — **CVE-2026-85253 (unauthenticated authorization bypass + path traversal, affecting all versions)**, CVE-2026-5712 (incorrect authorization) and CVE-2026-12341 (OAuth token validation auth bypass). Recurring auth-bypass flaws in an *identity governance* product are existential to the value proposition; I could **not** confirm whether CVE-2026-85253 was added to CISA's KEV catalog (unverified).
- **Sponsor/leverage overhang and competitive squeeze.** Thoma Bravo control implies eventual exit/Secondary monetization; the 2022 LBO leaves a leveraged capital structure that constrains R&D and M&A flexibility. Meanwhile **Microsoft (Entra ID Governance)** bundling and Okta/Saviynt/CyberArk compete aggressively against a 25%-ARR-growth SaaS — bundling pressure on pricing is the single biggest threat to the 2029 plan.
- **Key-person and go-to-market dependency.** Founder-era CEO McClain is the public face of both strategy (AI-agent identity) and the 2029 target; simultaneous CEO/President/CFO turnover risk would be material given the pending litigation narrative. Board churn (chair resigned Oct 2025; two sponsor designees in eight months, neither on a committee) weakens continuity of oversight.

### 5. Reputational Risk Assessment: **MODERATE (contained, but fragile)**

**Positive:** Named a **Leader in IDC MarketScape 2026** for Augmented Identity Security; record stock high; strong institutional accumulation (First Trust +613% in Q3); high-volume positive product cadence (AWS re:Invent AI-agent integrations, Navigate 2026 launch). Brand perception among customers and analysts remains strong.

**Negative:** (a) The **April 2026 GitHub compromise** is reputationally asymmetric for an identity-security vendor — a supply-chain intrusion into the company that sells access governance; (b) the **IdentityIQ CVE pattern**; (c) the noise cluster of **plaintiff-firm alerts** (securities fraud + self-dealing), which will keep a governance discount in the multiple; (d) sponsor-controlled status fuels retail/perception risk around self-dealing. No evidence of customer backlash, churn events, or ESG controversies.

### 6. Overall Non-Financial Risk Rating: **HIGH**

Driven by governance (controlled company, sponsor designation rights, active fiduciary-duty and disclosure allegations), not by operational failure. Nothing here is presently *critical* — no enforcement action, no confirmed customer-data breach, no going-concern issue — but three independent risk vectors (governance structure, securities-litigation exposure, product-security incidents) are simultaneously live and mutually reinforcing. Beta of 2.08 amplifies the market impact of any single adverse headline.

### 7. Red Flags Requiring Escalation

1. **Halper Sadeh "self-dealing" investigation (Nov 23, 2026)** — unresolved, unspecified; if it matures into a derivative suit naming Thoma Bravo related-party transactions, this escalates governance to **Critical**. *Action: obtain the DEF 14A related-party-transactions section and any 8-K describing sponsor agreements (monitoring/TRA fees).*
2. **Triple securities-fraud investigation cluster (June 2026)** tied to the March 2026 FY27 guidance reset — watch for a formal consolidated class action and any insider sales executed before that guidance cut (the Oct/Dec sales post-date it, which is mitigating).
3. **Breadth of C-suite selling into all-time highs, 3 days before earnings** — ~$16.1M, zero buys. Confirm 10b5-1 adoption dates for McClain, Mills and Carolan.
4. **GitHub repository compromise via third-party application (Apr 2026) + repeated IdentityIQ auth-bypass CVEs** — a second incident, or KEV/active-exploitation confirmation on CVE-2026-85253, would be a brand-level event for an identity security vendor.
5. **Board oversight capacity** — two Thoma Bravo designees seated on **no committees** in eight months, following the chair's resignation. Escalate if audit committee composition/independence is further diluted.

**Gaps in this assessment (honest disclosure):** SEC 10-K, 10-Q and DEF 14A full text were **not retrievable** (EDGAR and IR-site 403/timeout errors) — risk-factor language, related-party transactions, exact Thoma Bravo post-IPO ownership percentage, and equity-compensation design are therefore inferred from secondary sources and filing metadata rather than primary text. Customer concentration and net revenue retention were not obtained. Halper Sadeh's specific allegations are unknown. Peer-relative governance benchmarking not performed. **Recommend a primary-source proxy/10-K review before finalizing the governance rating.**
