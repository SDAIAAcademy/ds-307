# Changes

## 2027.5.0 (2026-12-22)

Source: the Director's answers of 22 December 2026 (point C13). The method, the figures, the slides and the questions are unchanged.

- Warehouse table `dim_fare_product`: the product `single` is called "Single trip" (Arabic: "رحلة واحدة"). The old name promised a free transfer within 60 minutes, but many such taps are charged. The rule itself stays in `labs/data/catalogue/data_dictionary.md`: a transfer is free when the validator recognised it. The other ten tables are the same files as before.

## 2027.4.0 (2026-12-20)

The course now promises only what it holds.

- Assessment: the supervised check is no longer promised, because the course holds no items for it. Its 20% is shared between the other two parts: the capstone repository counts for 75% and the live trace for 25%. Passing stays at 70% overall and at least 60% on the capstone rubric. Changed in the README, the capstone brief, the notes of `live-trace` (capstone day) and `how-we-work` (day 1).
- AI policy: AI stays off in the first lab of each day. Labs 1.1 and 2.1 now give the live trace as the reason.
- The pre-work notebook with its entry quiz stays: a self-check without marks.
- No slide id, checkpoint key, outcome, practice question, data file or lab code changed.

## 2027.3.1 (2026-12-20)

Corrections after a check of every figure against the labs. Slide ids, checkpoint keys, outcomes and lab results are unchanged.

- Corrected: the rule under the board report (Lab 1.1) names the Hijri month that begins, not ends, in the month of the meeting.
- Corrected: Lab 1.2 says that there are about twice as many taps as cards (19,826 and 9,864), not 60% more.
- Corrected: the data dictionary and the notes of `taps-cards-journeys` and `fare-two-figures` (day 1) say that a transfer within 60 minutes is free only when the validator recognised it; other taps within 60 minutes were charged.
- Corrected: `restate` and `anomaly-note` (day 3) and the example note of Lab 3.4 said that no route lost riders. Some routes had slightly fewer taps in that week; the text now says that East buses gained 4%.
- Corrected: the notes of `keep-the-parts` (day 3) compare the 1.9 points with the smallest target miss of that week, 2.6 points.
- Corrected: question Q8 on `brief-questions` (day 3) matches the brief; the limits of `timepoint_on_time_rate` in the catalogue match the data; the notes of Lab 1.2 say that DuckDB rejects a distinct count of two columns without brackets.
- Corrected: `check-net-gross` (day 1) and practice item `d1-two-report-gaps` use the figures of the warehouse. `d1-definition-parts` names a role as owner, as the course teaches.
- Corrected: the trainer's answer key lists every deck checkpoint of days 1 to 3, and gives the share of linked and of free transfers.
- Changed: `checkpoint-4` (day 2), `check-cumulative` (day 3) and practice item `d2-model-scope` are worded so that only the key fits. The keys are unchanged.

## 2027.3.0 (2026-12-20)

Revised to the pacing standard: one idea a slide, shown step by step, with the question asked before its answer. Slide ids, checkpoint keys, outcomes, measured figures and lab code are unchanged.

- Added: `course-map` after the agenda of day 1 and `course-assumes`, a three-line refresher (data warehouse, grain and key, aggregate), at the start of session 1. Two other assumed ideas are recalled in one line where they are first needed: what a join does to rows (day 2) and the standard deviation (day 3).
- Added: each technical term is defined once, where the room first meets it (`terms` in course.json).
- Changed: content slides reveal in steps that the notes follow press by press; headings, kickers and tables no longer show an answer before the question is asked. Three slides moved within day 1: `agenda`, `the-warehouse` and `taps-cards-journeys`.
- Corrected: `r07-before-after` (day 2) called the effect of the wrong route version "a fall that never happened"; it is a jump in June that never happened. `fewer-false-alerts` (day 3) no longer says that a real fault lasts: the October fault lasted four days, and a two-week rule on route taps would miss it.
- Corrected: `ramadan-per-day` (day 2) gives the length of Hijri months, 29 or 30 days, and `benchmark-gap` (day 4) dates its scores to the 2025 paper they come from.
- Changed: the course description and the notes of `conformed-dimensions` no longer name a course that is not on offer.
- Pre-work: one sentence no longer names the days of another course. No code changed.
- Practice: one wrong option of `d2-key-test-versions` says "natural key" instead of "business key", the term the course teaches; the key is unchanged.
- README: outcome LO2 now matches course.json.

