# Short Analyst

- Symbol: AKAM
- Elapsed: 80.8s

---
## Forensic Short-Seller Workup — Akamai Technologies (AKAM)

**Price ~$107 / Market cap ~$15.5B / Net debt ~$2.7B (see caveat) / EV ~$18B**

First, a framing correction that matters: this is **not** an accounting-fraud story. The numbers are clean. The bear case has to be earned on **capital allocation, customer concentration, and quality of earnings** — and the picture changed materially in 2026 when Akamai signed a $11.6B, seven-year Anthropic cloud contract. That deal drives both the bull and bear case.

---

### 1. Earnings Quality Assessment: **MEDIUM** (not Fraudulent Risk)

| Metric | Value | Read |
|---|---|---|
| Beneish M-Score | **−2.837** | Low manipulation risk (well below −2.22) |
| Accruals ratio | **−0.093** | Negative = conservative, cash-backed |
| Cash conversion (OCF/NI) | **3.36x** | Flattered by D&A (157% of NI) |
| Piotroski F-Score | **5** | Deteriorating: ROA↓, leverage↑, GM↓, turnover↓ |
| Receivables vs revenue (FY25) | AR +9.1% vs rev +5.4% | Mild flag; DSO 66.6→68.9 days |
| Altman Z-Score | **1.556 — Distress zone** | Leverage-driven |

The accounting itself passes forensics: no accrual build, no revenue-recognition anomaly, no auditor issues, goodwill flat at $3.82B (no serial impairment). But **trailing earnings quality scores are now stale** — they use FY2025, which predates the capex regime change. On a forward basis, quality of earnings collapses because **free cash flow goes negative**.

---

### 2. Key Red Flags Found

**RF1 — Free cash flow has turned structurally negative.**
9M 2026 FCF = **+$49M**; Q3 2026 alone was **−$172M**. Q4 2026 capex is guided at **$2.445–2.645B**. That implies full-year 2026 FCF of roughly **−$2.0B, or ~13% of market cap burned in one year**. Critically, even *excluding* the ~$1.7B memory pre-purchase, underlying FY2026 FCF is approximately **−$350M**, because capex ex-prepay (~$1.8–2.0B) now exceeds operating cash flow (~$1.5–1.6B).

