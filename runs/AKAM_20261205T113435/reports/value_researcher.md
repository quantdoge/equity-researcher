# Value Researcher

- Symbol: AKAM
- Elapsed: 72.7s

---
I have enough to reach a conclusion. Note one data caveat: my price series ends at $98.39 (2026-02-27), while later analyst notes reference a $77–84 price. I'll anchor on the verified close and flag the sensitivity.

---

# Akamai Technologies (AKAM) — Value Investment Analysis

**Reference price:** $98.39 | **Shares (diluted):** 147.0M | **Market cap:** ~$14.5B | **Net debt:** $5.98B | **EV:** ~$20.4B

---

## 1. Business Quality Assessment — Moat Rating: **NARROW (and narrowing)**

Akamai is really three businesses bolted together, and the moat differs sharply by segment:

**Security (~$2.3B revenue, the profit engine)** — *Genuine but contested moat.* WAF, DDoS, API security and Zero Trust (Guardicore) are embedded in customer infrastructure; ripping out an inline security control requires re-architecture and re-certification. Switching costs are real. But this is the most crowded aisle in enterprise software — Cloudflare, Palo Alto, Zscaler, Fortinet, F5. Akamai is a share donor, not a price-setter.

**Traditional CDN / Delivery** — *Moat has eroded materially.* This was once a textbook efficient-scale asset (4,000+ PoPs, 20+ years of embedded peering). AWS CloudFront and Cloudflare have commoditized delivery. Akamai has no cost advantage against hyperscalers who amortize the same edge infrastructure across a dozen services.

**Cloud Infrastructure / Edge Compute (Linode)** — *No moat; capital sink.* Akamai is attacking AWS, Azure and GCP head-on in general-purpose cloud compute, where it lacks scale, developer mindshare and cost position. This segment is where the capex is going, and it is why returns are collapsing.

**The decisive evidence — the moat is narrowing, not widening:**

| Metric | FY2021 | FY2025 | Change |
|---|---|---|---|
| Gross margin | 63.3% | 59.0% | **−430 bps** |
| Operating margin | 22.6% | 13.5% | **−910 bps** |
| ROIC | 9.0% (2022) | **4.8%** | **−420 bps** |
| Capex / revenue | 15.8% | 19.5% | +370 bps |
| SBC / revenue | 5.9% | **10.9%** | +500 bps |

**ROIC of 4.8% is below any defensible cost of capital (~8–9%).** This is the single most important fact in the analysis: Akamai is currently investing capital at returns below its cost of capital. Four consecutive years of ROIC decline (9.0% → 7.0% → 5.6% → 4.8%) while capex intensity rises is the signature of value-destructive growth — the opposite of a widening moat. A business with genuine pricing power does not concede 910 bps of operating margin in four years.

---

## 2. Financial Quality Score: **4 / 10**

| Year | Revenue ($M) | Growth | GAAP EPS | FCF ($M) | **FCF ex-SBC ($M)** | Buybacks ($M) | Net Debt ($M) |
|---|---|---|---|---|---|---|---|
| 2021 | 3,461 | +8.2% | — | 859 | **657** | 522 | 2,632 |
| 2022 | 3,617 | +4.5% | 3.26 | 816 | **599** | 608 | 4,047 |
| 2023 | 3,812 | +5.4% | 3.52 | 618 | **290** | 654 | 4,117 |
| 2024 | 3,991 | +4.7% | 3.27 | 834 | **441** | 557 | 5,979 |
| 2025 | 4,208 | +5.4% | **3.07** | 699 | **240** | 800 | 5,979 |

**Revenue (score 6/10):** Consistent 5–6% growth — dependable but decelerating, and increasingly dependent on lower-margin cloud/security mix shift.

**Margins (3/10):** Relentless compression. Gross margin down 670 bps from FY2020 (64.6%), operating margin down from 22.6% in FY2021. No evidence of stabilization.

