# Build log: MarketWise (Topic 10 Hackathon, M3)

Team: TEAM PI · Date: 10 December 2026 · Class time 08:40–12:40
Live app: https://agrinkas.github.io/marketwise/

## First prompt
> "App: MarketWise – Smart Marketing Budget Planner. Purpose: Help businesses decide where to invest their marketing budget based on performance rather than habit. Main features: Dashboard (total budget, revenue, ROI, conversions); Channel analysis (Google Ads, Instagram, TikTok, Email, Facebook); Decision recommendations: STOP (consistently underperforming), KEEP (meeting performance targets), TEST (not enough evidence yet); Budget simulator; Management insights explaining the recommendations with course theory." … then: "would you get to work in completing the task with this idea"

## Three biggest changes
1. **Theory moved inside the app's logic.** Our first idea only *explained* theory in an insights box. We rebuilt the flow so each step *is* a theory point: the pass mark is locked before results are shown, an evidence rule splits risk from uncertainty, a gut check catches sunk cost and escalation, and results are judged against the locked standard (planning → control).
2. **Phone-first app redesign.** From a long web page to an app: title page, one task per screen, a fixed bottom button, every step fits a phone screen, round (i) info buttons next to every point (theory in the (i) next to each step title), our logo and team colours.
3. **From verdicts to action.** Added the next-month plan (Do first in priority order with biased decisions first, risk figures, dated week-by-week checklist with stop-loss and test halfway check, review loop, PDF download), plus saved periods (History) and free choice of the months analysed.

## What the AI got wrong and how we fixed it
- **Built for a laptop, not a phone.** Screens needed a lot of scrolling on a phone. We tested on an iPhone and asked for phone-first; it rebuilt the layout (tabs, pop-ups, one channel at a time) until every step fit.
- **Emoji icons looked broken on iPhone.** We sent a screenshot; they were replaced with clean line icons.
- **History overwrote itself.** Every save replaced the previous one, so only one period could be kept. Fixed: every save is a new entry.
- **Months were fixed (Sep–Nov) and dates came from today.** The plan month and test dates did not follow the data. Fixed: any 3 months can be picked, and the plan month and test dates follow the months analysed.
- **Budget defaulted to last month's split.** The plan could keep money in a STOP channel without anyone choosing that. Fixed: the budget starts from the recommended split, and the plan warns if money stays in a STOP channel.

## Course model inside the app and where the user sees it
| Course model | Where the user sees it |
|---|---|
| **A pass mark set in advance** | Step 1 *Targets*: set minimum return and maximum cost per sale, then 🔒 lock. Results stay hidden until locked; unlocking later is shown in red in the decision record. |
| **Decision criteria** | Step 1 → Advanced settings: weighted sliders (return, cost per sale, trend) → the score on each result card and the budget split. |
| **Decisions under risk vs uncertainty** | Step 2 *Numbers*: each channel is tagged "measurable risk" or "uncertainty"; uncertain channels get TEST with a capped budget and a decision date (Step 4, Plan → Overview "At risk in tests"). |
| **Sunk cost and escalation of commitment** | Step 3 *Gut check* ("Would we start it today?", "Why do we pay for it?", gut feeling) → red bias warnings on Step 4 and first in Plan → *Do first*. |
| **Confirmation bias** | Gut feeling recorded before verdicts; warning when scaling a channel with no data. |
| **Planning → control** | Step 4 *Results* (standard vs actual), Step 6 *Plan* (weekly checkpoints, stop-loss rule, Review tab: compare actual vs plan, lock next targets first), *History* of saved periods. |
| **Opportunity cost** | Step 5 *Budget*: fixed total, money moved from STOP to better channels. |

Every step title has an (i) that explains its theory.

## Timeline
| Time | What we did | Decision / why |
|---|---|---|
| 09:05 | Read the brief and the 5 challenges, checked scoring (5 × 20) and deadline rules | Need a working app, a public repo, a build log and a last commit "Final version" by 12:40 |
| 09:06 | Chose **M3 "Where should the money go?"** and brainstormed 10 app ideas with an AI assistant (Claude) | M3's theory (pass mark, criteria, risk/uncertainty, sunk cost) turns most directly into app features |
| 09:11 | Wrote our own concept: MarketWise with dashboard, channel analysis, STOP/KEEP/TEST verdicts, budget simulator, management insights | |
| 09:13 | Reviewed the concept against the scoring. Feedback: theory was only an "explanation box" | Added: pass mark **locked before** results, sunk cost check, evidence rule for TEST (risk vs uncertainty), stated simulator assumptions, demo company |
| 09:15 | Started the build: single `index.html` (HTML/CSS/JS, no dependencies) so it deploys instantly on GitHub Pages | Keeping it simple lowers the risk for "it works" |
| 09:20 | First working version: 5-step flow, verdict logic, simulator, audit log. Tested in a browser with no console errors | |
| 09:21 | Fixed a style clash in the KPI cards and labelled assumed projections correctly | |
| 09:27 | Created public GitHub repo `agrinkas/marketwise` and connected it to Claude | |
| 09:28 | First commit pushed: "First working version" | |
| 09:29 | Turned on GitHub Pages (main / root). Live link: https://agrinkas.github.io/marketwise/ | |
| 09:32 | Asked for an app-like, very simple and user-friendly design | Usability matters for "it works" and the video |
| 09:45 | Redesign: welcome screen, one task per screen, progress bar, big bottom button, tap buttons instead of dropdowns, advanced settings hidden, theory in tap-to-open boxes, mobile layout | Same decision logic, easier to use |
| 09:52 | Asked for a clear next-month plan in the last tab that can be downloaded | Turns the decision into action (planning → control) |
| 09:58 | Added "Your plan" tab: monthly goals, budget per channel with actions, week-by-week checklist, stop-loss rule, review date, bias warnings, sign-off. Download as PDF | |
| 10:38 | Added our own MarketWise logo (app bar, welcome screen, browser icon). Asked that every screen fits in one window | Less scrolling = easier to use |
| 10:50 | Full-window app layout: fixed top bar and bottom button, two-column screens on laptop, gut check one channel at a time, result details in a pop-up, plan split into tabs (Overview / Week by week / Rules). PDF still prints the full plan | |
| 10:42 | Clarified: screens must fit on a **phone** | Most people will open the link on a phone |
| 11:05 | Phone-first layout: compact header ("Step x of 6"), theory moved into a 📘 button that opens a pop-up, plan split into tabs (Overview / Actions / Weeks / Rules) with one week at a time, budget screen shows totals on top. Budget now starts from the recommended split | Every step fits an iPhone screen without scrolling |
| 10:48 | Matched the visual style of our teammate's version (sky-blue header, burgundy brand colour, Public Sans font, flat cards) | One consistent team look |
| 10:50 | Logo (top left) now opens the title page; removed the subtitle and made the app name bigger | |
| 10:52 | Redesigned the title page: minimal and clean (logo, name, one-line promise, Stop · Keep · Test, one Start button) | First impression for users and the video |
| 10:55 | Title page: "Start" now begins with your own numbers; demo moved to the link below | |
| 10:56 | Aesthetic polish across all screens, keeping team colours and logo: refined type, hairline borders, soft tinted Stop/Keep/Test badges, pill chips, calmer banners | |
| 10:59 | Input fields given a soft sky-blue tint so it's clear where to type | |
| 11:06 | Removed the "Theory" buttons. Added small round (i) info buttons next to every field and point (idea from our teammate's version): each explains what it is and why it matters; the theory is in the (i) next to each step title | Explanations exactly where they're needed |
| 11:07 | Added an "About us" button on the title page | |
| 11:15 | Team decision: we present only this version. Updated README to match the final app; empty start now begins with 3 blank channels and a hint; removed the duplicate start-over button (the logo goes home) | |
| 11:20 | Checked the live link: it loads with the latest version | |
| 11:22 | Compared our Plan with the Advice tab of our teammate's (dropped) version and merged the best of both | Strongest possible plan |
| 11:35 | Plan now has: **Do first** list in priority order (biased decisions first), risk figures (at risk in tests, funded without data, biggest channel share), practical test advice (tracking codes, change one thing, halfway early-stop), **Watch** tab (concentration, expected revenue drop) and **Review** tab closing the planning → control loop. Tests now start on the 1st of next month | |
| 11:32 | Tested on iPhone: emoji icons on the plan buttons looked bad. Replaced them with clean line icons + labels | |
| 11:34 | Removed the .txt record download: the PDF plan is the one download; the decision record stays viewable in the app | Simpler |
| 11:40 | Tested the live link on laptop and iPhone: all 6 steps, info buttons, About us, plan tabs and PDF download work | |
| 11:42 | First "Final version" commit | |
| 11:45 | Added **saved periods**: "Save" stores the analysed period in the browser; "History" (also on the title page) lists every period with its STOP/KEEP/TEST counts, expected return and budget per channel; open it again, delete it, or **start the next period from it** (same targets, stopped channels removed, oldest month dropped) | Lets a team track decisions over time: planning → control across periods |
| 11:55 | Tested on phone: save, history, reopen, next period and delete all work | |
| 12:00 | Months are now free to choose: each of the 3 data rows has a month picker (any month and year, shared by all channels). Plan and record show which months were analysed; "start next period" moves the months forward. Renamed the advanced setting to "Min. months of data" to make clear it is a count, not a choice of months | User feedback: fixed months felt limiting |
| 11:44 | Feedback: History only kept one period (a new save overwrote the old one). Fixed: every save is a new entry, newest first, showing the data months and the plan month. The plan month now follows the months you analysed (data Sep–Nov → plan for December) | |
| 11:50 | Added "First prompt", "Three biggest changes" and "What the AI got wrong" sections to this log for the hand-in | |
| 11:55 | Final test on phone and laptop. Commit **"Final version"** | Before 12:40 |

## Theory → feature map (summary)
- **A pass mark set in advance** → Step 1 lock with timestamp; verdicts hidden until locked; unlocking is logged in red
- **Decision criteria** → weighted sliders (ROI, cost per conversion, trend) drive the score and the budget split
- **Decisions under risk vs uncertainty** → evidence rule auto-tags channels; uncertain ones get a capped TEST, not a guess
- **Sunk cost and escalation of commitment** → Step 3 questions and red flags when instinct contradicts evidence
- **Confirmation bias** → instinct recorded before seeing verdicts; warning when scaling a channel with no data

## Use of AI
We used Claude (an AI assistant) to brainstorm ideas, critique our concept against the brief, and write the first version of the code. The team chose the challenge, wrote the concept, decided the rules and tested the app.