## 2027.2.1 (2026-12-15)

- Notes: `guardrail-and-owners` (day 1) points to DS-310 for designing guardrails against gaming.

## 2027.2.0 (2026-12-14)

- Case names (rule: no invented proper names for case organisations, no real places): the case organisation is now "a public city bus operator" (Arabic «مشغّل عام للنقل بالحافلات»), the agent under test is "the agent", and the routes that carried real district names are coded ("District D-01 Feeder" to "District D-04 Loop", R07 now reaches "the hospital in district D-03"). The helper modules are now `transit*.py`, the environment variables `TRANSIT_*`, and the semantic model file is `data/semantic/bus_network.yaml`. The warehouse was regenerated from the same seed: every value is unchanged, only the route names.
- Added: `fare-two-figures` and `gross-net-deductions` (day 1, session 2): September single-trip fares as SAR 181,563 gross and SAR 131,094 net, and a definition that lists each deduction; checkpoint `check-net-gross`. Lab 1.2 has a look-at cell that computes the three fare figures.
- Added: `agree-with-domain` (day 1, session 4): a KPI is drafted, reviewed with the team that runs the service, agreed and registered before it is published; checkpoint `check-kpi-agreed`.
- Added: `share-and-count` and `share-needs-its-whole` (day 2, session 4): late-running complaints rose to 40% of all complaints while their count barely moved and their rate per 10,000 taps fell; checkpoint `check-share-count`. Lab 2.4 has a look-at cell that prints the share, the count and the rate.
- Added: `cumulative-climbs` and `period-for-decisions` (day 3, session 2): September taps fell 12.0% in the month while the year-to-date total rose 12.4%; checkpoint `check-cumulative`. Lab 3.2 has a look-at cell that prints the months beside their year-to-date totals.
- Added: `many-checks` and `fewer-false-alerts` (day 3, session 4): 24 checks a week raised 17 alerts in 27 ordinary weeks with no event behind them; fewer pre-declared checks, a stricter rule, persistence and confirmation, and what each costs; checkpoint `check-false-alerts`. Lab 3.4 has a look-at cell that counts the alerts under each rule.
- Added: 20 exam-style practice questions, at least one per session, with worked arithmetic in each explanation.
- Day 4: more explanation on the slides of all four sessions (what the agent is, why benchmark scores do not transfer, why a tolerance is written first, what the layer changed and what it did not); no new topics.
- Day 1: opening and definition slides tightened; `cost-of-disagreement` folded into the notes of `three-figures`.
- Course outcome LO2 and the session outcomes of day 1 sessions 2 and 4, day 2 session 4 and day 3 sessions 2 and 4 name the new content.
- Capstone: the next Academy course is DS-308 Data Storytelling and Decision Briefings. Notes that pointed to a course outside the track now say the topic is beyond this course.
- Review fixes: in 35 practice items the right answer was the longest option (44 of 62 single-answer items before, 9 after); the key was shortened or a wrong option was given more detail. Every key is unchanged.
- Review fixes: lab 4.4 had no heading for its step 2, so the notebook showed 17 of the 25 minutes; the step "Decide for each type (8')" now has its heading, as in the manifest.
- Review fixes: the notes of `n-plus-one` say that the tile-by-tile time depends on the machine (24.6 s on the author's laptop, over three minutes on a slower Windows laptop in the review's full-mode run).
