# Nonfin Risk Analyst

- Symbol: RBRK
- Elapsed: 77.5s

---
## NON-FINANCIAL RISK ASSESSMENT — RUBRIK, INC. (NYSE: RBRK)

**Snapshot:** $23.1B market cap · $110.47/share (12/7/26) · Software–Infrastructure (data security/cyber resilience) · IPO 4/25/24 · 3,797 employees · CEO Bipul Sinha. Trailing revenue ~$1.65B (+38%), Subscription ARR $1.78B (+32%), GAAP net loss $(239.3)M TTM, fwd P/E ~189. Stock is **27% below its 10/28/26 record close of $136** and swung between $99 and $123 in the last five sessions.

---

### 1. Governance Quality Rating: **WEAK**

The board's individual caliber is high, but power is concentrated and the audit function has a related-party tilt.

**Evidence for Weak:**
- **CEO/Chairman duality.** Sinha is disclosed as "Chairman of the Board and CEO" (and 10%+ owner) — no independent chair, no disclosed lead independent director acting as counterweight. This is a textbook concentration-of-power flag, and it matters here specifically because Sinha is the public voice defending the guidance cut.
- **Founder/venture control.** Class A/Class B share structure; Sinha (~11.7M shares post-conversion) and CTO Nithrakashyap (~30.4M shares) hold large founder blocks, with Greylock XIV and Lightspeed as 10%+ holders. Effectively a founder-controlled company with a public float — minority holders have limited ability to check management.
- **Related-party presence on key committees.** Per the IR governance page, **Asheem Chandna (Greylock) sits on the Audit Committee**, and **Ravi Mhatre (Lightspeed) sits on the Compensation Committee**. VC directors whose funds are actively distributing the stock (Form 144s, recurring sales) sitting on audit and comp is a structural conflict. Compensation alignment cannot be judged as shareholder-aligned when the comp committee includes a pre-IPO sponsor.
- **One-way insider flow** (see §3) — no open-market purchases by any officer or director in the observable window, including at the August ~$74 low.
- **Revenue-opacity episode.** The "material rights" adjustment — which drove reported growth optics — was disclosed at the margin rather than as a headline metric until it collapsed. Management "left the selloff unexplained" (24/7 Wall St), then attributed the Q4 step-down to hardware mix on the call only after an analyst pressed.

**Mitigants:** Genuinely strong independents — John W. Thompson (ex-IBM chairman/VMware CEO), Mark McLaughlin (ex-Palo Alto Networks CEO), R. Scott Herren, Yvonne Wassenaar, Rakefet Russak-Aminoach (ex-Bank Leumi CEO). KPMG is independent auditor. 302 certifications are clean and unqualified. This is "quality board, captured chairmanship," not a captured board.

---

### 2. Regulatory Risk Summary: **MODERATE**

- **SEC enforcement:** None found. EDGAR full-text search returned **zero** SEC enforcement actions referencing RBRK. No DOJ, FTC, or antitrust matter identified.
- **Securities litigation — active and escalating.** Following the 11/30/26 8-K/earnings release, at least four plaintiff firms are soliciting claims: **Schall, Brown & Schwartz**, **Levi & Korsinsky**, **SueWallSt**, and a "SBS Law" campaign (12/4/26 Business Wire). Allegation: false/misleading statements and failure to disclose the material-rights revenue collapse. These are pre-suit investigations; a consolidated 10(b) complaint typically follows within ~60 days. *This is the single most likely near-term legal cost.*
- **IP litigation:** Commvault filed patent infringement suits against Rubrik and Cohesity (D. Del., ~2020, seven patents). Long-running; settlement/license status not verifiable from available sources — treat as a known but non-acute exposure.
- **No existential pending approvals** (no FDA/FCC-type gate). Government/public-sector customer base implies FedRAMP/procurement compliance obligations, not identified as a current issue.
- **Data privacy:** No GDPR/CCPA action identified against Rubrik.

---

### 3. Insider Activity Analysis: **HEAVILY NET SELLING — NO BUYING**

Every single open-market transaction by officers and directors in the observable window (May–Dec 2026) is a **sale**. There are **zero purchases**.

