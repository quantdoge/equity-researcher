# Nonfin Risk Analyst

- Symbol: APP
- Elapsed: 73.4s

---
# Non-Financial Risk Assessment — AppLovin Corporation (APP)

**Price/context (Dec 18, 2026):** ~$488, market cap ~$149–163B (sources differ), beta 2.50, 887 employees, FY26 revenue run-rate ~$8.8B. Stock was down ~36% YoY at one point, then rallied >70% off lows in a single month.

*Data caveats: SEC archives returned 403 on the 10-K/proxy text; `fetch_filing_text` had no 10-K/DEF 14A. Board independence count, CEO pay ratio, and exact compensation metrics are therefore **unverified**. Insider transaction detail is from Form 4 aggregators (gngresearch, tracefour, arincen), not raw filings.*

---

## 1. Governance Quality Rating: **WEAK**

| Evidence | Assessment |
|---|---|
| **Dual-class control** — 301.3M Class A vs 30.06M Class B (Oct 31, 2026). Insiders, principally CEO/co-founder Adam Foroughi, "control the company through super-voting Class B shares" (Argus). | ~9% of the economic shares carry effective majority voting power. Company operates as a **controlled company**, exempt from majority-independent board requirements. |
| **Written-consent governance** — DEF 14C information statement filed ~Nov 23, 2026 (Section 14(c), action without a meeting). | Corporate actions can be effected by controller consent rather than a shareholder vote. Minority holders have no practical voice. |
| **Committee concentration** — Director Craig Billings chairs the Compensation Committee *and* sits on the Audit Committee (per *Patel v. Foroughi*, N.D. Cal. 26-cv-11568). Audit Committee is nominally all-independent per Nasdaq rules. | Small board, overlapping mandates; compensation oversight and financial-reporting oversight not fully separated. |
| **Sponsor-era director liquidation** — Eduardo Vivas (director since Aug 2018, KKR lineage) sold **$166.5M**, 46% of all insider dollars. | Classic late-stage sponsor exit; board no longer aligned with a long-duration holder base. |
| **Executive → contractor conversion** — Victoria Valenzuela (ex-CALO/Corporate Secretary) signed a Consulting Services Agreement effective Aug 1, 2026 (10-Q Ex-10.1), after selling $11.3M in June 2026. | Departing officer retained as an outside contractor — a related-party structure that reduces disclosure and oversight of a former insider. |
| **No insider buying** | See §3. |

**Conclusion:** Not a fraud-adjacent board, but structurally answerable to one person. Governance is a persistent **valuation discount driver**, not a solvency risk.

## 2. Regulatory Risk Summary — **ELEVATED / CLUSTERED**

**Resolved:**
- **SEC investigation into data-collection practices** (Reuters-reported). **Closed Aug 5, 2026 with no recommended enforcement action** — management disclosed this to investors. This removes the single largest binary regulatory overhang from 2025. EDGAR full-text search returns **no SEC enforcement actions** against APP.

**Active/accruing:**
- **Federal securities class action** (*Patel v. Foroughi*, N.D. Cal.; §10(b)/Rule 10b-5), **class period Feb 12 – Aug 5, 2026**; lead-plaintiff deadline **Nov 16, 2026**. Allegation: materially false/misleading statements about the **readiness, integration and adoption of its AI models and self-service ad tools**. Multiple firms competing for lead (Rosen, Hagens Berman, Faruqi, Bronstein, SBS). Named defendants include the CEO and directors — a governance and D&O exposure, not just a cash item.
- **San Diego County / People of California v. AppLovin** (San Diego Superior Court, filed **Oct 5, 2026**; 62 pages; California False Advertising Law + UCL). Filed by outside counsel **Bernstein Litowitz** and **Bishop Partnoy**. Alleges device-level evidence that AppLovin **bypassed Google Family Link and Apple tracking opt-outs via fingerprinting**, serving adult dating, bondage, cannabis and vaping ads inside games rated for 4–10 year-olds; alleges removal of a "COPPA Support" flag (until Sept 2024); seeks **$2,500 per ad and per data record** → theoretically enormous, functionally a negotiated settlement. This is the **highest-velocity new risk**.
- **Dutch collective action** — *The Privacy Collective v. AppLovin and Adjust* (filed May 2026, WAMCA opt-out regime), seeking **€1,500/affected child and €500/adult** for alleged unlawful tracking and data monetization. Opt-out status means claim size scales with the EU user base.
- **US state AG probes** (Delaware, Oregon, Connecticut reported) into data collection — note the **amended COPPA Rule compliance date of April 22, 2026**, which now requires separate parental consent before disclosing children's data to third parties. AppLovin's alleged conduct sits directly in the crosshairs of the new rule.
- **Criteo acquisition regulatory path** — $27.50/share cash, ~$1.5B equity / $1.2B net, all-cash from balance sheet. Structured as a **one-way put option (binding on AppLovin only, no break fee disclosed)**. Conditions: (i) **French works council consultation**, (ii) Criteo's **US domicile migration stockholder vote**, (iii) regulatory reviews; closing expected **mid-2027**. Expect EU/French merger filings; adtech data concentration is politically sensitive in Europe. **Criteo's board has not approved a merger and no definitive agreement exists.**