**Cash conversion (2/10):** This is the crux. Reported FCF looks respectable ($699M, and 155% of net income) — but only *because* $459M of stock-based compensation is added back as if free. Strip SBC and true owner earnings are **$240M**, down **63% from $657M in FY2021**. SBC is now 10.9% of revenue and rising ~17% annually. Reported FCF/net income of 155% is an accounting illusion when capex is 19.5% of revenue.

Buffett's owner-earnings test (NI + D&A − maintenance capex) via the DCF tool gives **$341M for 2025**, down from $658M in 2022. Whatever measure you use, owner earnings are shrinking.

**Balance sheet (3/10):** Net debt has more than doubled from $2.63B (2022) to $5.98B. Net debt/EBITDA ≈ **4.5x** — high for a business with declining returns. Goodwill $3.8B (34% of assets), reflecting the Guardicore/Linode/Noname acquisition program. Cash $1.19B vs $6.91B debt. No dividend.

**Capital allocation (3/10):** $800M of 2025 buybacks — but $459M of SBC was issued in the same year. Net share reduction (160.5M → 147.0M over three years) is largely *offsetting dilution*, not returning capital. Layering debt to fund buybacks while ROIC falls below WACC is value-destructive financial engineering.

---

## 3. Valuation Analysis — Intrinsic Value ≈ **$72–78/share**

| Multiple | AKAM | Comment |
|---|---|---|
| P/E (GAAP, $3.07) | **32.0x** | For declining EPS — expensive |
| P/E (non-GAAP ~$7.13) | 13.8x | Optical; excludes $459M SBC |
| EV/EBITDA | 15.2x | Peer median P/E 25.1x; AKAM at 35.5x = **41% premium** |
| P/B ($33.85 BVPS) | 2.9x | Against 4.8% ROIC — unwarranted |
| FCF yield | 4.8% | But **SBC-adjusted FCF yield 1.7%** |

**Implied expectations:** At 32x GAAP earnings the market is pricing a durable high-teens grower with a widening moat. The reported business delivers 5% revenue growth, falling margins and sub-WACC returns. That is a fundamental mismatch.

**My own DCF (three scenarios, SBC-adjusted cash flows, net debt deducted):**

| Scenario | Normalized FCF | Growth / WACC / Terminal | Equity Value |
|---|---|---|---|
| **Bear** — capex stays elevated, edge compute fails to scale | $650M | 3% / 9.5% / 2.0% | ~$30/share |
| **Base** — capex normalizes to ~15% of revenue, mid-single-digit growth | $800M | 6% / 9.0% / 2.5% | **~$73/share** |
| **Bull** — edge compute + security scale, capex pays off | $850M | 7% / 8.5% / 2.5% | ~$105/share |

Probability-weighted (25/50/25): **~$70/share**. The tool's own DCF (0% FCF growth, 8.5% WACC) returns a $9.87B EV — implying equity of ~$26/share, a stark reminder of how much terminal optimism the current price embeds.

**Intrinsic value: ~$75/share. At $98.39 the stock trades at a ~31% *premium*, not a discount.** Even on the bull case ($105) there is no margin of safety — and a bull case is not a discount.

*Sensitivity note:* Later analyst notes (Oct–Nov 2026) reference prices of $77–84, suggesting the shares have fallen. At ~$84 the stock would be roughly fairly valued (≈10% above my $75 estimate) — closer to Hold, still not a Buy. Sell-side targets are bimodal and unhelpful: $85 (RBC) to $175 (KeyBanc), with a ~$135 median that has been repeatedly cut.

---

## 4. Management Quality Assessment — **Adequate operator, poor capital allocator**

**Positives:** Founder-led (Dr. Tom Leighton, co-founder, still CEO) — an owner-operator with deep technical credibility. Honest, transparent communication about the delivery-to-security transition. Execution on the security pivot has been real: security is now the largest profit pool. Buybacks are consistent and the share count does fall.

