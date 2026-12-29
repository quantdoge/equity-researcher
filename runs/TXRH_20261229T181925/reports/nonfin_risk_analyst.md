# Nonfin Risk Analyst

- Symbol: TXRH
- Elapsed: 71.0s

---
# Texas Roadhouse, Inc. (TXRH) — Non-Financial Risk Assessment
**As of late December 2026 | Price $183.22 | Market cap ~$12.0B | 101,000 employees | Louisville, KY**

---

## 1. Governance Quality Rating: **ADEQUATE** (trending weaker)

**Positives**
- Board of 9: seven independent directors, one non-independent/non-employee, one executive director (CEO Morgan) — a genuine independent majority, not a controlled or founder-dominated board.
- Recent refresh with independent additions (e.g., Elizabeth K. Ingram), and orderly post-founder transition (W. Kent Taylor, founder/Chairman, died in 2021).
- CEO pay is 78% equity ($8.4M of $10.8M in FY2025 stock awards) — mechanically shareholder-aligned.
- No going-concern, no restatement, no material weakness disclosed; Q3 2026 10-Q carries clean SOX 302 certifications from Morgan as PEO.

**Concerns**
- **CEO/board-leadership blending.** Morgan holds both CEO and *Executive Vice Chairman* (title created August 2025). Elevating a sitting CEO into board leadership narrows the management/oversight gap — the classic duality problem in softer form.
- **Compensation optics.** CEO total pay rose **75% to $10.8M** in FY2025, in a year that preceded a ~25% peak-to-trough shareholder drawdown. CEO-to-median-employee ratio is **527:1** (median pay $20,524, 28 hrs/week) — a reputational and proxy-advisor (ISS/Glass Lewis "pay versus performance") flashpoint.
- **Finance leadership churn.** The FY2026 proxy names D. Christopher Monroe as *former* CFO, Keith Humpich as *former interim* CFO, and Michael Lenihan as current CFO with only a partial-year stub ($534K). Three occupants of the top finance seat inside roughly two years is a control-environment watch item — not evidence of impropriety, but it raises the bar for audit-committee scrutiny.

---

## 2. Regulatory Risk Summary: **MODERATE–ELEVATED**

