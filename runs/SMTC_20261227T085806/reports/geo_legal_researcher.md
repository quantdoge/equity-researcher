# Geo Legal Researcher

- Symbol: SMTC
- Elapsed: 57.6s

---
## SMTC (Semtech Corp.) — Geopolitical & Legal Risk Assessment
*Data as of Dec 2026. FY2026 = fiscal year ended Jan 25, 2026.*

**Gap note:** sec.gov direct fetch returned HTTP 403 and the filing-text tool had no 10-K on file for SMTC; FY2026 10-K geography/disclosure language below is sourced from search-indexed excerpts of that filing (`smtc-20260125.htm`) and the FY26 Annual Report, plus Q3 FY27 10-Q-era disclosures. No 10-K full text was reviewed.

---

### 1. Geographic Risk Map

| Geography | Revenue exposure | Basis | Risk level |
|---|---|---|---|
| **China (incl. Hong Kong)** | **47% of FY26 net sales** | FY26 10-K: "Net sales to customers located in China (including Hong Kong) comprised 47% of our net sales in fiscal year 2026" | **Very High** |
| **Taiwan** | **6% of FY26 net sales** | FY26 10-K: "Net sales to customers located in Taiwan comprised 6%… No other geography outside the U.S. comprised more than 5%" | **High** (Taiwan Strait tail risk; Compal is counterparty on module divestiture) |
| **Asia-Pacific (aggregate)** | **~66%** | Third-party FY26 segmentation (APAC 66%, North America 22%, Europe 11%) | Very High |
| **United States** | **~22%** | Same source; also HQ, Camarillo CA, and where the AI data-center growth engine sits | Low |
| **Europe** | **~11%** | Same source | Low–Medium |
| **Malaysia** | Manufacturing subsidiary (Semtech Semiconductor (Malaysia)); Penang ops | SEC Ex-21 subsidiary list; Semtech locations page | Medium (supply-chain, tariff) |
| **Philippines** | Ops/back-office presence | Semtech locations page | Medium |
| **Hong Kong** | Legal entity: Sierra Wireless (Asia Pacific) Ltd | SEC Ex-21 subsidiary list | High (being divested with module business) |

Important nuance: 47% China is *ship-to* revenue, and ~**80% of Q1 FY27 net sales flowed through independent distributors** (vs 71% a year earlier). Distributor ship-to geography overstates true end-demand in China and obscures ultimate end customers — a both analytical and compliance-relevant distinction.

Customer concentration (FY26): **Customer B 14%, Customer A 11%** of net sales.

---

### 2. Top 3 Geopolitical Risks

**Risk 1 — US–China export-control escalation onto Semtech's product set. Probability: Medium-High. Impact: High.**
A "chip export bill" is pending presidential signature (Dec 24, 2026), with Trump himself flagging trade-war risk over it and China threatening rare-earth retaliation; separately the White House extended the US–China trade truce by six months — i.e., a *time-boxed* de-escalation, not a resolution. With 47% of net sales shipping to China/HK and data-center photonics (the 158%-growth segment) increasingly AI-adjacent, Semtech sits squarely in the blast radius of any widening of controls or licensing requirements. Mitigant: the highest-growth end market is US hyperscalers, and FY28 guidance of >$1B data-center revenue is largely ex-China.

**Risk 2 — Tariffs and China retaliation on critical minerals/components. Probability: Medium. Impact: Medium-High.**
Semtech is fabless/assembly-light but imports finished goods and components from Malaysian, Philippine and (residual, ~4% of footprint) Chinese operations. Rare-earth and component retaliation raises landed cost and lengthens lead times; gross margin guidance (path to 70% adj. GM) leaves little room for tariff absorption. Note the stock's violent 13–18% single-day drawdowns in Nov–Dec 2026 show how quickly trade headlines reprice SMTC (beta 2.55).

