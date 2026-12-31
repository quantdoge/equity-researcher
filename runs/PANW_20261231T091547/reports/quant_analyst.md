# Quant Analyst

- Symbol: PANW
- Elapsed: 37.9s

---
# PANW — Quantitative Factor & Risk Report

**Palo Alto Networks | Technology / Software–Infrastructure | Price $522.92 | Mkt cap ~$400–429B**

⚠️ **Data integrity flag (read first).** The OHLC feed terminates 2026-02-20 at **$148.70**, while the profile, valuation, and risk modules use **$522.92**, and price targets are dated through 2026-12-30. The two vintages differ by ~3.5x. All factor/risk statistics below come from the newer vintage (through the current $522.92 quote); the OHLC series is stale and I have **not** used it for return math. Where an estimate depends on the missing window I say so rather than guess.

## 1. Factor Scores Table

| Factor | Score | Sector Rank | Signal |
|---|---|---|---|
| **Value** | P/E **1307.3** · EV/EBITDA **286.8** · P/B **14.53** · P/FCF **97.1** · FCF yield ~1.0% | **Bottom quintile** (2nd of 3 vs FTNT/CRWD) | **Very Negative** |
| **Momentum** | 12-1: **+6.94%** · 6-1: **+1.82%** | Mid-pack (decelerating) | **Weak Positive** |
| **Quality** | ROE **1.12%** · ROIC **2.32%** · GP/Assets **0.167** · Accruals **−0.0876** · F-Score **5/9** | **Low** (engine "low") | **Negative** |
| **Low Vol** | Ann. vol **59.4%** · Beta **1.24** · Max DD **26.3%** | **Worst quintile** | **Very Negative** |
| **Earnings Revision** | **Not measurable** — see note | N/A | **N/A (tool artifact)** |

**Value detail.** On every multiple PANW screens expensive; the P/E of 1,307 is a GAAP artifact of FY2026 net income collapsing to **$307M** on ~$11.4B revenue (~2.7% net margin). Peer context: FTNT (P/E 88.8, EV/EBITDA 70.2, P/FCF 73.8) is genuinely cheaper; CRWD is not profitable (EV/EBITDA 1,470, P/FCF 208). PANW sits between them — cheap vs CRWD on cash multiples, dear vs FTNT. It is not a value stock on any construction.

**Momentum detail.** Both lookbacks are positive — the only factor tailwind — but 6-1 (+1.82%) is materially weaker than 12-1 (+6.94%), i.e. **momentum is decaying**, not accelerating. That is the classic pre-reversal signature rather than a breakout signature.

**Quality detail — the key deterioration.** ROIC fell **15.23% (FY25) → 2.32% (FY26)**; ROE **14.49% → 1.12%**. Piotroski 5/9 with failures on ROA improvement, gross-margin improvement, asset-turnover improvement, and **share dilution (F7 = 0)**. One genuine positive: accruals are **−0.0876** (strongly cash-backed; OCF $4.55B vs NI $0.31B) and have been negative four years running — earnings are understated, not overstated. Quality weakness is real but is a *margin/investment* problem, not an accounting-quality problem.

**Earnings Revision — do not use the tool output.** The revision module returned **−100%** by comparing FY**2031** consensus EPS of **0.00** (zero analysts, placeholder period) against FY2030's $5.64. That is a missing-data artifact, **not** a downgrade. The usable curve: FY2026 $3.78 (29 analysts) → FY2027 $4.28 (31) → FY2028 $4.92 (20) → FY2029 $5.72 (12), i.e. ~13–15% implied EPS growth. Only one estimate vintage was retrievable, so **true 3-month revision breadth cannot be computed** — a genuine gap. Directional proxy: six of the last ten published price targets were **raised** (Jefferies $550, Rosenblatt $460, Freedom $450, BTIG $442, DA Davidson $430, Morgan Stanley/Evercore $418) against one downgrade to Hold at $400 (StoneX, 2026-12-30) — mild upward skew, but note the $400 target is now **~24% below spot**, so the analyst floor has fallen behind price.

