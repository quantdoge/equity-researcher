# Short Analyst

- Symbol: CRCL
- Elapsed: 153.4s

---
# FORENSIC SHORT-SELLER ANALYSIS — CIRCLE INTERNET GROUP (CRCL)

**Price $40.77 (15 Dec 2026) | Market cap ~$10.5B | Net cash ~$1.49B | EV ~$9.0B**
Peak close $263.45 (23 Jun 2025) → now −84.5%. 52-wk range ~$40.77–$140.

---

## 1. Earnings Quality Assessment: **LOW**

Not fraudulent — but genuinely poor quality, and deteriorating. The distinction matters, and I'll defend it below.

The single most important fact in this company's financials is this: **revenue is a function of stablecoin float × short-term interest rates, and both variables are currently moving against Circle.**

| Metric | FY2023 | FY2024 | FY2025 | Q3'26 |
|---|---|---|---|---|
| Revenue ($M) | 1,450.5 | 1,676.3 | 2,746.6 | 864.9 |
| Gross profit ($M) | 426.7 | 395.5 | 238.1 | 295.0 |
| **Gross margin** | **29.4%** | **23.6%** | **8.7%** | **34.1%** |
| Operating income ($M) | 269.5 | 167.2 | (91.1) | 223.1 |
| Net income ($M) | 267.6 | 155.7 | (69.5) | 226.0 |
| SBC ($M) | 108.0 | 50.1 | **566.2** | n/d |
| Diluted shares (M) | 67.5 | 73.0 | 158.7 | 267.8 |

Gross margin went 29.4% → 23.6% → 8.7% over two years while revenue grew 89%. That is not a growth company; that is a spread business whose distribution partners are capturing the economics.

**The Q3'26 "blowout" is largely manufactured.** Headline: revenue $865M (+17% YoY), net income $226M, EPS $0.84 vs $0.42 consensus — a 100% beat. Buried inside: **$182M of the quarter's revenue came from a one-time ARC token presale.** Excluding Arc:
- Revenue $683M, RLDC margin **39.7%** (vs. 52.4% headline) — *below* the low end of full-year guidance of 41.7–43.7%
- Other revenue just **$25M, down 11% YoY** despite CPN payment volume up >15x
- **Reserve income $658M, down 8% YoY** — the core business is shrinking in absolute dollars

Arc contributed ~80% of quarterly net income. A token presale is not recurring revenue; it is Circle selling units of its own ecosystem token and running the proceeds through the top line.

**This is a pattern, not an accident.** In Q2'25, Circle reported a $482M net loss driven by $591M of "one-time" non-cash IPO charges ($424M SBC, $167M other). In Q3'26 it reported a $226M profit 80% funded by a "one-time" token sale. Management reliably asks you to ignore the charges and count the windfalls. That is the definition of low-quality earnings.

**Cash conversion score 0/100.** Cash conversion ratio −7.8x (operating CF $542M against a net loss of −$70M) is arithmetically "good" but entirely an artifact of adding back $566M of stock compensation. The FCF of $530M is not free — it is paid for in dilution. Share count rose from 234M (Q3'25) to 253M (Q3'26), +8% YoY, before the $400M all-stock Tazapay acquisition.

**Below-the-line dependency:** In Q3'25 and Q4'25, net income exceeded operating income by $133M and $77M respectively. A large share of reported profit in those quarters came from outside operations. Any time 30–60% of net income sits below the operating line, you should ask what it is.

---

## 2. Key Red Flags

**Red Flag 1 — Float is flat while volume explodes. The monetization engine is broken.**
Average USDC circulation $73.3B, **+8% YoY but −4% sequentially**. Quarter-end circulation $73.9B, **flat year-over-year**. Meanwhile onchain transaction volume hit $13.9T (+49%) and Circle claims 79% share of stablecoin transaction volume. So Circle is *winning* the volume war and *losing* the float war. It earns nothing on transaction volume — it earns on the float and the yield. Its own KPI table proves the network is real and the revenue model isn't attached to it. USDC has fallen from a March 2026 peak near $80B.

**Red Flag 2 — Reserve return rate falling; extreme rate sensitivity.**
Reserve return rate 3.54%, −61bp YoY. Reserve income is ~96% of ex-Arc revenue (Jefferies). Approximate gross sensitivity: **~$740M of annual reserve income per 100bp of rate cuts** ($73.9B float × 1%). At a 37.8% net reserve margin, that is ~$280M of net revenue per 100bp. Against ~$530M of annualized ex-Arc adjusted EBITDA, a 200bp easing cycle takes this business close to breakeven on a GAAP basis. This is a levered, undiversified short-duration rates position wearing a fintech multiple.

