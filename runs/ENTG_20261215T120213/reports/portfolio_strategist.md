# Portfolio Strategist

- Symbol: ENTG
- Elapsed: 106.8s

---
# PORTFOLIO CONSTRUCTION RECOMMENDATION — ENTG (Entegris, Inc.)

**Price $132.69 (14-Dec-2026 close, verified) · Mkt cap $20.2B · EV $23.7B · 152.2M sh**

---

## 0. Data Reconciliation Before Sizing (material to the recommendation)

Three discrepancies across the agent reports would distort sizing if left unresolved. I resolved all three against the data layer.

| Issue | Conflicting readings | Resolution |
|---|---|---|
| **Current price** | $132.69 (sector, value, short) / $179.59 (quant, fin-risk) / $141.39 (alt-data) | **$132.69 confirmed** as the 14-Dec close. The $179.59 figure is the 30-Jun close; $141.39 is the 11-Dec close. Momentum and vol statistics built on $179.59 are stale. |
| **Beta** | 1.40 (5-yr monthly, sector) vs **3.24** (daily, quant/fin-risk) | Both are real but measure different things. R² vs SPY is only **0.44**, so daily beta is inflated by idiosyncratic variance. For risk budgeting I use **~2.0** — a blend that respects the 3.24 downside beta without over-penalizing a low-R² regression. This is the single most conservative assumption in the sizing. |
| **ROIC** | 11.8% (value, quant, tool) vs **4.8%** (short analyst) | **The short analyst is right.** The tool's 11.77% is contaminated by the same FY25 SG&A sign error the Fin Risk Analyst identified (reported operating income $923.5M vs true EBIT $454.4M). True FY25 ROIC ≈ **5–7%**, below a ~9.5% WACC. Ex-goodwill tangible returns are ~24%. Both facts are true: the *business* earns high returns; the *price paid in 2022* does not. A buyer today inherits the goodwill. |

Also verified: 252-day volatility **80.1%**, max drawdown **41.8%**, correlations to AMAT/LRCX/KLAC/MKSI of **0.82–0.86**, FY27 consensus EPS **$5.73** (10 analysts), FY28 **$6.96** (6 analysts), next print **9-Feb-2027** on $1.36 / $1,043M.

---

## 1. Agent Conviction Summary Table

| Agent | View | Conviction | Key Finding |
|---|---|---|---|
| **Sector Researcher** | Constructive (ATTRACTIVE sector) | **High** on business, Med on timing | Top-2 CMP/filtration franchise, 18–36mo qualification lock-in, best materials-intensity leverage in peer set; but "mid-cycle, not early-cycle" and Gartner's 2028 pause caps the multiple |
| **Growth Researcher** | **BUY** | **High** (not Strong Buy) | Organic inflection is real and measurable: +25% rev, backlog >2x y/y, book-to-bill >1, GM +530bps with *zero pricing*, FY27 EPS +31%. Upgrade trigger: $115 **or** Q4 beat + FY27 ≥$4.4B |
| **Value Researcher** | **HOLD** | **High** | Intrinsic value **$110–120**; price is a 10–20% *premium*. Buy zone ≤$88–90. Trim >$155–160. "Great assets, improving execution, wrong price" |
| **Quant Analyst** | **NEUTRAL / Hold** | Medium | Worst-in-class on value (85.6x P/E), quality (ROE 5.96%), and low-vol (80% σ) *simultaneously* — no safety net beneath the momentum. Sole offset: best-in-peer accruals |
| **Short Analyst** | **NO EDGE** (fraud REJECTED) | **High** | Beneish −2.62, four years negative accruals, cash conversion ~3x — **no accounting case**. Valuation case valid but mistimed. Would short >$160–165 |
| **Fin Risk Analyst** | MODERATE | High | BB+/Ba1 positive outlook; net leverage 3.08x falling ~100bp/yr; **no maturities before 2028**; EBIT coverage 2.27x→3.34x. Downturn binding constraint is coverage, not liquidity |
| **Non-Fin Risk Analyst** | MODERATE | High | **Zero open-market insider buys vs 43 sales / $50.8M** in 12 months; CFO seat turned over twice in 5 months; one customer ~15% of sales |
| **Geo Legal Researcher** | **MEDIUM-HIGH** | High | ~20% China + ~20% Taiwan = ~40% of revenue in the US–China flashpoint. Legal/IP contained (DuPont settled). PFAS is the unquantified vector |
| **Macro Researcher** | **UNFAVOURABLE** | High | Fed *hiking* (4.13%), core PCE 3.3%, 10Y 4.97%, USD +5.5%. **Neutral-to-positive for earnings, clearly negative for the multiple** — that split *is* the debate |
| **Alt Data Analyst** | **BULLISH** (moderate) | Low–Medium | Beat rate 85.7%, avg surprise +7.6%, four quarters of *building* beats; capacity doubling + Kioxia + SiC/diamond. Explicitly "a fundamentals edge, not a timing edge" |
| **ESG Analyst** | **AVERAGE / Neutral** | High | Sub-$1M lifetime penalties, no PFAS mass-tort. Not a thesis driver, not a constraint. Say-on-pay 77.2% is the real flag |
| *(Portfolio Strategist)* | *Initiate small* | — | Synthesis below |

