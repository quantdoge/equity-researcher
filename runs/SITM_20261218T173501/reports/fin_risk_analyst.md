# Fin Risk Analyst

- Symbol: SITM
- Elapsed: 90.6s

---
I have what I need. The picture is a genuine transformation: a net-cash company became a leveraged one inside three quarters. Writing the assessment now.

---

# SITM — SiTime Corporation
## Financial Risk Assessment | Data as of Q3 FY2026 (period ended 2026-09-30), market data to 2026-12-18

**Critical framing note:** SITM's risk profile changed structurally in 2026. Nine months ago it was a net-cash, no-debt company. It closed a major acquisition in Q3 2026 funded with **$1.32B of new debt, ~$2.4B of equity, and ~$1.6B of its own cash**, adding **$3.93B of goodwill/intangibles**. Any pre-2026 risk metric is now stale. I flag where the tool-supplied scores mislead.

---

## 1. Credit Risk Assessment

**Rating: Sub-Investment Grade (BB–/B+ equivalent, unrated)**

| Metric (9/30/26 unless noted) | Value | Read |
|---|---|---|
| Total debt | $1,319.1M (all long-term) | New; was $4.7M at FY25 |
| Cash + ST investments | $324.4M | Down from $1,921M in Q2'26 |
| Net debt | $994.8M | Was **–$803.7M net cash** at FY25 |
| Net debt / TTM EBITDA | **7.7x** | Aggressive for a cyclical semi |
| Debt / equity | 0.38x | Manageable |
| Debt / assets | 26.5% | Moderate |
| Interest coverage (TTM EBIT / interest) | **3.1x** | Thin |
| Interest coverage (Q3'26 annualised) | **1.6x** | Deteriorating |
| Short-term debt / near-term maturities | **$0** | No 12-month cliff |
| Current ratio | 5.56x | Strong |
| Cash / TTM interest | 44x | Ample |

**Why not Distress:** no near-term maturity wall (zero short-term debt), 5.56x current ratio, $324M cash, and the business just inflected to positive EBITDA ($129M TTM) and net income ($26.5M TTM). Liquidity is not the binding constraint.

**Why not Investment Grade:** leverage went from net cash to 7.7x EBITDA in three quarters; interest coverage of 3.1x TTM falls to ~1.6x on the Q3 run-rate; and **tangible equity is negative** (see below).

**The decisive credit fact — the equity cushion is entirely goodwill.** Goodwill + intangibles of **$4,155.8M = 83.4% of total assets** and **119% of book equity** ($3,493.3M). Tangible book equity is **–$662.5M**. Net debt / tangible assets = **121%**. The "0.38x debt/equity" ratio is therefore not a real cushion: an impairment is a direct hit to the only thing standing behind the debt.

---

## 2. Key Financial Risk Metrics Table

| Metric | FY2025 | Q3'26 / TTM | Comment |
|---|---|---|---|
| Revenue | $326.7M | $683.0M TTM | Q3 alone $298.7M (+90% QoQ) — acquisition step-up |
| Gross margin | 53.6% | 56.2% | But **63.0% Q2 → 51.6% Q3** — acquired mix dilutive |
| Operating margin | –18.5% | +2.4% | Genuine inflection |
| EBITDA | –$2.1M | ~$129M | Q3 D&A ($69.8M) inflated by purchase accounting |
| Net income | –$42.9M | +$26.5M | |
| FCF | $35.1M | $27.5M (9M'26) | See quality issue below |
| **FCF yield** | **0.22%** | ~0.23% | Essentially nil vs $16.1B cap |
| **Economic FCF (FCF – SBC)** | **–$68.4M** | **–$69.3M (9M'26)** | **Cash-flow quality red flag** |
| SBC | $103.5M (31.7% of rev) | $96.8M (9M'26) | ~3x EBITDA |
| Shares out | 69.4M (FY24) → 74.9M (FY25) → **90.4M** | +30% in 21 months | Persistent dilution |
| Altman Z (tool, FY25 basis) | **5.71 "Safe"** | **STALE** | Describes the pre-acquisition company |
| **Altman Z (my est., Q3'26, book equity)** | — | **1.63 → DISTRESS** | Below 1.81 threshold |
| Altman Z (Q3'26, market cap in x4) | — | **6.72 → Safe** | The divergence *is* the finding |
| Piotroski F-Score (tool, FY25) | 7 "Moderate" | **STALE** | F7 = 0 (dilution) already flagged |

**On the Z-score divergence:** on book equity the score is 1.63 (distress zone); on market cap it is 6.72 (safe). Both are "correct." The gap means the company's solvency rests on market confidence and goodwill rather than tangible assets — the classic post-acquisition setup where an impairment turns a "safe" score into a distressed one. Retained earnings are **–$207.6M** (x2 negative) and EBIT/TA is 0.003 (x3 near zero); the score is carried almost entirely by the x4 equity term.

**Reconciliation flags:**
- `calculate_leverage_ratios` returned **net_debt_to_ebitda = 379.8x** — arithmetically meaningless (near-zero FY25 EBITDA denominator). Ignore.
- Balance-sheet `net_debt` field (–$12.0M at FY25) contradicts cash less total debt (–$803.7M). I used the latter; the reported field appears to be a stale/erroneous roll-up.
- Interest coverage "null" at FY25 was correct (no interest expense existed then). It exists now.

---

## 3. Market Risk Profile

| Metric | Value | Interpretation |
|---|---|---|
| Annualised volatility (756d) | **88.6%** | Extreme; ~5.6% daily σ |
| Beta vs SPY | **2.91** (profile: 2.881) | ~3x market sensitivity |
| Max drawdown (3y) | **–60.6%** | Peak $300.49 (5/11/26) → trough $118.33 (11/5/26) |
| Sharpe ratio (rf=0) | 1.01 | Decent return, but earned via enormous risk |
| Sortino | **Not available** | Data gap — with a 60% DD, downside deviation is large |
| 2026 YTD | +50.9% ($117.73 → $177.72) | |
| Position vs May peak | **–40.9%** | |
| Off Nov 5 low | +50% in ~6 weeks | Violent two-way |

**This is a high-beta, event-driven security, not a compounder.** Verified single-session gaps: **+28% (5/7/26)**, **–13% on 9.1M shares (11/5/26, earnings)**, +18% (2/5/26), and a 190% run from March to May 2026 followed by a 60% collapse. Beta of 2.91 implies a 20% S&P drawdown mechanically maps to ~58% downside for SITM *before* any idiosyncratic move — and SITM has already demonstrated it can halve independently of the index.

**Valuation is itself a risk factor:** market cap $16.1B, EV ≈ $17.1B → **25.0x TTM revenue** and **~133x TTM EBITDA**. There is no cash-flow support (FCF yield 0.22%). The stock is priced for flawless execution of an unproven, debt-funded acquisition. The two >35% drawdowns in 2026 show what happens when that narrative slips.

---

## 4. Downside Scenario Analysis — Revenue –20%

Base: TTM revenue $683.0M, gross margin 56.2%, EBIT $16.6M, EBITDA $129.1M, net debt $994.8M, cash $324.4M.

| Line item | Base | Revenue –20% | Revenue –20% + $1.5B impairment |
|---|---|---|---|
| Revenue | $683.0M | $546.4M | $546.4M |
| Gross profit (56.2%) | $384.1M | $307.3M | $307.3M |
| EBIT | $16.6M | **–$60.2M** | –$60.2M |
| EBITDA | $129.1M | **$52.3M** | $52.3M |
| Net debt / EBITDA | 7.7x | **19.0x** | 19.0x |
| Interest coverage (EBIT) | 3.1x | **Negative** | Negative |
| Book equity | $3,493.3M | ~$3,493M | **~$1,993M** |
| Debt / equity | 0.38x | 0.38x | **0.66x** |
| Tangible equity | –$662.5M | –$662.5M | **–$2,163M** |
| Cash | $324.4M | ~$319M | ~$319M |

**Key finding: a 20% revenue decline does NOT create a liquidity crisis.** Because D&A is now enormous (~$107M TTM, running toward ~$280M annualised on the acquired intangibles), cash flow is sheltered. Post-shock EBITDA of $52.3M less interest $7.3M less capex ~$50M ≈ **–$5M/year**, covered by $324M of cash for decades. The company survives comfortably.

**The damage is to the equity and to covenants, not to solvency.** At 19x net debt/EBITDA and negative EBIT coverage, a 20% revenue shock almost certainly breaches a leverage-based maintenance covenant on $1.32B of debt (terms undisclosed — see gaps). That would hand leverage over to lenders at the worst moment.

**The severe tail is impairment.** With 83% of assets in goodwill, a growth-assumption reset forces a write-down. A $1.5B impairment leaves the company solvent but with tangible equity of –$2.2B and debt/equity at 0.66x — and remember book equity is only ~22% of the $16.1B market cap, so the *share price* downside in this scenario is far larger than the credit downside.

**Refinancing sensitivity (important):** implied cash cost of debt is only ~1.5–1.7% (Q3 interest $5.1M annualised vs $1.32B), which is inconsistent with a market-rate term loan in a 4.68% 2Y / 4.97% 10Y environment. This strongly suggests a **low-coupon convertible**. If instead it is floating-rate and reprices toward ~5%, cash interest becomes **~$66M/yr** against TTM EBIT of $22.5M → coverage of **0.25x** and EBITDA coverage of 1.96x. That is a covenant and liquidity event. Confirming the debt structure is the single highest-value diligence item.

---

## 5. Overall Financial Risk Rating: **HIGH**

**Rationale:** Fortress balance sheet → leveraged acquirer in nine months. Leverage of 7.7x net debt/EBITDA, thin and deteriorating interest coverage (1.6x on run-rate), an equity base that is 119% goodwill with *negative* tangible book, negative economic free cash flow after stock comp, persistent dilution, and extreme market risk (88.6% vol, 2.91 beta, –60.6% drawdown within 2026). Offset by genuine liquidity ($324M cash, 5.56x current ratio), no near-term maturities, and a real EBITDA inflection.

Not "Critical": no maturity wall, no liquidity cliff even in a –20% revenue scenario, positive EBITDA and net income.

---

## 6. Key Red Flags

1. **Goodwill concentration — the #1 risk.** $4.16B of goodwill/intangibles = 83.4% of assets, 119% of equity; tangible equity **–$662.5M**. An impairment is the most likely route to genuine distress.
2. **Leverage transformation.** Net cash of –$803.7M → net debt of $994.8M in three quarters; 7.7x net debt/EBITDA.
3. **Interest coverage fragility.** 3.1x TTM, ~1.6x on Q3 annualised. Implied coupon of ~1.5% looks convertible-like; if floating and repriced to market, coverage collapses to ~0.25x.
4. **Cash-flow quality is poor.** 9M'26 FCF of $27.5M exists only because $96.8M of SBC is added back; **economic FCF is –$69.3M**. FCF yield of 0.22% against a $16.1B market cap.
5. **Relentless dilution.** 69.4M → 90.4M shares (+30%) in 21 months; Piotroski F7 = 0. The Q3 raise (~$2.4B) was done at high prices and is unlikely repeatable after a drawdown.
6. **Valuation risk.** ~25x TTM sales and ~133x TTM EBITDA leave no room for error; two separate >35% drawdowns in 2026 prove the market will reprice violently.
7. **Gross margin compression on acquisition.** 63.0% (Q2'26) → 51.6% (Q3'26) — the acquired revenue is structurally lower-margin, which erodes the deleveraging story.
8. **Working capital drain.** Q3'26 operating cash flow –$6.6M on a –$126.5M working capital outflow during integration.
9. **Stale tool scores are actively misleading.** The Altman Z of 5.71 "Safe" and F-Score of 7 both describe a debt-free company that no longer exists. My restated book-equity Z is **1.63 (distress zone)**. Do not cite the 5.71 in the memo.

### Data Gaps (explicit)
- **Debt maturity ladder and covenant terms** — not available; short-term debt is $0 but the $1.32B schedule is unknown. This is the critical missing input.
- **Coupon structure** (fixed/floating/convertible, conversion price) — unconfirmed; inferred ~1.5% from reported interest.
- **Acquisition target, purchase price, and pro-forma EBITDA** — not identified from available data. This makes net debt/EBITDA of 7.7x an estimate; the range under different D&A normalisations is roughly 3x–26x, so treat leverage as "high and imprecisely measured."
- **Credit rating / CDS spreads** — no agency rating or CDS data available (company appears unrated).
- **Sortino ratio** — not computable from the tool.
- FY2025 Altman/F-Score and all `calculate_*` leverage/liquidity outputs are computed on the pre-acquisition balance sheet and should be superseded by the Q3'26 figures above.
