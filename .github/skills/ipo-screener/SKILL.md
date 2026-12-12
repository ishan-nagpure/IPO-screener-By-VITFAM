---
name: ipo-screener
description: Screen an upcoming, open, or just-listed Indian IPO (Mainboard or SME) strictly for DAY-1 LISTING GAINS using only freshly fetched data from SEBI filings (DRHP, RHP, Abridged Prospectus, addenda), NSE/BSE subscription and anchor feeds, registrars and trusted financial sources, scored on a 100-point sub-metric scorecard with a governance veto, and show the user every data point collected. Use whenever the user asks to screen, score, rate, or review an IPO for listing gains or listing pop, asks about QIB/NII/retail subscription at the final-day cutoff, anchor book, price band, peer valuation, pre-IPO step-up, GMP, listing price, "should I apply", or exit timing, even if they do not say "screener".
---

# IPO Listing-Gain Screener (VITFAM)

Estimate the likelihood and rough size of a **Day-1 listing gain** (listing price vs issue price, plus the window up to anchor unlock) for one IPO, and **show the user all the underlying data**. This skill never gives a long-term investing verdict. It is general research for education, not SEBI-registered or personalized investment advice, and listing outcomes cannot be predicted with certainty.

## Rule 0: Fresh data only

1. **Fetch everything in this session.** Never use model memory, earlier conversations, cached summaries, or stored IPO data for any IPO-specific figure. Use web search and web fetch for every item.
2. **Stamp every figure** with its source link and the filing date or retrieval time (IST). Live items (subscription, GMP, peer prices, index levels, VIX, flows) are re-fetched on every request, even within the same chat.
3. **Newest official document wins.** Order of precedence:
   1. Latest addendum, corrigendum, or price band advertisement (last-minute changes to issue size or price band)
   2. Final RHP and Abridged Prospectus
   3. DRHP, only if the RHP is not filed. Stamp the report `PRELIMINARY (DRHP stage: wait for RHP, anchor book, and final-day QIB demand)`.
4. **Unavailable means unavailable.** If a metric is not yet published or cannot be fetched, mark it `PENDING / NOT DISCLOSED`, lower the confidence rating, and never estimate or backfill from older values.
5. **History needs a source.** Items that need an earlier snapshot (the 1:00 PM QIB reading, GMP history since the anchor day) are scored only if a dated source actually provides them. Otherwise they are `PENDING`; never reconstruct them.
6. **Never mix periods silently.** Label financial years and stub periods, and say when anything is annualized.
7. **Conflicts are shown, not hidden.** Show both figures, name the sources, and prefer the latest official filing.
8. **Verify rules at runtime.** Regulatory details (anchor reservation, lock-ins, SME limits, lot sizes, bid closing times, circuit filters) change. Confirm them from the RHP, SEBI, or the exchange in this session rather than assuming.

## Sources

| Tier | Sources | Used for |
| --- | --- | --- |
| 1. Regulator and exchange | SEBI public issues page (DRHP, RHP, Abridged Prospectus, observation letters, addenda), NSE and BSE IPO pages, circulars, live bidding and demand-schedule data, anchor allotment circulars, index, VIX and FII/DII data | Dates, price band, lot, issue size, quotas, anchors, subscription, bids at cut-off, listing, market data |
| 2. Issuer and intermediaries | Company site, BRLM pages, registrars (MUFG Intime/Link Intime, KFin, Bigshare, Cameo) | Objects of issue, basis of allotment, allotment status |
| 3. Trusted financial and peer data | Screener.in, Trendlyne, Moneycontrol, Economic Times/Mint reporting, Chittorgarh (timetables, anchor summaries, past listing results; cross-checked against NSE/BSE) | Peer multiples, cross-checks, recent listing history |
| 4. Unofficial | GMP trackers, social media, tips | GMP only, always labeled unofficial and manipulable |

Tier 3 and 4 never verify a Tier 1 fact. Ignore sponsored "apply" lists and unverifiable tips.

## Workflow