---

## 2. Consensus Assessment: **SPLIT** (business quality: High agreement / price: Split / timing: Split)

**Where all eleven agents agree (this is the strong part of the case):**
- **The business is high quality and the moat is real.** Growth, Value, Sector, Short, ESG and Quant all concede qualification lock-in, design-in status and genuine switching costs. There is no dissent.
- **The fundamental inflection is genuine and organic.** +25% revenue, 48.9% adjusted gross margin, backlog more than doubled, record FCF. Even the Short Analyst calls this "the strongest bull data point in this entire file."
- **There is no accounting fraud and no credit event.** Beneish −2.62, negative accruals, no enforcement actions, no maturities before 2028. The fraud thesis is unanimously rejected.
- **Nobody recommends selling or shorting at $132.69.** The Short Analyst explicitly declines to press the short and calls it a "crowded trade with poor near-term risk/reward."

**Where they split — and how I resolve it:**

The Growth Researcher says BUY and the Value Researcher says HOLD **on identical facts**. This is not a factual dispute; it is a discount-rate and terminal-multiple dispute. I resolve it in favour of the Value Researcher, for one decisive reason: **the Macro Researcher independently establishes that every variable driving the multiple is moving the wrong way.** In a hiking cycle with a 4.97% 10-year, a 30x-forward-earnings, 80%-volatility, 70%-international franchise does not get the benefit of the doubt on terminal value. The 2028 pause risk is not hypothetical — it is quantified in the consensus dispersion itself: **FY28 EPS estimates range from $4.07 to $10.04 across six analysts, a 147% spread.** No one knows what 2028 looks like.

**The decisive non-consensus finding:** the Short Analyst's bear math ($60 on a 15x multiple applied to a 10% revenue shortfall) and the Value Researcher's DCF ($91–99 at an honest 8.5–9.5% WACC) arrive at broadly the same place from completely different methods. When two independent agents with opposite mandates converge on ~$60–100 of downside, that is the risk to size against — not the $197 median price target.

**Net:** I do not have an edge that justifies a full position. I do have enough to justify a small one.

---

## 3. Position Sizing Recommendation: **1.5% starter, max 2.5%**

| Derivation step | Output |
|---|---|
| **Full Kelly** (p=0.45 up to ~$197 / q=0.55 down to ~$95; b=1.71) | **12.8%** — absurd for an 80%-vol name; discard |
| **Quarter-Kelly** (fractional, for estimation error) | **~3.2%** |
| **Volatility constraint** (target ≤1.2% portfolio vol contribution at σ=80%) | **~1.5%** |
| **Beta constraint** (at blended β 2.0, a 1.5% weight = 3.0% market-equivalent; 2.5% = 5.0%) | Caps at **2.5%** |
| **Risk-flag haircut** (leverage 3.1x, geo MEDIUM-HIGH, macro UNFAVOURABLE, zero insider buying, price above intrinsic) | −0.5% |
| **FINAL STARTER** | **1.5% of portfolio** |