**RF2 — Capex/Depreciation disconnect → the D&A shock is still ahead.**
FY2026 capex $3.46–3.66B vs D&A ~$750M — a **4.7x ratio**. Capex/revenue goes from **19.5% (2025) → ~42% ex-prepay (2026)**. The depreciation of this asset base has barely begun. GAAP operating margin has already compressed 13.5% (FY25) → **9.7% (Q3'26)**; this gets worse, not better.

**RF3 — Revenue is accelerating while earnings are declining.** This is the tell that incremental economics are poor:
- Revenue: +6% YoY (Q3'26)
- GAAP operating income: **−35% YoY** ($166M → $109M)
- Non-GAAP EPS: **$1.77, DOWN 5% YoY**
- Gross margin: 64.6% (2020) → 58.9% (2025) → **55.0% (Q3'26)** — a 965bp, six-year slide that is *accelerating*
- Consensus confirms it: FY2027 revenue +20% but FY2027 EPS $6.90 vs FY2026 $6.57 = **+5% EPS growth on 20% revenue growth**

**RF4 — Existential single-customer concentration.** Of $14B in 2026 CIS commitments, **$11.6B (83%) is one counterparty: Anthropic**. The 2028 ">$7B revenue" outlook explicitly assumes no additional Anthropic orders. An unrated, cash-burning AI lab now determines Akamai's growth narrative — and Akamai is financing their compute buildout off its own balance sheet.

**RF5 — $1.7B memory pre-purchase at what looks like a cyclical peak.** Look at the peer data: Micron at **$770B** and SK Hynix at **$885B** market cap — that is a historic memory supercycle top, not a normal market. Akamai is pre-buying $1.7B of DRAM/HBM ahead of need. A 30% memory price normalization = **~$510M inventory write-down ≈ one full year of GAAP net income**. This is the Cisco 2001 playbook (Cisco took a $2.2B inventory charge that preceded an 80% drawdown).

**RF6 — Buybacks halted and dilution is resuming.** Q3 2026 repurchases: **$0**, after $800M in FY2025 and ~$616M YTD 2026. Diluted shares: 147.0M (Q4'25) → **151.2M (Q3'26), +2.9%**. The company bought back $800M/yr at ~35x GAAP earnings, then stopped the moment cash was needed.

**RF7 — SBC is now ~100% of net income.** FY2025 SBC $459M vs net income $452M; Q3 2026 SBC $132M/quarter (~$528M annualized, 11.8% of revenue). The FY2026 non-GAAP EPS guide of $6.47–6.68 sits against GAAP EPS of ~$2.70 — a **~$3.80/share (~$550M) gap** made up of SBC and intangible amortization. Investors capitalizing $6.60 are capitalizing a number that excludes the company's largest real cost.

**RF8 — Delivery franchise is shrinking while the balance sheet is levered into a new one.** Delivery & Other Cloud Apps: $391M, **−3% YoY**, guided mid-single-digit decline. Security decelerating: +9% (Q3'26) vs +10% (Q2'26). The cash cow funding the buildout is melting.

---

### 3. Beneish & Accruals Detail

`DSRI 1.034 | GMI 1.007 | AQI 1.030 | SGI 1.054 | DEPI 1.131 | SGAI 1.060 | LVGI 1.070 | TATA −0.093`

Every index is benign; **TATA of −0.093 is the strongest possible signal** (cash earnings exceed reported earnings). Accruals ratio has been negative and stable for four years (−0.081 to −0.098). **Conclusion: management is not manipulating reported numbers.** They are, however, increasingly relying on non-GAAP framing — which is legal but materially misleading if taken at face value. The forensic risk here is *disclosure* risk (what "commitments" and "75% adjusted EBITDA margin" actually mean), not *fraud* risk.

---

### 4. Competitive Threat Assessment — **Severe, and worsening**

- **Legacy CDN is commoditised.** Six straight years of gross margin contraction (64.6%→55.0%) is the arithmetic of lost pricing power against hyperscaler edge (CloudFront, Cloudflare) and customer in-sourcing (Netflix Open Connect). Delivery at −3% is the visible symptom.
- **CIS/Compute is subscale.** At $109M/quarter (~$436M/yr, ~10% of revenue) Akamai is a rounding error against AWS/Azure/GCP. It is spending more than **3x the segment's annual revenue on capex**. The Anthropic deal doesn't fix subscale — it converts Akamai into a **single-tenant GPU/memory lessor**, competing on capital cost against CoreWeave and the hyperscalers, who have cheaper capital. The correct comp is **not** Cloudflare (asset-light, 75% GM) — it is **a leveraged neocloud with a melting CDN attached**.
- **Security is the real franchise** ($622M/qtr, ~$2.5B/yr) but is decelerating to high-single-digits against Palo Alto, CrowdStrike, Cloudflare and Zscaler. It is no longer able to carry group growth.

---

### 5. Management Red Flags — **Moderate**

1. **Capital allocation whipsaw**: $2.0B+ of buybacks (2023–25) at high multiples, halted immediately in Q3 2026; simultaneously adding $2.27B of debt in FY2025. Buying high and stopping at the bottom.
2. **Non-GAAP dependency**: ~55% of guided "EPS" is add-backs (SBC + amortization). "75% adjusted EBITDA margin" on the Anthropic deal excludes the depreciation of the very assets that generate it — an economic margin likely closer to 40%.
3. **Guidance credibility**: FY2025 Q4 earnings (Feb 2025) triggered a −22% single-day gap; Feb 20, 2026 another −14% on 15.8M shares. Volatile, promotion-tinged disclosure.
4. **Form 4 activity**: heavy filing clusters on 2026-05-14 (~9 filings) and 2026-11-13 (~4 filings, immediately after the +16% Q3 beat) — consistent with scheduled plan sales into strength. **Caveat: I could not verify transaction direction or net insider flows; the tool returned filing metadata only.**
5. **Not a red flag**: no auditor change, no related-party issues, negative accruals, and the CEO is the founder-technologist. Governance is unremarkable.

---

### 6. Short Thesis Summary — **There is a credible bear case, but it is a quality/capital-allocation short, not a fraud short**

**The one-sentence thesis:** Akamai is converting a 60%-gross-margin, asset-light CDN into a capital-devouring neocloud on the back of one AI-lab counterparty, and the market is paying an infrastructure-growth multiple for revenue that will arrive with far lower economic margins than the "75% adjusted EBITDA" framing implies.

**Mechanism:** ~$1.8–2.0B of annual capex ex-prepay against ~$1.5B of operating cash flow → negative FCF, rising D&A, GAAP margins compressing toward mid-single digits, and non-GAAP EPS already *declining* despite 6% revenue growth. Consensus itself only models +5% EPS growth in 2027 on +20% revenue. Meanwhile the legacy Delivery segment shrinks −3% and Security decelerates to +9%. Leverage (Altman Z 1.556, total debt $6.9B vs equity $5.0B) removes the buyback support that previously offset 11%+ SBC.

**The other side — and it is genuinely strong (I
