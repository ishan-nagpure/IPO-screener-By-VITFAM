---
name: ipo-screener
description: Screen an upcoming, open, or just-listed Indian IPO (Mainboard or SME) strictly for short-term LISTING GAINS using only freshly fetched data from SEBI filings (DRHP, RHP, Abridged Prospectus, addenda), NSE/BSE subscription and anchor feeds, registrars and trusted financial sources, scored on a 100-point rubric, and show the user every data point collected. Use whenever the user asks to screen, score, rate, or review an IPO for listing gains or listing pop, asks about QIB/NII/retail subscription, anchor book, price band, peer valuation, GMP, listing price, "should I apply", or exit timing, even if they do not say "screener".
---

# IPO Listing-Gain Screener (VITFAM)

Estimate the likelihood and rough size of a **listing-day gain** (listing price vs issue price, plus the window up to anchor unlock) for one IPO, and **show the user all the underlying data**. This skill never gives a long-term investing verdict. It is general research for education, not SEBI-registered or personalized investment advice, and listing outcomes cannot be predicted with certainty.

## Rule 0: Fresh data only

1. **Fetch everything in this session.** Never use model memory, earlier conversations, cached summaries, or stored IPO data for any IPO-specific figure. Use web search and web fetch for every item.
2. **Stamp every figure** with its source link and the filing date or retrieval time (IST). Live items (subscription, GMP, peer prices, index levels) are re-fetched on every request, even within the same chat.
3. **Newest official document wins.** Order of precedence:
   1. Latest addendum, corrigendum, or price band advertisement (last-minute changes to issue size or price band)
   2. Final RHP and Abridged Prospectus
   3. DRHP, only if the RHP is not filed. Stamp the report `PRELIMINARY (DRHP stage: wait for RHP, anchor book, and final-day QIB demand)`.
4. **Unavailable means unavailable.** If a live metric (final-day subscription, peer EV/EBITDA) is not yet published or cannot be fetched, mark it `PENDING / NOT DISCLOSED`, lower the confidence rating, and never estimate or backfill from older values.
5. **Never mix periods silently.** Label financial years and stub periods, and say when anything is annualized.
6. **Conflicts are shown, not hidden.** Show both figures, name the sources, and prefer the latest official filing.
7. **Verify rules at runtime.** Regulatory details (anchor reservation, lock-ins, SME limits, lot sizes, circuit filters) change. Confirm them from the RHP, SEBI, or the exchange in this session rather than assuming.

## Sources

| Tier | Sources | Used for |
| --- | --- | --- |
| 1. Regulator and exchange | SEBI public issues page (DRHP, RHP, Abridged Prospectus, observation letters, addenda), NSE and BSE IPO pages, circulars, live bidding data, anchor allotment circulars | Dates, price band, lot, issue size, quotas, anchors, subscription, listing |
| 2. Issuer and intermediaries | Company site, BRLM pages, registrars (MUFG Intime/Link Intime, KFin, Bigshare, Cameo) | Objects of issue, basis of allotment, allotment status |
| 3. Trusted financial and peer data | Screener.in, Trendlyne, Moneycontrol, Economic Times/Mint reporting, Chittorgarh (timetables and anchor summaries only, cross-checked against NSE/BSE) | Peer multiples, cross-checks, recent listing history |
| 4. Unofficial | GMP trackers, social media, tips | Sentiment only, always labeled unofficial, never scored |

Tier 3 and 4 never verify a Tier 1 fact. Ignore sponsored "apply" lists and unverifiable tips.

## Workflow

### Step 1: Identify the offer and the stage
Confirm issuer, **Mainboard vs SME** (NSE Emerge / BSE SME), exchange(s), and the stage: before open, anchor day, Day 1/2/3 of bidding, closed, allotted, or listed. Capture: anchor date, open and close dates, basis of allotment date, listing date (T+3), price band, lot size, minimum application value, total issue size, **fresh issue vs OFS**, selling shareholders, and BRLMs. For SME IPOs, check the current SME rules for lot size and application value, OFS limits, and restrictions on using proceeds to repay promoter or related-party loans.

**Compute the anchor unlock dates from the basis of allotment date (not the listing date):** 50% of anchor shares unlock after 30 days and the remaining 50% after 90 days. Show both dates and confirm them against the RHP and the exchange lock-in report.

If already listed, report the actual listing price and gain vs issue price, and compare it with what the data suggested.

### Step 2: Collect the full data sheet

