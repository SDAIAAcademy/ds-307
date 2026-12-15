# Changes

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
