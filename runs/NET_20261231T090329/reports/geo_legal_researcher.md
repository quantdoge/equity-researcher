# Geo Legal Researcher

- Symbol: NET
- Elapsed: 145.4s

---
# Geopolitical & Legal Risk Assessment — Cloudflare, Inc. (NYSE: NET)

**Prepared:** early January 2027 | **Market cap:** ~$135.5bn | **Sector:** Technology / Software – Infrastructure | **HQ:** San Francisco, US (CIK 0001477333)

*Methodology note: `fetch_filing_text` returned "No 10-K/10-Q found" for NET and sec.gov direct fetches 403'd, so filing-level geography was sourced via the FY2025 10-K revenue disaggregation as mirrored by Bullfincher, cross-checked against Cloudflare press releases. Litigation items are sourced from law-firm/public-court reporting rather than primary dockets — confidence flagged where relevant.*

---

## 1. Geographic Risk Map

Revenue attributed by customer location (FY2025 total revenue $2,167.9M, per FY2025 10-K disaggregation):

| Region / Country | FY2025 Rev ($M) | % of Rev | FY2023 % → FY2025 % | Risk Level |
|---|---|---|---|---|
| **United States** | $1,072.9 | 49.5% | 52.3% → 49.5% | **Low–Medium** (policy/export-control origin, litigation venue) |
| **EMEA** (incl. EU, UK) | $598.6 | 27.6% | 27.5% → 27.6% | **Medium–High** (blocking orders, sovereignty, DSA/GDPR) |
| **Asia-Pacific** | $329.8 | 15.2% | 13.0% → 15.2% | **Medium** (copyright liability, China structural separation) |
| **Other regions** (Canada, LatAm) | $166.6 | 7.7% | 7.2% → 7.7% | **Low–Medium** |
| **Mainland China** | Not separately disclosed; served only via **JD Cloud** partner network, customer opt-in, ICP licence + content vetting | — | — | **Medium** (indirect only) |

