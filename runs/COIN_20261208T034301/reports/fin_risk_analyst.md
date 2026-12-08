# Fin Risk Analyst

- Symbol: COIN
- Elapsed: 55.9s

---
## COIN — Financial Risk Assessment
*Latest close $98.55 (2026-12-07) · Market cap $26.09B · FY2025 10-K (filed 2026-02-12) · Price/vol window 756 days*

---

### 1. Credit Risk Assessment — **Sub-Investment Grade (cyclicality-driven), not solvency-driven**

Coinbase's ratings are sub-investment grade (S&P BB / Moody's Ba-tier; Moody's placed ratings on review for upgrade in 2025). Critically, **the balance sheet does not behave like a junk credit**: net cash of **$3.45B** ($4.08B on the leverage tool's treatment), $11.9B of cash and short-term investments, and interest coverage of **17.1x**. This is a company that is rated below investment grade because of *earnings volatility*, not *leverage*.

The structural vulnerability is hidden in the coupon. Interest expense of $85.4M on $7.83B of debt implies an **all-in cost of capital of ~1.1%** — this book is almost entirely 0.00%–0.50% convertible notes (per SEC filings: 0.50% converts due 2026, 0% converts due 2029 of $1.5B, 0.25% converts due 2030 of $1.1B, plus senior notes). **Coverage of 17x is an artefact of the coupon, not of earnings power.** If that $7.83B were repriced at a realistic ~7% unsecured rate, annual interest becomes ~$548M and coverage falls to **~2.9x**. The credit is therefore a bet on continued access to cheap convertible financing — and convertibles are only cheap when the equity is a call option the market wants to own.

**Refinancing cliff:** $1.72B of the debt is short-term at FY2025 (the 0.50% 2026 converts becoming current). With the stock at $98.55 versus conversion prices in the $300–$430 range, those notes are **deeply out of the money — they settle in cash, not stock**. That converts a "conversion" into a genuine $1.4–1.7B cash outflow. Against $11.9B of cash this is easily absorbed, but it is a consumptive, not accretive, use of liquidity.

**Altman Z = 1.784 → "Distress" zone — I would explicitly dis-count this.** Two distortions:
- x4 is computed on *book* equity ($14.79B) instead of market cap ($26.09B). Recomputing with market cap/large liabilities = 26,092/14,879 = 1.754, the 0.6-weighted x4 term rises by **+0.456**, lifting Z to **≈2.24 — grey zone, not distress**.
- x3 (EBIT/total assets) = 0.054 is structurally understated because total assets are inflated by crypto inventory and exchange-type balances. The Z-score model was not built for an exchange.

---

### 2. Key Financial Risk Metrics

| Metric | Value | Read |
|---|---|---|
| Debt / Equity | 0.53 | Low |
| Debt / Assets | 0.26 | Low |
| Net Debt / EBITDA | **−2.27x** | Net cash — no leverage |
| Interest Coverage (op. income) | 17.1x (18.8x on EBIT) | Strong, but coupon-dependent |
| Current ratio / Quick ratio | 2.34 / 2.34 | Strong (zero inventory) |
| Cash ratio | 1.37 | Strong |
| Cash to liabilities | 0.80 | Strong |
| Working capital | $11.69B | Strong |
| Altman Z | 1.784 reported · **2.24 market-cap adj.** | Grey zone on a correct read |
| Piotroski F | **5 / 9** (Moderate) | Mixed |
| Op. margin | 20.3% (FY25) vs 35.1% (FY24) | **Sharp deterioration** |
| FCF | $2.43B | Positive |
| FCF yield | **9.3%** ($2.43B / $26.09B) | Attractive — but see caveat |
| FCF after SBC | $1.59B → **6.1% yield** | More honest figure |
| Goodwill + intangibles | $5.57B = 37.6% of equity | New impairment exposure |
| Total debt trend | $2.99B → $4.63B → $7.83B (+161% in 2yr) | Rising fast |

**Two data-integrity caveats on the "strong" numbers:**
1. **FCF is really operating cash flow.** The feed reports capex = $0 in every year, which is not credible for a firm building infrastructure; capex appears to be buried in "other." FCF of $2.43B also embeds a **$839M SBC add-back**. Cash FCF after treating SBC as the real cost of labour is ~$1.59B, and the 9.3% yield becomes **6.1%** — still respectable, but half the headline story.
2. **Piotroski's 5/9 is telling**: it fails on **F7 (dilution — basic shares 247.4M → 260.1M, +5.1%)**, F3 (ROA deterioration), F8 (gross margin) and F9 (asset turnover). It spent **$790M on buybacks** in FY2025 while issuing $839M of stock — net dilution despite the repurchase.

---

### 3. Market Risk Profile — **extreme; the dominant risk in this name**

| Metric | Value |
|---|---|
| Annualised volatility | **78.65%** |
| Beta vs SPY (756d) | **2.42** (profile 5Y beta: 3.41) |
| Max drawdown (3yr) | **−78.25%** |
| Sharpe ratio | **−0.026** (≈zero risk-adjusted return) |
| Peak-to-now | **$419.78 (2025-07-18) → $98.55 = −76.5%** |

A 78.65% vol implies a **1-day 95% VaR of ~8.2%**, or roughly **$2.1B of market cap** in a single bad session. The beta of 2.42 vs SPY means a garden-variety 10% market drawdown mechanically maps to a ~24% hit here, before any crypto-specific shock.

The Sharpe of −0.026 is the key number: over three years, an investor earned approximately **nothing** for enduring a 78% drawdown and a beta north of 2.4. That is an unambiguously poor risk-adjusted profile — and it also means COIN provides no diversification, only leveraged beta plus idiosyncratic crypto exposure.

