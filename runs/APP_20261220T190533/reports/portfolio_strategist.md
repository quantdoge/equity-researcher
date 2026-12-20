# Portfolio Strategist

- Symbol: APP
- Elapsed: 52.9s

---
# Portfolio Construction Recommendation — AppLovin Corp (APP)

**Price $491.71 (18-Dec-26 close) · Fully diluted mkt cap ~$168B · ADV ~$2.3B/day · Next catalyst: Q4 print 10-Feb-27**

---

## 0. Data Conflicts Resolved Before Sizing

Four agent disagreements had to be adjudicated before a position size is meaningful:

| Conflict | Resolution | Basis |
|---|---|---|
| **SEC probe: active (Geo Legal) vs. closed Aug-2026 (Non-Fin)** | **CLOSED, no enforcement recommended.** The Geo Legal report is dated to Feb-2026; Non-Fin captures the Aug-5-2026 closure disclosed on the Q2 call. The securities class period *ends* on Aug-5-2026 — corroborating that a corrective disclosure occurred that day. | Later evidence + internal corroboration. Residual: not verified against a primary filing. |
| **Market cap $148.1B vs $164–168B** | **$168B.** $148.1B = Class A only (301.3M sh × $491.71). 342.0M diluted = $168.2B (tool-confirmed). **All multiples are ~13% worse than the sector brief implies.** P/E 50.4x FY25 / ~33x TTM / ~30x FY26E. | `calculate_valuation_ratios` |
| **Momentum +20.5% (tool) vs −42.3% (raw)** | **Raw series is authoritative.** 12M return from $721.37 → $491.71 = **−31.8%**; 12-1 momentum deeply negative. The +60% 3M move is a counter-trend rebound. | Verified against 260 days of OHLCV |
| **Price $408.90 (Short Analyst) vs $491.71** | **$491.71** — Short Analyst used the 30-Nov close. The stock then ran **+20% in three weeks, including +9.2% on 18-Dec alone** (13.3M sh). | `get_price_history` |

---

## 1. Agent Conviction Summary

| Agent | View | Conviction | Key Finding |
|---|---|---|---|
| **Sector Researcher** | Constructive franchise / cautious price | **High** | +70% rev growth vs 15.8% peer median; 77.8% op margin = 5.7x peers; valuation is the sole objection |
| **Geo Legal** | Negative | **High** (legal) / Medium (geo) | Criteo needs French FDI + works-council clearance, $90M reverse break fee; undisclosed China-ecommerce advertiser concentration; *SEC item superseded — see §0* |
| **Macro** | Neutral | **Medium** | Nominal-GDP tailwind to P&L; 10Y real yield 2.83% (+50bp) and a bear steepener are a direct multiple headwind. Verified: 2s10s **+29bp**, 30Y **5.34%** |
| **Value** | **Hold — not a buy** | **High** | IV $342–397 vs $491.71 → **negative margin of safety**. Buy zone $300–340. Trim >$550 |
| **Growth** | **Buy** | **High** | Rule of 40 = 142; PEG ~1.0 at 30x FY26E for a 52% grower; ~30% LT algo vs 19.7% consensus |
| **Fin Risk** | **Moderate** (credit LOW / equity HIGH) | **High** | Net debt 0.05x EBITDA, 20–35x coverage, no maturity until Aug-2030, F-score 9/9 — *but* 76–86% vol, −68.9% realized drawdown |
| **Non-Fin Risk** | **High** | **High** | ~67% voting power in Class B; **$361M insider sales / zero open-market buys**; San Diego child-privacy suit (Oct-26) + Dutch collective action; Nevada reincorporation |
| **Quant** | **Neutral, tilt negative** | **Medium** | Composite ≈ −0.65σ. Top-decile quality (ROIC 73%, F 9/9) fully offset by top-decile expensiveness + broken 12-1 momentum + 77% vol |
| **Short Analyst** | **No edge — do not short** | **High** | Fraud thesis *refuted*: OCF/NI 119%, accruals −8.8%, M-score −2.52, DSO improving. Bear case is mechanism/durability, not accounting |
| **ESG** | ESG Risk; neutral-to-negative for ESG capital | **Medium** | Governance 4/10; no GHG inventory; shrinks the marginal buyer base — a persistent cost-of-equity penalty |
| **Alt Data** | **Bullish** | **Medium** | Sentiment **+0.684** (16 pos/3 neg); fresh PT revisions (Needham $550, JPM OW $525, Jefferies Top Pick); retail attention at **12-month lows** despite a 115% rally = un-crowded |
| **Short/Portfolio (me)** | **Initiate, size-limited** | **Medium** | Quality is consensus; price and risk are consensus-negative; edge ≈ zero at $491.71 |

---

