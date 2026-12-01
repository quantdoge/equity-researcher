# Value Researcher

- Symbol: ANT
- Elapsed: 121.3s

---
I have enough to form a view. Note I found material data-integrity issues in the feed that had to be reconciled before any valuation work — I'll flag those explicitly.

---

# Anthropic PBC (NASDAQ: ANT) — Value Investment Analysis

**Price $106.45** (close 30-Nov-2026) | IPO 19-Nov-2026 at $78.00 | Sector: Technology / Software-Infrastructure

## ⚠️ Data Reconciliation (read first — the feed is misleading)

Three feed outputs are unusable and I discarded them:

| Feed output | Problem | Resolution |
|---|---|---|
| Market cap $193.9B (ratio engine) | Used 1,821M diluted shares — a **pre-IPO private share count** | S-1 bridge: 13,069M basic / **17,999M fully diluted** |
| Profile market cap $1.46T | Basic-shares figure at IPO-day pricing | Consistent with S-1; use for cross-check only |
| P/E −4.62, EV/EBITDA −5.14, P/FCF −70 | Built on FY2025 loss of −$42.0B and the wrong share count | Discard |
| FY2025 cost of revenue $7,326M (→ −60% GM) | Contradicts S-1's $2,773M (~40% GM) | Use S-1 audited figure |
| DCF tool → IV of −$243M | Negative base FCF; terminal value collapses to zero | Not meaningful; I built my own |

