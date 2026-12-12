# IPO-screener-By-VITFAM

An agent skill that screens Indian IPOs (Mainboard and SME) for **short-term listing gains**, using only **freshly fetched** data from SEBI filings, NSE/BSE and other trusted sources, and shows you every data point behind its verdict.

Built by [VITFAM](https://www.instagram.com/vitfam_/) (VIT Finance & Management Club, VIT Chennai).

> **Read [CAUTION.md](CAUTION.md) before using this.** This is educational research tooling, not investment advice.

## What it does

Given an upcoming, open, or just-listed IPO, the skill:

1. Identifies the offer, its board (Mainboard or SME), and its stage (before open, bidding days, closed, allotted, listed).
2. Fetches the latest official documents (addendum, then RHP, then DRHP) and live exchange data.
3. Collects a full data sheet: offer terms, category quotas and free float, anchor book, day-by-day subscription, peer and pre-IPO valuation, 3-year financials, red flags, and market backdrop.
4. Scores the IPO out of 100 on a sub-metric scorecard (eight drivers), after a governance/litigation veto check.
5. Gives a verdict, a confidence level, bear/base/bull listing-price scenarios, and an exit-risk checklist.
6. Shows all the underlying tables, sources, and any data it could not get.

It does **not** give long-term investing verdicts, personal allocations, or trade instructions.

## Fresh data only

Every run must fetch its data in that session. The skill is instructed never to use model memory, earlier chats, cached numbers, or stored IPO data. Each figure carries its source and an IST timestamp. If a number can't be fetched, it is marked `PENDING / NOT DISCLOSED` rather than estimated.

Source priority:

| Tier | Sources |
| --- | --- |
| 1. Regulator and exchange | SEBI public issues page, NSE, BSE |
| 2. Issuer and intermediaries | Company site, lead managers, registrars |
| 3. Trusted financial data | Screener.in, Trendlyne, Moneycontrol, ET/Mint, Chittorgarh (cross-checked) |
| 4. Unofficial | GMP trackers and social media (GMP only, shown in its own labeled section) |

## Scoring (100 points)

A governance/litigation veto is checked first and forces **SKIP** whatever the score. Then:

| Driver | Weight |
| --- | ---: |
| Bid-book demand at the final-day cutoff (QIB multiple, midday QIB surge, NII multiple, bids at cap price) | 20 |
| Valuation and pre-IPO step-up (vs peers, cap price / WACA) | 20 |
| GMP and trajectory (unofficial) | 15 |
| Anchor book quality (fill, domestic institutional share) | 10 |
| Size, float and OFS mix | 10 |
| Market and streak (midcap trend, VIX, FII/DII flows, last 5 IPOs) | 10 |
| Fundamentals and growth (PAT, revenue, total assets) | 10 |
| Positive news and catalysts (verified only) | 5 |

Each driver has numeric sub-metric thresholds in the skill, with linear interpolation between them. The default decision cutoff is 2:30 to 2:45 PM IST on the final bidding day.

| Score | Verdict |
| ---: | --- |
| 75 to 100 | STRONG APPLY (listing-gains screen) |
| 60 to 74.9 | SELECTIVE APPLY (only if cutoff GMP is 15% or more and indices are not in a sharp drawdown) |
| Below 60, or veto | SKIP |

Before the final-day cutoff the verdict is **WAIT (PRELIMINARY)**, and with key data missing it is **INSUFFICIENT EVIDENCE**. A final (post-close) QIB multiple below 3x forces SKIP; a cutoff reading below 3x before close only caps the verdict at SELECTIVE APPLY, because QIB money often arrives late.

GMP (grey-market premium) is unofficial and manipulable but is part of the score, so every report also shows the score **without** GMP and flags it if the verdict changes. Scorecard thresholds are calibrated for Mainboard IPOs; SME results are indicative only.

## Using the skill

The skill lives at [`.github/skills/ipo-screener/SKILL.md`](.github/skills/ipo-screener/SKILL.md).

1. Use an agent that supports skills **and** has web search/fetch access. The skill makes no API calls itself, so without browsing it cannot get fresh data and should return Insufficient evidence.
2. Add the skill folder to your agent's skills location (for example, a repo's `.github/skills/` directory or your agent's skills directory).
3. Ask in plain language, for example:
   - "Screen the <company> IPO for listing gains."
   - "How is QIB subscription looking for <company> today?"
   - "Score <company> IPO and show me the anchor book."
4. Re-run close to the final bidding day. QIB demand tends to arrive late on the last day, so an early screen is preliminary.

## Repository contents

| File | Purpose |
| --- | --- |
| `.github/skills/ipo-screener/SKILL.md` | The skill itself |
| `Points.md` | The original screening checklist the skill was built from |
| `CAUTION.md` | Limitations, risks, and disclaimer |
| `LICENSE` | License |

## Known limitations

- Output quality depends on what the agent can actually fetch. Paywalled, delayed, or blocked pages lead to gaps.
- Live data (subscription, GMP, peer prices) changes within hours. A report is only valid at its timestamp.
- Regulatory rules change (anchor reservation, lock-ins, SME limits, lot sizes). The skill tells the agent to verify them at runtime, but verify important ones yourself.
- Scorecard thresholds (for example the 3x QIB floor at the cutoff) are rough heuristics and have not been back-tested.
- QIB demand often keeps rising after the cutoff, so a cutoff reading can understate the final QIB multiple.
- Scores are a structured summary of evidence, not a model with a tested track record.

## Contributing

Issues and pull requests are welcome, especially for source corrections, rule updates, and test cases against real past IPOs. If you change the rubric weights, note the reason in the pull request.

## License

See [LICENSE](LICENSE).
