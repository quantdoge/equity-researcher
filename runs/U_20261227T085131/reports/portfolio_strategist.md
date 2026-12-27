# Portfolio Strategist

- Symbol: U
- Elapsed: 40.6s

---
## Data Integrity Resolution (first, because it changes a rating)

The Quant's headline SELL rests on a price panel ending **2026-02-20 at $18.25**. I pulled the raw series: **$53.49 (24-Dec-2026) is correct.** The panel was stale by ten months. Consequences:

- **Quant momentum score (22) is void and reverses sign.** The real series shows $28.58 (30-Jun) → $40.81 (6-Aug) → $56.21 high (10-Dec) → $53.49. Above all moving averages, +192% off the Feb-2026 low. Corrected momentum is **strongly positive**, not "freefall."
- **Quant value score (12) stands** — those ratios (P/B 6.45, P/FCF 55.7) were computed at $53.49, not $18.25. So the bearish *valuation* read survives; the bearish *trend* read does not.
- **Vol/beta confirmed:** 59.4% annualised, beta 1.01 vs SPY (252d) — but R² ≈ 0.08, so beta is a poor descriptor. Use the profile's 1.96 as the risk-sensitivity anchor.
- **Correlations (180d):** APP **0.45** (highest), RBLX 0.37, SPY 0.31, CRM 0.17. Critical for portfolio fit — see §4.

---

## 1. Agent Conviction Summary

| Agent | View | Conviction | Key Finding |
|---|---|---|---|
| Growth | **BUY** (not Strong) | High | Vector +126% YoY/+40% QoQ; strategic rev +59%; Q4 guided +65–67%; ~16x FY27E EBITDA vs APP 40x |
| Sector | **Neutral sector / positive sub-segment** | Medium | Only name in comp set where the *trend line*, not the level, is the case; but subscale vs APP (~1/3 revenue, ~half margin) |
| Value | **HOLD; buyer ≤$36** | High | Prob-weighted IV **~$45** vs **$53.49** → 19% *premium*, not a discount. Owner earnings 37% below reported FCF |
| Short | **SHORT** (not Strong) | Moderate-High | **No fraud** (Beneish −2.956, negative accruals). Pure expectations short; target **$32–38**, stop >$57 |
| Fin Risk | **IG-equivalent, unrated** | High | Net cash ~$0.4B, coverage ~36x adj. EBITDA, no liquidity risk. **2027 converts convert at $48.89 — only 9% cushion** |
| Macro | **Neutral, negative asymmetry** | High | 10Y 5.02%, real yield 2.85%, two more hikes signalled; 72% non-US revenue vs USD +6.8%; −11% in one day on a 20bp move |
| Geo Legal | **MEDIUM** | Medium | China 18% of rev and fastest-growing; **PIF/Silver Lake ~$25B take-private → >70% CFIUS review**; legacy suits cleared |
| Non-Fin Risk | **HIGH** | High | Governance **WEAK**: Silver Lake board seat + $207M sale during live bid; **AppLovin arbitration strikes at Vector's data input** |
| Alt Data | **Neutral, bearish skew** | Medium | Consensus ($694.6M) sits *above the top of guidance* into Q4 app-ad spend **−8.5%**, gaming = 90% of the cut. Print in 47 days |
| Quant | **SELL** — *discredited on price* | Low | Value/quality/low-vol flags valid at $53.49; momentum/sharpe/alpha computed on a stale panel. **Do not rank on it** |
| ESG | **Neutral** | Medium | Average, improving. Board refresh + PSU alignment offset by the live bidder-in-boardroom conflict |
| **Portfolio Strategist** | **PASS on new capital / HOLD ≤1.5%** | **Medium** | See below |

---

## 2. Consensus Assessment: **SPLIT — and the split is instructive**

The disagreement is **not about facts**. Every agent accepts: Vector is compounding at 126%, gross margin inflected to 81.9%, Q3 was the first GAAP-profitable quarter, and the balance sheet is net cash. The disagreement is entirely about **what price those facts are worth.**

That resolves into two coherent camps:

- **Camp A (Growth, Sector):** on relative value, 16x FY27E EBITDA for 35% growth is cheap against APP at 40x.
- **Camp B (Value, Short, Macro, Alt Data, Non-Fin):** on absolute value, the stock trades *above* intrinsic value, into a negative-duration macro tape, with a binary print 47 days out and a governance conflict at the top.

**Two independent agents converge on the same number, which is the single strongest cross-agent signal in this dataset.** The Value researcher's buy price is **≤$36**; the Short analyst's target is **$32–38**. They arrived there by unrelated methods (owner-earnings DCF vs. forward-multiple de-rate). The Growth case never disputes that arithmetic — it substitutes a peer multiple.