**Red Flag 3 — Receivables growing ~2x revenue.** AR +115.9% vs revenue +63.9% in FY2025 (AR $347M vs $161M). Not large in absolute terms (11% of TTM revenue) but the direction is wrong and DSRI of 1.318 confirms it in the Beneish model.

**Red Flag 4 — The "payments platform" is not monetizing.** CPN annualized volume $41B, +15x YoY, 205 financial institutions. Revenue from that entire platform: **$25M/quarter, declining 11% YoY.** That is roughly a 25bp take rate on money that mostly isn't Circle's. Either the platform is a loss-leader for float (which is flat) or it's a narrative without a P&L.

**Red Flag 5 — Dilution as a business model.** SBC $566M in FY2025 = 20.6% of revenue. Adjusted EBITDA excludes all of it. Add Tazapay ($400M stock) and the trajectory is ~8–10% annual share growth.

**Red Flag 6 — FY2026 guidance is load-bearing on Arc.** FY26 other-revenue guidance of $310–330M cannot be met from a $100M/yr ex-Arc run-rate. Guidance implicitly assumes token presales recur.

---

## 3. Beneish M-Score and Accruals Analysis

**Beneish M-Score: −0.799 — "HIGH RISK — likely manipulator"** (threshold −1.78)

| Index | Value | Read |
|---|---|---|
| DSRI | 1.318 | Receivables outpacing revenue ⚠ |
| **GMI** | **2.721** | Gross margin collapse — the dominant driver |
| AQI | 0.795 | Asset quality improving |
| **SGI** | **1.639** | Aggressive sales growth |
| DEPI | 0.949 | — |
| SGAI | 0.853 | Opex leverage (genuine positive) |
| LVGI | 0.970 | Leverage stable |
| TATA | −0.0078 | **No accrual inflation** |

**My honest read: this is a margin-collapse flag, not a fraud flag.** The score is driven almost entirely by GMI (2.72) and SGI (1.64) — mechanically what a high-growth company with collapsing gross margin produces. TATA is *negative*, meaning earnings are not being propped up by accruals. The tool's "likely manipulator" label overstates the case.

**Accruals ratio: −0.0078 ("ok") — and structurally meaningless here.** The denominator (total assets $78.7B) is inflated ~25x by consolidated USDC reserve assets. The ratio is pinned near zero by construction and tells you nothing. Same for the Altman Z-score of **0.072 ("Distress")** — current assets $77.8B vs current liabilities $75.3B is a 1.03 ratio driven entirely by stablecoin redemption obligations against T-bill reserves. **Both scores should be discarded as artifacts.** I flag them because a naive screen would read "distress" and be badly wrong.

The genuinely relevant balance-sheet fact: **equity of $3.33B supporting $75.4B of redemption obligations — a 4.4% cushion.** Reserves are short-duration Treasuries, so this is not SVB. But USDC depegged in March 2023 on exactly this kind of shock, and a confidence run is the one true existential risk.

**Piotroski F-Score: 4/9 (Weak).** Fails on ROA, ROA improvement, gross margin improvement, asset turnover, and dilution. Only positive: operating cash flow, accruals, leverage, equity change.

---

## 4. Competitive Threat Assessment: **SEVERE — and structurally worsening**

Circle's position is *not* a moat; it's a head start in a commodity.