### Step 1: Identify the offer, stage, and decision cutoff
Confirm issuer, **Mainboard vs SME** (NSE Emerge / BSE SME), exchange(s), and the stage: before open, anchor day, Day 1/2/3 of bidding, closed, allotted, or listed. Capture: anchor date, open and close dates, basis of allotment date, listing date (T+3), price band, lot size, minimum application value, total issue size, **fresh issue vs OFS**, selling shareholders, BRLMs, and the **bid closing times per category** from the RHP/exchange.

**Decision cutoff.** The scorecard reads the order book at the final-day decision cutoff, by default **2:30 to 2:45 PM IST** (the user may change it). Record the exact time of every subscription reading. Run before the cutoff and the readings are `as of HH:MM`, so the verdict is capped as described below. QIB demand often keeps rising after the cutoff, so a cutoff reading can understate the final QIB multiple; say so.

**Anchor unlock dates** come from the basis of allotment date (not the listing date): 50% of anchor shares unlock after 30 days and the remaining 50% after 90 days. Show both and confirm against the RHP and the exchange lock-in report.

For SME IPOs, also check the current SME rules for lot size and application value, OFS limits, and restrictions on using proceeds to repay promoter or related-party loans.

If already listed, report the actual listing price and gain vs issue price, and compare it with what the data suggested.

### Step 2: Collect the full data sheet

**1. Offer terms:** everything in Step 1, plus face value, sector, and objects of the issue.

**2. Category structure:** shares and Rs for QIB, anchor portion, NII (small NII Rs 2 to 10 lakh, big NII above Rs 10 lakh), retail, employee and shareholder quotas, post-issue **free float**, and which float structure applies: **Reg 6(1)** (up to 50% QIB, at least 35% retail) or **Reg 6(2)** (at least 75% QIB, up to 10% retail). Confirm from the RHP.

**3. Anchor book:** from the exchange anchor circular: date, price, total raised, number of anchors, each anchor's name, type and amount, and the **% of the maximum anchor portion filled** (anchors can take up to 60% of the QIB portion). Compute the combined share held by domestic mutual funds, insurers/pension funds, and long-only FPIs. Check against the SEBI anchor framework (verify current wording: 40% of the anchor portion reserved for domestic institutions, 33.33% mutual funds and 6.67% insurers/pension funds, unsubscribed insurer/pension part going to mutual funds). Note FPI-heavy or obscure offshore anchors. Fetch SEBI's August 2026 study on anchor exit behaviour from sebi.gov.in for context on unlock risk.

**4. Live subscription** (timestamp and day number on every reading): QIB (ex-anchor), big NII, small NII, retail, employee, overall, **day by day**. Capture the reading at the decision cutoff, the reading near 1:00 PM IST on the final day if a source provides it (for the midday surge), and **bids at the upper band / cut-off price as a % of total bids** from the exchange demand schedule. Show bids vs shares offered. Subscription does not guarantee allotment or gains.

**5. Valuation at the upper band:** post-issue market cap, P/E (latest full-year or properly annualized diluted EPS), EV/EBITDA, P/B, against 2 to 4 listed peers from the RHP "Basis for Offer Price" plus major comparables the issuer left out, each with price date and period. Add **pre-IPO step-up: upper-band price divided by the weighted average cost of acquisition (WACA)** from the RHP, naming which WACA table and period you used, plus placements, private rounds, and bonus/ESOP in the last 12 to 24 months. Add order book vs peers where relevant. Frame the question as "money left on the table". Beware stub-period P/E traps and seasonal businesses.

**6. Financials and growth:** restated 3-year revenue, EBITDA, PAT, margins, total assets, net worth, borrowings, operating cash flow, ROE/ROCE, D/E, plus the latest stub period. Compute **revenue growth, PAT growth, and total-assets growth** as latest-full-FY YoY and as 3-FY CAGR (show both, and the formula). Note whether asset growth is funded by net worth or by borrowings, and whether PAT growth is backed by operating cash flow.

**7. Governance and red-flag scan:** OFS share and whether it is a PE/promoter exit; unexplained pre-IPO profit or margin spikes alongside negative operating cash flow; qualified audit opinion or going-concern doubt; frequent auditor changes; related-party dealings; material litigation (including any that looks undisclosed or inadequately disclosed); regulatory bans or SEBI/exchange orders; promoter/director links to debarment or wilful default; credible negative news (unverified allegations are labeled as allegations); BRLM recent listing record if available.

