# Geo Legal Researcher

- Symbol: CRDO
- Elapsed: 141.7s

---
# CRDO — Geopolitical & Legal Risk Assessment
**Credo Technology Group Holding Ltd | Semiconductors (high-speed connectivity: AECs, SerDes, DSPs, optical) | FY ends early May | Mkt cap ≈ $19.4bn**

> **Data note / honest gaps:** SEC.gov returned HTTP 403 and the Q4CDN 10-K PDF returned unparsed binary, so I could not read Item 1A or Item 1 (Legal Proceedings) verbatim. Findings below rely on (a) a structured summary of the **FY2026 10-K filed 15 Jun 2026** (gloom.sh), (b) SEC-filing-derived coverage (Quantisnow), (c) press and third-party research. Items I could not verify are flagged **[unverified]**.

---

## 1. Geographic Risk Map

Credo is a Cayman Islands holding company (CIK 0001807794, ISIN KYG254571055) with executive HQ in San Jose, CA and 807 employees; the profile lists operations in the **US, Mexico, Mainland China, Hong Kong and "other" regions**.

| Geography | Revenue exposure | Risk level | Rationale |
|---|---|---|---|
| **United States / North America** | **~70% of Q2 FY27 revenue** (quarter ended 31 Oct 2026) | **Low–Medium** | Demand from US hyperscalers; exposed to Section 232 tariffs and export-control *origin* obligations rather than political instability |
| **Hong Kong** | Materially >10%; third-party analysis of a recent quarter put HK at **$243.7M / 55.8%** of that quarter **[unverified quarter]** | **High** | Billing/distribution hub for Greater China demand; eroded autonomy, US–HK policy risk, and diversion/enforcement sensitivity |
| **Mainland China** | **China + HK = 34.4% of FY2026 revenue (≈$459.2M)** per 10-K cited by Seeking Alpha; mainland ≈18.3% of one recent quarter | **High** | Direct target of US AI-chip export controls; customer and end-user screening risk |
| **Taiwan** | ~0% revenue, but **100% of wafer supply** — "In fiscal year 2026, we exclusively used TSMC" | **High (supply-side)** | Single-source foundry in a geopolitical flashpoint; risk factor #39 expressly cites Taiwan–China tension |
| **Mexico / other intl.** | <10% (not broken out) | Low–Medium | Manufacturing/design support; USMCA tariff review exposure |
| **Cayman Islands (domicile)** | n/a | Low (legal/tax, not political) | PFIC risk for US holders (#24); OECD Pillar Two 15% minimum tax exposure "possible in fiscal 2028" (#25) |

**Critical nuance — reported geography is volatile, not stable.** Greater China was ~74% of one recent quarter and North America ~70% of the next (Q2 FY27). Credo bills where hyperscalers/ODMs take title, so *reported* country mix swings violently quarter-to-quarter. Underlying end-demand is concentrated in a handful of US hyperscalers plus Chinese cloud/OTT buyers. **Do not read the 34.4% China figure as a stable run-rate in either direction.**

**Customer concentration (the real concentration risk):** FY2026 had **two customers >10% each**; **top 10 ≈ 90% of revenue**; FY2025 had a single customer at **67%**. Q2 FY26 commentary attributed roughly half of revenue to one AI customer (xAI) and ~85% of incremental growth **[press commentary, unverified]**. This is commercial risk with a geopolitical overlay: a single export-control or entity-list action against one customer is revenue-material.

---

## 2. Top 3 Geopolitical Risks

### Risk 1 — US–China export-control escalation capturing connectivity silicon
**Probability: Medium-High (already underway) | Impact: Medium (High if AECs/DSPs are formally classified as controlled)**
The policy trajectory in the last 30 days alone is adverse: BIS published an **interim final rule (Nov 2026) targeting remote access to advanced semiconductors and rescinding the AI Diffusion Rule**, imposing new licensing duties on "chip suppliers… data center operators and service providers" (Greenberg Traurig); **Commerce added 47 entities to the Entity List on 18 Dec 2026**, including Megaspeed's Indonesia operation, after Senate testimony on Nvidia-chip diversion to China (CNBC); and the **Senate passed the Chip Security Act (20 Dec 2026)** to tighten AI-chip export controls (Bloomberg). Credo's FY2026 10-K added a **new risk factor** for "changes in global trade policies, including tariffs, sanctions and trade barriers," and reworded its China outbound-investment risk factor by 51%. Credo's AECs are largely commodity-classified interconnect, but they ship *with* accelerators — the compliance perimeter around the end system is what tightens, and Hong Kong billing concentration amplifies screening exposure.

### Risk 2 — Taiwan Strait / TSMC single-source
**Probability: Low-Medium (3-yr) | Impact: Severe**
FY2026 wafer production was **exclusively TSMC**, with no long-term supply contracts (risk factors #9, #13) and assembly/test also outsourced in Asia. Risk factor #39 is explicit: "significant economic and political risks associated with doing business in Taiwan, particularly due to the geopolitical tension between Taiwan and mainland China." Compounding this, the Trump administration's December 2026 remarks on Taiwan's semiconductor industry and US troop posture in Asia have raised allied-supply questions (Bloomberg, 19 Dec 2026). This is the least-hedgeable risk in the model: a blockade, quarantine, or TSMC allocation shock has no near-term second source at 3nm/5nm.

### Risk 3 — Tariffs, sanctions and Chinese retaliation
**Probability: High (tariffs already live) | Impact: Low-Medium**
A **25% Section 232 tariff on a narrow class of advanced AI chips took effect 15 Jan 2026**, with carve-outs for chips destined for US data centers and a **Phase 2 expansion under active consideration** (Morgan Lewis; industry trackers). Credo's products are imported into the US from Asian OSAT, so Phase 2 scope is a direct gross-margin variable — the 10-K's new tariff risk factor names exactly this. Offset: ~70% of revenue is now North-American-billed, which raises tariff exposure but lowers China-policy exposure. China-side retaliation (rare earths, entity listings, Hong Kong status changes — risk factor #40) remains a tail risk to the HK/China revenue base.

---

## 3. Legal & Regulatory Highlights

- **Marvell patent dispute — settled 17 Nov 2026.** Credo announced a **confidential settlement resolving two AEC patent disputes** with Marvell (Business Wire/Yahoo Finance; ad-hoc-news). This removes a live IP overhang over the core AEC franchise — the single largest legal positive of the year. Terms undisclosed; monitor for royalties in gross margin.
- **IP litigation remains a structural risk.** Risk factors #44–45 (IP infringement, customer/vendor-triggered disputes) are standard for this space; Credo competes directly with **Broadcom, Marvell, Astera Labs, MACOM** — all of whom name Credo in their own IP risk disclosures. Expect further assertions as optical (ZeroFlap) and OmniConnect scale.
- **Securities-litigation exposure elevated.** The 10-K carries the standard "shareholders have instituted securities class action litigation following periods of market volatility" language, and one aggregator referenced a securities-fraud class action involving CRDO **[unverified — could not confirm a filed case; treat as watch item]**. With the stock down ~40–48% in 2026 despite ~100% revenue growth, and heavy customer-concentration disclosure, the conditions for a filing exist.
- **Regulatory regime:** EAR/BIS export licensing and Entity-List screening (#37); OFAC/economic sanctions (#37); **Reverse-CFIUS outbound-investment rules on China (#38)**; **FCPA/anti-corruption (#41)** — relevant given HK distributor and China ODM channels; **PRC SAFE foreign-exchange registration for PRC-resident option holders (#42)**; OECD Pillar Two 15% minimum tax from FY2028 (#25); PFIC risk (#24).
- **No government investigation, DOJ/SEC probe, or FTC action identified** in any source reviewed. Item 1 Legal Proceedings text could not be retrieved — **residual gap**.
- **M&A integration:** Hyperlume and CoMira acquisitions closed; the 10-K flags regulatory-delay and integration risk (new risk factor #3 in General Risks).

---

## 4. Compliance Red Flags

1. **Hong Kong billing concentration + China end-demand.** A quarter in which HK alone was ~56% of revenue, during an enforcement wave focused on **diversion of advanced chips to China via intermediary jurisdictions** (Megaspeed/Entity List, Dec 2026), is precisely the profile BIS screens. Credo needs demonstrable end-user due diligence on HK/China distributors. **Highest-priority diligence item.**
2. **Export-classification ambiguity for AECs/DSPs.** Whether Credo's 1.6T-class DSP/AEC products fall under ECCN 3A090/4A090 or remain EAR99-adjacent determines whether China sales require licences. Not disclosed in accessible excerpts.
3. **Related-party / governance noise.** A third-party complaint filed with HHS OIG references a CRDO share purchase (Apr 2026) — appears unrelated to company conduct; **no action indicated**.
4. **Customer-concentration disclosure asymmetry.** FY2025's "one customer = 67%" versus FY2026's "two customers >10%" suggests rapid customer-set churn (xAI-scale ramps). Aggressive revenue-recognition and receivables build ($151.6M AR increase in six months) is a secondary governance flag, not a geopolitical one.

---

## 5. Overall Geopolitical / Legal Risk Rating

# **HIGH**

**Justification.** Three independent, simultaneous exposures: (i) **~34% FY2026 revenue from China + Hong Kong** inside the most actively escalating export-control regime in a decade (new BIS remote-access rule, Chip Security Act, 47 new Entity List additions — all within 30 days); (ii) **100% TSMC wafer single-sourcing** in a Taiwan Strait flashpoint with no contractual supply protection; and (iii) **~90% top-10 customer concentration** that converts any single policy action into a material revenue event. Mitigants that keep this from "Very High": the **Marvell patent settlement removed a live IP overhang**, the mix has **shifted to ~70% North America** (reducing net China policy beta), Credo is a **Cayman holding company with no manufacturing assets in China** (low expropriation/nationalisation risk), and **no government investigation or adverse judgment is currently identified**.

**What would move the rating:** *Up to Very High* — a BIS rule capturing AEC/DSP interconnect, an Entity-List action against a named Credo customer, or China/HK revenue re-concentrating above 50% on a sustained basis. *Down to Medium* — sustained North America >75% of revenue, qualification of a second foundry, and formal disclosure that products are EAR99/not controlled for China.

---

**Sources:** Credo FY2026 10-K (filed 15 Jun 2026) risk-factor structure via gloom.sh summary; Seeking Alpha (34.4% China/HK = $459.2M, citing 10-K); Quantisnow SEC 10-Q analysis (2 Dec 2026: Q2 FY27 revenue $540.2M, 70% North America); Business Wire / Yahoo Finance / ad-hoc-news (Marvell settlement, 17 Nov 2026); Bloomberg (Senate passes Chip Security Act, 20 Dec 2026; Taiwan remarks, 19 Dec 2026); CNBC (47 entities added to Entity List, 18 Dec 2026); Greenberg Traurig (BIS interim final rule on remote access, Nov 2026); Morgan Lewis / SIA tracker (Section 232 25% AI-chip tariff effective 15 Jan 2026, Phase 2 pending); FMP company profile (CRDO, Cayman Islands, 807 employees); FMP news feed (customer concentration commentary, FY27 guidance).