- **Tether**: ~$175B supply, ~61% share vs. USDC ~24%. USDT is 2.4x larger and Circle's share has been reported down double digits this year.
- **GENIUS Act**: Bans yield on payment stablecoins. This is the key regulatory fact and it cuts *against* Circle. When you cannot differentiate on yield, stablecoins compete purely on distribution — and Circle's distribution runs through partners (Coinbase, Binance) who take 60%+ of reserve income as distribution cost. Regulation has commoditized the product while leaving Circle with the weakest structural position: **no deposit franchise, no balance sheet, no branch network.**
- **Bank issuance**: JPM, BofA and the bank consortiums can now issue compliant stablecoins with captive corporate treasuries. Circle must *rent* distribution from the very intermediaries who can now build in-house.
- **Tokenized money market funds** (BlackRock BUIDL, and Circle's own USYC at $2.4B, +230%) let holders earn the T-bill yield directly. This is Circle cannibalizing its own zero-yield float — rational defense, but it converts a 100%-margin float business into a fee business.
- **Coinbase** is simultaneously largest distributor, largest cost line, and a potential competitor. Distribution costs of $412M/quarter against $658M of reserve income is the tell.

The 79% transaction-volume share is the bull's best number and the bear's best evidence: Circle has dominant usage and stagnant float. Dominance in a zero-monetization activity is not a moat.

---

## 5. Management Red Flags

- **Aggressive adjusted metrics**: Adjusted EBITDA excludes $566M of FY2025 SBC. Adjusted opex of $139M/quarter sounds disciplined until you add back ~$100M+/quarter of stock comp.
- **Own-token proceeds in revenue**: Booking a $182M ARC token presale as top-line revenue and then presenting "record growth" and "record adjusted EBITDA" is promotional bordering on misleading.
- **Serial one-time items**: −$591M (Q2'25) and +$182M (Q3'26) within four quarters. Each one conveniently flips the headline sign.
- **Insider activity**: 30 Form 4 filings between early October and 10 December 2026, heavily clustered on 3 November (10 filings) and 3 December (6 filings) — pattern-consistent with scheduled post-lockup selling into a declining tape. *I could not verify buy/sell direction from the filing metadata; treat as a flag to confirm, not a conclusion.*
- **Promotional language vs. delivery**: "Record USDC volume," "79% share," "15x CPN growth" — against reserve income −8% YoY, float flat, other revenue ex-Arc −11%.

---

## 6. Short Thesis Summary

**The bear case is credible and specific:**

Circle is a $9B enterprise value attached to a spread business that is shrinking on both axes. Reserve income — ~96% of ex-Arc revenue — fell 8% YoY despite an 8% increase in average float, because the return rate fell 61bp. Float is flat YoY and down 4% sequentially. The payments platform, however impressive its volume metrics, produces $25M/quarter and is *declining*. The headline beat was 80% funded by a token presale.

**Consensus is the vulnerability.** Analysts model FY2027 revenue of $3.69B (+23%) and EPS of $1.34; FY2028 revenue $4.74B (+29%) and EPS $2.11. For that to happen, float must re-accelerate *and* rates must hold *and* Arc-style token sales must recur. Two of those three are outside management's control and currently moving the wrong way. Each 100bp of easing removes roughly $740M of gross reserve income. **The estimates are not conservative — they are a rates call the company doesn't control.** Guidance cuts are the catalyst.

**Fair-value math.** Normalized TTM net income is ~$320M (stripping the ~$144M after-tax Arc contribution) → ~28x. At 30x FY2027E the market is already paying for delivery. In a bear case (150bp of cuts, float to $90B), 2027 EPS power is closer to $0.50–0.80, implying $15–25. Bull case (rates hold, float re-accelerates past $100B, CPN monetizes) supports $70–85.

**Now the other side — and it is real. This is not Enron.** Circle is audited, SEC-registered, and attests reserves monthly. There is no fraud here; the M-Score flag is a margin artifact. It has $1.49B of net cash, $37M of debt, and adjusted opex growing only 13%. Net reserve margin actually *improved* 70bp YoY to 37.8%. CPN at 205 institutions and $41B annualized is genuine option value. Under GENIUS, Circle is the compliant onshore leader while Tether is offshore and structurally disadvantaged — if regulation bites on Tether, Circle's float could inflect violently upward. And the stock has already fallen 84.5%; short interest is reportedly elevated. **This is a crowded, late-stage short.** A rate-cut pause or a Tether enforcement action produces a 50% squeeze without warning.

---

## 7. Contrarian Rating: **SHORT** (moderate conviction — not Strong Short)

**Rationale.** The bear thesis on *business quality and estimate risk* is intact and well-supported: declining reserve income, flat float, non-monetizing payments platform, one-time-item-driven headlines, 8% annual dilution, and consensus numbers that require the Fed to cooperate. The stock is still 30x forward earnings for a shrinking spread business.

But I will not call this a Strong Short, for three reasons I'd be dishonest to omit:
1. **The de-rating has largely happened** (−84.5%). The clean 2025-era short — "priced like SaaS, is actually a rates carry trade" — has been paid out.
2. **The balance sheet is net cash and the product is real.** There is no solvency event, no accounting fraud, and no going-concern risk. Downside is multiple compression, which is finite.
3. **Reflexivity risk is high.** Elevated short interest + a binary regulatory catalyst (Tether) + a levered rates exposure means the squeeze potential is asymmetric against the short.

**Preferred expression:** short into strength, sized small, with a defined catalyst (FY2027 guidance in the Q4'26 print and the Fed path). The single number to monitor is **average USDC circulation** — if it re-accelerates above $85B with rates stable, cover. The single number that validates the short is **reserve income YoY**, currently −8%.

**Bottom line:** A structurally inferior business trading at a growth multiple, dressed up with a token sale. Worth being short. Not worth being aggressively short at $40.77.

---
*Data gaps: CoinDesk Q3'26 detail page returned HTTP 429; insider Form 4 buy/sell direction not resolvable from filing metadata; quarterly SBC not disclosed post-IPO. Beneish, Altman and accruals ratios are materially distorted by the $78.7B consolidated stablecoin reserve balance sheet and should not be used at face value.*