**Rationale.** The framework's "medium conviction *or* elevated risk → 1–3%" bucket fits, but ENTG trips **four** of the "low conviction or multiple risk flags" conditions (valuation premium, macro hostility, 3.1x leverage, zero insider corroboration). That argues for the bottom of the range, not the top. Conversely, conviction on *business quality* is genuinely high across eight agents and the near-term catalyst is strong — passing entirely would be an overreaction to a tape problem rather than a company problem.

**Why not larger:** at 1.5% with a 3.24 daily beta, ENTG already contributes **~4.9% market-equivalent exposure** — roughly the beta footprint of a 5% index position. Sizing this like a normal 3% holding would import a 10% market-equivalent bet into a name that fell 57% peak-to-trough in 2025 and 22% in seven sessions this month.

**Why not smaller / pass:** the stock is 28% off its June high and has *already* de-rated 22% in seven sessions into a hostile macro print. That is a materially better entry than three weeks ago, the sell-side has not cut a single target, and the 9-Feb catalyst has an 85.7% beat rate behind it.

---

## 4. Portfolio Fit Analysis: **POOR on diversification — this is a levered semicap proxy, not a diversifier**

**Correlation (252d, verified):**

| | ENTG | AMAT | LRCX | KLAC | MKSI | SPY |
|---|---|---|---|---|---|---|
| **ENTG** | 1.00 | **0.82** | **0.85** | **0.86** | **0.84** | 0.66 |

- **Sector concentration:** ENTG is 0.82–0.86 correlated with every major semicap name. It is **not a diversifier** — it is the *same* AI-capex factor with more leverage and more idiosyncratic risk. If the portfolio already holds AMAT/LRCX/KLAC/MKSI, adding ENTG is concentration dressed as a new position.
- **Factor exposure — this is the key finding:** ENTG *worsens* nearly every factor the portfolio wants. It is worst-in-peer on **value** (85.6x P/E vs 23.9x median), **quality** (ROE 5.96% vs 38.6% AMAT / 58.3% LRCX), and **low-volatility** (80% σ, β 3.24) *simultaneously*. It adds **momentum** (+72.7% 12-1) and **earnings quality** (best-in-peer negative accruals) — and nothing else. A portfolio already long momentum and short quality would be doubling down.
- **The one genuine offset:** R² vs SPY of just 0.44 means **56% of ENTG's variance is idiosyncratic.** That is real diversification *of variance* — but it is uncompensated, firm-specific risk (customer concentration, Taiwan, PFAS, leverage), not a factor premium.
- **Correlation is regime-dependent and asymmetric.** The 0.82–0.86 figures are full-period. In a semiconductor drawdown — exactly when diversification matters — these converge toward 1.0. The April-2025 episode (−16%, +24.7%, −12.2% on consecutive days) is the template.

**Sizing rules I would impose at the portfolio level:**
1. Count ENTG against the **semiconductor/semicap bucket**, not as a separate position. Total bucket cap ≤15%.
2. **Fund it by trimming a higher-quality, lower-beta semicap holding** (KLAC or LRCX) rather than adding net semis exposure. Same factor, better quality, lower volatility — there is no portfolio-level argument for owning both at full weight.
3. **Do not add ENTG to a book already holding >8% semicap.** In that case, pass.
4. Re-run the correlation matrix if the 10Y breaks 5.25% — this name's beta to the discount rate is the dominant live exposure, not its beta to SPY.

---

## 5. Entry Strategy: **Scale in across three tranches — do not buy full size at $132.69**

The price sits **10–20% above** the Value Researcher's $110–120 intrinsic value while the near-term catalyst is eight weeks out. Both facts are actionable simultaneously: buy a *little* now for catalyst exposure, buy *more* if the multiple compresses.

