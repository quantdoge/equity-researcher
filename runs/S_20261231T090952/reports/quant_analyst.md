# Quant Analyst

- Symbol: S
- Elapsed: 20.7s

---
# Quantitative Factor Analysis — SentinelOne, Inc. (NYSE: S)

**Company:** SentinelOne, Inc. · Technology / Software – Infrastructure · Cybersecurity (AI-powered Singularity XDR)
**Price:** $39.41 · **Market cap:** ~$13.4B · **Enterprise value:** ~$12.4B · **FYE:** Jan 31
**Note on data:** Company still GAAP-unprofitable; factor scoring below uses trailing FY2026 (Jan-2026) financials and 252-day price history. Forward estimates extend to FY2030. **Cross-sectional sector ranks are estimated** — the peer tool returns mega-cap semis/software (AAPL, MSFT, NVDA, AVGO), not direct cyber comps (CRWD/PANW were pulled for correlation only). Treat rank column as directional, not a computed quintile.

---

## 1. Factor Scores Table

| Factor | Score | Sector Rank (est.) | Signal |
|--------|-------|--------------------|--------|
| **Value** | 1 / 5 (P/E −28.8, EV/EBITDA −55.2, P/FCF 171×, P/B 9.1) | Bottom quintile | **Sell** |
| **Momentum** | 3.5 / 5 (+9.1% 12-1, plus sharp recent rally) | Top half | **Buy** |
| **Quality** | 2 / 5 (ROE −31%, ROIC −21%, GP/assets 0.30, F-score 3, but accruals −0.22) | Bottom third | **Sell** |
| **Low Vol** | 1 / 5 (63.2% annualized vol; beta 1.02) | Bottom quintile (on vol) | **Sell** |
| **Earnings Revision** | 3 / 5 (+34% est. trend, but low-confidence — see flag) | Top third | **Weak Buy** |

**Factor detail:**
- **Value:** Negative GAAP P/E and EV/EBITDA (unprofitable), P/FCF 171× on the newly positive $76.6M OCF. No dividend. Deeply expensive on any cash-multiple basis → bottom-quintile value.
- **Quality:** ROE −31.4%, ROIC −21.3%, ROA −18.5% — negative across all four years. Piotroski **F-Score = 3 (Weak)**: positive operating cash flow (+1) and accruals quality (+1) are the only strengths; negative ROA, deteriorating leverage, dilution, no margin improvement. **Accruals ratio −0.216 is genuinely good** (OCF far exceeds net income = cash-backed earnings), the one bright spot. Quality downgraded by the large GAAP-vs-non-GAAP EPS gap (FY26 GAAP −$1.37 vs non-GAAP est. +$0.19) implying heavy stock-based comp.
- **Low Vol:** 63.2% annualized vol is ~4× the market — a *high*-vol, not low-vol, name. Beta 1.02 vs SPY looks moderate but is misleading (see alpha caveat).
- **Momentum:** +9.1% 12-1 total return (excludes last 21 trading days). Price has accelerated from ~$22–26 (Oct–Nov) to $39.41 now — a strong recent leg that the 12-1 measure *excludes*, meaning true trailing momentum is stronger still.
- **Earnings Revision:** Forward EPS estimate ladder rising every year (FY26 $0.19 → FY27 $0.34 → FY28 $0.49 → FY29 $0.63 → FY30 $0.84). Multiple Dec-2026 "PT Raised" notes (Needham $35, Rosenblatt $36, Guggenheim, Cantor, Citizens). **CAVEAT: the +34% revision metric compares FY2030 ($0.84) vs FY2029 ($0.63) — different forward periods, not same-period-over-time — and FY2030 is covered by only 2 analysts.** This is not a clean revision signal; treat as low-confidence.

---

## 2. Price Statistics (252-day window)

| Metric | Value | Read |
|--------|-------|------|
| Alpha (annualized) | **+146.2%** | Headline huge, but see R² flag |
| Beta vs SPY | **1.025** | At-market on paper |
| R² vs SPY | **0.074** | ⚠️ Only 7.4% of variance explained — alpha/beta statistically unreliable |
| Annualized volatility | **63.2%** | Very high |
| Annualized return | **165.3%** | Exceptional trailing year |
| **Sharpe ratio** | **2.59** | Strong (0% rf assumption) |
| **Sortino ratio** | **4.57** | Strong — little downside vol vs upside |
| Max drawdown | **−21.2%** | Contained given 63% vol |

**Correlation context:** SPY 0.27 · MSFT 0.27 · **CRWD 0.63 · PANW 0.67**. S trades far closer to cyber peers than to the broad market — its true "beta" is a *sector* beta, not a market beta. The 146% "alpha" is largely cyber-sector/idiosyncratic return, **not** market-neutral skill, and the 0.074 R² means the estimate carries essentially no statistical confidence.

---

## 3. Composite Quant Signal: **NEUTRAL** (momentum-tilted, high risk)

Factor scores split cleanly: **momentum and revisions positive**, but **value, quality, and low-vol all bottom-tier**. The 2.6 Sharpe / 4.6 Sortino are genuinely strong, but they rest on a one-year, low-R², single-sector rally in a GAAP-unprofitable name trading at 171× FCF. Growth is decelerating hard — revenue +47% (FY24) → +32% (FY25) → +22% (FY26) → +21%/+18% (FY27/28E). For a pure quant screen, this is a **momentum/quality-momentum trade, not a value or quality holding**. Composite lands Neutral: attractive momentum tape, but no fundamental factor support to justify a Buy.

---

## 4. Key Quant Risk Flags

1. **Alpha is a statistical artifact — not real alpha.** R² = 0.074. The 146% "alpha" is sector-specific (CRWD/PANW corr 0.63–0.67) return, not market-beating skill. Do not treat beta 1.02 as a low-sensitivity signal.
2. **Momentum-reversal risk.** The recent vertical move (low-$20s → $39.41) puts price *above the highest analyst PT* ($36 Rosenblatt; range $20–36). Extremely stretched; vulnerable to mean reversion on any guidance wobble.
3. **Low-vol factor is inverted.** 63% annualized vol makes this a high-beta-in-disguise holding — poor fit for low-vol / risk-parity mandates despite headline beta ≈ 1.
4. **Earnings-revision metric unreliable.** The +34% compares mismatched forward periods and relies on 2 analysts for FY2030 — do not overweight.
5. **Quality/dilution.** F-Score 3, negative ROIC all years, shares outstanding still rising (277M → 330M), and a wide GAAP-to-non-GAAP EPS gap (heavy SBC). Accruals (good at −0.22) is the lone quality positive.
6. **Valuation has no cushion.** P/FCF 171×, P/B 9.1×, EV negative-EBITDA — any growth deceleration compresses multiples violently.
7. **Sample-size caveat:** Single 252-day window; alpha/beta/revision estimates are low-confidence given low R² and thin forward analyst coverage.

**Bottom line:** Strong trailing momentum and risk-adjusted return statistics, but no fundamental factor (value/quality/low-vol) confirmation and an unreliable alpha. A **Neutral** quant call — a tactical momentum name, not a core factor holding.