**1. Offer terms:** everything in Step 1, plus face value, sector, and objects of the issue.

**2. Category structure:** shares and Rs for QIB, anchor portion, NII (small NII Rs 2 to 10 lakh, big NII above Rs 10 lakh), retail, employee and shareholder quotas, and **post-issue free float**.

**3. Anchor book:** from the exchange anchor circular: date, price, total raised, number of anchors, each anchor's name, type and amount. Check the allocation against the SEBI anchor reservation framework (verify current wording: 40% of the anchor portion is reserved for domestic institutions, 33.33% for mutual funds and 6.67% for life insurers and pension funds, with any unsubscribed insurer/pension part going to mutual funds). Note FPI-heavy or obscure offshore anchors. Fetch SEBI's August 2026 study on anchor exit behaviour from sebi.gov.in and use its current findings as context for unlock risk.

**4. Live subscription** (with timestamp and day number): QIB (ex-anchor), big NII, small NII, retail, employee, overall, shown **day by day**. Highlight QIB. Institutional bids tend to cluster late on the final day, so use the final-day afternoon reading (after about 2:00 PM IST, up to close). Show bids vs shares offered. Subscription does not guarantee allotment or gains.

**5. Valuation at the upper band:** post-issue market cap, P/E (latest full-year or properly annualized diluted EPS), EV/EBITDA, P/B, against 2 to 4 listed peers from the RHP "Basis for Offer Price" plus major comparables the issuer left out, each with price date and period. Add **pre-IPO vs IPO pricing** (placements, private rounds, bonus/ESOP in the last 12 to 24 months) and order book vs peers where relevant. Frame the question as "money left on the table": is there room for the market to price it higher after listing? Beware stub-period P/E traps and seasonal businesses.

**6. Financials:** restated 3-year revenue, EBITDA, PAT, margins, growth, total assets, net worth, borrowings, operating cash flow, ROE/ROCE, D/E, plus the latest stub period.

**7. Red-flag scan:** OFS share and whether it is a PE/promoter exit; unexplained pre-IPO profit or margin spikes alongside negative operating cash flow; qualified audit opinion or going-concern doubt; frequent auditor changes; related-party dealings; material litigation or regulatory action; steep pre-IPO placements; promoter/director links to debarment, wilful default, or SEBI/exchange orders; credible negative news (unverified allegations are labeled as allegations); BRLM recent listing record if available.

**8. Sentiment and market backdrop:** Nifty/Sensex and sector trend, FII/DII flow direction, scheduled events before listing, listing-day results of comparable IPOs in the last 30 days (issue price, listing price, gain %, subscription), and how many IPOs open the same week.

**9. GMP (unofficial, excluded from the score):** current value, % of upper band, implied listing price, source, timestamp, and several-day trend. Always show it in its own section titled `Unofficial Market Chatter (Excluded from Score)`. GMP is unregulated and can be manipulated, so it is never treated as verified demand, fair value, or a forecast.

### Step 3: Score the five pillars (100 points)

| Pillar | Weight | What it measures |
| --- | ---: | --- |
| Subscription momentum and institutional demand | 35 | QIB (ex-anchor) first, then NII as a liquidity/sentiment gauge; discount retail-only oversubscription if QIB is weak |
| Anchor book quality and float | 20 | Domestic MF/insurer/pension anchors, long-only FPIs vs obscure offshore anchors; issue size and free-float tightness |
| Relative valuation, "money left on the table" | 20 | Discount or premium to peers and to pre-IPO pricing, adjusted for growth and margins |
| Issue structure and red flags | 15 | Fresh vs OFS, proceeds use, governance and audit flags, litigation |
| Near-term growth and primary-market mood | 10 | Revenue/margin/ROE trajectory, sector tailwinds, recent listings |

Rate each pillar from the evidence, show the points and a one-line justification with source for each. If the user supplies custom weights, use theirs instead. **Compute the arithmetic deterministically:** use Python when available, otherwise show every pillar score and the exact sum before stating the verdict. Do not score a pillar whose data is pending; mark it pending and cap the verdict as below.

### Step 4: Map score to verdict, then apply overrides

| Score | Verdict | Meaning |
| ---: | --- | --- |
| 80 to 100 | **Strong case for listing gain** | Heavy final-day QIB and NII demand, credible domestic anchors, valuation room, no deal-breakers |
| 65 to 79 | **Favorable for listing gain** | Solid institutional backing and acceptable pricing; disciplined exit planning matters |
| 50 to 64 | **Watch final day / Neutral** | Tight valuation, mixed anchors, or still awaiting final-day QIB demand |
| Below 50 | **Avoid (high listing-loss risk)** | Weak QIB demand, no margin left on the table, exit-heavy OFS, or material red flags |