| Tranche | Size | Trigger | Rationale |
|---|---|---|---|
| **1 — Now** | **0.75%** | At market, ~$132.69 | Secures exposure to the 9-Feb catalyst (85.7% beat rate, avg +7.6% surprise) at a price already 22% below the 3-Dec level. Small enough that a further 20% drawdown costs ~15bps of portfolio. |
| **2 — Pullback** | **0.50%** | **$115–120** | Converts to the top of the Value Researcher's intrinsic range *and* the Growth Researcher's explicit upgrade trigger ($115). This is the one price at which both the value and growth frameworks agree. |
| **3 — Confirmation** | **0.75%** | **9-Feb-2027: Q4 beat + FY27 revenue guide ≥$4.4B** | The Growth Researcher's stated Strong-Buy condition. Removes the 2028-uncertainty discount by putting a real number on FY27. |
| **Total** | **2.0%** | — | Leaves 0.5% headroom to 2.5% cap only if volatility normalizes below 60%. |

**Explicit anti-chasing rule:** if ENTG rallies to **$160+** before Tranche 2 fills, **do not chase**. Hold the 0.75% starter and begin trimming into that strength — $160–165 is simultaneously the Short Analyst's flip-to-short zone and the Value Researcher's trim zone. Converging signals from opposite mandates at the same price is the strongest sell signal in this file.

---

## 6. Risk Management Rules

**Stop-loss (hard, price-based): $105.00 close (−21%).**
Justified structurally, not arbitrarily: it sits below the July-2026 low of $107 and well below the November low of $116.58. A close below $107 breaks the entire 2026 uptrend sequence. At a 1.5% position this caps portfolio loss at **~31bps** — well inside tolerance.

**Fundamental stop (triggers a review regardless of price) — any one of:**
- DSO back above **58 days** (the Short Analyst's specific tripwire; the 2024 spike to 60.2 days was the last warning)
- Book-to-bill falling **below 1.0** or backlog failing to grow y/y
- Adjusted gross margin falling **below 46%** (signals the pricing/mix inflection has broken)
- Net leverage rising back above **3.5x**, or the S&P outlook reverting from positive

**Thesis invalidation (exit the position):**
1. Two consecutive quarters of revenue growth **below 10% y/y** — the inflection thesis is dead.
2. **FY27 revenue guidance below $4.2B** on 9-Feb (vs $4.335B consensus) — the 15% CAGR model is broken.
3. **BIS extends controls to Entegris's own China-based manufacturing**, or PRC designates ENTG on the Unreliable Entity List — this is the ~20%-of-revenue tail the Geo Legal Researcher rates HIGH probability of incremental restriction within 12–24 months.
4. **Goodwill impairment** on the $4.72B CMC intangible base — non-cash, but it would confirm the Value Researcher's sub-WACC ROIC critique and force a full re-underwrite.
5. First hard evidence of memory/logic **order push-outs** (the Short Analyst's flip-to-short catalyst).

**Trim triggers:**
- **$160–165:** trim one-third. Two independent agents (Value's trim zone, Short's short zone) converge here.
- **$180–195:** trim to a token/half position. This is 90%+ of the $197.5 median price target, and the median target was set when the stock was $142–166 — i.e., it is *stale, not fresh conviction*.
- **Time-based:** if by 30-Jun-2027 the position is flat-to-down while FY27 guidance has been raised, reassess — that combination would mean the multiple, not the earnings, is the binding constraint, which is the Macro Researcher's core warning.

**Position-level monitoring:** re-run the correlation matrix and beta quarterly. If daily beta stays above 3.0, hold the position at 1.5% and do not execute Tranches 2–3 — the volatility, not the thesis, becomes the binding constraint.

---

## 7. Final Portfolio Action: **INITIATE (small starter, 1.5%) — staged scale-in to 2.0%, not a full position**

**This is not a BUY and it is not a PASS.** It
