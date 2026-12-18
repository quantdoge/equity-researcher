# Short Analyst

- Symbol: CRDO
- Elapsed: 76.5s

---
I have what I need. Writing the forensic assessment now.

---

# CRDO — Forensic Short-Seller Analysis

**Credo Technology Group Holding Ltd** · Semiconductors · Price $102.61 (18-Dec-26) · Mkt cap $19.40B · Beta 3.34
Peak $302.52 (22-Jun-26) → low $83.52 (14-Dec-26) = **-72%**, now -66% from peak

---

## 1. Earnings Quality Assessment

### Rating: **MEDIUM** — clean accrual accounting, but deteriorating cash conversion and a structurally aggressive non-GAAP presentation

This is the most important conclusion of the whole exercise, and it cuts against a reflexive bear stance: **CRDO is not committing accounting fraud.** The accrual accounting is pristine, cash backs the earnings, the receivables trend is anti-manipulation, and the balance sheet is a fortress. Anyone shorting this as a fraud is going to get carried out.

What is genuinely poor quality is the *economic* earnings, not the *reported* earnings:

| Metric | FY2024 | FY2025 | FY2026 | Q1 FY27 | Q2 FY27 |
|---|---|---|---|---|---|
| Accruals ratio | -0.102 | -0.016 | **+0.0035** | — | — |
| Cash conversion (OCF/NI) | n/a (loss) | 125% | **98.3%** | **69.7%** | **97.3%** |
| FCF conversion (FCF/NI) | n/a | 56% | **86.2%** | 64% | **77.6%** |
| SBC / revenue | 20.2% | 17.7% | 13.7% | **18.4%** | **18.9%** |
| GAAP gross margin | 61.9% | 64.8% | 68.0% | 64.5% | **63.9%** |

The composite quality score is **50/100** — mid-pack. The drag is entirely SBC and working capital, not accruals.

---

## 2. Key Red Flags Found

**R1 — Extreme, worsening customer concentration (existential risk)**
Q2 FY27 10-Q: **Customer A = 51% of revenue**, up from 16% a year earlier. Customer B = 21% (was 64%). **Top two = 72% of revenue.** On an end-customer basis, one end customer is 51% with two others at 12% each. FY2026 10-K: top 10 ≈ 90% of revenue; end-customer basis 33% / 32% / 19%. Concentration is not diversifying — it is *consolidating into a single counterparty*. If that one customer dual-sources to Astera Labs/Marvell, or in-sources, over half the revenue disappears.

**R2 — Single product family, single foundry, single end market**
The 10-Q states AEC shipments "contributed over **90% of the increase in revenue**" in the quarter and >85% for the six months. All wafers come from **TSMC in Taiwan** ("we rely on TSMC in Taiwan as the foundry for all of our semiconductor products"). So the entire thesis reduces to: one copper cable product, sold mostly to one customer, fabbed at one foundry, into one end market (AI datacenter capex). That is the definition of a fragile revenue stream.

**R3 — Inventory days up 37 days in three quarters, with write-downs up 4.5x**

| Quarter | Revenue | COGS | Inventory | Inv. days | DSO |
|---|---|---|---|---|---|
| Q2 FY26 (Nov-25) | $268.0M | $87.0M | $150.2M | 157.1 | 83.2 |
| Q3 FY26 (Jan-26) | $407.0M | $128.1M | $208.0M | **147.7** | 54.4 |
| Q4 FY26 (May-26) | $437.0M | $138.9M | $250.8M | 164.2 | **48.6** |
| Q1 FY27 (Aug-26) | $479.0M | $169.9M | $313.1M | 167.7 | 54.9 |
| Q2 FY27 (Oct-26) | $540.2M | $195.2M | **$397.2M** | **185.2** | **65.0** |

*(91-day fiscal quarters)*. Inventory days +37.5 off the Q3 FY26 low; DSO +16.4 days. Simultaneously, **inventory E&O write-downs hit $36.1M in H1 FY27 vs $8.1M a year ago — a 4.5x increase.** You do not take a 4.5x step-up in obsolescence charges while being genuinely supply-constrained. This is the signature of either (a) demand forecasting gone wrong, or (b) a copper→optics product transition stranding copper inventory. The company's own 10-Q cites "increased write-downs for excess and obsolete inventories" as a cause of the margin decline.

