# Geo Legal Researcher

- Symbol: LSCC
- Elapsed: 49.2s

---
## LSCC — Geopolitical & Legal Risk Assessment

**Company:** Lattice Semiconductor Corp. (NASDAQ: LSCC), fabless low-power FPGA + firmware vendor, HQ Hillsboro, Oregon. Market cap ~$22.9bn; ~1,174 employees. Acquired AMI (American Megatrends) 27 Jul 2026 for $1.0bn cash + $650m stock, funded with a $950m 364-day term loan — materially raising leverage and adding BIOS/BMC firmware exposure.

**Data note:** SEC.gov returned HTTP 403 on the raw 10-K; figures below are drawn from the FY2025 Form 10-K (filed 02/13/2026, FYE 03 Jan 2026) via search-surfaced excerpts and a BusinessQuant aggregation of the filing, plus the Q1 FY2026 10-Q and Q3 FY2026 press release.

---

## 1. Geographic Risk Map

FY2025 (FYE 03-Jan-2026, total revenue $523.26m). Foreign sales = **83%** of revenue (10-K).

| Country / Region | FY2025 Revenue | % of Total | YoY | Risk Level |
|---|---|---|---|---|
| **China (incl. HK)** | $273.25m | **52.2%** | +32.4% | **Very High** |
| Americas (largely US) | $102.76m | 19.6% | +1.5% | Low |
| Europe | $66.81m | 12.8% | — | Low |
| Other Asia (Taiwan, Korea, SE Asia) | $51.85m | 9.9% | +14.4% | Medium |
| Japan | $28.60m | 5.5% | −64.7% | Low |

**Concentration is deteriorating, not stabilising.** Per the Q1 FY2026 10-Q (quarter ended 04-Apr-2026): Asia = 78% of revenue, **Greater China = 64%**, Americas 11%, Europe 11%. China's share rose from 32.4% (FY2023) → 52.2% (FY2025) → 64% (Q1 FY2026). Scale matters: revenue has since re-accelerated to $291.0m in Q3 FY2026 (+118% YoY) with Q4 guided $325–345m, so a 64% China share now implies roughly **$200m+/quarter of Greater China revenue** — versus a $523m full-year FY2025 base. This is one of the highest China revenue concentrations in the US semiconductor universe.

**Channel concentration compounds the geographic risk.** Distributors were **84%** of FY2025 revenue (10-K) and **94%** in Q1 FY2026, with two large distributors dominating receivables (10-Q). Sales flow primarily through **Lattice Semiconductor Corp. and its wholly-owned Singapore subsidiary, Lattice SG Pte. Ltd.** (10-K) — meaning a large part of "China" revenue may be booked at the Singapore entity and shipped onward, so reported geography likely understates or obscures true Chinese end-demand.

**Supply chain:** fabless; wafer supply concentrated in Taiwan (TSMC-class foundries) with assembly/test in Asia. This creates a separate, non-diversifiable Taiwan Strait tail risk.

---

## 2. Top 3 Geopolitical Risks

### Risk 1 — US export controls / Entity List expansion reaching mid-range FPGAs or Lattice's distributor channel
**Probability: Medium (35–45% over 24 months) | Impact: High**

Lattice's own 10-K risk factors explicitly flag that the US has imposed export controls on semiconductor technology to China and that **"China has responded by implementing additional export controls on products exported from China,"** and that Beijing has built an **"unreliable entity list"** restricting listed companies' ability to trade in China. The controlling policy trajectory: BIS added 140 entities and expanded the advanced-computing/semiconductor FDP rules in its December 2024 action, and enforcement posture has hardened further (BIS enforcement surge; a $253m re-export/Entity List settlement setting a new benchmark for "item follows the end user" liability).

Two specific transmission channels matter for Lattice:
- **Product-scope creep.** Section 232's January 2026 tariff proclamation covered only advanced logic (TPP >14,000/20,800 thresholds), which Lattice's small/mid-range FPGAs sit below. But nothing in the export-control architecture limits future rules to advanced nodes — FPGAs are dual-use by nature (Lattice devices are widely used in defence, aerospace, comms infrastructure), and any extension of end-use or Entity-List restrictions to FPGA families would hit Lattice disproportionately because of its China mix.
- **Distributor diversion liability.** With 94% of revenue through distributors and 64% from Greater China, Lattice has limited line-of-sight to ultimate end users. This is precisely the fact pattern BIS pursues in re-export and diversion cases. A civil settlement or (less likely) a BIS denial order would be a both financial and reputational event.

### Risk 2 — Chinese retaliation: unreliable entity list, dual-use export controls, or de facto market access squeeze
**Probability: Medium (30–40%) | Impact: High**

Beijing's counter-architecture is now mature: export controls on gallium, germanium, rare earths and at least seven other critical materials between 2023–2026; a dual-use export control list effective December 2024; and the Nexperia episode demonstrating willingness to choke specific chip flows. China has also demonstrated the ability to delay export clearance administratively without formal action. Because AI-server and industrial demand is now Lattice's growth engine (Q3 FY2026: FPGA revenue +90% YoY "fueled by accelerating data center AI demand"), a Chinese "buy-local"/procurement directive aimed at US programmable-logic vendors would hit the highest-growth, highest-margin part of the mix. Evidence of partial de-escalation exists (China postponed rare-earth controls and Nexperia-related measures; Section 301 China chip tariffs delayed 18 months per the Jan-2026 Proclamation), which is why this is Medium rather than High probability — but the tail is severe and uncorrelated with Lattice's own conduct.

### Risk 3 — Section 232 broadening to all semiconductors and derivative products
**Probability: Low–Medium (30%) | Impact: Low near-term / Medium if broadened**