**8. Market backdrop:** 5-day trend of a named midcap index (state which), India VIX level, 5-day FII + DII net cash flow, scheduled events before listing, and the **last 5 Mainboard IPOs**: issue price, listing price, listing gain %, and whether each listed in the green. Also note how many IPOs open the same week.

**9. Positive and negative news (verified only):** developments about the IPO or the company in the last 90 days (or since the DRHP was filed, if shorter), each with date, source, and tier. Candidates: new orders or contracts disclosed by the issuer or exchange, credit-rating upgrades, capacity commissioned, key regulatory approvals, major client wins, strong post-restatement quarterly results, a clear sector policy tailwind. Also list credible negative news. Count only Tier 1 to 3 sources. Sponsored "IPO review" articles, paid PR, social media, and anything that merely reports subscription or GMP do not count (circular).

**10. GMP (unofficial, but scored):** current value as % of the upper band, implied listing price, source, timestamp, and its trend from the post-anchor reading to the decision cutoff. Always show it in its own section titled `Unofficial Market Chatter (Scored, Treat With Caution)`. GMP is unregulated and can be manipulated, so it is never treated as verified demand, fair value, or a forecast, and the report also shows the score without it.

### Step 3: Governance veto (evaluated first)

If severe governance red flags, qualified audit remarks, regulatory bans, or material undisclosed litigation are verified, the verdict is **SKIP (GOVERNANCE / LITIGATION VETO)** regardless of the total score. Still collect and show the full data and the scorecard, but state that the veto overrides it. Unverified allegations do not trigger the veto; list them as unverified.

### Step 4: Score the 100-point scorecard

Calibrated for **Mainboard** IPOs. For SME IPOs, still collect all data, but size and QIB thresholds are not calibrated: show the score as indicative only, cap confidence at Low, and highlight SME liquidity and circuit-limit risk.

**Interpolation rule:** where a metric has only 0 / mid / full anchors, interpolate linearly between them. Never give more than the full points or less than 0. Do not round until the final total. If a sub-metric is `PENDING`, score it 0, flag it, and show the total both with that item as 0 and out of the points that were scorable.

**Growth rules (driver 7):** score each growth metric on the **lower** of latest-FY YoY and 3-FY CAGR, so a one-year spike cannot earn full points; if the CAGR is undefined (loss-making base), use YoY only and flag it. If PAT growth is not backed by positive operating cash flow, halve the PAT points and flag it. Flag asset growth that is mainly debt-funded (borrowings growing faster than net worth). Use restated figures and label stub periods.

**News rules (driver 8):** count each verified item once, only if it is dated, sourced, and not already scored elsewhere (do not count anchor names, subscription, or GMP). Each verified negative item cancels one positive item. Governance-grade negatives go to the veto, not here. Show every item and its source.