- **SEC/DOJ:** No enforcement actions, investigations or litigation releases referencing TXRH found in EDGAR full-text search. Clean on securities-regulatory front.
- **Employment/labor — the recurring theme.** A pattern, not a one-off: a **$12M EEOC age-discrimination settlement** (one of the agency's largest restaurant accords), a **$5M wait-staff class action settlement** (nine restaurants, tip/wage practices), and a **$1.4M sexual-harassment settlement** at an Ohio franchisee. With 101,000 employees across ~1,600+ units, wage-and-hour, tip-credit and discrimination exposure is a structural, recurring cost of doing business — and franchisee conduct is now attributable to brand reputation.
- **Labor relations:** An NLRB case (Region 14, 14-CA-101990) exists; union penetration in casual dining remains low, but 2026 NLRB precedent on protected concerted activity (salary-sharing discharges) raises organizing-risk sensitivity.
- **Data privacy — newly elevated.** The December breach claim (below) creates exposure under state breach-notification statutes, CCPA/CPRA and (for international units) GDPR. If the claimed card data (tokens with CVV/AVS) is real, that implies **PCI-DSS non-compliance** — inviting card-network fines, state AG inquiry and class litigation.
- **No pending FDA/FCC/antitrust approvals** of consequence. Menu labeling, tip credit and state minimum-wage legislation remain live, state-by-state variables.

---

## 3. Insider Activity Analysis: **BEARISH SIGNAL — 12 sellers, 0 buyers**

Trailing 12 months (Form 4s through Dec 5, 2026): **46 filings, 64 transaction rows, 12 distinct insiders, 21 open-market sales totalling ~$10.7M, and ZERO open-market purchases.**

| Insider | Role | Shares | Value | Date |
|---|---|---|---|---|
| Gerald L. Morgan | CEO / Exec. Vice Chair | 5,000 | $990K | Dec 4, 2026 |
| Curtis Warfield | Director | 1,316 | $250K | Nov 12, 2026 |
| Gerald L. Morgan | CEO | 15,000 | $3.03M | Aug 21 @ $202.17 |
| Gregory N. Moore | Director | 3,000 | $625K | Aug 14 |
| Donna Epps / Hugh Carroll / L.P. Marshall | Directors / CGO | 500–820 ea | ~$100–170K | Aug 19–28 |
| Hernan Mujica | CTO | 5,000 | $850K | Mar 13 |
| Regina Tobin | President | 4,450 | $761K | Mar 20 |

- **CEO total: ~30,000 shares / ~$5.9M across four separate sales** — the single largest source of insider supply, and executed in tranches (Jan, Jan, Aug, Dec) rather than one diversification event.
- **Timing is the concern.** The CEO's 15,000-share sale on Aug 21 at $202.17 and Director Moore's 3,000 shares at ~$208 on Aug 14 both landed within days of the mid-August top (~$212) and two weeks before the hoax-driven slide to ~$156. Only a minority of recent sales are reported as Rule 10b5-1 pre-arranged. This is not proof of improper conduct — but a cluster of discretionary sales immediately ahead of a 25% drawdown demands disclosure review.
- **No insider bought the dip** at $156–165 in late September, despite management publicly calling the hoax a "proven hoax." That is the loudest non-financial signal in this file: insiders with the best information did not put personal capital behind their own recovery narrative.

---

## 4. Top Operational Risks

1. **Beef/commodity concentration — the dominant, uncontrollable risk.** Commodity inflation ran **7.9% in Q3 2026** (above guidance), with ~7% forecast for FY2026 and ~5% still expected in Q4. US cattle inventories sit near **multi-decade lows** after drought-driven herd liquidation, a multi-year biological cycle that cannot be hedged away quickly. Management took only **~1.9% menu price** in April 2026 — deliberately absorbing margin to protect traffic. An essentially single-protein brand concept (steak-centric) with limited pricing headroom is structurally exposed through at least 2027.
2. **Cybersecurity — active, unconfirmed, potentially severe (NEW, Dec 2026).** The **Inception ransomware group listed TXRH on its leak site on Dec 2, 2026**, claiming ~70GB including 57M order records (2023–26), 27.4M CRM profiles (25.5M unique emails, 16.6M names), 16.5M phone numbers, 66K street addresses, **18.3K card tokens with brand/last-4/CVV/AVS**, and **40GB of corporate OneDrive**. Alleged vector is a third-party ordering platform; the group set a Dec 4 deadline (passed). The company has not publicly confirmed the incident, and TXRH filed an 8-K on Dec 22, 2026 whose content I could not retrieve. **Treat as unverified but high-consequence.** Two aggravating details: third-party/vendor concentration in the ordering stack, and claims touching corporate file shares (OneDrive) — not just a marketing database.
3. **Key-person and store-level execution dependency.** Morgan is a 29-year insider now holding CEO *and* board-leadership roles; the finance seat has turned over three times; and the operating model rests on a managing-partner system where restaurant-level leaders are "compensated off their restaurants." That model is a performance asset and a concentration risk — it makes service consistency hostage to individual partner quality and attrition.
4. *(Also monitor)* New-unit growth, international expansion and a five-brand portfolio (Texas Roadhouse, Bubba's 33, Jaggers, et al.) add multi-concept complexity while the core brand is under cost and reputational pressure.

---

## 5. Reputational Risk Assessment: **HIGH**

**This is the most instructive non-financial event in the file: a hoax was weaponized into a 25% drawdown.**

- In **August 2026**, a fabricated Facebook post ("Nancy Smith") claimed TXRH employees planned to racially contaminate Black customers' food. It spread on TikTok and X; the company engaged a third-party online forensics firm, found **zero evidence** the conduct, the alleged group, or any employee connection existed, and publicly labeled it a proven hoax by Aug 27.
- **Damages were real regardless of falsity.** Monthly comps: **July +5.9%, August +6.8%, September +1.0%** — a ~580bp collapse in the attacked month. Q3 comps still finished +4.3% with traffic +0.7%. Consumer Edge data showed new-customer acquisition of 7.2% versus 8.1% a year earlier, indicating lapsed-trial damage beyond existing loyalists.
- **Recovery is underway but slow:** +1.5% comps in the first five weeks of Q4 (including a 30bp Halloween calendar drag), with management citing sequential weekly improvement and "absolutely, our sales are coming back." Peak-to-trough equity decline exceeded 20% (from ~$212 in mid-August to ~$156 by Sept 30).
- **Structural lesson:** TXRH's core asset is *trust* — "Legendary Food, Legendary Service," family-and-community positioning. That asset can be impaired in 72 hours by an anonymous post with no legal remedy, and defense costs (forensics, marketing, comp) are real while the attacker bears none.
- **Compounding layer:** the December ransomware claim, if confirmed even partially, converts a reputational episode into a **privacy/consumer-trust crisis** in the same fiscal year — while the brand is still rebuilding traffic. Media framing has already shifted from "hoax victim" to "breached company."

---

## 6. Overall Non-Financial Risk Rating: **HIGH**

Rationale: no fraud indicators, no SEC/DOJ enforcement, an independent-majority board, clean certifications and no restatements argue against Critical. But three independent, simultaneously live risks — **unresolved material cyber-extortion claim, multi-year beef cost shock with limited pricing power, and demonstrated vulnerability to viral disinformation** — plus a **unanimous insider selling pattern with zero buys** and executive-pay optics at 527:1, together justify a High rating. The financial statements do not price any of this.

---

## 7. Red Flags Requiring Escalation

1. **⚠️ CRITICAL — Dec 2, 2026 ransomware claim (Inception).** Verify immediately: (a) contents/purpose of the **Dec 22, 2026 8-K**; (b) whether TXRH has received a supply-chain/third-party notice; (c) whether card data including **CVV** was genuinely stored (a PCI-DSS violation with card-network and state-AG consequences); (d) 8-K Item 1.05 materiality assessment timing vs. the Dec 2 leak-site listing — a disclosure-timing gap of ~20 days is itself a securities-law question. **Do not underwrite until the company speaks.**
2. **⚠️ Insider selling cluster.** 12 insiders, 21 sales, **$0 purchases** in 12 months; CEO sold 15,000 shares at $202 on Aug 21, days before a 25% decline; insiders declined to buy at $156. Review 10b5-1 adoption dates for the Aug sales — if any plan was adopted or modified shortly before the sales, escalate to compliance.
3. **⚠️ CFO churn.** Monroe → Humpich (interim) → Lenihan within roughly two years, alongside the addition of a director with prior management ties. Request the audit committee's rotation rationale and any disclosed disagreements (Item 4.01 8-Ks).
4. **⚠️ Pay-vs-performance.** +75% CEO comp and a 527:1 ratio into a drawdown raises "say-on-pay" and proxy-advisor risk at the 2027 annual meeting.
5. **⚠️ Employment-litigation pattern.** $12M EEOC + $5M wage class + $1.4M harassment settlements signal systemic, not incidental, people-practices exposure at 101,000 employees — and franchisee conduct is now brand-attributable.
6. **Watch — recovery durability.** If Q4 comps fail to re-establish the ~5–6% pre-hoax run rate, the reputational damage is structural rather than transient, and the September 1.0% print becomes the base case.

---

**Data gaps (disclosed):** No 10-K or DEF 14A text was retrievable through the filings tool (returned "not found" despite their existence); EDGAR 8-K documents were blocked (403); beef/commodity and comp detail is sourced from third-party aggregators (tracefour, gloom.sh) and press reporting rather than primary filings; the ransomware claim remains **unverified by the company**. Insider values and proxy comp figures should be re-confirmed against original Forms 4 and the April 10, 2026 DEF 14A before use in the memo.