**R4 — Working-capital-funded growth**
Since 2-May-26, revenue grew **+23.6%** while receivables grew **+65.3%** and inventory **+58.4%**. Q2 FY27 working capital was a **-$164.3M** drag against $157.0M of net income. H1 FY27: OCF $243.0M vs NI $286.4M (85%). The business is now consuming balance sheet to produce reported growth. *(Fair counter: mix shift toward a mega-cap hyperscaler plausibly explains longer payment terms — I cannot rule this out from the filings.)*

**R5 — Margin structure is eroding, and the erosion is structural, not one-off**
Q4 FY26 GAAP GM 68.2% → Q1 FY27 64.5% → Q2 FY27 63.9%. **-430bp in two quarters.** Guidance is 64-66% and non-GAAP adjusted GM slipped to 67.6% from 68.0%. The 10-Q attributes it to three things, all of which are recurring: acquired-intangible amortization, E&O write-downs, and equity compensation. Critically, **~370bp of the gap between GAAP (63.9%) and adjusted (67.6%) is acquisition amortization that management asks you to ignore** — on a business it just bought. Meanwhile the lower-margin ZeroFlap optical ramp is only beginning.

**R6 — $1.3B DustPhotonics acquisition at the cycle peak; 45% of equity is now goodwill and intangibles**
May-28-26, total consideration **$1.3B**: $769.6M cash, $169.1M shares, **$310.0M contingent earn-out**. Goodwill $986.7M + intangibles $364.3M = **$1.351B**, or **45% of $2.98B total equity**. This is a capital-allocation red flag on two counts: (i) it is an implicit admission that the **copper AEC moat is time-limited** — the company paid 1.0x FY26 revenue for an optical hedge; (ii) a $310M earn-out creates a powerful incentive to hit near-term numbers, precisely when margins and inventory are deteriorating.

**R7 — SBC at 19% of revenue; dilution compounding**
Q2 FY27 SBC **$102.0M = 18.9% of revenue**. Six-month SBC $190.0M against six-month operating cash flow of $243.0M — **stock pay consumes 78% of operating cash flow.** Ordinary shares 171.2M (May-25) → 188.9M (Oct-26) = **+10.3% in 18 months**, plus $169.1M of shares issued for DustPhotonics and a further $310M of contingent consideration potentially payable. Piotroski flags this explicitly (F7 "no dilution" = fail).

**R8 — Take-or-pay commitments hard-wire the inventory build**
$302.2M of unconditional purchase commitments to foundry/manufacturing vendors, **all due within the remainder of FY2027**, plus $113.7M of refundable capacity deposits. Combined with the earn-out, management has locked in supply commitments that must be absorbed. If the 51% customer slows, this converts straight into more E&O charges.

---

## 3. Beneish M-Score and Accruals Analysis

**Raw M-Score: +0.063 — "HIGH RISK — likely manipulator" (>-1.78)**

I do not believe this reading, and I want to be explicit about why, because a careless short-seller would hang the entire thesis on it and be wrong:

| Index | Value | Direction | Interpretation |
|---|---|---|---|
| DSRI | **0.471** | *Anti-manipulation* | Receivable days **fell** sharply — the opposite of channel stuffing |
| GMI | 0.952 | Mild concern | Gross margin slightly worse |
| AQI | **3.519** | Mechanical | Driven entirely by DustPhotonics goodwill/intangibles, not expense capitalization |
| SGI | **3.057** | Mechanical | Sales grew **+206%**. This alone drives most of the score |
| DEPI | 1.011 | Neutral | — |
| SGAI | **0.608** | *Anti-manipulation* | SG&A fell as % of sales (operating leverage) |
| LVGI | **0.641** | *Anti-manipulation* | Leverage fell |
| TATA | **0.0035** | *Anti-manipulation* | Total accruals essentially **zero** |