| Insider | Role | Est. sales (May–Dec '26) | Notes |
|---|---|---|---|
| A. Nithrakashyap | CTO / co-founder | **~$38.0M** | ~38,460 sh/month; **$18.9M block (225,087 sh) on 6/1** |
| J.W. Thompson | Director | **~$9.7M** | Disciplined 13,500 sh/month, every month |
| K.K. Choudary | CFO | **~$4.3M** | 10k/mo Sept & Aug + 28,000 sh ($2.3M) 7/15 |
| R. Mhatre / Lightspeed | Director | **~$0.9M** | Plus separate Form 144 distributions |
| Y. Wassenaar | Director | **~$0.75M** | Small, explicit **Rule 10b5-1** plan |
| **Total** | | **≈$53.7M+** | **$0 purchases** |

**Read-through:**
- Much of this is **mechanical and plan-based** (10b5-1, monthly cadence, vest-and-sell). That limits the informational content of any single sale — but not the aggregate signal.
- **The critical datapoint is the absence of buying.** The stock traded at ~$71–$80 in July–August 2026 and insiders still sold. After a 27% drawdown from the October high, no officer or director stepped in. That is a weak conviction signal from people with the best view of net new ARR trends.
- **Sinha's activity is conversion/gift, not sale**: 9/24–9/25/26 — 1,110,000 shares converted, 500,000 disposed "Other" (indirect), 55,000 gifted. Prior-year pattern (Sept 2025: 615,807 sold at $75.63 + 150,000 gifted) suggests an annual liquidity/lockup rhythm. Gifting large blocks is often estate/tax planning; it is not a bullish signal either.
- **Sponsor overhang persists** — Greylock/Lightspeed distribution programs cap upside and add supply.
- **Sell-side timing note:** Director sales on 12/1 (Thompson, $100.45) and 12/3–12/4 (Mhatre $119.89, Wassenaar $106.50) occurred *through* the volatility, consistent with preset plans rather than reactions.

---

### 4. Top Operational Risks

1. **Key-person and founder concentration.** The CEO is also Chairman and co-founder; the CTO is a co-founder holding ~30.4M shares and is visibly monetizing. Both are the strategic and cultural center of the company. There is no disclosed succession depth behind either. Loss of either is a step-change risk to product velocity and investor confidence.
2. **Third-party technology and channel dependency.** Deep and growing reliance on external platforms: AWS (two 2026 AWS Partner Awards; Apache Iceberg Protection for AWS; Blast Radius Investigation for AWS), **CrowdStrike** (closed-loop identity workflows), and — most acutely — **Anthropic**, whose Claude models power Rubrik Code Guardian and Agent Cloud. A pricing change, model deprecation, or service disruption at Anthropic, or a hyperscaler deciding to compete directly in backup/recovery, transmits straight into Rubrik's product roadmap and revenue.
3. **Execution risk from aggressive product proliferation, plus a hardware tail.** In one quarter the company announced Project Hourglass expansion (AHEAD, Trace3, WWT), Rubrik MCP, Code Guardian private preview, Iceberg Protection, and the CrowdStrike integration — a very wide simultaneous front. Separately, the legacy appliance business ("other revenue," hardware-heavy) fell from ~5% to ~2% of total and is the stated cause of the Q4 sequential revenue decline; it remains a low-margin supply-chain/tariff-exposed component with lumpy recognition.

*(Also: competition is intensifying — Commvault, Cohesity post-Veritas merger, Veeam, Dell, and Microsoft's native Azure Backup. Adjusted net new Cloud ARR grew only 17% vs. 36% Cloud ARR growth — the incremental-growth engine is slowing faster than the headline.)*

---

### 5. Reputational Risk Assessment: **ELEVATED**

- **Acute credibility paradox: a data-security vendor with its own breach history.** Rubrik was hit by the **GoAnywhere zero-day** (2023), with the Cl0p ransomware group naming the company on its leak site, and separately disclosed a **server compromise involving log files / "access information"** (customer data reportedly unaffected). For a company selling *cyber resilience and immutable backup*, its own security posture is the brand. Each incident is a live sales-cycle objection and a recurring press liability.
- **"Fraud investigation" press-release cluster.** Plaintiff-firm marketing (SueWallSt, SBS Law, Levi & Korsinsky) is currently circulating under the RBRK ticker in national wires (Business Wire, PR Newswire, GuruFocus, Morningstar). This is low-substance but high-velocity: it reaches retail investors directly, and it frames the guidance cut as possible fraud rather than conservatism — the most damaging available narrative.
- **Retail-momentum shareholder base.** Coverage skews heavily toward "could it still make you a millionaire?"-style pieces and Jim Cramer commentary, with the stock gapping ±15% on earnings. That shareholder register is unusually sensitive to narrative, amplifying drawdowns and inviting further litigation solicitation.
- **Management communication own-goal.** Reporting a beat-and-raise quarter and a 15% after-hours collapse while "leaving the selloff unexplained" is a self-inflicted credibility wound; the CFO's later clarification ("nothing to do with pull-forwards"; revenue growth will "lag Subscription ARR growth by a few points" in FY2028) confirms deceleration ahead.

---

### 6. Overall Non-Financial Risk Rating: **MODERATE**

Financial momentum is real — 32% ARR growth, 119% NRR, $96M quarterly FCF, $1.78B cash — and there are no enforcement actions, restatements, or disclosed material weaknesses in the record I could retrieve. But the non-financial risk stack is heavier than for a typical large-cap software name: **founder-controlled governance with CEO/Chairman duality, a related-party audit committee, unanimous insider selling with zero buying, an active securities-litigation cluster, and a data-security vendor that has itself been breached.** These do not threaten solvency; they threaten multiple and credibility.

I would move this to **HIGH** on any of: a formal 10(b) class action being filed with scienter allegations naming Sinha and Choudary; any SEC informal inquiry or subpoena; a restatement or ICFR material weakness tied to material-rights recognition; or a further material "material rights" true-up.

---

### 7. Red Flags Requiring Escalation

1. **🚩 Flagged — Revenue quality / potential accounting optics (fraud indicator, watch-level).** "Material rights" — accounting credits from migrating legacy customers to cloud subscriptions — collapsed from **$24.5M (Q3 FY26) to $5.1M (Q3 FY27)**, roughly 7% of the prior-year quarter's revenue. Reported Q3 growth of 32% became 40% "normalized." The company beat consensus by 7% on a headline number flattered by *normalization framing*, then guided Q4 **below** the quarter just reported — sequentially down in what should be the seasonally strongest quarter. This is not evidence of fraud, but it is precisely the pattern plaintiffs will build a 10(b) case on, and it is the reason to scrutinize FY2026 comparatives and the FY2026 10-K revenue-recognition disclosures closely. **Needs a forensic read of the 10-K/10-Q revenue footnote — I could not retrieve it (see gaps).**
2. **🚩 CEO/Chairman duality + founder voting control + VC directors on Audit and Compensation committees.** No independent chair; no visible mechanism for minority shareholders to check management on compensation or disclosure.
3. **🚩 Zero insider purchases across a 27% drawdown, alongside ~$54M of planned sales.** In isolation, mechanical. In aggregate, with the CTO's $18.9M June block and the sponsor distribution programs, it signals a leadership team that sees the risk/reward as asymmetric in the other direction.
4. **🚩 Active securities plaintiff-firm cluster (4+ firms)** following the 11/30/26 8-K, with a 10(b) complaint likely within ~60 days. Track docket entry as the trigger for re-rating.
5. **🚩 Own-breach history at a cyber-resilience vendor** (GoAnywhere/Cl0p 2023; "access information" server compromise) — recurring brand and sales-cycle liability.
6. **⚠️ Growth-engine deceleration beneath a strong headline:** net new ARR +25% vs. total ARR +32%; adjusted net new Cloud ARR only +17%; non-GAAP gross margin down 160bp to 81.2%; CFO guiding FY2028 revenue growth to lag ARR. The 189x forward P/E has no cushion for this.

---

### Data gaps (honest disclosure)
- **10-K risk factors and DEF 14A unavailable** via the filing tool ("No 10-K / No DEF 14A found"); SEC.gov direct fetches returned HTTP 403. Governance detail is sourced from the IR governance page and Form 4 metadata, not the proxy text — **board independence percentages, exact dual-class voting ratio, and executive comp metrics remain unverified.**
- **No material-weakness determination confirmed either way** — the clean 302 certification is consistent with, but not proof of, effective ICFR.
- **Commvault patent suit current status unknown** (filing dates from 2020).
- **Peer tool returned broad-sector mega-caps** (MSFT, NVDA, AVGO) rather than direct comparables; true comps are Commvault (CVLT), Cohesity (private, post-Veritas), Veeam (private), and Dell — no multiples comparison performed.
- **EDGAR enforcement search returned empty**, which I treat as "no known action" rather than proof of no inquiry (informal SEC inquiries are not publicly indexed).
