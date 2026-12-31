# Quant Analyst

- Symbol: SNAP
- Elapsed: 36.7s

---
# SNAP Inc. — Quantitative Factor Report

**Price $5.90 | Mkt cap $10.15B | EV $11.91B | Comm. Services / Internet Content**

## 1. Factor Scores

| Factor | Score | Sector Rank* | Signal |
|---|---|---|---|
| **Value** | P/E −21.85 · EV/EBITDA −71.96 · P/FCF 23.22 · P/B 4.44 | **3 / 5** | **Mixed — disqualified on earnings** |
| **Momentum (12-1)** | +4.21% | **2 / 5** | Positive, but decaying |
| **Quality** | ROE −20.18% · GP/A 0.425 · Accruals −0.145 · F-Score 5/9 | **4 / 5** | Weak (ROE-driven) |
| **Low Vol** | Vol 65.9% · Beta 2.19 · MaxDD −31.0% | **5 / 5** | **Strong negative** |
| **Earnings Revision** | Tool output invalid (see flag) · PT median $7.00 (+18.6%) | n/a | Unreliable |

*Peer set = META, GOOGL, SPOT, DASH (1 = best of 5). **PINS is absent from the sector feed** — the closest pure comp is missing, so ranks are against mega-cap/adjacent proxies and should be read as indicative, not rigorous quintiles.

**Value bifurcation is the key finding.** SNAP has the *cheapest* P/FCF in the peer set (23.2 vs META 39.4, DASH 34.9, SPOT 45.7, GOOGL 47.1) yet the *worst* earnings multiples — it is the only loss-maker (net income −$460M). Cheap on cash, uninvestable on profit. See flag #3: that cash is not owner earnings.

**Quality nuance:** GP/A of 0.425 is genuinely 2nd of 5 (behind META 0.450, ahead of GOOGL 0.404, SPOT 0.366, DASH 0.355) — Novy-Marx quality is real. The composite nonetheless ranks 4/5 because ROE is −20.2%. Accruals of −0.145 (best in set) is **not** conservative accounting here — with SBC of $1.02B added back, negative accruals are mechanically manufactured. ROIC improving: −20.7% → −20.7% → −11.8% → **−7.62%**. Revenue +10.6% (FY25), 2-yr CAGR 13.5%, gross margin 55.0% (up 112bp).

## 2. Price Statistics (252-day, vs SPY)

| Metric | Value |
|---|---|
| Annualised return | **50.24%** |
| Alpha (annualised) | **+23.79%** (t ≈ 7.2 → significant) |
| Beta | **2.198** (R² = 0.313) |
| Annualised vol | 63.0% (alt calcs: 65.9%) |
| **Sharpe** | **0.798** (alt 0.923) |
| **Sortino** | **1.24** (downside/vol ratio 1.55) |
| Max drawdown | **−31.0%** |

Alpha is statistically significant but only 31% of variance is market-explained — **69% is idiosyncratic**, so a 2.2 beta plus stock-specific risk. Profile beta of 1.076 (long-window monthly) contrasts sharply with the 1-year daily 2.20; the low published beta **understates** current market sensitivity. Sharpe 0.80–0.92 is respectable in isolation and beats META (0.73) and DASH (0.53); GOOGL sits at 0.10.

## 3. Composite Quant Signal: **NEUTRAL** (negative tilt)

Best-in-class 12-1 momentum and a defensible GP/A are offset by worst-in-class volatility (65.9% vs peer 38–48%), negative ROE/ROIC, an F-Score of only 5/9 (fails on leverage, equity change, dilution — F5/F6/F7), and cash flow consumed entirely by compensation. Improvement trajectory is genuine (ROIC, gross margin, FCF $218M→$437M), but the level does not yet support a Buy on quant grounds alone.

## 4. Key Quant Risk Flags

1. **Momentum reversal risk — highest priority.** 12-1 is +4.21%, but 126-day momentum is **−6.31%**. The positive reading is front-loaded and has already rolled over; the +50% annual return sits *before* the exclusion window. Cross-sectionally SNAP also has the most to lose: peers META (−12.6%), GOOGL (−15.5%), DASH (−12.7%) are already negative, so SNAP's "rank 2/5" is relative strength in a weakening group.
2. **SBC-funded FCF — P/FCF of 23.2 is illusory.** SBC FY25 = **$1,016.8M** vs FCF $437.2M (17.1% of revenue). SBC-adjusted FCF = **−$580M**. Diluted shares rose 1.710B → 1.720B (+3.7%) *despite* a $2,745M buyback — repurchases only partially offset dilution, and were funded by the balance sheet, not operations.
3. **Estimate revision signal is invalid.** The revision tool compared FY2030 EPS ($0.528) to FY2029 EPS ($0.462) — **different fiscal years**, so its "+14.35% upgrade" is a growth rate, not a revision. No same-period 3-month-ago data exists in this feed. Genuine revision read: FY2026 consensus is still **negative (−$0.013)**, with the profitability inflection deferred to FY2027. Dispersion is extreme — FY2028 range $0.155–$0.538 (3.5x) — and FY2030 rests on only **13 analysts**. Treat as no signal.
4. **Leverage and refinancing cost.** Net debt ≈ $1.76B. Interest expense jumped **$21.6M → $89.0M (+313%)** YoY. F-Score leverage component fails (F5 = 0).
5. **Factor crowding: LOW — a positive.** Correlations 0.20 (SPOT) to 0.48 (GOOGL), all below 0.5; not a crowded long, so unwind risk is limited relative to its beta sensitivity.
6. **Liquidity: no flag.** $10.2B cap, $5.9B revenue — institutional capacity is ample. Sample-size caveat applies to the *rankings* (n=5 peers, one 252-day window), not to liquidity.

**Bottom line for the memo:** the bull case rests on operating leverage inflecting and a cheap FCF multiple; the quant data says that multiple is an artifact of stock-based compensation, momentum has already turned, and the stock is a 2.2-beta instrument with 69% idiosyncratic variance. Neutral — the numbers do not yet override the story.