## 2. Price Statistics (252d, vs SPY)

| Metric | Value | Read |
|---|---|---|
| Annualised return | **176.71%** | Exceptional — reflects the Feb→Dec 2026 re-rating |
| Annualised volatility | **59.69%** | ~3.7x market; extreme |
| Beta (regression) | **1.243** | High, and stable across vol/beta modules (low-vol module 1.236) |
| Alpha (annualised) | **+152.9%** | **Statistically fragile** — see below |
| R² vs SPY | **0.1229** | Only 12% of variance explained |
| Sharpe | **2.96** | Very strong, but flattered by a low-vol denominator and 0% rf assumption |
| Sortino | **5.53** | Upside/downside ratio ~1.9x the Sharpe — return path skewed up |
| Max drawdown | **26.34%** | Meaningful; single-day −24.9% and −14.6% gaps appear in the record |

**The alpha estimate should not be trusted as a skill measure.** With R² = 0.123 and n = 252, the standard error on annualised alpha is roughly **45–50 percentage points** — a 152.9% alpha is within noise of a beta-driven melt-up. Recalculating over 63-day or 126-day windows would almost certainly move it by >100pp. Treat the *direction* (positive idiosyncratic drift) as informative; treat the *magnitude* as unmeasurable with this sample.

## 3. Composite Quant Signal

### **NEUTRAL** (with a negative tilt)

Scoring: Value −2, Momentum +1, Quality −1, Low Vol −2, Revision 0 (unmeasurable). Positive momentum and a genuinely strong Sharpe/Sortino are real, and the negative accruals mean the slim GAAP profit is not manufactured. But four of five factors point the wrong way, momentum is decelerating, and the entire 176% trailing return has been earned by a stock now priced at 287x EV/EBITDA with ROIC down to 2.3%. The risk-adjusted case rests on one momentum observation with a decaying slope.

## 4. Key Quant Risk Flags

1. **Momentum reversal risk — HIGH.** 12-1 (+6.94%) vs 6-1 (+1.82%) shows sharp decay. Combined with a 26.3% max drawdown and 59% vol, a one-standard-deviation adverse year is −60%.
2. **Factor crowding / it isn't alpha, it's the group.** Correlation with **CRWD 0.878** — higher than any of them correlate with SPY (0.29–0.35). PANW is effectively a leveraged cybersecurity-sector bet; paired with beta 1.24 and R² 0.12, the "alpha" is largely undecomposed sector-plus-idiosyncratic noise. Any long held against a CRWD short is far less hedged than the names suggest.
3. **Valuation compression risk — HIGH.** At 287x EV/EBITDA and 97x FCF, the price embeds flawless multi-year compounding while ROIC has already fallen to 2.32%. There is no valuation floor.
4. **Earnings-quality caveat is positive, not negative.** Accruals of −0.0876 and OCF/NI of ~14.8x mean the low ROE is *not* an accounting red flag. Do not let the "Quality: Low" label be read as a fraud/aggressive-accounting signal.
5. **Dilution.** Piotroski F7 = 0, diluted shares 764M — but market cap inferred from profile (~$429B) implies ~821M shares vs 764M in the valuation module. Either figure is a ~7% discrepancy worth resolving before sizing; flag to the fundamentals desk.
6. **Liquidity — not a constraint.** Multi-billion-dollar ADV (peaks 88M shares/day). No liquidity risk.
7. **Sample size / data quality.** (a) Earnings-revision factor is **unavailable** — the −100% is a zero-analyst FY2031 placeholder, discard it. (b) Sector ranking is drawn from a 3-name cybersecurity subset (PANW/FTNT/CRWD); the sector peer list is dominated by semis and hardware and is a poor comparative frame — treat quintile labels as indicative. (c) The OHLC feed is truncated ~10 months before the price used in all risk stats.

**Bottom line:** The tape says winner; the fundamentals say expensive and deteriorating; the statistics say the alpha claim is unproven at this sample size. Neutral, not Buy — and if the position is held, the risk budget should be sized off 59% vol and 0.88 CRWD correlation, not off the 2.96 Sharpe.