**Precedence rules applied:**
1. **Short's fraud override does NOT trigger** — he explicitly cleared the accounting (Beneish −2.956, clean SOX cert, no restatement). His signal is therefore a *valuation* input, which reinforces Value rather than overriding it.
2. **Non-Fin Risk's AppLovin arbitration takes precedence over the Growth thesis.** Geo Legal ("SDK data collected without proper consent") and Non-Fin ("trade-secret misappropriation striking the *input* to Vector") independently identify the **same asset-level failure point**: the Ad Quality SDK data flow that feeds the product generating essentially all of the growth. Damages are survivable; a data-use injunction is not. No sell-side model carries this.
3. **Alt Data's Q4 signal overrides Growth's catalyst list for the near term.** Growth lists the Feb 10 print as an *upside* catalyst; Alt Data shows consensus already 1.1% above the guide midpoint into a **contracting** ad category. Same event, opposite sign — and Alt Data has the third-party evidence (Singular Q4).

**Agreement High on:** the turnaround is real, cash-backed, and the moat is thin in Grow and narrowing in Create.

---

## 3. Position Sizing: **1.0–1.5% of portfolio (cap), PASS on new capital at $53.49**

| Test | Result |
|---|---|
| Conviction (risk-weighted) | **Medium-Low** — 5 negative, 3 neutral, 1 positive, 1 partial, 1 discredited |
| Risk flags | **4 simultaneous**: HIGH non-financial, MEDIUM geo-legal, HIGH realized vol (59%), binary event in 47 days |
| Kelly fraction | Probability-weighted IV **~$45** < price **$53.49** → **edge ≈ 0 to negative.** Kelly says *zero*. Only the momentum/growth optionality justifies a non-zero position |
| Rule applied | "Low conviction or multiple risk flags: **0.5–1% or pass**" |

**Recommendation:**
- **Existing holders: HOLD, trim to ≤1.5%** if the position has grown past that on the +192% run. Do not add.
- **New capital: PASS at $53.49.** If a position is required for mandate/universe reasons, **initiate at 1.0% maximum** — sized to a ~2x-beta name, not to the thesis.

**Why not larger despite the accelerating fundamentals:** at 59% realised vol, a 3% position carries the same variance budget as a ~7% position in a market-beta name. The stock has gapped −21% (30-Jan), −26% (11-Feb) and −34% in a single session within twelve months. Sizing dominates conviction here.

**What would move me to 2.5–3%:** Q4 GM held >78% **and** FY27 guide ≥$3.2B **and** the AppLovin arbitration resolved without data-use restriction. Any two of three justifies ~2%; all three justify 3%.

---

## 4. Portfolio Fit Analysis

**Sector/factor:** Adds to Technology/Software-Application **and** the AI-ad-tech factor. Unity is now ~73% Grow — it is functionally an ad-tech company with an engine attached. If the book already holds APP, META, GOOGL or any performance-marketing exposure, this is a **double-down, not a diversifier.**

**Correlation — the critical finding:**

| Pair | 180d corr | Read |
|---|---|---|
| **U–APP** | **0.45** | Highest. **Do not pair.** APP is the direct competitor; owning both is one bet on mobile UA spend, levered twice |
| U–RBLX | 0.37 | Moderate — gaming/creator beta |
| U–SPY | 0.31 | Low |
| U–CRM | 0.17 | Very low |

Correlation *looks* attractive — genuinely low versus enterprise software. **But R² vs SPY is ~0.08–0.09: 92% idiosyncratic.** Translated: Unity adds *portfolio* diversification in the correlation sense while providing **no downside protection whatsoever.** In a risk-off event it behaves as a standalone high-beta security, not as a hedge. Capacity should be sized as a single-name idiosyncratic bet, not as a factor sleeve.

**Factor tilts introduced:** high momentum (post +192%), high volatility, negative GAAP earnings quality, event-driven/M&A. This **increases crowding risk** if the portfolio already owns recent momentum winners — note Alt Data's observation that "Unity stock" search interest fell from 100 to 12 *while* price made highs: the rally is institutionally driven and has **no retail bid to absorb a miss.**

**Duration/rate tilt — the mismatch to flag:** Macro has the 10Y at 5.02% with two further hikes signalled and a ~2.85% real yield. A 9–10x EV/sales, beta-1.96 name is the most rate-sensitive instrument in a growth book. If the portfolio is already long duration, adding U compounds an unintended macro bet that no agent's fundamental work would endorse.

---

## 5. Entry Strategy: **Scale-in, heavily back-loaded — or simply wait 47 days**