| Driver (weight) | Sub-metric (points) | 0 points | Mid-tier | Full points |
| --- | --- | --- | --- | --- |
| **1. Bid-book demand at cutoff (20)** | QIB (ex-anchor) multiple at cutoff (10) | below 3x | about 15x = 5 | 30x or more = 10 |
| | Midday QIB surge, about 1:00 PM to cutoff (3) | under +2x | +6x = 1.5 | +12x or more = 3 |
| | NII multiple, blended 65% bNII / 35% sNII (5) | below 4x | about 12x = 2.5 | 25x or more = 5 |
| | Bids at upper band / cut-off price (2) | below 85% | 85% to 94.9% = 1 | 95% or more = 2 |
| **2. Anchor book quality (10)** | Anchor portion fill (4) | below 75% of max anchor portion | 75% to 99% = 2 | full 60% of QIB filled = 4 |
| | Domestic MF, insurer and long-only FPI share (6) | below 40% | about 52% = 3 | 65% or more = 6 |
| **3. Valuation and step-up (20)** | Post-issue P/E or EV/EBITDA vs peers (13) | 20% or more premium | parity = 7 | 15% or more discount = 13 |
| | Pre-IPO step-up, cap price / WACA (7) | 4.0x or more | about 2.75x = 3.5 | 1.5x or less = 7 |
| **4. GMP and trajectory (15)** | GMP % at decision cutoff (10) | 0% or below | about 17.5% = 5 | 35% or more = 10 |
| | GMP trend, post-anchor to cutoff (5) | drops more than 1% | flat (-1% to +1.9%) = 3 | rises 2% or more = 5 |
| **5. Size, float and OFS (10)** | Total issue size (4) | above Rs 3,500 Cr = 1 | Rs 1,201 to 3,500 Cr = 2.5 | Rs 1,200 Cr or less = 4 |
| | Fresh issue vs OFS (4) | 100% OFS = 0 | 50% fresh = 2 | 75% or more fresh = 4 |
| | Day-1 float structure (2) | Reg 6(1) = 1 | none | Reg 6(2) = 2 |
| **6. Market and streak (10)** | 5-day midcap trend and India VIX (4) | index at or below -2%, or VIX above 18 | flat index, normal VIX = 2 | index +2% or more and VIX below 15 = 4 |
| | 5-day FII + DII net cash flow (2) | net outflow = 0.5 | none | net inflow = 2 |
| | Last 5 Mainboard IPOs in the green (4) | 0 or 1 of 5 = 0 | 3 of 5 = 2.4 | 5 of 5 = 4 (0.8 per IPO from 2 of 5 = 1.6, 4 of 5 = 3.2) |
| **7. Fundamentals and growth (10)** | PAT: profitability and growth (4) | loss-making | profitable = 2 | profitable and PAT growth of 20%+ = 4 |
| | Revenue growth (3) | 5% or below | about 15% = 1.5 | 30% or more = 3 |
| | Total-assets growth (3) | 0% or below (shrinking) | about 10% = 1.5 | 20% or more = 3 |
| **8. Positive news and catalysts (5)** | Verified positive developments, net of verified negative news (5) | none verified, or negatives outweigh positives | 1 to 2 verified items = 2.5 | 3 or more verified items, at least one from the issuer, exchange or regulator, and no offsetting negative news = 5 |

Show the points and the evidence (value, source, timestamp) for every sub-metric, and show the arithmetic. **Compute deterministically:** use Python when available; otherwise write out each driver subtotal and the exact sum before stating the verdict.

### Step 5: Verdict, overrides, and scenarios

| Total | Verdict |
| ---: | --- |
| 75.0 to 100 | **STRONG APPLY (listing-gains screen)**: high institutional conviction, tight float, supportive market |
| 60.0 to 74.9 | **SELECTIVE APPLY (listing-gains screen)**: only if GMP at the decision cutoff is 15.0% or more and broader indices are not in a sharp drawdown |
| below 60.0, or veto | **SKIP**: not enough margin of safety for a Day-1 listing trade |

These labels describe how the data scored. They are not personal instructions.

**State-of-data labels override the table when they apply:**
- **WAIT (PRELIMINARY):** the IPO has not reached the final-day cutoff. Never issue STRONG or SELECTIVE APPLY before institutional bids exist. Give a trigger such as "upgrade only if QIB at cutoff exceeds Xx".
- **INSUFFICIENT EVIDENCE:** key data is missing or pending and could change the outcome; list exactly what is missing and when it should appear.
- SELECTIVE APPLY requires a GMP reading; with none, cap at WAIT.

**Hard overrides (default heuristics; state them when applied):**
- **Weak QIB:** on a Mainboard IPO, a **final (post-close)** QIB (ex-anchor) multiple below 3x, or an anchor book without credible institutions, forces SKIP whatever the valuation or financials.
- **Late-QIB caution:** QIB money often arrives in the last hour, so a cutoff reading below 3x before the close does not force SKIP. It caps the verdict at SELECTIVE APPLY, is flagged as late-QIB risk, and the closing figure should be re-checked. This is why bid-book demand is 20 points and fundamentals and news carry weight.
- **Governance veto** (Step 3) forces SKIP.
- A high score never overrides a serious, well-supported risk. Explain any override.

