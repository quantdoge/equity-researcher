# Value Researcher

- Symbol: NET
- Elapsed: 110.6s

---
# Cloudflare, Inc. (NYSE: NET) — Value Investment Analysis
**Price: $331.75 (Nov 30, 2026 close) | Market cap: ~$118.8B | Diluted shares: ~358M | Net cash: ~$0.6B**

*Data note: the DCF tool returned a corrupted WACC input (treated 10% as 1000%) and is unusable; I built the valuation by hand below. Peer multiples were not retrievable in clean form (negative trailing P/E breaks the peer screen), so I reference peer ranges qualitatively.*

---

## 1. Business Quality Assessment — Moat: **Narrow** (with a widening distribution moat, narrowing unit economics)

Cloudflare runs one of the largest anycast networks on earth (~330 cities) and sells 60+ networking, security, and developer services off that single platform. The moat evidence is genuinely impressive:

- **Reaccelerating at scale.** Q3 FY26 revenue $782.5M, **+39% YoY** — the fastest growth in nearly four years at a $3B+ annualized run-rate. Current RPO +37%. Very few $2.7B-revenue software companies reaccelerate. That is share-taking, not market beta.
- **Switching costs + bundling.** Customers consolidate WAF, DDoS, ZTNA, CDN, and increasingly compute (Workers, R2, D1) on one control plane. Egress-free R2 and no-cost data transfer create a real cost advantage versus hyperscaler cloud.
- **Intangible/brand.** Cloudflare is a default trust layer for a large share of the public internet; the free tier is a massive, low-cost funnel.

**But the moat is narrowing at the economic layer, not the product layer:**

| Metric | FY22 | FY23 | FY24 | FY25 | Q3 FY26 |
|---|---|---|---|---|---|
| Gross margin | 76.2% | 76.3% | 77.3% | 74.5% | **71.2%** |
| GAAP op margin | -20.6% | -14.3% | -9.3% | -9.6% | -8.7% |

Gross margin is down **~610bps from FY24**. Management attributes the compression to edge AI inference and network capacity build. That is the tell: the fastest-growing incremental revenue (AI inference, GPU-adjacent workloads) is structurally **lower-margin** than the security/CDN core. Pricing power in classic Cloudflare is intact; the new mix dilutes it. A moat that requires more capital and more cost of revenue per dollar of growth is a *weaker* moat, even as revenue accelerates.

ROIC is **negative** (−4.2% in FY25, improving from −9.1% in FY22). By the Buffett test — sustained ROIC above WACC — Cloudflare does not yet qualify. It is a high-quality *candidate* moat, not a proven one.

---

## 2. Financial Quality Score: **5 / 10**

Trailing twelve months (Q4 FY25 → Q3 FY26):

| Metric | Value | Comment |
|---|---|---|
| Revenue | $2,732.8M | +~36% YoY |
| GAAP gross margin | ~71.4% | Declining trend |
| Non-GAAP op margin | 17.5% (Q3) | Genuinely improving |
| GAAP operating income | **Negative** | −$67.9M in Q3 |
| Free cash flow | **$322.0M** | 11.8% of revenue |
| **Stock-based comp** | **$565.4M** | **20.7% of revenue** |
| **FCF less SBC** | **−$243.4M** | **−8.9% of revenue** |
| Capex | $359.7M | 13.2% of revenue, rising fast |
| Balance sheet | ~$0.6B net cash | Convertible-heavy, $3.5B debt |

**The central financial fact:** Cloudflare's reported "free cash flow" exists *only* because SBC of $565M is added back. On an owner-earnings basis — treating stock compensation as the real expense it is — the business consumed roughly **$243M** over the last four quarters. The `calculate_owner_earnings` tool, using net income + D&A − capex, agrees: **−$255M in FY25**, negative in every one of the last four years.

Dilution confirms it: shares went from 312.3M (2021) to 358.2M (Q3 FY26), **~2.8%/year**. At today's $118.8B market cap, that dilution transfers roughly **$3.3B of shareholder value annually** — versus $322M of reported FCF. The accounting expense ($565M, at grant-date value) materially understates the economic cost at today's share price. This is the single most important number in the analysis, and it is why I score financial quality at 5, not 8.

To its credit: net cash balance sheet, no dividend, improving non-GAAP margins, and genuine operating leverage emerging (non-GAAP op margin 15.3% → 17.5% YoY). FCF conversion is real *before* compensation. The business is not burning cash operationally; it is paying its people in equity instead of cash, and the bill is enormous.

---

## 3. Valuation Analysis

| Multiple | Value |
|---|---|
| P/S (TTM) | **43.5x** |
| EV/Revenue | **~43x** |
| P/FCF (TTM) | **~369x** |
| FCF yield | **0.27%** |
| P/E on FY26E non-GAAP EPS (~$1.30) | **~255x** |
| P/E on FY27E non-GAAP EPS (~$1.90) | **~175x** |
| P/B | 79x |

For context, best-in-class infrastructure peers trade at roughly 15–25x forward FCF and 30–60x earnings. Cloudflare trades at **roughly 6–15x the multiple of far more profitable franchises.** Even against high-growth security peers (CrowdStrike, Zscaler, Palo Alto), NET is at or above the top of the range on cash-flow multiples while generating *negative* owner earnings.