**Correct valuation basis:** 17,999M FD shares × $106.45 = **$1,916B FD market cap**, less $216.6B net cash (Q4'26E, post-IPO) = **EV ≈ $1,699B**. The FY2025 −$42.0B "net loss" is almost entirely a **non-cash mark-to-market on convertible instruments that rose with Anthropic's own valuation** — an accounting artifact, not cash burn. Actual FY2025 FCF was −$2.8B. Anyone screening ANT on the reported P/E is looking at noise.

## 1. Business Quality Assessment — Moat: **NARROW (trending narrower)**

Anthropic is genuinely winning the enterprise AI race: it overtook OpenAI in summer 2026 on combined committed spend, has 11,900 customers spending >$100K/yr, over half the Fortune 500 as customers, and net revenue retention where year-ago customers spend ~9x as much. That is real.

But measured against moat criteria, it fails the decisive test:

- **Cost advantage: none.** Anthropic owns no silicon. It rents from AWS Trainium, Google TPU, Nvidia and AMD — companies that are simultaneously its **largest shareholders, its suppliers, and its competitors**. $900.9B of take-or-pay commitments is a *liability*, not a moat.
- **Pricing power: negative.** Opus 5.5 cut customer cost per task ~40%; Google's Neon/Hydro pricing pressures both Anthropic and OpenAI; open-weight models commoditize the low end. A moated business does not hand back 40% of unit price.
- **Switching costs: moderate.** Claude Code creates real developer workflow stickiness, but model APIs remain routable and multi-model is standard practice.
- **Network effects: weak.** Enterprise is contestable; consumer belongs to others.
- **ROIC: deeply negative** (−38% FY2025, −41% FY2024). The hallmark of a moat — ROIC above WACC across a cycle — is absent.

The growth deceleration is the tell: **sequential revenue growth fell from 144% (Q2'26) to 47% (Q3'26)**. Moated franchises don't decelerate that hard that fast.

## 2. Financial Quality Score: **4 / 10**

Genuine strengths:
- Revenue $41M → $386M → $4,585M → **$53.7B FY26E** (~957% CAGR)
- 9M'26 revenue **$33.2B**, 13x YoY; Q3'26 **$17.0B**; October run-rate **~$81B**
- Functional gross margin: −95% (2024) → ~40% (2025) → **85% (H1'26)**
- **12% adjusted operating margin YTD 2026**; Q2'26 was the one GAAP-profitable quarter ($974M, 8%)
- Net cash **$216.6B** post-IPO

Serious deductions:
- **Zero years of positive FCF** in the company's history
- The 85% gross margin is an *allocation*, not an inference margin. **48% of H1'26 revenue flows through AWS/Google/Azure marketplaces booked gross, with reseller fees (~17% of revenue, ~$2.7B) buried in S&M.** True economic gross margin is more like 60–65%
- ~$6.6B of H1'26 compute sat *outside* cost of revenue (in R&D/S&M), so the 85% overstates steady-state economics
- **80% of revenue is usage-based** — low visibility
- **$900.9B take-or-pay compute commitments** = 4.2x net cash, ~47% of FD market cap; **$70.7B due in the next 12 months against $53.7B FY26E revenue**

## 3. Valuation Analysis

At $106.45 the shares are **+36.5% above the $78 IPO price** and **+81% above the Series H round at $58.90**.

| Metric | At $106.45 |
|---|---|
| EV / LTM revenue ($35.3B) | 48.1x |
| EV / FY26E revenue ($53.7B) | 31.6x |
| EV / Oct-26 run-rate ($81B) | 21.0x |
| EV / NTM revenue ($109B, base) | 15.6x |
| EV / NTM adj. EBITDA (~$20.6B) | **~82x** (peers ~13x) |

**My own DCF** (compute is opex, so FCF ≈ NOPAT; 11% WACC):
- **Base case** — revenue to $440B by FY31, adj. EBIT margin ramping to 22% → IV ≈ **$50/share**
- **Bull case** — $446B FY30 revenue at 28% EBIT (Compound's bottom-up base) → IV ≈ **$98/share**
- **Bear case** — commoditization + commitment trap → **$20–30/share**
- **Probability-weighted IV ≈ $70/share** (range $50–100)

Cross-checks that corroborate: Compound's independent bottom-up base case was **$96–101/share** at a $78 IPO price; Damodaran's numbers made even $78 too rich.

**The most damning single fact:** the *most bullish* public five-year target is Motley Fool Rule Breakers' **$160**. From $106.45 that is a **~8.5% annualized return** — below a 12% hurdle, for a business with a $900B non-cancellable obligation. You are accepting equity-like downside for bond-like upside.

**Margin of safety: none.** A 25–30% discount to my ~$70 midpoint implies buying near **$50–55**. The stock trades at a ~52% premium to intrinsic value.

## 4. Management Quality: **5 / 10**

Dario Amodei is a founder-operator of exceptional technical credibility who has raised capital brilliantly (Series H $58.90 → IPO $78 → $106.45 in eight sessions) and disclosed thoroughly in the S-1. No integrity concerns.

But three structural problems for an owner:
1. **Public shareholders have essentially no vote.** The seven co-founders control **50.1%** via a single special share, and the Long-Term Benefit Trust selects a majority of the board. The board is accountable to a *mission*, not to owners — a permanent, unresolvable conflict.
2. **The defining capital allocation decision was made privately**: a **$900.9B** take-or-pay compute commitment — roughly 2x the IPO equity value — with no shareholder ratification and no cancellation right. That is an enormous unhedged bet, not disciplined allocation.
3. SBC of $1.16B (FY2025) is compounding rapidly; **FD shares exceed basic by 38%** — a substantial dilution overhang.

## 5. Investment Verdict: **SELL / AVOID**

To be unambiguous: this is a **superb company at a poor price**. The business quality is real and improving fast. But it violates every pillar of the framework simultaneously:

- **Circle of competence:** a five-year-old frontier lab whose cash flows depend on unknowable 2030 model economics, token pricing, and competitor behavior is not estimable with confidence. That alone is close to disqualifying.
- **Moat:** narrow and narrowing; no proprietary silicon, no pricing power, suppliers are competitors.
- **Margin of safety:** the price already capitalizes the bull case. Even bulls' five-year targets don't clear a 12% hurdle.
- **Predictability:** negative ROIC, no FCF history, 80% usage-based revenue, $70.7B due in 12 months against $53.7B of revenue.

**What would change my mind:** two to three years of positive FCF at scale, gross margin holding >75% *after* properly netting reseller fees, sequential growth stabilizing above 30%, and a price near $60–70 (25–30% below intrinsic value). I would rather miss the first leg than underwrite the commitment risk at this multiple.

## 6. Key Risks to the Value Thesis

**Downside (supports Avoid):**
1. **Commitment trap** — $900.9B take-or-pay ($451.6B before 2030) against $446B *base-case FY30 revenue*. Compute commitments alone approximate 100% of forecast revenue five years out. Operating leverage cuts both ways and cannot be cancelled.
2. **Lockup supply overhang** — unlocks are *staged*, not a flat 180 days: **first release 15-Dec-2026** (two weeks away), co-founders eligible **17-May-2027**, full unlock **18-Nov-2027**. 38% FD dilution overhang.
3. **Price deflation** — Opus 5.5's 40% cost-per-task reduction, Google Neon/Hydro, open-weight models.
4. **Deceleration** — 144% → 47% sequential growth.
5. **Channel economics** — 48% of revenue through marketplaces at 25–30% reseller cuts; reported margin overstates reality.
6. **Governance** — no shareholder recourse; mission-first board.
7. **Legal/regulatory** — copyright exposure and AI regulation.

**Upside (what would make me wrong):** If revenue compounds to $150B+ by 2028 at 30%+ margins, or Anthropic becomes the enterprise standard as SAP/Salesforce did, today's price is cheap and my base case is far too conservative. This is a genuine risk to the thesis, and it is why I say *avoid* rather than *short*.

---

**Summary:** Wide headline growth, narrow and narrowing moat, negative ROIC, no FCF history, a $900B non-cancellable obligation, shareholders with no vote, and a price that already embeds the bull case. **Avoid at $106.45; revisit below ~$60–70.**