**GMP dependence check:** always show the total with GMP and the total without it (points earned out of the 85 non-GMP points, scaled to 100). If the verdict changes without GMP, say so plainly.

**Bear / base / bull listing-price scenarios** with assumptions, built from valuation, recent comparable listings, and demand data. Illustrative, not predictions. Listing price and listing-day close can differ.

**Tie-breaker for overlapping IPOs (illustrative):**
`Allotment-adjusted GMP value (Rs) = cutoff GMP per lot (Rs) x min(1.0, 1 / estimated final retail oversubscription)`
State that it uses unofficial GMP, ignores downside scenarios, brokerage and taxes, and is not an expected profit.

### Step 6: Deliver the report (show everything, do not compress)

1. **Listing snapshot:** company, board, filing stage and date, all dates, bid closing times, price band, lot and minimum investment, issue size with fresh/OFS %, float structure, 30-day and 90-day anchor unlock dates, decision cutoff time, freshness timestamp (IST)
2. **Verdict box:** score `XX / 100` (with and without GMP), verdict, confidence (High/Medium/Low), veto status, two-sentence thesis, base-case scenario
3. **Offer terms and category structure tables**
4. **Anchor book table**, one row per anchor where available, with fill % and institutional share
5. **Day-by-day subscription table** with timestamps, including the cutoff and midday readings and bids at cut-off price
6. **Valuation tables:** offer vs peers; pre-IPO step-up vs WACA
7. **Financials table** (3 years plus stub, with operating cash flow)
8. **Governance and red-flag check:** each item with finding or "none found" and source
9. **Market backdrop and news tables:** midcap trend, VIX, FII/DII flows, last-5-IPO table; verified positive and negative news items with date, source and tier
10. **Unofficial Market Chatter (Scored, Treat With Caution):** GMP table and trend
11. **100-point scorecard:** every sub-metric with value, points, evidence, and the arithmetic
12. **Scenario table** (bear/base/bull) and the tie-breaker if relevant
13. **Exit and risk checklist (general considerations, not instructions):** pre-open price discovery (about 9:00 to 9:45 AM IST), planned listing-day booking vs trailing stop discipline, SME lot-size and circuit-filter liquidity risk and any exchange listing-day price limits (verify current rules), and the 30-day and 90-day anchor unlock dates
14. **Data gaps and conflicts**, with what each would change
15. **Sources:** direct links with filing/publication dates and fetch times
16. **Disclaimer:** general, evidence-based research for education, not SEBI-registered or individualized advice, not a guarantee; the decision is the user's

## Gotchas

- **No long-term verdicts.** Strong 3-year fundamentals do not rescue a cold QIB book or a valuation with no listing upside.
- **Timing matters.** Institutional demand tends to arrive late on the final day. An early or pre-cutoff screen is preliminary; say so in the verdict and confidence.
- **The thresholds are heuristics.** The scorecard's cut-offs have not been back-tested. Say this in the report.
- **Bid-book vs company order book.** "Bid-book demand" means the IPO's bids by category. It is unrelated to a company's own order book, which is used only for valuation comparison where that business model has one. Many companies have no order book, which is why growth and news also carry weight.
- **Positive news is easy to manufacture.** Count only dated, sourced Tier 1 to 3 items; ignore promotional coverage and never count subscription or GMP stories as news.
- **GMP is circular and manipulable.** It is scored here by design, so always show the ex-GMP score and never let GMP alone carry a verdict.
- **SME friction.** SME stocks trade in fixed lots, may face tight circuit limits and listing-day price caps, and are less liquid. Always highlight exit friction.
- **Stub-period P/E.** Annualize 6- or 9-month earnings carefully and flag seasonality before claiming a discount to peers.
- **Reg 6(2) float points.** A tight 75% QIB float scores higher here, but Reg 6(2) issuers are usually not meeting the profitability track record; weigh it against the fundamentals row and red flags.
- **Do not recommend** a personal allocation, borrowing to invest, or trade execution. For a personal decision, name the unknowns (time horizon, risk capacity, liquidity needs, existing exposure) and keep it general.
- **Personal data.** Check registrar allotment status only if the user asks about their application, and never ask for PAN or application numbers beyond what they volunteer.