## 2. Consensus Assessment: **SPLIT — with unusually clean disagreement lines**

Three separate consensuses, not one:

- **Business quality: HIGH agreement, unanimous.** All twelve agents accept the franchise is exceptional — 88% gross / 78% operating margin, 73% ROIC, 102% FCF conversion, 887 employees, net cash. Even the forensic short concedes the cash flow statement is real.
- **Valuation: HIGH agreement, negative.** Value (IV $342–397), Quant (−1.2σ value), Short ("25x FY26E, not a bubble but not cheap") and the tape itself (price now **above the median sell-side target of $455** and above the $464 mean) all agree there is no discount.
- **Risk: HIGH agreement, negative.** Fin Risk, Non-Fin Risk, ESG, Geo Legal and Quant independently flag the same three things: 76–86% volatility, a governance structure minority holders cannot contest, and a binary legal/mechanism overhang.
- **Direction: SPLIT.** Growth + Alt Data + Sector are constructive; Value + Quant + Non-Fin are cautious.

**Resolution rule applied:** where the value researcher is cautious but the short analyst says the bear case fails, the short analyst's *negative* finding (no fraud) removes the tail that would justify a pass — but it does **not** create upside. The result is a **quality-long / price-short** configuration: own a little, at a size where being wrong is survivable, and do not chase.

---

## 3. Position Sizing Recommendation: **1.0% initial, 2.5% hard cap**

**Kelly check says ~zero.** Blending the two intrinsic-value frameworks (Value's probability-weighted $342 vs Growth's discounted ~$700), fair value is roughly **$450–520** against a $491.71 price — an expected 12-month edge of approximately **zero to −5%**. Kelly on a zero edge is a zero position. So this is explicitly **not** a Kelly-sized bet; it is an option on a best-in-class franchise bought at fair value, sized by risk budget rather than by expected return.

**Risk-budget sizing (the binding constraint).** APP's 76.3% annualised vol against 0.20–0.29 correlation to QQQ/SPY means a 1.0% weight contributes roughly **0.6–0.7% of portfolio volatility** — about **5–6% of total risk for 1% of capital**. Per dollar, this is ~5x the risk contribution of a normal large-cap. That, not the valuation, is what caps the size.

| Tranche | Size | Trigger |
|---|---|---|
| **T1 — now** | **0.50%** | Immediate, at market |
| **T2** | **0.50%** | Price ≤ $430 (−13%) **or** post-Q4 print with Q1-27 guide ≥35% |
| **T3 (optional)** | **+1.00%** | Price ≤ $390 **and** SEC matter confirmed closed in a 10-K **and** e-commerce revenue disclosed |
| **Hard cap** | **2.50%** | Never exceed — a −65% drawdown at 2.5% costs 1.6% of portfolio |

**Rationale for 1.0% rather than 0% or 3%:** below 0.5% the position is unownable noise; above 2.5% a repeat of the −68.9% drawdown (which occurred *while revenue grew 55%*) becomes a portfolio-level event. 1.0% is the largest size at which the worst realized outcome in this stock's own recent history is a rounding error.

---

## 4. Portfolio Fit Analysis

**Correlation (252d, verified):** APP–SPY **0.217**, APP–QQQ **0.201**, APP–META **0.287**, APP–TTD **0.294**, APP–RDDT **0.402**. This is a genuinely low-correlation asset — it is diversifying in the correlation sense because 76% of its variance is idiosyncratic (R² vs SPY ≈ 0.05), **not** because it is defensive. Do not mistake low correlation for low risk.

- **Sector concentration:** APP is classified Software–Application but economically AdTech. Check the book's aggregate exposure to META, GOOGL, TTD, RDDT, PINS, SNAP, U — this is a *second-order* digital-advertising bet, and correlation to RDDT (0.40) is the highest in the set. If adtech is already >5% of the book, halve the recommended size.
- **Factor exposure:** APP adds **high-growth, high-multiple, long-duration, momentum-reversal** factor loadings and *subtracts* from value and low-vol. It is the single most duration-sensitive name available in this cohort: Macro estimates each +50bp in real yields costs 12–18% of multiple. With the 30Y at 5.34% and the 2Y above the funds rate, this position is a direct short on the term premium.
- **Beta:** daily beta 0.98 but 5Y monthly beta **2.50**. The 5Y figure is the one that matters in a growth-factor drawdown; the daily figure is a statistical artifact of idiosyncratic dominance.
- **ESG-constrained sleeves:** effectively uninvestable (no GHG inventory, dual-class, active child-privacy litigation, Nevada domicile). Route this position only to unconstrained capital — it cannot be counted toward Article 8/9 exposure.

---

## 5. Entry Strategy: **Scale in — do not chase**