If key data is missing and could change the outcome, the verdict is **Insufficient evidence** with the exact missing items and when they should appear.

**Hard overrides (default heuristics, state them when applied):**
- **Weak QIB:** if final-day QIB (ex-anchor) is still below about 2x past 2:00 PM IST on a Mainboard IPO, or the anchor book lacks credible institutions, cap the verdict at Watch final day / Neutral or downgrade to Avoid, whatever the valuation or financials.
- **Before the final day:** never issue Strong or Favorable before Day 2/Day 3 institutional bids exist. Cap at Watch final day / Neutral with a trigger such as "upgrade only if final-day QIB exceeds Xx".
- **Red flag:** downgrade to Avoid if a critical governance or regulatory red flag is verified (going-concern qualification, major fraud or regulatory action, unexplained profit surge with negative operating cash flow, proceeds routed to repay promoter/related-party loans).
- A high score never overrides a serious, well-supported risk. Explain any override.

Also give **bear / base / bull listing-price scenarios** with their assumptions, built from valuation, recent comparable listings, and demand data. These are illustrative scenarios, not predictions. Listing price and listing-day close can differ.

### Step 5: Deliver the report (show everything, do not compress)

1. **Listing snapshot:** company, board, filing stage and date, all dates, price band, lot and minimum investment, issue size with fresh/OFS %, 30-day and 90-day anchor unlock dates, freshness timestamp (IST)
2. **Verdict box:** score `XX / 100`, verdict, confidence (High/Medium/Low), two-sentence thesis, and base-case scenario
3. **Offer terms and category structure tables** (with free float)
4. **Anchor book table**, one row per anchor where available
5. **Day-by-day subscription table** with timestamps
6. **Valuation tables:** offer vs peers; pre-IPO vs IPO
7. **Financials table** (3 years plus stub, with operating cash flow)
8. **Red-flag check:** each item with finding or "none found" and source
9. **Sentiment and backdrop:** comparable recent listings, market context
10. **Unofficial Market Chatter (Excluded from Score):** GMP table
11. **100-point scorecard:** pillar, weight, points, evidence, and the arithmetic
12. **Scenario table** (bear/base/bull)
13. **Exit and risk checklist (general considerations, not instructions):** pre-open price discovery (about 9:00 to 9:45 AM IST), planned listing-day booking vs trailing stop discipline, SME lot-size and circuit-filter liquidity risk and any exchange listing-day price limits (verify current rules), and the 30-day and 90-day anchor unlock dates
14. **Data gaps and conflicts**, with what each would change
15. **Sources:** direct links with filing/publication dates and fetch times
16. **Disclaimer:** general, evidence-based research for education, not SEBI-registered or individualized advice, not a guarantee; the decision is the user's

## Gotchas

- **No long-term verdicts.** Strong 3-year fundamentals do not rescue a cold QIB book or a valuation with no listing upside.
- **Do not treat Day 1 as decisive.** Institutional demand tends to arrive on the final day afternoon; flag early timing in the verdict and confidence.
- **SME friction.** SME stocks trade in fixed lots, may face tight circuit limits and listing-day price caps, and are less liquid. Always highlight exit friction.
- **Stub-period P/E.** Annualize 6- or 9-month earnings carefully and flag seasonality before claiming a discount to peers.
- **Do not recommend** a personal allocation, borrowing to invest, or trade execution. For a personal decision, name the unknowns (time horizon, risk capacity, liquidity needs, existing exposure) and keep it general.
- **Personal data.** Check registrar allotment status only if the user asks about their application, and never ask for PAN or application numbers beyond what they volunteer.


# 100-Point Day-1 Listing Gains IPO Scorecard (2:30–2:45 PM IST Cutoff Edition)

## Hard Veto Rule (Evaluated First)
- **Governance / Litigation Override:** If severe governance red flags, qualified audit remarks, regulatory bans, or material undisclosed litigation exist, force `SKIP (GOVERNANCE / LITIGATION VETO)` regardless of total score.

---

## Scoring Matrix (100 Points Total)

