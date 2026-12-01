# Quant Analyst

- Symbol: DKS
- Elapsed: 51.1s

---
# DKS — Dick's Sporting Goods | Quantitative Factor Report
**Sector:** Consumer Cyclical / Specialty Retail · **Price:** $150.55 · **Mkt Cap:** $12.8–13.4bn · **EV:** ~$19.2bn · **Div yield:** 3.32%

---

## 1. Factor Scores Table

Peer set for ranks: **HD, LOW, TJX, ASO, DKS** (n=5 → each rank step ≈ 20 percentile points; ranks are coarse, treat as indicative).

| Factor | Raw Metrics | Score /10 | Peer Rank | Signal |
|---|---|---|---|---|
| **Value** | P/E 15.1 · EV/EBITDA 11.34 · P/B 2.31 · P/FCF 32.03 · FCF yield ~3.1% | **7.0** | **2/5** on earnings multiples, 3/5 blended | **Attractive** |
| **Momentum (12-1)** | −19.04% (252d ex-last-21d) · 6m: **+5.43%** | **2.5** | **5/5** | **Negative** |
| **Quality** | ROE 15.33% · GP/Assets 0.326 · Accruals −3.95% · ROIC 10.0% (was 19.2%) | **4.0** | **4/5** | **Weak / deteriorating** |
| **Low Vol** | Vol 56.5% · Beta 0.737–0.741 · Max DD −48.9% | **1.0** | **5/5** | **Very negative** |
| **Earnings Revision** | Tool: +14.4% "upgrade" — **artifact, see note** · PT trend: 8 cuts (Aug-26) → 4 raises (Nov-26) | **4.5** | ~3/5 | **Mixed / stabilizing, low confidence** |

**Value detail:** 2nd cheapest on P/E (15.1 vs peers 12.6–28.4) and EV/EBITDA (11.3 vs 9.8–19.1); only P/FCF (32.0) screens rich — distorted by Foot Locker integration capex. Cheapest large-cap in the set ex-ASO.

**Quality detail:** Lowest GP/Assets of the five (0.326 vs HD 0.522, TJX 0.523, LOW 0.534) — structurally lower-margin retail. Only accruals quality is good (CFO/NI = 1.81×, accruals −3.95%). Piotroski **F-Score 5/9** (moderate); points lost on: no ROA improvement, no gross-margin improvement, no asset-turnover improvement, and **share dilution** (FL deal).

**⚠ Earnings Revision data caveat:** the revision tool compared the FY-**2031** consensus (EPS $18.17) against the FY-**2030** consensus ($15.88) — different fiscal periods, so the "+14.4%" is **fiscal-year growth, not a revision**. A valid revision read must come from price-target/rating flow: **Aug 2026 was a broad downgrade cycle** (Truist Buy→Hold, Telsey, KGI downgrades; PTs slashed from $264–300 to $99–180), followed by Nov 24–25 raises (Truist $128→150, Cantor $151, GS $182, WF $200). Direction has inflected **up** off a very depressed base, but dispersion is extreme ($99 BNP → $205 D.A. Davidson), i.e. high analyst disagreement, not conviction.

---

## 2. Price Statistics (252-day window, vs SPY)

| Metric | Value | Read |
|---|---|---|
| Annualised return | −17.64% | Underperformed |
| Annualised volatility | **56.5–57.4%** | ~2× sector (HD 28.6%, LOW 30.9%, TJX 26.4%) |
| Beta (OLS) | **0.741** | Low-market-sensitivity on paper (profile beta 1.095 on longer window — discrepancy) |
| **Alpha (annualised)** | **−32.4%** | Large negative, **not statistically significant** |
| R² vs SPY | **0.044** | Only 4.4% of variance is market — **95.6% idiosyncratic** |
| **Sharpe** | **−0.308** | Negative risk-adjusted return |
| **Sortino** | **−0.336** | Negative; downside dev dominates |
| **Max drawdown** | **−48.9%** | Peak ~$236.9 (Jun-26) → $121.15 (18-Sep-26) |
| Median analyst PT | ~$155–166 (latest 4 raises) | ~+3–10% vs spot; range $99–205 |