The stock closed **+9.2% on 18-Dec on 13.3M shares** (2.7x ADV), driven by the Criteo announcement and Nasdaq-100 inclusion. Price is now **above the median sell-side target ($455)** and above the mean ($464), +115% off the 30-Oct low, and sitting in a **negative 12-1 momentum trend**. Buying the full size at this print is buying the most extended point of a counter-trend rally.

**Plan:**
1. **Buy 0.50% at market.** Accept the entry slippage; the position is too small to be worth waiting on.
2. **Reserve 0.50% for a ≤$430 fill.** The stock traded below $430 on nine separate sessions in December alone — this is a realistic, not aspirational, level.
3. **Do not add into the 10-Feb-27 print.** Three of the last four earnings produced **±20% single-day moves** (−16.1%, −19.7%, −19.7%, +31.2%). The Q4 revenue bar ($2.392B = +44% YoY) sits *above* management's "over 40%" guide, and the Street's own notes flag a Q1-27 e-commerce reset. Hold 1.0% through the print; a −20% gap costs 20bp of portfolio.

---

## 6. Risk Management Rules

**Stop-loss**
- **Price stop: close below $365 (−26%).** Below the entire Dec-2026 base and above the 20-Nov swing low ($346.17).
- **Caveat: gaps will blow through it.** This stock gapped −19.7% twice in 2026. The stop is a discipline device, not a protection. The real protection is the 1.0% weight.
- **Volatility stop (preferred):** exit if 20-day realised vol exceeds 110% *and* the position is underwater — a signal that the model-cadence narrative has broken, which is the actual risk.

**Thesis invalidation — exit on any one:**
1. **OCF/net income < 100% for two consecutive quarters** (Short Analyst's #1 flip trigger; currently 119%).
2. **DSO > 115 days or AR growth outpacing revenue growth** (currently ~100 and improving).
3. **Any Google or Apple policy action against the SDK, or app-store enforcement on attribution identifiers.** This is the true existential risk — faster and more damaging than any court.
4. **FTC or multi-state AG COPPA action, or an injunction on child-directed ad serving** (San Diego County suit, Dutch WAMCA claim, reported DE/OR/CT probes).
5. **Q1-27 guidance < 35% growth while the multiple remains > 25x forward.**
6. **A Wells notice, or any reopening of the SEC data-collection matter.**
7. **Criteo blocked** ($90M break fee) — this resets the TAM-expansion narrative and removes the only answer to the "mobile-gaming TAM is capped" bear case.

**Trim trigger**
- **Trim 50% at $600–620** (~1.1x the bull-case IV of $550, and above the highest credible sell-side target ex-Wedbush's $600).
- **Full exit above $650** absent upward FY27 estimate revisions — at that level the market would be capitalizing ~2029 numbers.
- **Reassess (not trim) if the stock re-rates >25% on no fundamental news** — this name has twice round-tripped 50%+ moves; take the gift.

**Monitoring calendar:** 10-Feb-27 (Q4 + Q1 guide — the single largest risk event); mid-2027 (Criteo close); each 10-Q for the legal-proceedings footnote.

---

## 7. Final Portfolio Action: **INITIATE — 1.0% risk-budgeted starter position**

**Buy 0.50% now; 0.50% on a ≤$430 fill. Hard cap 2.5%.**

This is a **quality-long at fair value, not a value-long**. The franchise is the best in adtech on every operating metric — 70% growth against a 15.8% peer median, 78% operating margin, 73% ROIC, 9/9 Piotroski, net cash, 119% cash conversion — and the forensic short's honest conclusion that *there is no accounting fraud here* is the most important single input in the file, because it removes the tail that would otherwise justify a pass. What remains is a stock priced at ~30x FY26E with intrinsic value clustered at **$450–520**, i.e. no margin of safety, 76% volatility, a 2.5 five-year beta, a founder holding ~67% of the votes, $361M of insider selling against zero buys, and an unresolved child-privacy litigation cluster that attacks revenue rather than just the multiple.

**Mandate note:** for a value-disciplined book, **PASS is the correct call** — the Value Researcher's $300–340 buy zone is the honest entry for that mandate. For a growth or total-return book with tolerance for a 60%+ single-name drawdown, initiate at 1.0% and let the scaling ladder, not conviction, do the work. The asymmetry is genuinely poor at $491.71; it becomes attractive below $430 and compelling below $390.

**Honest gaps:** the SEC-closure fact rests on a Q2-call disclosure relayed by the Non-Fin analyst, not a verified primary filing — confirm in the FY2026 10-K before adding T3. Criteo's definitive agreement, board approval and break-fee terms are inconsistently reported across agents and should be re-checked. Peer multiples (TTD/META/RDDT) were never tool-retrieved by any agent; the premium analysis rests on hand-collected figures.