**Do not buy all at once.** The Feb 10, 2027 print is a genuine two-sided binary, and the evidence skews *against* the near term: consensus revenue sits above the top of management's guide, into a Q4 where third-party data shows app ad spend −8.46% QoQ with gaming driving ~90% of the cut. History favours a beat (7/7 revenue beats, accelerating: +1.3% → +6.2% → +9.7%), but the *cadence* is decelerating versus the +9.7% needed to clear the new bar.

**Structure:**
- **Now: 0% new capital.** The asymmetry is poor — +11% to analyst median ($60), +5.5% to the reported take-private price (~$56), versus −16% to probability-weighted IV ($45) and −33% to the $36 zone.
- **If forced to hold: 1.0% now, 0% until the print.**
- **Post-print add (to 2.5–3%):** only on GM >78% **and** FY27 guide ≥$3.2B. That is the Short analyst's own kill criterion — buying on his stated invalidation is the cleanest evidence-based entry available.
- **Post-print add on a de-rate:** an air-pocket to **$38–43** that comes from *multiple compression, not guidance cuts* is the highest-quality entry at any point in the next two quarters.

> **Note on the M&A floor:** a ~$25B deal on ~443M shares ≈ **$56.4**. Anyone assuming the take-private provides downside support is wrong — it sits only ~5% above spot and therefore **caps upside rather than cushioning drawdown.** Worse, Silver Lake sold 4M shares at $51.75 in December with the 10b5-1 box unchecked. Treat the deal as a **ceiling, not a floor.**

---

## 6. Risk Management Rules

**Stop-loss (price):** **$44.50 close basis** (−17%). Rationale: breaks the Nov 5 earnings gap (~$48) and the Dec 16 low ($46.43); below that, the post-earnings uptrend is structurally broken. At a 1.0% position this is ~17bp of portfolio risk — sized correctly for a 59%-vol name. Widen to $42 if sized at 2%+.

**Trim triggers:**
1. **$57–60 → trim one-third.** Above $56.4 you are paying *more* than the reported take-private price, holding a stock with no M&A floor and no sell-side upside (median target $60).
2. **$63–65 → trim to core (≤1.0%).** Wedbush's $63 and the top of the analyst range; the bull DCF ($75) requires Vector >30% growth through 2029 — do not underwrite that.
3. **$72+ → exit.** Fully prices the bull case.

**Thesis invalidation (fundamental, exit regardless of price):**
1. **Q4'26 gross margin <76%.** This is the Short's core flag and the single highest-value check: 81.9% is 6–7pts above structural, worth ~$49M/quarter. Under 76% and ~40% of the GAAP profit story vanishes.
2. **Vector growth <60% or Grow guidance cut.** The entire re-rating rests on one product with two quarters of hyper-growth.
3. **AppLovin arbitration restricts or enjoins Ad Quality SDK data collection.** ⚠️ **The most under-priced risk in the book** — this hits the *input* to Vector. A damages award is fine; a data-use restriction breaks the model. Escalate to immediate exit, no stop-loss discretion.
4. **FY27 revenue guide <$3.0B.**
5. **10Y sustained >5.40%** — compound with any margin softness; this is the channel that produced the −11% single-day move.

**Governance watch (does not gate sizing but gates adding):** an insider-disclosure or special-committee dispute tied to the Silver Lake board seat during live bid talks.

---

## 7. Final Portfolio Action: **PASS (new capital at $53.49) / HOLD-and-trim-to-1.5% (existing)**

**The recommendation in one line:** the turnaround is real and cash-backed — the Short analyst cleared fraud explicitly, which is the most valuable finding in the set — but at $53.49 the stock trades ~19% **above** probability-weighted intrinsic value, the two most rigorous valuation agents independently converge on **$35–45**, the entire growth case funnels through a single algorithm whose data input is under litigation, and the next 47 days contain a binary print with consensus already above guidance into a contracting ad market.

**That is a textbook "right story, wrong price, wrong week" configuration.** Size it as a 1.0% option on the Vector thesis, not as a 3–5% conviction position, and let the Feb 10 gross margin line — not the narrative — determine whether it becomes one.

**Overriding discipline:** conviction here is *Medium*, but the uncertainty is **idiosyncratic, not market-related** (R² 0.08). No amount of diversification elsewhere in the book protects this position. Position size **is** the risk control.

---

*Gaps to note for the memo: patent/R&D trend unavailable (tool failure); no primary 10-K/DEF 14A (SEC 403 on three separate feeds, flagged independently by Non-Fin, ESG and Geo Legal); no peer quarterly data so latest-quarter benchmarking is Unity-only; no observable credit spreads (unrated, no CDS). The 10-Q should be pulled manually to confirm total debt (~$2.24B) and the Q3 COGS composition before the gross-margin anomaly is resolved one way or the other.*