**Statistical honesty:** with R² = 0.044, the alpha estimate is nearly meaningless — SE(alpha) ≈ 56% annualised, so **t ≈ −0.6**. Do not cite the −32.4% alpha as evidence of manager skill/lack of it; the correct statement is *"DKS has no measurable market relationship; its returns are stock-specific event risk."* The 0.74 beta materially **understates** realised risk.

**What actually happened (verified from price data):** 25-Aug-26 gap-down **−30.7%** ($177.65 → $123.14) on **38.9m shares** (~13× ADV) — a single-day idiosyncratic repricing, almost certainly the Q2 print plus Foot Locker guidance reset. Rebound of +35% off the Sep low; the stock has since retraced to $150.55.

---

## 3. Composite Quant Signal

**Weighted composite (Value 25% / Quality 25% / Momentum 20% / Low-Vol 15% / Revision 15%):**
(7.0×.25) + (4.0×.25) + (2.5×.20) + (1.0×.15) + (4.5×.15) = **4.13 / 10**

### ➡️ SIGNAL: **SELL (moderate conviction)**

Rationale: only one of five factors (Value) is above median, and it is **offset by** (a) worst-in-peer momentum, (b) worst-in-peer volatility with a −48.9% drawdown, (c) quality in structural decline (ROIC 19.2%→10.0%, ROE 36.4%→15.3%), and (d) negative Sharpe/Sortino. Statistically this is a **value-trap profile** — cheap on earnings, but the "E" is the part being questioned by the market, and there is no momentum or estimate-revision support to act as a catalyst.

**Nuance:** if the mandate is deep-value/contrarian with a 24m+ horizon, the signal degrades to **Neutral** — the 6-month momentum is already positive (+5.4%), accruals are clean, and forward estimates (FY28E $13.23 → 11.4× P/E) imply a low bar. But there is **no statistical basis for a Buy today**.

---

## 4. Key Quant Risk Flags

1. **Idiosyncratic / event risk dominates (highest priority).** R² 0.044 means sector and market hedges provide almost no protection. Beta 0.74 is a **risk-model illusion**; size positions off 56% total vol, not beta. A repeat of the 25-Aug −31% gap is the modal tail risk at each earnings date.
2. **Value-trap / deteriorating-quality risk.** ROIC halved YoY (19.2% → 10.0%) post-Foot Locker; ROE 36.4% → 15.3%; F-Score 5/9 with dilution, no margin or turnover improvement. Cheap multiple + falling returns on capital = classic value-trap signature.
3. **Leverage.** Net debt ≈ $6.4bn (EV $19.2bn − mkt cap $12.8bn) on EBITDA ≈ $1.69bn → **~3.8× net debt/EBITDA**. Elevated for a 10% ROIC retailer; constrains buyback/div growth and amplifies equity vol.
4. **Momentum reversal risk is two-sided.** 12-1 momentum is −19% (sellers in control) but 126-day is **+5.4%**. A short-horizon reversal trade is live; a 12-month trend-following overlay is short. These conflict — do not size as a pure momentum long.
5. **Not crowded (positive).** DKS is a neglected, under-owned name; no factor-crowding or unwind risk. Liquidity is **excellent**: ADV ≈ 2.5–3.0m shares (~$400m notional), no capacity constraint.
6. **Analyst dispersion is extreme** ($99–$205 PT range, ~107% spread) — a proxy for genuine fundamental uncertainty, consistent with the 56% vol. Consensus breadth thins rapidly out the curve (12 analysts FY28, 5 FY31), so long-dated EPS estimates carry little weight.
7. **Data-quality gaps (disclosed, not corrected):** FY2031-vs-FY2030 estimate comparison makes the revision score unreliable; FY2024 accruals ratio reported as −480,816,000 (unit error); ROE/ROIC null for FY2023–24; profile beta 1.095 vs OLS 0.737–0.741; market cap $13.39bn (profile) vs $12.82bn (share-count calc).

**Bottom line:** Cheap, cash-generative, liquid, and unloved — but the quant stack says the cheapness is compensation for a genuine risk transfer, not a mispricing. **Sell / underweight until either ROIC stabilises above ~13% or 12-1 momentum turns positive.**
