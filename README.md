# MarketWise: Evidence-Based Marketing Budget Planner

**Topic 10 Hackathon · Challenge M3 "Where should the money go?"**

**Live app:** https://agrinkas.github.io/marketwise/

## The problem
The marketing budget doesn't grow, but the number of channels does. Managers keep paying for what they used last year, with no evidence that it still works.

**How might we help a marketing team decide, on evidence, which channels to stop, keep and test?**

## The solution
MarketWise guides a team through five steps and gives every channel a **STOP / KEEP / TEST** verdict, then lets them move the fixed budget and see the projected results.

| Step | What the user does | Course theory built in |
|---|---|---|
| 1. Pass mark | Sets minimum ROI, maximum cost per conversion, an evidence rule and weighted criteria, then **locks** them with a timestamp *before* results are shown | A pass mark set in advance · decision criteria · confirmation bias |
| 2. Evidence | Enters 3 months of spend, conversions and revenue per channel. Channels with too little data are tagged automatically | Decisions under **risk** (measurable) vs **uncertainty** (no data) |
| 3. Bias check | Answers "Would we start this today?", "Why do we pay for it?" and "What's our instinct?" for each channel | Sunk cost · escalation of commitment |
| 4. Verdicts | Gets STOP / KEEP / TEST with reasons, a weighted score, bias warnings and a capped test plan with a decision date | Planning → control (standard vs actual) |
| 5. Simulator | Moves the fixed budget between channels and compares projected conversions, revenue and ROI. Assumptions are stated openly | Opportunity cost · stated assumptions |
| 6. Your plan | Auto-generated plan for next month: goals, budget per channel with actions, week-by-week checklist, stop-loss rule, review date. Download as PDF | Planning → control |
| Record | Audit log of every lock and unlock (unlocking after seeing results is flagged in red) plus a downloadable record | Control · accountability |

## Decision rules
- **TEST (uncertainty):** fewer months of data or fewer conversions than the evidence rule. Gets a capped budget (% of the total) and a decision date.
- **KEEP:** the 3-month totals meet both the ROI and cost-per-conversion pass marks.
- **STOP:** fails the pass mark on totals **and** in at least 2 of 3 months (consistently underperforming).
- **TEST (mixed evidence):** fails on totals but in only 1 month.
- **Suggested split:** STOP → €0, TEST → capped test budget, the rest split between KEEP channels by current scale × weighted score.

## Demo data
"Pupa & Co. cafés (Vilnius)" is a fictional café chain with a €5,000 monthly budget across Google Ads, Facebook, Instagram, Email and TikTok.

## Tech
A single `index.html` file (HTML, CSS, vanilla JavaScript), with no build step and no dependencies. State is saved in the browser's localStorage. Hosted on GitHub Pages.

## Run locally
Open `index.html` in any browser.