Proclamation 11002 (14-Jan-2026) imposed a 25% ad valorem duty effective 15-Jan-2026 on a **narrow** set of advanced logic chips (HTSUS 8471.50/8471.80/8473.30; TPP 14,000–17,500 or >20,800 bands), with use-based exemptions for US data centres, R&D, startups, consumer/automotive and civil-industrial applications. Lattice's devices fall outside those technical parameters, so **direct tariff exposure today is minimal**. The material point is what the Proclamation *signals*: Commerce found that imports in all three investigated categories threaten national security, stopped short of broad tariffs only to preserve negotiating leverage, and directed USTR/Commerce to pursue arrangements. Broader tariffs on semiconductors, SME and **derivative products** (i.e., boards and systems containing Lattice FPGAs, imported into the US) remain explicitly on the table. Note the Proclamation bars duty drawback and excludes covered goods from IEEPA reciprocal tariffs — implying a framework designed to be extended.

**Additional tail risks (not in top 3 but monitored):** Taiwan Strait disruption to wafer supply (catastrophic, low probability); CFIUS/outbound-investment rules affecting any future M&A; and post-quantum-crypto/firmware security regulation — Lattice is actively selling PQC-enabled FPGAs and Sentry 5.0 against US federal PQC migration deadlines beginning January 2027, which is a *tailwind* but also invites tighter certification and supply-chain-security requirements on the AMI firmware stack.

---

## 3. Legal & Regulatory Highlights

- **De Jaray et al. v. Lattice Semiconductor Corp.** (3:19-cv-86-SI, D. Or.) — trade-secret / misrepresentation dispute; second amended complaint filed 24-May-2023. **Lattice obtained a trial victory in February 2024** (per Steptoe LLP, counsel). Treated as resolved in Lattice's favour; no material remaining accrual identified.
- **Prior securities class action** — consolidated Oregon class action settled in principle for **$3.5m** (historic; immaterial). 
- **Current litigation:** No active securities class action, DOJ, SEC, FTC or international government investigation against LSCC surfaced in searches of filings and news. The FY2024/FY2025 10-K legal-proceedings disclosure references the de Jaray matter and ordinary-course IP matters rather than any regulatory enforcement. **Gap:** I could not read the FY2025 10-K "Legal Proceedings" note in full (SEC 403), so a low-probability unlisted matter cannot be excluded.
- **Regulatory perimeter for the business:** BIS/EAR export licensing (Lattice publishes product-level ECCN classifications), CBP tariff/end-use certification (if exemptions are claimed), China MOFCOM dual-use and unreliable-entity regimes, and — post-AMI — US cyber-supply-chain scrutiny of BIOS/BMC firmware used in servers. AMI's MegaRAC/BIOS stack also carries latent product-liability and critical-infrastructure-vulnerability litigation exposure typical of firmware vendors.
- **Approvals/conditionality:** The AMI deal was announced 04-May-2026 and closed 27-Jul-2026 — a ~12-week close implies no prolonged antitrust or national-security review, consistent with a US-to-US transaction.

---

## 4. Compliance Red Flags

1. **Distributor-mediated China concentration (highest-priority flag).** 94% distributor share + 64% Greater China revenue = structurally weak end-user visibility. Classic diversion/re-export risk into Entity-Listed Chinese customers, and a plausible BIS enforcement target. Lattice's controls environment (end-user screening through independent distributors) is the single most important compliance question for this name.
2. **FCPA / third-party anti-bribery.** Heavy reliance on independent distributors and reps in China and Asia, plus a Shenzhen customer summit with 700+ attendees — third-party and gift/hospitality risk is inherent. No FCPA matter identified.
3. **Encryption/PQC export classification.** Lattice's security-enabled FPGAs (Mach-N2, MachXO5-NX TDQ, Sentry) and AMI firmware are encryption-bearing items; mis-classification risk rises as the portfolio shifts to security-first products.
4. **Chinese counter-compliance obligations.** Any listing on Beijing's unreliable entity list or MOFCOM dual-use list would create conflicting legal obligations between US export rules and Chinese law — a genuine no-win compliance scenario that would force disclosure.
5. **No identified sanctions (OFAC/Russia) exposure**, but the same distributor network creates latent Russia/CIS diversion risk; not flagged in filings.

---

## 5. Overall Geopolitical / Legal Risk Rating: **HIGH**

**Rationale.** Legal and litigation risk is genuinely *low*: no active enforcement actions, no securities class action, a litigation win in the de Jaray matter, and a clean regulatory history. What drives the rating is the **geopolitical and trade-policy exposure**: 52% China revenue in FY2025 rising to 64% in Q1 FY2026, 83% foreign revenue, 94% distributor-mediated sales, a Taiwan-concentrated fabless supply chain, and an operating environment in which both Washington and Beijing are actively deploying export controls on semiconductors. The company sits on the wrong side of every one of those vectors simultaneously.

**What would change the rating:**
- *To Very High:* any BIS Entity-List/end-use rule extension to FPGA families; any BIS enforcement action or subpoena against Lattice or a top distributor; Chinese unreliable-entity listing; or announcement of broad Section 232 semiconductor/derivative tariffs without carve-outs.
- *To Medium:* China revenue share falling below ~40% (the AMI mix shift toward US/European server OEMs is directionally helpful), demonstrable end-customer-level export screening, and formalisation of the US–China April 2026 de-escalation into a durable truce.

**Key monitorables:** BIS rule-making docket (FPGA/mature-node scope); Commerce/USTR Section 232 follow-on actions and CBP end-use certification guidance; China MOFCOM dual-use and unreliable-entity list updates; Taiwan Strait developments; LSCC's FY2026 10-K geographic disclosure (due ~Feb 2027) — watch whether Greater China share stabilises or keeps climbing.