**Negatives:** The capital allocation record is the problem. Roughly $3.8B of goodwill sits on the balance sheet from the acquisition program (Guardicore, Linode, Noname), and consolidated ROIC has fallen every year since. Management is spending ~$800M/year of capex plus acquisitions into general-purpose cloud compute — a market where it has no structural advantage — while returns on total capital sit at 4.8%. Debt has more than doubled to fund this alongside buybacks. SBC is running at 10.9% of revenue, which transfers roughly $3.12/share annually from owners to employees.

Leighton is a superb technologist and an honest steward. He has not demonstrated the discipline to shrink capital deployment when incremental returns fall below the cost of capital. Insider ownership is modest. I would want to hear a credible plan to **cap capex and let FCF inflect**, or to exit the sub-scale cloud compute investment.

---

## 5. Investment Verdict: **SELL**

Reasoning within a Buffett framework:

1. **The moat fails the quantitative test.** ROIC (4.8%) < WACC (~8.5%). A moated business earns returns above its cost of capital *consistently*. Akamai has not for four consecutive years, and the trend is deteriorating.
2. **Owner earnings are shrinking, not compounding.** SBC-adjusted FCF fell from $657M to $240M in four years. You cannot compound intrinsic value per share on that.
3. **The price embeds optimism the business isn't delivering.** 32x GAAP earnings and a 41% premium to peer multiples for 5% growth with margin compression.
4. **No margin of safety.** $98 vs. ~$75 intrinsic value is a 31% premium. My hurdle is a 20–30% *discount*. This fails by roughly 50 percentage points.

**Where I would get interested:** Below **~$55–60** (a 20–30% discount to the ~$75 base-case intrinsic value), *and* only with evidence that capex intensity is peaking and ROIC is inflecting upward. I would want to see two consecutive quarters of capex/revenue below 16% and ROIC above 7% before buying. Until then, this is a value trap dressed as a "cheap on non-GAAP EPS" turnaround.

---

## 6. Key Risks to the Value Thesis

**Risks to my bearish view (what would make me wrong):**
- **Capex normalization surprise.** If the edge-compute buildout peaks in 2026–27 and capex falls to ~$700M, FCF could snap back to $900M+ and my base case rises to $110+. This is the single largest swing factor and the bull case's core claim.
- **Security re-acceleration.** Security at ~$2.3B growing mid-teens with 30%+ non-GAAP margins would change the mix math materially; security is a genuinely good asset.
- **Valuation floor from the non-GAAP lens.** At 13.8x non-GAAP EPS, an acquirer or activist could argue the sum-of-parts (security + delivery + Linode) exceeds the current EV.
- **Beta of 0.66 and low absolute valuation** may attract defensive/quant flows regardless of fundamentals.

**Risks that reinforce the thesis:**
- **Hyperscaler price competition** in both CDN and edge compute is structural, not cyclical. CloudFront and Cloudflare have shown willingness to price aggressively.
- **Leverage at 4.5x net debt/EBITDA** limits flexibility if FCF disappoints; interest expense is already 6.8x higher than in 2022 ($30.8M vs $11.1M).
- **SBC escalation** (10.9% of revenue and rising) means reported "adjusted" earnings overstate economic earnings; buybacks are largely a dilution offset, not a return of capital.
- **Goodwill impairment risk** on $3.8B of intangibles if the cloud compute thesis fails to deliver returns.
- **Margin trajectory has no floor yet** — I see no evidence of stabilization in gross or operating margin.

---

**Bottom line:** Akamai is a decent business with one genuinely moated segment (security) attached to two challenged ones, run by an honest founder-CEO who is currently allocating capital below its cost of capital. The stock is not cheap on any measure that matters — GAAP earnings, owner earnings, or EV/EBITDA — and the "cheap on non-GAAP" argument depends on treating $459M of annual stock compensation as free. **Sell.** Revisit below $60 or on hard evidence of a capex peak and ROIC inflection.