| Driver & Weight | Sub-Metric | 0 Points (Weak) | Mid-Tier (Moderate) | Full Points (Strong) |
| :--- | :--- | :--- | :--- | :--- |
| **1. Order-Book Demand at Cutoff** (30 pts) | QIB Multiple at 2:30/2:45 PM (14 pts) | `< 3x` | `~15x` (7 pts) | `>= 30x` (14 pts) |
| | Midday QIB Surge: 1:00 PM to Cutoff (6 pts) | `< +2x` jump | `+6x` jump (3 pts) | `>= +12x` jump (6 pts) |
| | NII Multiple: 65% bNII / 35% sNII (7 pts) | `< 4x` blended | `~12x` blended (3.5 pts) | `>= 25x` blended (7 pts) |
| | Bids at Upper Price Band (3 pts) | `< 85%` at cap price | `85% - 94.9%` (1.5 pts) | `>= 95%` at cap price (3 pts) |
| **2. Anchor Book Quality** (10 pts) | Anchor Portion Fill (4 pts) | `< 75%` of max QIB anchor | `75% - 99%` filled (2 pts) | Full `60%` QIB anchor filled (4 pts) |
| | Domestic MF, Insurer & Long-Only FPI Share (6 pts) | `< 40%` (regulatory floor) | `~52%` (3 pts) | `>= 65%` institutional share (6 pts) |
| **3. Valuation & Step-Up** (20 pts) | Post-Issue P/E or EV/EBITDA vs. Peers (13 pts) | `>= 20%` peer premium | At peer parity (7 pts) | `>= 15%` peer discount (13 pts) |
| | Pre-IPO Step-Up Multiple: Cap / WACA (7 pts) | `>= 4.0x` pre-IPO cost | `~2.75x` (3.5 pts) | `<= 1.5x` pre-IPO cost (7 pts) |
| **4. GMP & Trajectory** (15 pts) | Day-3 Cutoff GMP % (10 pts) | `<= 0%` | `~17.5%` (5 pts) | `>= 35%` (10 pts) |
| | GMP Trend: Post-Anchor to Day-3 Cutoff (5 pts) | Drops `> 1%` | Flat `-1%` to `+1.9%` (3 pts) | Rises `>= +2%` (5 pts) |
| **5. Size, Float & OFS** (10 pts) | Total Issue Size (4 pts) | `> Rs 3,500 Cr` (1 pt) | `Rs 1,201 - Rs 3,500 Cr` (2.5 pts) | `<= Rs 1,200 Cr` (4 pts) |
| | Fresh Issue vs. OFS Mix (4 pts) | Full OFS (`0%` fresh) | `50%` Fresh / `50%` OFS (2 pts) | `>= 75%` Fresh Issue (4 pts) |
| | Day-1 Float Structure (2 pts) | Reg 6(1): 50% QIB / 35% Retail (1 pt) | — | Reg 6(2): 75% QIB / 10% Retail (2 pts) |
| **6. Market & Streak** (10 pts) | 5-Day Midcap Trend & India VIX (4 pts) | Index `<= -2%` or VIX `> 18` | Flat index, normal VIX (2 pts) | Index `>= +2%` & VIX `< 15` (4 pts) |
| | 5-Day FII + DII Net Cash Flow (2 pts) | Net outflow (0.5 pts) | — | Net inflow (2 pts) |
| | Last 5 Mainboard IPOs Hit Rate (4 pts) | 0 - 1` listed in green | `3` of 5 in green (2.4 pts) | `5` of 5 in green (4 pts) |
| **7. Fundamentals & Veto** (5 pts + Override) | Latest FY Profitability & Revenue Growth (5 pts) | Loss-making & `< 15%` growth | Profitable (3 pts) or `>= 15%` growth (2 pts) | Profitable + >= 15% YoY growth (5 pts) |
| | Governance / Litigation Override | Serious red flag -> Forces SKIP | — | Clean audit & no material disputes |

---

## Decision Thresholds & Tie-Breaker Formula

- **75.0 - 100.0 (STRONG APPLY):** High institutional conviction, tight float, and supportive market regime.
- **60.0 - 74.9 (SELECTIVE APPLY):** Apply only if gmp_day3_cutoff_pct >= 15.0% and broader indices are not in a sharp drawdown.
- **< 60.0 or Veto Triggered (SKIP):** Insufficient margin of safety for a Day-1 listing trade.
- **Expected Value Tie-Breaker (for overlapping IPOs):**
  Expected Value (Rs) = Cutoff GMP per Lot (Rs) * min(1.0, 1 / Estimated Final Retail Oversubscription)