**Four of eight indices point away from manipulation**, and the two that generate the flagged score (SGI, AQI) are pure hypergrowth/acquisition artifacts of a model calibrated on stable firms. On DSRI specifically — the single most predictive index for revenue manipulation — CRDO scores in the *cleanest* decile. On annual data the receivables growth vs revenue test returns **red_flag: false** (AR +43.9% vs revenue +205.7%).

**Verdict: the Beneish flag is a false positive.** The correct manipulation-adjacent concern is not fraud but **presentation**: management's non-GAAP metrics strip out $20M+/quarter of acquisition amortization, E&O charges and SBC to present a 67.6% gross margin and roughly double the GAAP EPS. That is aggressive but legal and disclosed.

**Accruals ratio: +0.0035** (threshold for concern: >0.05). Effectively zero. Cash conversion 98.3% for FY26. No earnings-quality problem in the accounting sense.

---

## 4. Competitive Threat Assessment

**The moat is real but time-limited — and the company just told you so with $1.3B.**

*Structural threat: copper is a bridge, not a destination.* Credo's AEC franchise monetizes copper's cost/power advantage for intra-rack scale-up links. As lane rates move past 200G and reach extends, the physics increasingly favour optics — co-packaged optics and silicon photonics. Credo's own DustPhotonics purchase is the tell: rather than defend copper, it bought a sub-scale optical entrant to hedge. Competing there means fighting **Broadcom, Marvell, Coherent, Lumentum and TSMC's own CPO ecosystem** — a vastly harder competitive set than copper AECs.

*Direct competition is intensifying.* Astera Labs has extended from PCIe/CXL into AECs; Marvell sells AECs and retimers at scale; Broadcom bundles copper into its switch platforms; Nvidia controls NVLink copper for its own racks. Credo's differentiator was SerDes energy efficiency — but competitors are closing, which is exactly what -430bp of gross margin in two quarters looks like.

*The margin math is unforgiving.* At a $2.6B run-rate, every 100bp of gross margin = ~$26M of gross profit ≈ 4% of FY27E GAAP net income. A 500bp slide to the high-50s — entirely plausible as optics mix ramps and AEC pricing commoditizes — removes roughly 20% of earnings before any volume shortfall. And volume shortfall is the real tail risk: 51% of revenue in one customer.

*Counterweight (the bull case, stated fairly):* AEC is not a commodity yet. Credo's SerDes/DSP IP and its ZeroFlap reliability engineering give it a genuine technical lead in a segment where hyperscalers are desperate for power efficiency. Q3 FY27 guidance of **$645–655M implies +19–21% QoQ** — that is *sequential acceleration* from +12.8%, not deceleration. The order book is not rolling over on the company's own numbers. Note also the end-customer count is broadening (two other end customers at 12% each; FY26 end-customer split 33/32/19), which is the right direction.

---

## 5. Management Red Flags

- **Insider filings are dense and one-directional in timing.** 20 Form 4s between 5-Oct-26 and 15-Dec-26, including **nine on a single day (14-Oct-26)**. Filing density of that kind on a single date is characteristic of coordinated 10b5-1 plan sales. I could not verify buy/sell direction within the tool budget — treat as a *flag*, not a finding. But note the timing: the cluster sits after the 2-Sep earnings gap and through the collapse from $302 to $84.
- **Acquisition at the top.** Paying $1.3B (with a $310M earn-out) for DustPhotonics three weeks after the stock peaked is textbook pro-cyclical capital allocation.
- **Metric framing.** A 370bp GAAP-to-adjusted gross margin gap built on acquired-intangible amortization while guiding on the adjusted figure; ~19% of revenue paid in stock while buybacks ($45M over two quarters) partially mask dilution.
- **Guidance credibility.** FY26's "blowout" print was met with a 19% after-hours drop, and the Sept and Dec reactions both gapped the stock sharply. The market has stopped paying for beats — a classic late-cycle signal.
- **No auditor change, no restatement, no related-party exposure, no material litigation disclosed.** To be fair:
