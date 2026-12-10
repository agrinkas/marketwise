# MarketWise

**Put your marketing money where the evidence is.**

Topic 10 Hackathon · Challenge **M3 "Where should the money go?"** · TEAM PI

**Live app:** https://agrinkas.github.io/marketwise/

---

## The problem
The marketing budget does not grow, but the number of channels does. Managers keep paying for what they used last year, without evidence that it still works.

> How might we help a marketing team decide, on evidence, which channels to stop, keep and test?

## The solution
MarketWise is a phone-first web app that walks a marketing team through six short steps and ends with a downloadable plan for next month.

| Step | What the user does | Course theory built into the app |
|---|---|---|
| **1. Targets** | Sets the monthly budget, the pass mark (minimum return on spend, maximum cost per sale), the evidence rule and weighted criteria, then **locks** them. Results stay hidden until locked; unlocking later is logged in red. | **A pass mark set in advance** · **decision criteria** · confirmation bias |
| **2. Numbers** | Picks any 3 months (month pickers) and enters spend, sales and revenue per channel. Each channel is tagged automatically. | **Decisions under risk vs uncertainty**: enough data = measurable risk; too little = uncertainty → TEST |
| **3. Gut check** | Answers 3 questions per channel *before* seeing the verdict: "Would we start it today?", "Why do we pay for it?", "What's our instinct?" | **Sunk cost** · **escalation of commitment** · confirmation bias |
| **4. Results** | Gets **STOP / KEEP / TEST** for every channel, with reasons, a weighted score, bias warnings and a capped test plan with a decision date. | **Planning → control** (standard vs actual) |
| **5. Budget** | Moves the fixed budget between channels (or taps *Recommended split*) and sees projected sales, revenue and return. Assumptions are stated. | **Opportunity cost** · stated assumptions |
| **6. Plan** | Gets a ready plan for next month in 5 tabs: **Do first** (priority actions, biased decisions first), **Overview** (goals, risk figures: at risk in tests, funded without data, biggest channel share; budget per channel with actions), **Weeks** (dated checklist with stop-loss rule and test halfway check), **Watch** (risks and bias warnings) and **Review** (compare actual vs plan, lock next targets first). **Download as PDF.** Full decision record (audit trail) also available. | **Planning → control** |

**Saved periods:** tap **Save** on the plan to store the analysed period in the browser. **History** (also on the title page) lists all saved periods with their decisions; open one again, delete it, or start the next period from it with the same targets.

Every field and point has a small round **(i)** button that explains what it is and why it matters. The **(i)** next to each step title holds the course theory for that step.

## Decision rules
- **TEST (uncertainty):** fewer months of data or fewer sales than the evidence rule → capped test budget and a decision date.
- **KEEP:** the 3-month totals meet both pass marks (return and cost per sale).
- **STOP:** fails the pass mark on totals **and** in at least 2 of 3 months (consistently underperforming).
- **TEST (mixed evidence):** fails on totals but in only 1 month.
- **Recommended split:** STOP → €0, TEST → capped test budget, the rest shared between KEEP channels by size × weighted score. The total never changes.
- **Bias flags:** red when the evidence says STOP but the gut says keep, or when the reason is "we did it last year" / "already invested a lot".

## Demo
On the title page tap **"or try the demo version"**: a fictional Vilnius café chain (Pupa & Co.) with a €5,000 monthly budget across Google Ads, Facebook, Instagram, Email and TikTok. Result: Facebook STOP (with sunk-cost warnings), Google Ads / Instagram / Email KEEP, TikTok TEST. The recommended split lifts projected return from 99% to 158% on the same budget.

## Tech
One `index.html` (HTML, CSS, vanilla JavaScript), no build step and no dependencies apart from the Public Sans font. Data is saved in the browser (localStorage). Hosted on GitHub Pages.

## Build log
See [BUILD_LOG.md](BUILD_LOG.md).