## 3. Insider Activity Analysis — **DECISIVELY NEGATIVE**

- **$361–366M of open-market sales across ~327 transactions (747,640 shares) in the 12 months to Dec 2026; ZERO open-market purchases.**

| Insider | Role | Sold | Last Trade |
|---|---|---|---|
| Eduardo Vivas | Director | $166.5M | Jun 16, 2026 |
| Adam Foroughi | CEO, Director, 10% owner | $97.3M (113 trades) | Jun 12, 2026 |
| Vasily Shikin | CTO | $75.9M (117 trades) | May 22, 2026 |
| V. Valenzuela | CALO/Corp. Sec. | $11.3M | Jun 4, 2026 |
| Matthew Stumpf | CFO | $5.4M | May 28, 2026 |
| M.G. Webb Jr. | Director | $3.4M | Jul 6, 2026 |

- **Timing is the red flag: 52% of dollars sold in Mar 20 – Jun 20, 2026** — i.e., concentrated in the quarter *before* the Aug 5, 2026 disclosure event that anchors the securities class action. Only **0.4% of sales occurred in the last six months** (post-decline). Selling into strength, stopping after the drop, and never buying the 40% drawdown is the pattern of sellers with a price view, not opportunistic diversification.
- Foroughi also received a **128,055-share award Oct 29, 2026** — issuance into continued sale programs (net structural dilution/overhang).
- CTO selling $76M while the company's entire moat is model architecture, and doing so *before* the model-reset disclosure, is a **key-person signal worth escalating**.

## 4. Top Operational Risks

1. **Single-model / key-person dependency.** 887 employees producing ~$2.2B/quarter; growth rests entirely on one ad-ranking engine. Management has publicly targeted a **new ad-model architecture across the platform in 2027 "with no fixed completion date."** A founder-controlled company whose 2026 securities litigation is *specifically about overstating AI readiness* makes this the dominant operational risk. The Q1 2027 e-commerce seasonality reset is a near-term air-pocket risk.
2. **Platform-policy dependency and SDK concentration.** AppLovin's SDK is reportedly embedded in **~73% of top ad-supported mobile games**. Revenue depends on continued access to iOS/Android identifiers, ATT/Play policy, and app-store enforcement. If Apple or Google treat the alleged fingerprinting as a policy violation, the remedy is technical and immediate — far faster and more damaging than any court case. Zero evidence of a mature compliance organization relative to that exposure (887 total FTEs).
3. **Criteo integration + M&A process risk.** ~17,000 performance advertisers and EU footprint, but a **shrinking-revenue asset** bought via a one-sided put option before a definitive agreement, works council sign-off, or target board approval — and settlement mid-2027. Integration of a declining French asset while simultaneously rebuilding the core model is a classic "too much at once" failure mode. Also dilutes focus from the highest-margin business.

## 5. Reputational Risk Assessment — **HIGH, and structurally sticky**