---

### 4. Downside Scenario Analysis

First, an empirical anchor that reframes the whole exercise: **FY2025 already demonstrated severe negative operating leverage.** Revenue rose +9.4% ($6,564M → $7,181M) while operating income fell **−36.9%** ($2,307M → $1,456M) — an implied incremental margin of **−138%**. SG&A rose +57% and D&A +48% during an acquisition-heavy year. The 2022 precedent is worse: revenue collapsed ~64% and operating income swung from ~+$2.8B to **−$2.7B**, with OCF at **−$1.59B**.

**Scenario A — Revenue −20% (mild crypto drawdown), 65% incremental margin:**
| Line | Base FY25 | Scenario A |
|---|---|---|
| Revenue | $7,181M | $5,745M |
| Δ Operating income | — | **−$934M** |
| Operating income | $1,456M | **~$522M** |
| Interest | $85M | $85M |
| Net income | $1,260M | **~$363M (−71%)** |

A 20% revenue decline wipes out **~71% of net income**. Coverage still comfortable at ~6x on operating income. Cash generation remains positive. **Survivable: yes. Earnings-resilient: no.**

**Scenario B — Revenue −45% (crypto winter), plus goodwill impairment:**
- Revenue $3,950M; at 65% incremental margin operating income ≈ **−$644M**
- Add a 20–30% writedown of the **$5.57B** goodwill/intangibles book → **$1.1–1.7B non-cash charge**
- Reported net loss: **~−$1.8B**; OCF roughly **flat to −$400M** (SBC and impairment are non-cash)
- Must also fund the **$1.7B** 2026 convert repayment in cash

**Cash runway: ~$11.9B against a peak burn well under $1B/yr, plus a $1.7B maturity = multiple years of coverage with no covenant trigger.** Convertible notes carry no meaningful maintenance covenants, so there is no technical default path. **Scenario B is an earnings and equity-price catastrophe, not a solvency event.** That distinction is the entire credit story.

**Scenario C — refinancing repricing (the under-modelled risk):** if convertibles must be replaced at ~7%, coverage goes 17.1x → **2.9x** in the base case and below **1.0x** in Scenario A. This is the path by which a sound balance sheet becomes a stressed credit.

---

### 5. Overall Financial Risk Rating: **HIGH**

**Split verdict — the rating is driven by market and earnings risk, not by balance-sheet risk:**
- **Balance-sheet / liquidity / solvency risk: LOW.** Net cash $3.45B, current ratio 2.34, cash ratio 1.37, no covenants, no dividend. This company can survive a prolonged downturn.
- **Credit risk: MODERATE.** Sub-investment-grade rating, but genuinely conservative leverage. Coverage quality is coupon-dependent, which is the one real soft spot.
- **Earnings / business-model risk: CRITICAL.** Revenue is a derivative of crypto prices and trading volumes; SG&A is sticky on the way up and slow on the way down; incremental margins are deeply negative.
- **Market / equity risk: CRITICAL.** 78.65% vol, 2.42 beta, −78% drawdown, zero Sharpe.

An equity holder in COIN is taking critical-tier market and earnings risk on a low-tier balance sheet. That is the correct framing: **this is not a credit problem, it is a volatility problem.**

---

### 6. Key Red Flags

1. **Operating leverage has inverted.** Revenue +9.4% → operating income −36.9% in FY2025. Margin fell 1,480bps. Cost discipline broke down precisely when revenue growth decelerated.
2. **Debt more than doubled in two years** ($2.99B → $7.83B, +161%), and the entire benefit rests on a ~1.1% blended coupon that will not survive refinancing.
3. **$1.72B of debt is current, and every convertible is deep out of the money** at $98.55 — cash repayment, not equity settlement.
4. **Goodwill/intangibles jumped to $5.57B** (from $1.19B) — 37.6% of equity is now acquisition-related intangible, concentrated in crypto-adjacent businesses and highly exposed to a crypto-winter writedown.
5. **Dilution alongside buybacks**: +5.1% basic share count in FY2025 *while* spending $790M on repurchases. Fails Piotroski F7.
6. **The tape is pricing something the financials don't yet show.** The stock fell 76.5% while FY2025 posted $1.26B of net income and revenue growth. Either the market is discounting a sharp forward deterioration, or the multiple was simply wrong before — both are risk-relevant.
7. **Rate sensitivity cuts both ways**: a large share of subscription/services revenue is USDC interest income. A Fed cutting cycle compresses this line *independently* of crypto prices — a second, uncorrelated revenue shock.
8. **FCF quality is weaker than headline.** $839M of SBC is embedded in the $2.43B "FCF," and capex is reported as $0, which understates real investment.

### Data Gaps (flagged explicitly)
- **Peer comparables unavailable.** `get_sector_peers` returns Vanguard ETFs and PIMCO funds (the feed buckets COIN into "Asset Management"). No peer-multiple benchmarking is possible from this source.
- **No CDS spread data and no confirmation of rating levels/outlook** — the Moody's review-for-upgrade source returned HTTP 403; rating commentary is drawn from search snippets and should be verified.
- **Sortino ratio not computable** from available tools; given a near-zero Sharpe and −78% max drawdown, downside deviation is large and Sortino is almost certainly negative.
- **Debt maturity ladder is partial.** Only the 2026 (current, ~$1.4–1.7B), 2029 ($1.5B) and 2030 ($1.1B) tranches could be confirmed; the full schedule through the senior notes should be taken from the 10-K debt footnote.
- **Capex is reported as $0 in all periods**, so reported FCF is effectively operating cash flow.