**Risk 3 — China channel/sovereignty risk around the distributor model, plus Taiwan concentration. Probability: Medium. Impact: Medium.**
A distributor-led China model (80% of sales) is structurally exposed to localization/"domestic substitution" policy and to Chinese distributors de-stocking. The Compal Electronics (Taiwan) sale of the Sierra Wireless cellular-module business for $62M (announced Aug 13, 2026, expected close Q4 FY2027) reduces China manufacturing exposure but adds closing risk tied to cross-strait and Taiwanese regulatory approvals.

---

### 3. Legal & Regulatory Highlights

- **Securities class action — settling.** *In re Semtech Corp.*, No. 2:25-cv-01474 (C.D. Cal., filed Feb 20, 2025), class period Aug 27, 2024 – Feb 7, 2025 (the CopperEdge/product-transition disclosures). Motion to dismiss **denied in part** (Oct 7, 2025); **class certified May 20, 2026**; on **Dec 21, 2026** plaintiffs moved for preliminary approval of a **$25.75M settlement** naming Semtech and CEO Hong Q. Hou. This is now a quantifiable, largely-provided-for item rather than an open-ended tail.
- **Derivative exposure.** Bronstein, Gewirtz & Grossman publicly solicits derivative claims on the same facts — a residual D&O/indemnity cost, not a balance-sheet event.
- **Export-control/AML compliance program.** No disclosed BIS/OFAC/DOJ/FCPA matter found. As a matter of standard practice for a US semiconductor issuer with majority-China ship-to revenue, its compliance regime covers EAR export licensing and end-use/end-user screening; the risk is *channel diversion* through Chinese distributors, which is exactly the scenario enforcement agencies pursue.
- **Data privacy.** AirVantage (IoT connectivity/cloud, AWS-hosted) processes subscriber and device telemetry globally; AirVantage publishes GDPR FAQs, implying EU/UK personal-data obligations plus US state privacy laws. Low severity absent a breach; the module divestiture transfers part of this data estate to Compal, requiring a transfer/DPA workstream.
- **Pending legislation to watch.** The US chip export bill (imminent); any re-tightening of the China truce at the six-month mark; EU Cyber Resilience Act obligations flowing to connected-device vendors.

---

### 4. Compliance Red Flags

1. **Distribution-channel visibility (most material).** 80% of sales through independent distributors with 47% China ship-to creates real re-export/end-user diversion risk under EAR/entity-list rules. This is the single issue I would escalate to the audit committee.
2. **Customer concentration + distributor opacity** compounds the above: two customers at 11% and 14% of net sales with limited disclosed end-user identity.
3. **No AML/FCPA/sanctions red flag identified**; no government investigation disclosed in the record reviewed.
4. **Residual gap:** full FY26 10-K "Legal Proceedings" and "Risk Factors" text could not be retrieved (SEC 403); a broader litigation inventory (IP, employment, foreign tax) may exist beyond what is captured here.

---

### 5. Overall Geopolitical/Legal Risk Rating: **HIGH**

Justification: legal risk has *de-risked* (class action resolving at $25.75M, ~0.25% of the $10.5B market cap, and dwarfed by the $255M TTM net income), but **geopolitical risk has not** — 47% China ship-to revenue, ~66% APAC, a live US chip-export bill, and a truce that expires in six months. The offsetting positive is that the growth narrative (data center photonics, FY28 >$1B) is North America-centric, so Semtech's *risk* is concentrated in the slower-growing half of the business. I would characterize this as **High geopolitical / Medium legal**, with the China revenue disclosure the single most under-appreciated line item in the story.

**Sources:** SEC EDGAR FY2026 10-K (`smtc-20260125.htm`) and EX-21 subsidiary list; Q3 FY27 10-Q (filed 2026-11-24); Levi & Korsinsky SMTC litigation docket; Westlaw/Reuters coverage of the $25.75M settlement (Dec 24, 2026); Business Wire/SullCrom/PacBizTimes on the Compal transaction (Aug 2026); CRS Report R48642 (US export controls on advanced semiconductors); WSJ/Bloomberg/Barrons (Dec 24, 2026) on the trade-truce extension and pending chip export bill; stockanalysis.com and mlq.ai for FY26 regional segmentation.
