# Geo Legal Researcher

- Symbol: NET
- Elapsed: 65.1s

---
# Cloudflare, Inc. (NET) — Geopolitical & Legal Risk Assessment
*As of November 30, 2026 | Market cap ~$118.8bn | HQ San Francisco, CA | 5,156 employees*

---

## 1. Geographic Risk Map

Cloudflare reports revenue by customer billing region (10-K FY2025 filed 2026-02-26; 10-Q Q3'26 filed 2026-11-05, via XBRL):

| Region | FY2025 ($M) | FY2025 % | Q3'26 ($M) | Q3'26 % | Risk Level | Rationale |
|---|---|---|---|---|---|---|
| United States | 1,073 | 49.5% | 408 | 52.1% | **Low–Medium** | Delaware governance litigation; federal procurement exposure; otherwise strong rule of law |
| EMEA | 599 | 27.6% | 202 | 25.8% | **Medium–High** | Italy (€14.2M fine), France (Conseil d'État blocking order), Spain (LaLiga IP blocks), UK/EU online-safety & AI Act creep |
| Asia Pacific | 330 | 15.2% | 112 | 14.3% | **Medium** | Fragmented blocking regimes; no material mainland-China presence disclosed (low confidence — see gaps) |
| Other (LatAm/ME/Africa) | 167 | 7.7% | 61 | 7.8% | **Medium** | EM volatility, FX/repatriation, uneven rule of law |
| **Total** | **2,168** | **100%** | **783** | **100%** | | International ≈ **47.9%** of Q3'26 revenue |

Q3 2026 total revenue $782.5M, +39% YoY (Cloudflare press release). Concentration is *not* the issue — Cloudflare is genuinely global, with roughly half of revenue outside the US, and growing fastest abroad (EMEA +32% YoY, APAC +32%).

---

## 2. Top 3 Geopolitical Risks

### Risk 1 — EU infrastructure-level blocking mandates (Italy, France, Spain)
**Probability: Near-certain (already materialised) | Impact: Medium**

This is the single clearest and most active geopolitical/regulatory threat. European authorities have begun treating a CDN/DNS provider — not the publisher — as the enforcement point:

- **Italy:** AGCOM fined Cloudflare **€14.2M** on 2025-12-29 for refusing to block pirate sites via its **1.1.1.1** public DNS under the "Piracy Shield" regime — a penalty explicitly set at ~1% of Cloudflare's 2024 global revenue. Italy's Regional Administrative Court **dismissed Cloudflare's appeal and confirmed the €14.25M fine on 2026-06-24**; Cloudflare has appealed further (MLex; Ars Technica; Cloudflare blog). Separately, the **Court of Milan** upheld an injunction ordering Cloudflare to block BitTorrent sites for Sony/Universal/Warner. CEO Matthew Prince has publicly floated **leaving Italy** ("this law can make us leave Italy" — Il Sole 24 Ore; SDxCentral).
- **France:** On **2026-07-15 the Conseil d'État dismissed Cloudflare's challenge** to an Arcom order requiring it to block 19 domains of EU-sanctioned Russian outlets for French DNS users, issued under **EU Regulations 833/2014, 269/2014 and 2022/350** (not the DSA). The court rejected Cloudflare's DSA Art. 9 and Charter Art. 16 arguments and refused a CJEU referral under *acte clair*. Critically, the order was served on **Cloudflare Portugal** — its DSA Art. 13 EU legal representative — establishing that **EU sanctions can be enforced directly against internet-infrastructure providers** (EU DisinfoLab). Peer Quad9 chose to **withdraw free DNS from France** rather than comply (Nov 2026), showing the exit path is live.
- **Spain:** LaLiga's court-authorised mass IP blocking (order dated 2024-12-18, extended Feb 2026) has repeatedly **collateral-damaged Cloudflare IP ranges**, knocking thousands of legitimate sites offline during matches (OONI; Euronews).

**Why it matters:** today's direct cost is ~0.1% of revenue. The strategic risk is a **template**: predictability of the legal environment is deteriorating in Cloudflare's second-largest region, and each new mandate forces either architecture re-engineering, geofencing, or market exit. Management has publicly signalled willingness to exit — which converts a fine into a revenue-at-risk scenario over time.

### Risk 2 — Delaware governance litigation and control-structure uncertainty
**Probability: High (litigation ongoing) | Impact: Medium–High**

*In re Cloudflare, Inc. Stockholders Litigation*, C.A. No. 2026-0772-JTL (Del. Ch.). On **2026-10-14/16 Vice Chancellor Laster preliminarily enjoined Cloudflare's recapitalization** — a transaction designed to preserve the founders' (Prince/Zatlyn) voting control. The court found a reasonable probability the special committee did not act in good faith, so the **DGCL §144(b)(1) safe harbour was unavailable** and entire fairness likely could not be shown. The evidentiary record was damning: advisor notes about crafting a "narrative," an unauthorised founder backchannel, and **auto-deleting Signal messages** (Troutman Pepper Locke; Debevoise; Fenwick). The court certified an **interlocutory appeal on 2026-11-03**; the **Delaware Supreme Court (No. 468, 2026)** is hearing it, with the reply brief due **2026-12-16**.

This is a control-and-governance risk, not a damages risk: an adverse outcome could unwind the founder-control structure, invite further fiduciary litigation, and create overhang on any future control transaction. It also carries a **compliance-hygiene red flag** (off-channel disappearing messaging) that US regulators have been actively policing across the sector.

### Risk 3 — Russia / authoritarian internet balkanisation
**Probability: Certain (ongoing) | Impact: Low (revenue), Medium (precedent)**

**Roskomnadzor has been blocking and degrading access to Cloudflare services** as part of Russia's "sovereign internet" campaign — Cloudflare has confirmed restrictions, and Russian blocking of thousands of sites hosted behind Cloudflare has caused major outages (The Record; Carnegie Endowment). Cloudflare **did not fully exit Russia**; it terminated services to sanctioned-linked customers (banks, influence operations) while continuing to serve civilians — a deliberate, publicly defended position that leaves it exposed to criticism from both directions (LeaveRussia.org; Cloudflare blog). Revenue impact is immaterial; the strategic signal is that the **global internet is fragmenting along jurisdictional lines**, raising the cost of a single global anycast architecture.

---

## 3. Legal & Regulatory Highlights

- **Copyright / intermediary liability:** mixed. Favourable: *Mon Cheri Bridals v. Cloudflare* (federal court rejected secondary-infringement claim). Adverse/pressuring: Milan injunctions (above); **DMCA §512(h) subpoena litigation** — *In re DMCA Subpoena to Cloudflare* (S.D.N.Y. 7:2025-mc-00555, decided 2026-07-21) and a N.D. Cal. discovery order of 2026-02-02 in *Shueisha v. Cloudflare* — testing whether US subpoenas can compel Cloudflare to identify customers for **foreign** copyright proceedings. This is a growing **privacy-vs-discovery friction** (US disclosure obligations vs. GDPR).
- **Content moderation in the AI era:** Cloudflare now **blocks AI crawlers by default** and launched **Pay Per Crawl**, with a default policy change effective 2025-07-01 and pay-per-use from 2025-09-15 / 2026 (Press Gazette; eMarketer). It is actively pressuring Google over AI scraping. This invites **intermediary-neutrality, competition and possibly common-carrier-style scrutiny** — Cloudflare is no longer a neutral pipe and is picking commercial sides in the AI content war.
- **EU AI Act:** Art. 50 transparency obligations became applicable **2026-08-02**; Cloudflare's Workers AI / AI Gateway / AI Crawl Control products may pull it into provider/deployer obligations.
- **Online safety creep:** Australia passed a **Digital Duty of Care (2026-11-25)** with fines up to **5% of global revenue or A$109.2M**; the UK is phasing in **under-16 social-media restrictions and age assurance from early 2027** (Ofcom). Cloudflare is not the primary target, but the direction of travel is toward holding infrastructure to platform-like duties.
- **No evidence found** of DOJ/SEC/FCPA/OFCAC enforcement action against Cloudflare. No securities class action of note surfaced (a 2023-era plaintiff-firm "investigation" appears stale).

---

## 4. Compliance Red Flags

1. **Blocking-order non-compliance is now an enforcement vector with quantified penalties** (Italy: 1% of global revenue). Cloudflare's principled "open internet" posture is a *commercial differentiator* but a *systematic regulatory liability* in the EU.
2. **Sanctions enforcement extending to infrastructure providers** (France/Arcom). Cloudflare's EU legal entity (Cloudflare Portugal) is the jurisdictional hook — its sanctions-compliance architecture must now cover DNS/content delivery for sanctioned-media domains, not just customer onboarding.
3. **Records-retention / off-channel communications** — the Delaware opinion's reliance on auto-deleting Signal messages and "narrative"-crafting advisor notes is exactly the fact pattern US enforcement agencies now penalise.
4. **Customer-identity disclosure** in copyright proceedings (DMCA subpoena litigation) — conflicts with GDPR and with Cloudflare's privacy commitments.
5. **Dual-use customer base**: serving sites that are simultaneously legitimate customers and copyright-infringement or sanctions-evasion vectors.

---

## 5. Overall Rating: **MEDIUM**

**Justification.** Cloudflare has no meaningful exposure to the highest-severity geopolitical vectors: no disclosed material operations in mainland China, no OFAC/EU designation, no war-zone asset base, and fines to date (~€14.2M, ~0.1% of revenue) are immaterial to the P&L. Balanced against that, roughly **half of revenue is non-US**, with the **EU — its second-largest and one of its fastest-growing regions — now the most adversarial regulatory environment for its specific business model** (Italy, France, Spain all actively imposing infrastructure-level mandates within the last 12 months). Add an **unresolved Delaware Supreme Court appeal** over the founders' control structure (reply brief due 2026-12-16) and a management team publicly willing to exit jurisdictions, and the risk is best characterised as **elevated and rising, but not yet balance-sheet threatening**.

**What would move it to High:** (a) a second member state following Italy with a percentage-of-global-revenue penalty; (b) Cloudflare actually withdrawing a service from Italy or France; (c) an adverse Delaware Supreme Court ruling that unsettles the dual-class structure.

**Data gaps / low-confidence items:** no tool-available breakdown of **public-sector vs. commercial** revenue (federal/.gov exposure inferred only, not quantified); no granular **per-country** revenue below the four-region disclosure; mainland-China footprint could not be verified; the FY2025 10-K risk-factor text was not retrievable through the filing tool (the 10-K is on EDGAR at accession 0001477333-26-000016 but could not be parsed within budget), so sanctions/export-control language is characterised via Cloudflare's own published policy blog rather than the filing itself.

*Sources: Cloudflare FY2025 10-K (filed 2026-02-26) and Q3'26 10-Q (filed 2026-11-05) via XBRL/Stackyear; Cloudflare Q3 2026 press release; Troutman Pepper Locke (2026-10-29), Debevoise, Fenwick, Harvardcorpgov on Delaware Chancery ruling; courts.delaware.gov No. 468, 2026; EU DisinfoLab (2026-09-08) on Cloudflare v. Arcom; MLex, Ars Technica, Il Sole 24 Ore, SDxCentral, Network World on AGCOM fine; OONI/Euronews/News Media Coalition on LaLiga blocking; The Record and Carnegie Endowment on Roskomnadzor; Reuters/Al Jazeera/Euronews on Australia's Digital Duty of Care; Ofcom; Press Gazette and eMarketer on AI crawler policy; Justia/Digital Policy Alert on DMCA subpoena cases.*