**Structural read:** ~50% non-US revenue and rising (US share fell ~280bp in two years, APAC +220bp). Cloudflare is a *pure-play global network* — traffic is global even where billing is domestic, so jurisdictional exposure materially exceeds the revenue table. No single customer exceeded 10% of revenue in 2023–2025 (FY2025 10-K), but that will change in FY2027 (see Risk #3).

---

## 2. Top 3 Geopolitical Risks

### Risk 1 — Jurisdictional DNS/content-blocking mandates fragmenting the network (Probability: **High** | Impact: **Medium–High**)
The EU is now *directly* forcing Cloudflare to withdraw products country-by-country, a genuinely new operating model.
- **Italy:** AGCOM fined Cloudflare **€14.25M** (announced 8 Jan 2026) for refusing to block pirate sites via its 1.1.1.1 resolver under "Piracy Shield." Cloudflare appealed 8 Mar 2026; the **Regional Administrative Court (TAR) dismissed the appeal on 24 June 2026**, confirming the fine. Cloudflare publicly threatened to exit Italy. (digitalpolicyalert.org/event/41890; arstechnica.com, 2026-03; techradar)
- **Belgium:** Following a Brussels court order, Cloudflare will **stop serving 1.1.1.1 to Belgian users effective 2 January 2027** (Cloudflare's own blog/community post cites 9 January 2027 — date discrepancy unresolved). (blog.cloudflare.com/1111-withdrawal-from-belgium; bleepingcomputer.com; cybernews.com)
- **Compounding policy:** EU DNS4EU sovereign resolver (launched June 2025) explicitly targets dependency on US resolvers; EU data-sovereignty legislation in progress.

**Why it matters:** Cloudflare's architecture is a single global anycast network; bolted-on national filtering erodes the product's core value proposition, invites copycat orders (France, Spain, Japan, Brazil), and creates a template where each €10–15M fine and each country exit is a recurring cost. Contractually, enterprise customers in regulated sectors (banks, telcos, public tenders) increasingly demand written EU residency/sovereignty — a share-shift risk in the 27.6% EMEA book.

### Risk 2 — Intermediary liability contagion across jurisdictions (Probability: **Medium–High** | Impact: **Medium**)
- **Japan:** Tokyo District Court (19 Nov 2025, Case No. 2022 (Wa) 2388) ordered Cloudflare to pay **¥500M (~$3.2M)** to four major publishers (incl. Kodansha) for caching/serving pirated manga after notice — the first APAC judgment treating a CDN/DNS provider as liable for customer content. *(unverified whether on appeal)*
- **US:** Recurring DMCA third-party subpoena fights, incl. *In re DMCA Subpoena to Cloudflare, Inc.* (Watchtower), where EFF filed a motion to quash in March 2026.
- **Direction of travel:** Rights-holder and regulator pressure is converging on *infrastructure* providers, not just hosts — the exact layer Cloudflare occupies.

### Risk 3 — AI-contract counterparty concentration & export-control entanglement (Probability: **Medium** | Impact: **High**)
- On 10 Dec 2026 Cloudflare signed a **CPU Compute Infrastructure Agreement** (8-K, accession 0001477333-26-000063); announced 14 Dec 2026 as a **7-year, >$8.6B** agreement with an **unnamed U.S.-based AI company** — ~$7.9B single-tenant CPU infrastructure + >$750M software/prepaid credit, **~$1.2B average annual contract value**, requiring **~$2.3B of incremental capex** (roughly half in Q4 2026). (cloudflare.com press release; Reuters 2026-12-14; Bloomberg)
- **Risks:** (a) **single-counterparty concentration** — ACV ≈ 40% of FY2025 revenue from one unnamed customer; (b) credit/renegotiation risk in a historically volatile AI capex cycle; (c) if the counterparty or its downstream workloads touch controlled compute, the contract becomes exposed to **US export-control and end-use restrictions**; (d) supply chain — server/CPU/memory costs and tariffs against a politically volatile trade backdrop (Trump signalling he will let new China AI-chip restrictions become law, Bloomberg 2026-12-28). Physical builds are also sited in specific jurisdictions, raising future data-residency and national-security-review friction.

**Secondary risk (lower probability, high tail):** sanctions/abuse exposure from the free self-serve tier — see §4.

---

## 3. Legal & Regulatory Highlights

**A. Delaware stockholder litigation over founder voting control — the most material legal matter**
- *Kaul v. Cloudflare, Inc.*, C.A. No. 2026-0810-JTL (Del. Ch., V.C. Laster) and consolidated *In re Cloudflare, Inc. Stockholders Litigation*.
- Board approved the recapitalization **29 May 2026** — replacing Class B with Class A plus a new high-vote share, after founders' voting control had eroded to **~50.3% by June 2026** through share sales and donations.
- **14–16 Oct 2026:** Chancery granted a **preliminary injunction**, finding the special committee did not act in good faith despite the new DGCL §144 safe harbor (Debevoise; Troutman; Fenwick).
- **3 Nov 2026:** Chancery certified **interlocutory appeal** to the Delaware Supreme Court (No. 468, 2026).
- **9 Dec 2026:** Chancery **permanently enjoined** the recapitalization (Sigma Law Group, 14 Dec 2026 headline/summary; secondary source — recommend verification against the December 2026 docket before publishing).
- **Assessment:** Non-operational, but unresolved control structure overhangs equity issuance, index/governance screens, and any future M&A or financing. Dollar exposure is not quantifiable from public sources; derivative follow-on claims are plausible.

**B. Regulatory enforcement**
- Italy AGCOM €14.25M fine confirmed on appeal-dismissal (see Risk 1). Fine was computed at ~1% of global revenue, which Cloudflare argues exceeded AGCOM's statutory cap (2% of *Italian* revenue) — a legal issue with EU-wide precedent value on how national regulators size penalties against global platforms.
- **No active DOJ/FTC/SEC investigation into Cloudflare was found** in this search round (negative finding; not exhaustive). Antitrust attention in the CDN/DNS sector remains focused on other players.
- US federal posture: FCC "Evolving Risks" proceeding (Oct 2026 fact sheet) and expanding BIS/OFAC restriction activity (EU 21st/22nd Russia packages; US sanctions on ransomware infrastructure providers, Treasury 13 July 2026) raise the baseline cost of operating a global abuse-tolerant free tier.

**C. Data protection / sovereignty**
- **Portugal (CNPD, 27 April 2021 — historic but still the canonical precedent):** ordered the national statistics institute INE to **halt transfers to Cloudflare within 12 hours**, citing inadequate US-adequacy guarantees and CLOUD Act exposure. Cloudflare publicly disputed the finding. The EU's 2026 enforcement posture has hardened since.
- Third-party EU sovereignty scorecards rate Cloudflare low (~35/100) on CLOUD Act exposure — low-credibility source, but it is being used in European procurement conversations.

---

## 4. Compliance Red Flags

1. **OFAC / sanctions exposure (structural, recurring).** In its 2019 S-1 Cloudflare **voluntarily self-disclosed to Treasury** that its technology was "used by, or for the benefit of" Specially Designated Nationals — entities in **counter-terrorism and counter-narcotics programs and affiliated with comprehensively sanctioned governments** — and that a small number made payments. It also **self-disclosed to the Census Bureau** regarding "incorrect electronic export information" on hardware exports. Because the free tier, 1.1.1.1 resolver and Workers free allotment accept customers without identity verification, this exposure is **permanent rather than episodic**; new 2026 designations (e.g., ransomware infrastructure providers) can name Cloudflare-hosted infrastructure instantly. (cyberscoop.com; CRN; counterextremism.com)
2. **Intermediary/abuse-for-rent liability.** Japan judgment; recurring DMCA subpoena volume; Wikimedia/Piracy Shield-style complaints.
3. **No evidence found of FCPA/AML violations.** No bribery or money-laundering enforcement actions against Cloudflare were identified.
4. **Disclosure hygiene risk.** The $8.6B contract counterparty is unnamed, and the single-tenant structure limits disclosure precision — a potential shareholder-suit surface if ramp timing slips.

---

## 5. Overall Geopolitical / Legal Risk Rating: **MEDIUM** (upgrade bias toward Medium-High)

**Rationale for Medium, not High:** Under 50% US revenue with no direct hard-sanctioned-market exposure; China exposure is structurally intermediated through JD Cloud (licensed partner, customer opt-in, no traffic transit absent consent); no customer >10% concentration through FY2025; no active DOJ/FTC/SEC investigation located; strong demand tailwinds from nation-state AI-enabled attack surge (attack-response requests **+3,000% since 1 December 2026**, TechCrunch/Business Insider 2026-12-23) and a demonstrated role in defending the 2026 US midterms.

**Rationale for the upgrade bias:** Three trends are all moving against the company simultaneously — (i) **EU courts/regulators now impose binding product-withdrawal orders** (Italy fine affirmed, Belgium exit January 2027), converting regulatory risk from fines into revenue and product-integrity risk; (ii) **intermediary liability is now a mainstream theory of liability** in APAC and Europe; (iii) **one unnamed US counterparty will soon represent a large single share of revenue and of a ~$2.3bn capex programme**, in a jurisdiction (US export controls vs. China) that is actively re-escalating. Add an unresolved Delaware injunction over the founder control structure and the risk profile is meaningfully skewed to the downside versus 12 months ago.

**Watch items (next 6–12 months):** Delaware Supreme Court ruling on No. 468/2026 and the December permanent injunction; whether Cloudflare's exit threat materialises in Italy and which state (France, Spain, Brazil, Japan) copies the Belgium DNS order; EU sovereign-DNS/cloud procurement policy; escalation of US–China chip controls after the pending law; Q4 2026/Q1 2027 disclosure on the single-tenant AI buildout's counterparty and siting.