- **The child-safety narrative is the most dangerous thing in this file.** "Explicit ads shown to a six-year-old's tablet with parental controls enabled" is a story that writes itself, has photographic evidence, and unites plaintiff bar, press, regulators, and child-advocacy NGOs. It converts every future earnings miss into a moral story rather than a cyclical one.
- **A two-year short-seller drumbeat** — Muddy Waters ("Just Another Scammy AdTech Company," Mar 27, 2025) and others wiped ~$20B of value in a day; the SEC probe that followed dominated 2025–26 headlines. The **Aug 2026 closure** materially repaired credibility, and sell-side has turned (JPM upgrade to Overweight, $525 target; BTIG $550; Mizuho Outperform $550 initiation).
- Transmission channel: this is a **B2B advertiser/publisher brand**, so consumer backlash is indirect. The real risk is **advertiser brand-safety pullback, publisher SDK removal, and app-store policy action** — plus continued SBC/compensation optics.
- Offsets: genuine product performance (Q3 2026 revenue $2.185B, +55% YoY; net income $1.44B, +72%; ~82% adj. EBITDA margin, best-in-class), and the SEC exoneration. Reputation among *buyers* is intact; reputation among *regulators and the press* is not.

## 6. Overall Non-Financial Risk Rating: **HIGH**

**Rationale:** Weak control structure (dual-class, written consent, no insider buying, sponsor liquidation) + an active litigation cluster spanning securities, children's privacy, and EU collective redress + a business whose entire value depends on one model iteration cycle, run by a founder who is the subject of the securities suit. The SEC closure and elite unit economics prevent this from reaching "Critical," but the **risk is concentrated, correlated, and governance-amplified** — the same person controls both the narrative and the votes. Financial risk is low; non-financial risk is what will set the multiple.

## 7. Red Flags Requiring Escalation

1. **Insider sale timing vs. the Aug 5, 2026 disclosure.** 52% of $361M sold in the Mar–Jun 2026 window, then sales effectively stop, then the stock drops and securities litigation is filed. **Obtain Form 4 footnotes and 10b5-1 plan adoption dates** for Foroughi's and Shikin's Q2 2026 sales. If plans were adopted or modified within 90 days of the disclosure, this is a materially different risk profile. *Unresolved — highest priority.*
2. **What exactly was disclosed on Aug 5, 2026?** The class period *ends* on the date the SEC inquiry closed — implying the same communication contained the corrective AI-model/self-service disclosure. Pull the Q2 2026 8-K and transcript before any position sizing. The market has since re-rated the stock +70% in a month; confirm the re-rating is on the model, not on relief.
3. **Children's privacy enforcement path is not priced.** San Diego County (state-law damages, $2,500/data record) + Dutch WAMCA opt-out claim (€1,500/child) + reported state AG probes (DE, OR, CT) + amended COPPA Rule in force since April 22, 2026 = potential **FTC/AG enforcement, consent decree, and mandated product changes**. Ask management directly for: (a) any FTC or AG civil investigative demands, (b) whether the "COPPA Support" flag removal in Sept 2024 has been reversed, (c) app-store policy correspondence. **No disclosure found; absence of evidence here is itself a flag.**
4. **Controlled-company governance discount.** Written-consent actions (DEF 14C, Nov 2026) plus super-voting Class B mean minority shareholders cannot force any change. Combined with a director liquidating $166M, assume no governance catalyst will unlock value.
5. **Criteo deal process.** A "binding" offer with a one-way put, no break fee, undisclosed target board approval, and a French works council gating condition, closing ~12 months out. **Ask: what was the board's process, was a fairness opinion obtained, and who authorized a binding commitment before definitive diligence?**
6. **Former-executive consulting arrangement** (Valenzuela, effective Aug 1, 2026 — coincident with the disclosure window). Verify scope, compensation, and whether non-compete/confidentiality terms survive.

---

**What would change the call:** SEC/AG children's-privacy enforcement action or an app-store policy strike (→ Critical); a court denying the motion to dismiss in *Patel* with a widened class period; any 10b5-1 plan adoption date falling inside a blackout window; or the first open-market insider **purchase**. **Unverified gaps:** board independence count, CEO pay ratio, auditor identity/changes, cybersecurity incident history — SEC archive access was blocked and should be retrieved manually from the FY2025 10-K and 2026 proxy.
