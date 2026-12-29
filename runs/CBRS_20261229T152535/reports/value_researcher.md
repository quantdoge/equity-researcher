# Value Researcher

- Symbol: CBRS
- Elapsed: 80.4s

---
# Cerebras Systems Inc. (NASDAQ: CBRS) — Value Investment Analysis

**Price: $123.20 (Dec 29, 2026) | Market cap ≈ $28–29B | Net cash ≈ $6.5B | EV ≈ $22–23B**
*IPO May 14, 2026 at $185; opened at $350; peaked at $386; now −68% from high and −33% below the IPO price.*

---

## 1. Business Quality Assessment — Moat Rating: **Narrow**

Cerebras builds wafer-scale AI chips (the WSE, an entire silicon wafer as one chip) and increasingly sells inference *capacity* rather than chips. The technical differentiation is real: massive on-die SRAM eliminates the memory-bandwidth bottleneck that constrains GPU inference, giving a genuine latency advantage for certain inference workloads. Revenue growth has been extraordinary — $24.6M (2022) → $78.7M → $290.3M → $510.0M (2025) → ~$950M core run-rate expected for 2026.

But Buffett-style moat tests fail on the evidence:

- **No pricing power.** GAAP hardware gross margin was **11% in Q3 2026**, down from 50% a year earlier. A business with a durable moat does not sell its differentiated hardware at 11% gross margin. Total GAAP gross margin fell from 41% to **20%** year-over-year.
- **Customers hold the power, not Cerebras.** In Q3 2026, **MBZUAI was 38% of revenue and OpenAI 34%** — 72% from two counterparties. In 2025, two UAE-affiliated buyers were ~86% of revenue; in 2024, G42 alone was 85%. This is the opposite of a moat; it is customer dependency.
- **The moat has narrowed, not widened.** Nvidia has licensed Groq's inference technology, hyperscalers are ramping custom ASICs (TPU, Trainium, OpenAI–Broadcom), and custom silicon is projected to outsell merchant GPUs in 2027. Cerebras' window of inference superiority is being contested from every direction.
- **No switching costs.** Inference workloads are portable. There is no CUDA-equivalent ecosystem lock-in here.

**Verdict on moat:** a genuinely innovative technology company, but "innovative" is not "moated." Narrow at best, and currently *narrowing* on the metric that matters — gross margin.

---

## 2. Financial Quality Score: **2 / 10**

| Metric | 2023 | 2024 | 2025 | Q3 2026 |
|---|---|---|---|---|
| Revenue | $78.7M | $290.3M | $510.0M | $210.8M (+55%) |
| Gross margin (GAAP) | 33.5% | 42.3% | 39.0% | **20.0%** |
| Operating margin | −170% | −35% | −28.5% | **−106%** |
| Net income | −$127M | −$482M | +$238M* | −$161M |
| Free cash flow | −$86M | +$429M* | −$393M | **−$839M** |
| Owner earnings | −$123M | −$494M | −$110M | n/a |
| SBC | $26.6M | $58.6M | $49.8M | **$155M** |

\*Both asterisks are accounting artifacts, not operating results. The 2025 GAAP "profit" of +$238M arose despite **operating income of −$145M** — a ~$390M non-operating gain (Q2 2025 alone: +$309.5M net income vs −$57.2M operating loss), almost certainly a pre-IPO fair-value swing on warrant/preferred liabilities that reverses and does not recur. The 2024 positive FCF came from a **+$443M working-capital inflow** (customer prepayments), not from operations. On both counts, the apparent profitability is illusory.

The real operating picture is deteriorating on quality even as revenue scales:
- **FCF is deeply negative and worsening:** −$1.43B in the first nine months of 2026, including −$839M in Q3 alone.
- **Capex is enormous:** $383M in 2025 (75% of revenue); $497M in Q3 2026 alone — the company is building owned data centers to sell inference capacity, converting a fabless model into a capital-intensive one.
- **SBC is ~65% of core revenue** ($155M vs $230.9M core in Q3). Dilution is a real, recurring transfer of value to employees.
- **FCF conversion is negative.** The "FCF/NI > 80%" test is not merely failed, it is undefined.

**The one genuine strength:** the balance sheet. Post-IPO, cash and investments are **$7.36B** against ~$0.83B of debt — roughly **$6.5B net cash**, ~23% of market cap. Runway is 4–5 years at current burn. This is why the company will not fail; it is not why it is a good investment.

Management's "core" (non-GAAP) framing — core revenue $230.9M, core gross margin 41%, Q4 guide of 47–49% core GM and **core operating margin of −1% to +1%** — excludes SBC and customer-warrant amortization. Even taking management's own favorable numbers at face value, "breakeven" at a ~$1.3B annualized run rate is the *starting* point, not an achievement, for a $23B enterprise value.

---

## 3. Valuation Analysis

Because FCF is negative, a DCF on trailing FCF is meaningless (the tool returned a nonsensical negative value — I discard it). Valuation must be built forward.

**What you pay today:**
- EV / 2026E core revenue (~$950M): **~24x**
- EV / 2027E revenue (~$1.5B, assuming 55–60% growth): **~15x**
- EV / 2026E core gross profit (~$400M): **~57x**
- EV / forward "core" EBIT: **effectively 150–300x**
- Peer median P/E 25.8x vs. CBRS GAAP P/E of 300x (a meaningless multiple on an artifact; noted only for contrast)

**The bull case is the $26.1B remaining performance obligation (RPO)** — up from $25.4B in June, and ~27x 2026 revenue. If this backlog converts, revenue could reach $5B+ by 2030–31. I model that scenario honestly:

| Scenario | 2031 revenue | FCF margin | Terminal multiple | Implied value/share |
|---|---|---|---|---|
| **Bull** (RPO converts, GM recovers to 45%+) | $5.5B | 22% | 22x | **~$90** |
| **Base** (partial conversion, hardware commoditizes) | $3.2B (2030) | 18% | 20x | **~$58** |
| **Bear** (OpenAI insources; GM stays low) | ~$1.3B plateau | ~5% | 15x | **~$48** |

**Intrinsic value range: $48–90, midpoint ~$70.** The current price of $123 sits **~40% above the top of my range** and ~75% above the midpoint.

The critical point for a value investor: **even the bull case — full backlog conversion, margin recovery, five years of 40%+ compounding — produces roughly $90/share, i.e., a loss from today's price.** To justify $123 you must believe revenue reaches $7–8B by 2031 at 25% FCF margins. That is a ~52% five-year CAGR priced as a certainty, with no margin of safety whatsoever. Buffett's rule — "a business that trades at a fair price is not a buy" — applies with force: this is not even trading at a fair price.

The sell-side disagrees (targets $150–250, median ~$187), but those targets capitalize a much larger long-term revenue base and apply AI-infrastructure multiples. They are momentum-adjacent assumptions, not value assumptions.

---

## 4. Management Quality Assessment: **Mixed**

**Positives:** Founder-led (Andrew Feldman, CEO), technically credible, and an exceptional executor on the top line — 20x revenue growth in three years and a $26.1B backlog. The decision to move up the stack into cloud/inference services (cloud revenue +265% YoY to $141.9M) is strategically sound: it captures more of the value chain and creates recurring revenue.

**Concerns:**
- **Low insider ownership.** The CEO holds only **~4.6%** of the company. For a founder-led story, that is thin alignment — a consequence of a decade of private funding rounds.
- **Insider selling into weakness.** The 180-day lockup expired ~Nov 10, 2026, releasing 19.4M shares; insiders filed to sell ~$84M of stock. The CEO has executed tax-cover sales. Not alarming individually, but directionally unhelpful.
- **Related-party financing.** OpenAI is simultaneously a 34% customer (64% of receivables) *and* a lender to Cerebras. A supplier being financed by its largest customer is a governance and credit-quality red flag, not a sign of bargaining power.
- **Aggressive non-GAAP framing.** The "core revenue / core gross margin" presentation excludes warrant amortization and SBC, obscuring that GAAP gross margin is 20% and GAAP operating margin is −106%.
- **Capital allocation unproven.** ~$1.4B of capex in nine months into owned compute is a large, low-margin, fast-depreciating bet.

Honest, capable, and building something real — but not a management team a conservative investor should underwrite at this price.

---

## 5. Investment Verdict: **SELL / AVOID**

*(Not investable for a value portfolio at $123; existing holders should treat the position as a venture-style speculation, not an investment, and trim.)*

This is a genuinely impressive company that fails every test I apply:

1. **Outside the circle of competence** — the five-year competitive future of AI inference silicon is not knowable, and the technology roadmaps of Nvidia, Google, Amazon and OpenAI's in-house silicon are outside my ability to handicap.
2. **No demonstrated moat** — 72% revenue concentration in two customers, 11% hardware gross margins, and a narrowing advantage as custom ASICs scale.
3. **Poor financial quality** — negative owner earnings, negative FCF (−$1.43B in 9M 2026), deteriorating gross margin, SBC at 65% of core revenue. The 2025 "profit" is a non-operating accounting artifact.
4. **No margin of safety** — EV ~$23B on ~$950M revenue, and even a generous bull case yields ~$90/share against a $123 price.

A great business at a fair price is a wonderful thing. A promising business at 24x sales with no free cash flow, no pricing power, and no moat is a speculation. The net cash of $6.5B guarantees survival, not returns.

**What would change my mind:** sustained GAAP gross margin above 45% *with* hardware gross margin above 35%; top-two customer concentration below 40%; positive operating cash flow excluding working capital; and a price below ~$60 (a ~35% discount to my bull case), which would finally offer a margin of safety.

---

## 6. Key Risks to the Value Thesis

**Downside risks (to owning it):**
1. **OpenAI counterparty risk** — 34% of revenue, 64% of receivables, and the bulk of the $26.1B RPO sit with a cash-consuming entity that is simultaneously building competing silicon with Broadcom. A single relationship change is existential to the backlog narrative.
2. **Gross margin structurally broken** — hardware at 11% GM suggests merchant silicon economics are commoditizing; the shift to cloud lowers blended margin.
3. **Dilution** — SBC at ~$600M annualized run-rate (~65% of core revenue) transfers substantial value annually.
4. **Further capital raises** — $1.4B/9M burn against $7.4B of cash implies another raise within ~4 years, likely dilutive.
5. **Geopolitical/export-control exposure** — heavy UAE (MBZUAI/G42) revenue concentration in a sensitive technology corridor.
6. **Supply concentration** — wafer-scale dies on leading-edge TSMC nodes carry acute yield and single-source risk.
7. **Lockup overhang** — 19.4M shares released with insiders selling.

**Upside risks (to my Sell call — stated honestly):**
1. **$26.1B RPO converts faster than modeled** at improving margins, driving revenue to $6B+ by 2030.
2. **Nvidia's Groq licensing fails to close the latency gap**, leaving Cerebras' inference advantage intact and pricing power returning.
3. **A hyperscaler or sovereign customer** signs a second mega-deal, diversifying concentration and re-rating the stock.
4. **Oracle Cloud inference service launching summer 2027** validates the platform model at scale.

I accept the risk of being wrong on the upside. But the asymmetry at $123 is unattractive: my bull case returns a loss, while the bear case implies ~60% downside. That is the wrong side of the bet for a patient, fundamentals-driven investor.