**My intrinsic value estimate (hand-built DCF, owner-earnings basis):**

Assumptions: revenue from $2.73B growing at ~19% CAGR to ~$15.3B by FY36 (a demanding but not impossible path: 30% → 27% → 23% → 20% → 18% → 16% → 14% → 12% → 10% → 8%); FCF margin *net of SBC* ramping from −2% to 25%; terminal growth 3%.

- At **10% WACC** (appropriate for beta 1.65): **~$79/share**
- At **8% WACC** (generous): **~$121/share**
- Aggressive bull case (30% terminal margin, no execution stumbles): **~$150–170/share**

**Base-case intrinsic value: ~$95–115/share.** Current price is **2.9–3.5x intrinsic value**. To own this at a 25% margin of safety, I would need a price near **$75–85** — roughly 75% below today.

**Reverse DCF — what the market is paying for:** To justify $331.75 at a 10% discount rate, Cloudflare must earn roughly **$16B of FCF by 2037**, implying ~$60–65B of revenue at a 25% margin. That is a **~33% revenue CAGR for a decade**, ending with a company larger than Salesforce is today, with flawless margin expansion. That is not a forecast; it is a hope.

---

## 4. Management Quality Assessment: **Mixed — strong operators, poor stewards**

**Positives:** Founders Matthew Prince (CEO), Michelle Zatlyn, and John Graham-Cumming remain deeply involved; founder-led, technical, long-tenured, high insider ownership, credible long-term vision. No empire-building M&A (goodwill only $268M on a $118B company — excellent). No dividend, appropriate for the growth stage. Small buybacks initiated in 2026 ($48M over two quarters) — but buying back stock at 43x sales is *value-destructive* capital allocation, and the amount is immaterial tokenism.

**Serious red flag — governance:** *In re Cloudflare, Inc., Stockholders Litigation* challenges a conflicted-controller recapitalization designed to preserve the founders' voting control as it eroded toward 50.3%, while delivering them **$4.7B of personal liquidity**. On **October 14, 2026, the Delaware Chancery Court granted a preliminary injunction**, finding the special committee "did not act in good faith" and that stockholders would suffer irreparable harm. Argument before the Delaware Supreme Court is set for **December 22, 2026**.

For a Buffett-style investor, this is disqualifying in combination with the price. Management is optimizing for control and personal liquidity rather than per-share economics — and the board process was judicially found wanting. I want owner-operators whose interests are aligned with mine. Here, alignment is legally contested.

---

## 5. Investment Verdict: **SELL** (avoid; do not initiate)

**Reasoning in one line:** This is a genuinely excellent business — arguably the best pure-play connectivity/security platform of its generation — trading at roughly **three times** a generous estimate of intrinsic value, while consuming cash on an owner-earnings basis and carrying a live governance dispute over founder control.

- **As a business:** Narrow moat, widening on distribution, narrowing on unit economics. Would be a wonderful thing to own at the right price.
- **As a stock:** 43x sales, 369x FCF, 255x non-GAAP earnings, 0.27% FCF yield, negative owner earnings, 2.8%/yr dilution, 20.7% SBC. There is **no margin of safety** — there is a large margin of *danger*.
- **Action:** If held, sell into strength. If not held, do not buy. Revisit seriously at **$90–120**, where the price would begin to reflect a merely good outcome rather than a perfect one.

Momentum and narrative (Q3 beat, "best quarter ever," +18% single-day moves, 52-week range roughly $167–$367) are doing the work here. Value investors do not get paid for narrative.

---

## 6. Key Risks to the Value Thesis (i.e., how I could be wrong)

1. **AI inference becomes high-margin.** If Workers AI and the edge compute platform scale into a *higher*-margin business than the core, my terminal margin assumption (25%) is far too low. A 35% terminal margin at the same growth path raises intrinsic value to roughly $160–180 — still below today's price, but the gap narrows.
2. **Sustained 35%+ growth.** If Cloudflare compounds at 35% for a decade (rather than my ~19% average), it reaches ~$55B of revenue by 2036 and today's price becomes defensible. The reacceleration to 39% and +37% cRPO is real evidence for this scenario. My model may be underweighting the AI-driven TAM expansion.
3. **SBC normalizes faster than modeled.** If stock comp falls from 21% toward 8–10% of revenue as the company matures, reported FCF converts to genuine owner earnings quickly, and the earnings base roughly doubles versus my model.
4. **Discount rate.** A structural regime of 6–7% equity discount rates would justify materially higher multiples across the sector. My 10% WACC (justified by 1.65 beta) is the single largest swing factor.
5. **Governance resolution.** If the recapitalization is struck down or restructured to align founder and minority interests, my management-quality discount should be removed.
6. **My data gaps.** I could not retrieve the Q3 FY26 balance sheet directly (net cash is estimated at ~$0.6B from FY25 data), and clean peer multiple medians were unavailable. Neither gap is large enough to change the conclusion at a 43x sales multiple.

**Bottom line:** Great business, wrong price, contested governance. Patience is the entire edge here — put NET on the watchlist at $90–120 and let the multiple, not the story, decide.
