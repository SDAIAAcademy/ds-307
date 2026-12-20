---
course: "Metrics, Semantic Models and Dashboards"
code: "DS-307"
version: "2027.3.1"
scope: "course"
language: "en"
view: "trainee"
source: "https://sdaiaacademy.github.io/ds-307/"
---

# Metrics, Semantic Models and Dashboards

Define each number once, model it, show it to the person who decides, and test the agent that answers questions about it

Participants take over performance reporting for a fictional city bus operator (the case organisation) whose three reports give three different on-time figures. On a synthetic warehouse of trips, boardings and routes they write governed metric definitions, build a semantic model that defines each metric once, design a dashboard for one decision within a load-time budget, trace an anomaly to its source, and test a conversational analytics agent on certified questions with and without the semantic layer. Semantic layers that span many business areas are beyond this course.

- **Audience:** Practitioners. Data scientists and analysts who have completed the level 200 set or can show equivalent work: an analysis they framed, carried out and explained to a stakeholder.
- **Prerequisites:** FN-104 SQL and Data Wrangling; DS-203 Exploratory Analysis and Visualisation; Writes SQL with joins, grouping and window functions; Has built a chart-based report for others
- **Case study:** A public city bus operator: A fictional city bus operator with twelve routes from three depots, whose operations, planning and board reports give three different on-time figures for the same month. A synthetic warehouse (January to October 2026, fixed seed) holds about 85,000 trips, 329,000 timepoint arrivals, 849,000 card taps, 2,400 complaints and 121,000 fare sales, with planted problems for every session.

## Outcomes

- LO1 (Awareness): Explain why reports built on one warehouse disagree on the same measure, given three operator reports with different on-time figures
- LO2 (Applied): Draft metric definitions stating formula, grain, filters and deductions, time logic, owner and limits, agreed with the team that owns each measure, given twelve business questions and the data dictionary
- LO3 (Applied): Implement a star-schema semantic model with a slowly changing route dimension and each metric defined once, given the synthetic transit warehouse
- LO4 (Applied): Analyse a metric anomaly by drill-down and segmentation to find its source, given a seeded drop in weekly ridership
- LO5 (Performance): Design a dashboard for a named audience and decision within a load-time budget, given the operations director's brief and a three-second budget
- LO6 (Performance): Evaluate a conversational analytics agent against governed metrics and decide which question types it may answer unreviewed, given 40 certified questions and a stated tolerance for wrong figures

## Day 1: Define the numbers

Three reports, one warehouse: definitions someone else can compute

#### [day1#title] Define the numbers

*SDAIA Academy · Metrics, Semantic Models and Dashboards*

Day 1: Three reports, one warehouse: definitions someone else can compute

Data Science Track · 4 teaching days + capstone day · 4 sessions · 4 labs · DS-307

#### [day1#agenda] Define the numbers

*Today*

- **Session 1 · Why three reports disagree**: What makes three reports on one warehouse give three numbers
- **Session 2 · Anatomy of a metric definition**: The eight parts of a definition someone else can compute, and gross and net amounts as two metrics
- **Session 3 · Ratios, distinct counts and time logic**: Ratios, distinct counts and the calendar inside a metric
- **Session 4 · Metric trees**: From one goal metric to the drivers a team can move, with each KPI agreed with the team that runs the service

#### [day1#course-map] The course at a glance

*Metrics, Semantic Models and Dashboards*

#### [day1#four-days-one-operator] Four days, from a disputed number to one you can defend

*The course at a glance*

- **Day 1 · Define.** Write a number down so others get the same one.
- **Day 2 · Model.** Compute it in one place, for every report.
- **Day 3 · Show.** A dashboard for one decision; a sudden drop traced.
- **Day 4 · Test.** An agent: an AI program that answers by querying the data.

> **Day 5 · Capstone.** The same four pieces for fares, defended in a ten-minute review.

#### [day1#how-we-work] Every number you show this week can be traced to its definition and its rows

*How this course works*

- **Reproduce first.** Compute a number from its written rule before you argue.
- **Define once.** One name, one formula, one owner.
- **Test it.** Against hand values and source totals.

> **AI policy.** Off in each day's first lab and the supervised check. Elsewhere a tutor: it explains errors and writes no definitions.

#### [day1#bus-operator] A public city bus operator: twelve routes, three depots, three on-time figures

*One case study all week*

The case organisation (مشغّل عام للنقل بالحافلات), fictional, with synthetic data for January to October 2026. You are its new performance analyst.

- **Operations director.** Decides each Sunday where reserve buses go
- **Three report owners.** Control centre, network planning, strategy and finance (the board pack)
- **Platform and governance.** Data platform lead, data governance officer

#### [day1#setup-check] Run the setup check before the first lab

*Lab environment*

1. **Google Colab**: open a lab from the course page
2. On a laptop: install **uv**, then the commands
3. Run `00_setup_check.ipynb` first

```bash
# file: terminal (local option)
git clone https://github.com/SDAIAAcademy/ds-307
cd ds-307/labs
uv sync
uv run jupyter lab
```

### Session 1: Why three reports disagree

#### [day1#s1] Why three reports disagree

*Session 1*

- Name the four places two definitions of one measure can differ
- Reproduce a published figure from its written rule
- Explain a gap between two figures one rule at a time

Course map: Day 1 of 4, session 1 of 4

#### [day1#course-assumes] What this course assumes you know

*Refresher*

- A data warehouse gathers an organisation's data in one database, for analysis.
- The grain of a table is what one row stands for; its key is the column, or columns, that identify that row.
- An aggregate turns many rows into one value: a count, a sum, a mean.

More depth: FN-104.

#### [day1#the-warehouse] Five tables of events, and six that describe them

*What you work on*

| Table | Rows | One row is |
| --- | --- | --- |
| `fct_trip` | 85,010 | a scheduled trip |
| `fct_timepoint` | 329,188 | a trip at one of four timepoints (timed stops) |
| `fct_boarding` | 848,501 | a card tap at a validator (the card reader) |
| `fct_complaint` | 2,400 | a complaint |
| `fct_fare_sale` | 121,133 | a pass sold (capstone) |

- **The other six.** Dates, routes, vehicles, depots, fare types, products.
- **DuckDB in the notebook.** `W.db()` opens the warehouse, read only.

#### [day1#three-figures] One warehouse, one month, three on-time figures

*The problem you inherit*

- **80.7%** Operations report, September
- **66.0%** Planning service review, September
- **58.4%** Board pack, September meeting

No arithmetic error: each figure is right for its own rule.

#### [day1#rules-as-written] The three owners wrote three different rules under one name

*Read the rules, not the totals*

| Report | Counts | On time means | Cancelled trips | Period |
| --- | --- | --- | --- | --- |
| Operations | trips | left the first stop 1 min early to 5 late | left out | September |
| Planning | timepoint arrivals | 1 min early to 5 late, at every timepoint | no arrivals to count | September |
| Board | trips | reached the terminus (last stop) at most 5 min late | count as late | Rabi al-Thani 1448 |

#### [day1#four-places] Two definitions of one measure differ in four places

*Where definitions differ*

- **Grain.** What is counted: trips, timepoint arrivals, cards.
- **Rule.** Where it is measured, and the tolerance: how far off still passes.
- **Filter.** What enters: cancelled trips, partial trips, holidays.
- **Period.** Gregorian or Hijri month; a week from Sunday or Monday.

> A gap that comes from one of these is a definitional difference. Look for it before a bug.

#### [day1#reconciliation-walk] Change one rule at a time and the gap explains itself

*From operations to the board*

| Item | Value |
| --- | --- |
| Operations rules | 80.7% |
| Measured at the terminus | 50.4% |
| Early arrivals allowed | 59.7% |
| Cancelled trips count as late | 58.0% |
| Hijri month, not September | 58.4% |

This is a reconciliation walk: every step accounted for, until one figure becomes the other.

#### [day1#grain-changes-question] Counting timepoints, not trips, asks a different question

*Operations and planning*

- **Per trip, at the first stop.** "Did the bus leave when the timetable said?"
- **Per timepoint arrival.** "Was the bus on time along the way?" Delays build up, so later timepoints pull the figure down.

> Neither is wrong: the fault is the shared name.

#### [day1#diagnosis-table] The diagnosis names a definitional cause for each difference

*What you hand over*

| Difference | Causes, in walk order |
| --- | --- |
| Operations 80.7% vs planning 66.0% | grain (trips vs timepoint arrivals) |
| Operations 80.7% vs board 58.4% | point measured, tolerance, cancelled trips, period |

#### [day1#checkpoint-1] Why is the planning figure lower?

*Checkpoint*

**Question:** Operations reports 80.7% and planning 66.0% for the same September and warehouse, with the same tolerance. What explains most of the gap?

- A. Planning reads a stale copy of the data
- B. Planning counts every timepoint arrival, where delays have built up
- C. Planning counts cancelled trips as late
- D. Planning reports a Hijri month

#### [day1#lab-1-1] Three on-time figures

Lab 1.1 · 25 min

Compute the operations, planning and board on-time figures for September from their written rules, walk from one to the next one rule at a time, and write the diagnosis.

[Open in Colab](https://colab.research.google.com/github/SDAIAAcademy/ds-307/blob/main/labs/D1_1_three_on_time.ipynb)

- [ ] Compute the operations figure from its rule (6 min)
- [ ] Compute the planning and board figures (7 min)
- [ ] Walk from one figure to the next, one rule at a time (8 min)
- [ ] Write the diagnosis: one cause per difference (4 min)
- [ ] ✱ Stretch: Which figure answers the question the operations director asks every Sunday?

### Session 2: Anatomy of a metric definition

#### [day1#s2] Anatomy of a metric definition

*Session 2*

- Write a definition with formula, grain, filters, time logic, owner and limits
- Tell taps, cards and journeys apart
- Reconcile a definition to the source totals
- Tell a gross amount from a net one by the deductions its definition names

Course map: Day 1 of 4, session 2 of 4

#### [day1#taps-cards-journeys] What can a ridership figure count?

*One word, many meanings*

1. **Tap** one card at one validator, every boarding
2. **Journey** one card's taps, each within 60 minutes of the last
3. **Card-day** one card that travelled on a day
4. **Card** one card seen in the period

#### [day1#ridership-four-numbers] "Ridership last week" is four different numbers

*The week of 13 to 19 September 2026*

| Item | Value |
| --- | --- |
| Card taps | 19,826 |
| Linked journeys | 16,231 |
| Card-days | 13,992 |
| Different cards | 9,864 |

None of the four counts people.

#### [day1#eight-parts] A definition someone else can compute has eight parts

*Anatomy of a definition*

1. **Name** and the **question** it answers
2. **Formula**: one aggregate, or a ratio of two
3. **Grain**: what one counted row is
4. **Filters**: what is in and out

5. Time logic: which date, which calendar, which week
6. **Unit** of the result
7. **Owner**: the role that answers for it
8. **Limits**: what it must not be used for

> **The test.** A colleague computes your number without asking you. A measure defined this way is a metric.

#### [day1#one-definition] Journeys, written so that anyone can compute it

*One definition, complete*

```yaml
# file: labs/data/catalogue/metric_catalogue.yaml
- name: journeys
  question: How many journeys did riders make, counting a transfer as part of one journey?
  formula: SUM(journey_start)
  table: boarding_linked
  grain: one card tap, journey_start = 1 when the card made no tap in the 60 minutes before
  filters: none
  time_logic: service_date of the tap; the 60-minute look-back crosses midnight
  unit: journeys
  owner: Network planning manager, network planning
  limits: a return trip within 60 minutes counts as a transfer
```

The metric catalogue holds every agreed definition. Its metrics are governed: agreed, owned, the same in every report.

#### [day1#owner-and-change] An owner decides what the metric means; a change gets a new version

*Owners and change control*

- The **owner** answers questions about the definition and approves changes
- A change that moves the number is announced and dated
- A second meaning is a **second metric** with its own name
- The board's measure stays, as `terminal_on_time_rate`

#### [day1#reconcile-to-source] A definition reconciles when its formula, run as written, gives the source total

*Proof, not belief*

```python
# file: Lab 1.2 · reconcile
for d in defs:
    got = W.measure(con, d, *WEEK)
    W.check(got == counts[d["name"]], d["name"])
```

- Run the formula as written
- Compare with a direct count of the source
- Sum test: **taps by route plus taps without a route equal all taps**

#### [day1#dictionary-classification] What may a metric do with a card number?

*The data dictionary*

- `card_id` follows one person's travel: personal data, marked **Restricted**
- Count distinct cards; never list them
- The Personal Data Protection Law limits personal data to what the purpose needs

- **Four levels.** The Data Classification Policy of the National Data Management Office (NDMO): Top Secret, Secret, Restricted, Public.

#### [day1#fare-two-figures] September single-trip fares: SAR 181,563 in one report, SAR 131,094 in another

*Money has the same problem*

| Item | Value |
| --- | --- |
| Every tap at the adult fare | 181,563 |
| After concession (reduced) fares | 145,322 |
| After free transfers | 131,094 |

The same 60,521 single-trip taps, in SAR.

#### [day1#gross-net-deductions] Gross is before deductions, net is after: the definition lists each deduction

*Two names for two amounts*

- **gross_fare_value.** "What would these taps pay at full fare?"
- **net_fare_revenue.** "What did riders pay?" Concessions and free transfers are taken off.

> "Revenue" that does not say gross or net is two numbers.

#### [day1#checkpoint-2] Which definition can a colleague compute without asking?

*Checkpoint*

**Question:** Four drafts of "weekly riders". Which one gives a colleague your number for any week?

- A. Distinct cards in fct_boarding per week
- B. COUNT(DISTINCT card_id)
- C. Riders who used the network last week, owned by planning
- D. COUNT(DISTINCT card_id) on fct_boarding, by service_date, weeks Sunday to Saturday

#### [day1#check-net-gross] Why do the two fare figures differ?

*Checkpoint*

**Question:** October had 62,628 single-trip taps. Finance reports SAR 135,447 of fare revenue; the concessions office reports SAR 187,884 for the same taps. The adult fare is SAR 3. What explains the gap?

- A. Finance left out the revenue from pass sales
- B. The concessions office counted transfers twice
- C. The concessions office values every tap at the adult fare: it is gross
- D. The two offices used different months

#### [day1#lab-1-2] Four ridership definitions

Lab 1.2 · 25 min

Count four ridership numbers for one week, write each as a governed definition, run the peer checklist and reconcile every definition to the source totals.

[Open in Colab](https://colab.research.google.com/github/SDAIAAcademy/ds-307/blob/main/labs/D1_2_ridership_metrics.ipynb)

- [ ] Count four ridership numbers for one week (6 min)
- [ ] Write the four definitions in the catalogue template (8 min)
- [ ] Run the peer checklist (5 min)
- [ ] Reconcile each definition to the source totals (6 min)
- [ ] ✱ Stretch: Add the Arabic name and a limits line to each definition

### Session 3: Ratios, distinct counts and time logic

#### [day1#s3] Ratios, distinct counts and time logic

*Session 3*

- Compute a ratio of sums and say why it differs from a mean of ratios
- Explain why distinct counts do not add across periods
- Test a metric against hand-computed values

Course map: Day 1 of 4, session 3 of 4

#### [day1#ratio-of-sums] Three routes, three rates. What is the network's rate?

*A small network*

| Route | Departed | On time | Rate |
| --- | --- | --- | --- |
| A | 100 | 90 | 90% |
| B | 10 | 5 | 50% |
| C | 40 | 30 | 75% |
| Network | 150 | 125 | 83.3% |

- **83.3%: add first, then divide.** A ratio of sums counts each trip once.
- **71.7%: the mean of the three rates.** It gives route B's 10 trips the weight of route A's 100.

#### [day1#when-mean-of-ratios] Is the mean of the route rates ever the right answer?

*The other calculation*

- Network performance: **ratio of sums**, each trip counted once
- The typical route: **mean of route rates**, each route counted once
- Both are right: **two metrics**, two names
- Averaging a column of percentages silently chooses the second

#### [day1#distinct-not-additive] How many different cards travelled in these four weeks?

*Distinct counts*

| Week starting | Distinct cards |
| --- | --- |
| 2026-09-06 | 9,909 |
| 2026-09-13 | 9,864 |
| 2026-09-20 | 9,257 |
| 2026-09-27 | 9,734 |

- **38,764** the four weeks added
- **22,962** distinct over the four weeks

A distinct count is not additive: its parts do not sum to the whole. Count again.

#### [day1#snapshots-and-flows] Can you add up the days to get the month?

*Events and states*

- **Flow.** Taps, trips, complaints: events in a period. A month is the sum of its days.
- **Snapshot.** Active passes, open complaints: a state on a date. A month is one day or a mean, never a sum.

> The time logic of a snapshot names the day it is taken.

#### [day1#time-logic] Which date, which week, which calendar

*Time logic*

| Choice | At the bus operator | What goes wrong otherwise |
| --- | --- | --- |
| The date that places a row | the service date: the day of the timetable | a trip after midnight lands on the next day |
| The week | Sunday to Saturday | a Monday start splits the working week |
| The month | Gregorian unless a Hijri month is named | Ramadan and the Eids move eleven days a year |
| Like with like | holidays with holidays | a holiday looks like a fall in demand |

#### [day1#test-a-metric] Test a metric on an example you computed by hand, then on the source

*Testing a metric*

1. **1 · By hand** three small routes, on paper
2. **2 · Same rows** as a table
3. **3 · Equal** function and hand value agree
4. **4 · Network** September, against a reference

> A test that would also pass with the wrong formula proves nothing.

#### [day1#checkpoint-3] How many cards travelled in September?

*Checkpoint*

**Question:** A dashboard shows distinct cards per week. A manager wants the September total. What do you give?

- A. A new distinct count over all of September's service dates
- B. The sum of the weekly figures
- C. The average of the weekly figures
- D. The largest weekly figure

#### [day1#lab-1-3] Two ratio metrics, tested

Lab 1.3 · 25 min

Implement the on-time rate and the cancellation rate as functions and test them against hand-computed values and the network totals; see why weekly distinct cards do not add to a month.

[Open in Colab](https://colab.research.google.com/github/SDAIAAcademy/ds-307/blob/main/labs/D1_3_ratio_metrics.ipynb)

- [ ] Hand-compute the on-time rate of a small example (5 min)
- [ ] Implement the two ratio metrics (8 min)
- [ ] Test them against the hand values and the network (6 min)
- [ ] Show that weekly distinct cards do not add to a month (6 min)
- [ ] ✱ Stretch: The same two metrics by Hijri month

### Session 4: Metric trees

#### [day1#s4] Metric trees

*Session 4*

- Decompose a goal metric into drivers that multiply back to it
- Add a guardrail that a driver could harm
- Assign an owner to each node
- Agree a KPI definition with the team that runs the service before it is published

Course map: Day 1 of 4, session 4 of 4

#### [day1#tree-shape] A metric tree links one goal to its drivers, the numbers that teams can move

*One goal, taken apart*

1. **Goal** weekly card taps
2. **Timetable** scheduled trips
3. **Delivery** 1 − cancellation rate
4. **Demand** taps per departed trip

> A guardrail stands beside the tree and watches for harm: here, complaints per 10,000 taps.

#### [day1#tree-kinds] Multiply to find which driver moved; add to find where

*Two kinds of tree*

- **Multiplicative.** Taps = trips × (1 − cancelled) × taps per trip.
- **Additive.** Taps = North + Central + East, the three depots.

#### [day1#tree-two-weeks] Taps fell 8.5% in a week. Which driver moved?

*The tree on two weeks*

| Part of the tree | Week of 13 Sep | Week of 20 Sep | Change |
| --- | --- | --- | --- |
| Taps (goal) | 19,826 | 18,146 | -8.5% |
| Scheduled trips | 1,950 | 1,794 | -8.0% |
| 1 − cancellation rate | 97.0% | 97.7% | +0.8% |
| Taps per departed trip | 10.48 | 10.35 | -1.3% |

The timetable explains almost all of it: National Day ran a holiday timetable.

#### [day1#guardrail-and-owners] Every part has an owner, and the guardrail has a direction

*Owners on the tree*

| Part | Owner |
| --- | --- |
| Taps | Data platform lead |
| Scheduled trips, taps per departed trip | Network planning manager |
| Cancellation rate | Control centre manager |
| Complaints per 10,000 taps (guardrail, worry if up) | Strategy and finance analyst |

#### [day1#tree-pitfalls] A tree misleads when its drivers overlap or do not reconcile

*What goes wrong*

- Two drivers that count the same thing double its effect
- A driver at another grain or period breaks the product
- A driver nobody owns is a number nobody acts on
- Without a guardrail, a tree rewards crowding

#### [day1#agree-with-domain] Agree a number with the team that runs the service, then publish it

*Before you publish*

A key performance indicator (KPI) is a metric by which a team's work is judged.

1. **1 · Draft** the analyst writes the eight parts
2. **2 · Domain review** the control centre tests it against how buses run
3. **3 · Agree** the owner signs, or it becomes two metrics
4. **4 · Register** who agreed, when, next review

> A KPI published alone becomes a fourth on-time figure.

#### [day1#nbia-kpis] The NDMO standards ask for analytics KPIs, measured and registered

*The national standard*

- The Business Intelligence and Analytics domain: **5 controls**, **10 specifications**
- Prioritised use cases, validated outcomes, KPIs and a register
- Our catalogue is that register

- **For this course.** Each dashboard is a use case: validate it and register its metrics.

#### [day1#checkpoint-4] Which driver belongs in the tree?

*Checkpoint*

**Question:** Taps = scheduled trips × (1 − cancellation rate) × taps per departed trip. A colleague proposes "on-time rate" as a fourth driver. What do you say?

- A. Add it: punctuality drives demand
- B. Replace the cancellation rate with it
- C. Keep it beside the tree, as a guardrail or its own goal
- D. Leave it out of the review

#### [day1#check-kpi-agreed] The control centre objects to your draft. What now?

*Checkpoint*

**Question:** Your draft KPI: on time is 1 minute early to 5 late. The control centre says buses on two routes (18% of trips) wait for the train by plan. The dashboard goes live on Sunday. What do you do?

- A. Publish the draft and revise it after complaints
- B. Agree the rule with the owner, record it, then publish
- C. Drop the two routes quietly and publish
- D. Publish both rules under one name

#### [day1#lab-1-4] A network metric tree

Lab 1.4 · 25 min

Build a tree from weekly boardings to three drivers and a guardrail, reconcile it for two weeks and say which driver moved.

[Open in Colab](https://colab.research.google.com/github/SDAIAAcademy/ds-307/blob/main/labs/D1_4_metric_tree.ipynb)

- [ ] Choose the goal and its decomposition (5 min)
- [ ] Compute the three drivers for two weeks (8 min)
- [ ] Reconcile the tree to the goal (6 min)
- [ ] Add the guardrail and the owners (6 min)
- [ ] ✱ Stretch: Attribute the week-on-week change to each driver with log changes

#### [day1#wrap-up] Three things to keep

*Day 1 · wrap-up*

- **Diagnose before you debug.** Grain, rule, filter or period first.
- **One name, one meaning.** Eight parts, agreed with the owner; gross is not net.
- **Ratios and distinct counts.** Add first, then divide; never add distinct counts.

#### [day1#next] Day 2: Model once

*Next*

Tomorrow each definition is computed in one place, for every report.

## Day 2: Model once

One semantic model in which each metric is defined once

#### [day2#title] Model once

*SDAIA Academy · Metrics, Semantic Models and Dashboards*

Day 2: One semantic model in which each metric is defined once

Data Science Track · 4 teaching days + capstone day · 4 sessions · 4 labs · DS-307

#### [day2#agenda] Model once

*Today*

- **Session 1 · Star schemas for analysis**: Facts at a stated grain, dimensions that describe them
- **Session 2 · Changing dimensions and calendars**: Type 2 history for a re-routed line, and two calendars in one date table
- **Session 3 · Fan-out and join paths**: Fan and chasm traps, and the test that catches them
- **Session 4 · Metrics in an open specification**: A semantic model as an open document: datasets, relationships, metrics, and shares defined with their whole

#### [day2#review-day1] Which part of the definition is missing?

*Review of Day 1*

**Question:** "journeys: SUM(journey_start) on boarding_linked; one card tap; filters none; unit journeys; owner network planning manager, network planning; limits: a quick return counts as a transfer." Which of the eight parts is missing?

- A. The grain
- B. The owner
- C. The time logic
- D. The limits

### Session 1: Star schemas for analysis

#### [day2#s1] Star schemas for analysis

*Session 1*

- State the grain of each fact table
- Prove a key by counting
- Draw the star of a subject area

Course map: Day 2 of 4, session 1 of 4

#### [day2#why-a-model] A definition says what a number means; a model computes it the same way everywhere

*From catalogue to model*

1. **Catalogue** meaning, owner, limits (Day 1)
2. **Star schema** tables of events, joined to tables that describe them
3. **Semantic model** a file where each metric and each join is written once
4. **Every consumer** dashboard, notebook, agent

#### [day2#facts-and-dimensions] Facts record events at a grain; dimensions describe them

*Two kinds of table*

- **Facts.** Trips, timepoint arrivals, taps, complaints. Many rows, numbers to aggregate, and the key of each dimension.
- **Dimensions.** Routes, dates, vehicles, depots. Few rows, descriptive columns to group and filter by, one key each.

> **Ask of every column:** do I add it up, or do I slice by it? The answer places it in a fact or in a dimension.

#### [day2#star-of-the-network] Four facts use the same dates, routes and vehicles

*The star*

Figure: Facts are rectangles, dimensions rounded. Every line is many-to-one: many trips, one route.

Taps and timepoints also point to trips: one trip, many taps.

#### [day2#grain-recap] A grain is a sentence; a key test proves it

*Proving a grain*

```sql
-- file: Lab 2.1 · key_test
SELECT count(*)                         AS rows,
       count(DISTINCT (trip_id, tp_seq)) AS keys,
       count(*) FILTER (WHERE trip_id IS NULL
                         OR tp_seq IS NULL) AS empty
FROM fct_timepoint;
```

- The sentence: one departed trip at one timepoint
- The proof: 329,188 rows, 329,188 keys, none empty

> **Recap.** A join repeats a row once for every row it matches on the other side. One match keeps the count; several matches multiply it.

#### [day2#natural-key-fails] dim_route has 13 rows for 12 routes

*A surprise in the route table*

| route_key | route_id | route_name_en | length_km | valid_from | valid_to |
| --- | --- | --- | --- | --- | --- |
| 7 | R07 | District D-03 Feeder | 11.4 | 2026-01-01 | 2026-05-31 |
| 8 | R07 | District D-03 Hospital Feeder | 15.8 | 2026-06-01 | (open) |

- `route_id` is the natural key, the name riders use; `route_key` is a surrogate key: a number the warehouse gives each version
- A join on `route_id` returns **91,418 rows for 85,010 trips**: every R07 trip twice

#### [day2#conformed-dimensions] One date table and one route table serve every fact

*Shared tables*

- Trips and taps grouped by the same `dim_date.week_start` mean the same week
- A second date table with Monday weeks would bring back yesterday's disagreement
- A conformed dimension has the **same keys, attributes and meaning** for every fact

#### [day2#checkpoint-1] What is the grain of the timepoint table?

*Checkpoint*

**Question:** `fct_timepoint` has 329,188 rows, 82,000 distinct `trip_id` values and `tp_seq` from 1 to 4. What does one row mean?

- A. One trip
- B. One timepoint of a route
- C. One scheduled minute of a trip
- D. One departed trip at one timepoint

#### [day2#lab-2-1] Facts, dimensions and their grain

Lab 2.1 · 25 min

Name the grain of each warehouse table, prove it with key tests, draw the star and find the dimension whose natural key is not unique.

[Open in Colab](https://colab.research.google.com/github/SDAIAAcademy/ds-307/blob/main/labs/D2_1_star_schema.ipynb)

- [ ] Name the grain of each table (5 min)
- [ ] Prove the grains with key tests (8 min)
- [ ] Draw the star: facts, dimensions, keys (6 min)
- [ ] Find the dimension whose natural key fails (6 min)
- [ ] ✱ Stretch: Check that dates conform across the two facts

### Session 2: Changing dimensions and calendars

#### [day2#s2] Changing dimensions and calendars

*Session 2*

- Join a fact to the dimension version valid on its date
- Compare a route before and after a change
- Report by Hijri month and in Ramadan from one date table

Course map: Day 2 of 4, session 2 of 4

#### [day2#dimensions-change] When a route changes, decide whether history changes with it

*Rows that change*

In a slowly changing dimension, a row changes now and then: a name is corrected, a route gets longer.

- **Type 1: overwrite.** The new value replaces the old everywhere, past included. Right for corrections: a misspelt name.
- **Type 2: add a version.** A new row with its own key and validity dates. Right for real changes: a longer route, a new depot.

> **The test.** Would a January figure be wrong if it used the June value? Then it is type 2.

#### [day2#as-of-join] An as-of join matches each fact row to the version valid on its date

*Picking the version*

```sql
-- file: Lab 2.2 · trips_with_version
SELECT t.*, r.route_key, r.route_name_en, r.length_km
FROM fct_trip t
JOIN dim_route r
  ON r.route_id = t.route_id
 AND t.service_date >= r.valid_from
 AND (r.valid_to IS NULL OR t.service_date <= r.valid_to)
```

An empty `valid_to` means "still valid". Without that condition, every trip of a current version is lost.

85,010 trips in, 85,010 rows out.

#### [day2#r07-before-after] R07 got longer in June. Did riders use it more?

*Why the version matters*

| Version | Length (km) | Departed trips | Taps | Taps per trip | Taps per trip-km |
| --- | --- | --- | --- | --- | --- |
| District D-03 Feeder (Jan to May) | 11.4 | 3,068 | 22,716 | 7.4 | 0.649 |
| District D-03 Hospital Feeder (Jun to Oct) | 15.8 | 3,187 | 33,513 | 10.5 | 0.666 |

A trip-km is one departed trip over one kilometre of its route.

> **With the current 15.8 km for every date**, January to May shows 0.469 taps per km: a jump in June that never happened.

#### [day2#dual-calendar] The date dimension carries the Gregorian and the Hijri calendar

*Two calendars, one table*

| Column | Example for 23 Sep 2026 |
| --- | --- |
| `gregorian_month` | 2026-09 |
| `hijri_date` | 1448-04-12 |
| `hijri_month_name_ar` | ربيع الآخر |
| `week_start` | Sunday 20 Sep |
| `holiday_en` | National Day |

- Built once with the Umm al-Qura calendar (`hijridate`)
- Every report picks a column, never a conversion of its own
- Ramadan, the Eids and school terms are flags, not guesses

#### [day2#ramadan-per-day] How busy was Ramadan against the months around it?

*Like with like*

Card taps per service day, by Hijri month.

| Item | Value |
| --- | --- |
| Shaban 1447 | 2,855 |
| Ramadan 1447 | 2,186 |
| Shawwal 1447 (Eid al-Fitr) | 2,642 |
| Muharram 1448 | 3,029 |

Per day, because Hijri months have 29 or 30 days: a total would compare their lengths too.

#### [day2#checkpoint-2] Which change is type 2?

*Checkpoint*

**Question:** Three changes reach the route dimension this month. Which one needs a new version row?

- A. Route R03 moves from the North to the Central depot
- B. A typo in the Arabic name of R06 is corrected
- C. The map colour of R10 changes
- D. The number of trips on R11 changes

#### [day2#lab-2-2] A re-routed line and two calendars

Lab 2.2 · 25 min

Query the re-routed R07 through the type 2 route dimension and report ridership by Hijri month and in Ramadan from the dual-calendar date table.

[Open in Colab](https://colab.research.google.com/github/SDAIAAcademy/ds-307/blob/main/labs/D2_2_route_history.ipynb)

- [ ] Read the two versions of R07 (4 min)
- [ ] Join trips to the version valid on the service date (8 min)
- [ ] Compare boardings per kilometre before and after (6 min)
- [ ] Report ridership by Hijri month and in Ramadan (7 min)
- [ ] ✱ Stretch: Eid days against ordinary Fridays

### Session 3: Fan-out and join paths

#### [day2#s3] Fan-out and join paths

*Session 3*

- Recognise a join that repeats rows
- Write a reconciliation test against a source total
- Aggregate each fact before joining

Course map: Day 2 of 4, session 3 of 4

#### [day2#report-four-times] The finance team's route report counts 334,786 taps in a month of 84,063

*A report that adds up wrong*

```sql
-- file: the route report, as written
SELECT t.route_id, count(b.tap_id) AS taps,
       avg(CASE WHEN p.delay_min BETWEEN -1 AND 5 THEN 1.0 ELSE 0.0 END)
FROM fct_trip t
JOIN fct_boarding  b ON b.trip_id = t.trip_id
JOIN fct_timepoint p ON p.trip_id = t.trip_id
WHERE t.service_date BETWEEN ... AND p.delay_min IS NOT NULL
GROUP BY t.route_id
```

#### [day2#fan-trap] Two "many" sides that meet at one row multiply each other

*Count the rows after each join*

1. **8,268 trips** September
2. **84,063 rows** taps joined: each trip once per tap
3. **334,786 rows** timepoints joined: each tap once per timepoint

3.98 times, not 4: a partial trip reached only two timepoints.

> A fan-out is a join that repeats the rows you are counting.

#### [day2#chasm-weighting] The punctuality column is wrong too, and nothing looks odd

*The quieter error*

- **49.0%** R01 timepoint punctuality in the report
- **51.1%** R01 timepoint punctuality, computed alone

Each arrival now counts once per tap of its trip, so busy, late trips weigh more.

A chasm trap: two facts, here taps and timepoints, meet only through a table on the "one" side of both, here trips.

#### [day2#reconciliation-test] A reconciliation test compares the report with the source counted another way

*A test for the report*

```python
# file: Lab 2.3 · reconciles
def reconciles(df) -> bool:
    source = W.scalar(con, """SELECT count(*) FROM fct_boarding
                              WHERE service_date BETWEEN ... AND trip_id IS NOT NULL""")
    return int(df.taps.sum()) == int(source)
```

- Write it first and watch it **fail on the faulty report**
- Then fix the query, and watch it pass

#### [day2#aggregate-then-join] Aggregate each fact to the shared grain, then join

*The repair*

```sql
-- file: Lab 2.3 · fixed_report
WITH taps  AS (SELECT t.route_id, count(*) AS taps
               FROM fct_boarding b JOIN fct_trip t USING (trip_id) ... GROUP BY 1),
     punct AS (SELECT t.route_id, avg(...) AS timepoint_on_time
               FROM fct_timepoint p JOIN fct_trip t USING (trip_id) ... GROUP BY 1)
SELECT route_id, taps, timepoint_on_time
FROM taps JOIN punct USING (route_id)
```

Each fact joins only "up" to trips, which is many-to-one; the two results meet at one row per route.

#### [day2#join-paths-rule] A semantic model joins only towards the "one" side

*The rule a model enforces*

- Every relationship is declared **from** the many side **to** the one side
- A metric is aggregated in its own table, joining only along those arrows
- Two metrics of two facts are aggregated apart, then joined on the dimensions asked for
- A grouping that needs a "many" side is **refused**, not computed

- request: boardings by timepoints.tp_seq
- refused: no many-to-one path from boardings to timepoints: grouping would repeat rows

#### [day2#checkpoint-3] Where does the report go wrong?

*Checkpoint*

**Question:** A report joins complaints and taps to routes in one query and counts both per route. Complaints come out about 7,000 times too high. What happened?

- A. The complaints table has duplicate rows
- B. Each complaint was repeated once per tap of its route: two facts met through one dimension
- C. The date filter was left out
- D. The join should have been a left join

#### [day2#lab-2-3] The double-counting join

Lab 2.3 · 25 min

Find the join that inflates boardings in a route report, write a reconciliation test that fails on it, and fix the query by aggregating before joining.

[Open in Colab](https://colab.research.google.com/github/SDAIAAcademy/ds-307/blob/main/labs/D2_3_fan_out.ipynb)

- [ ] Run the route report as written (5 min)
- [ ] Find the join that repeats rows (6 min)
- [ ] Write a reconciliation test that fails on it (6 min)
- [ ] Fix the query by aggregating before joining (8 min)
- [ ] ✱ Stretch: Ask the semantic layer for the same report and read its refusal

### Session 4: Metrics in an open specification

#### [day2#s4] Metrics in an open specification

*Session 4*

- Write datasets, fields, relationships and metrics in an Apache Ossie document
- Tell a dataset-scoped from a model-scoped metric
- Validate a model and run test queries against it
- Tell a share from a count and define a share with its whole

Course map: Day 2 of 4, session 4 of 4

#### [day2#define-once] Write each metric once; every tool asks for it by name

*Who writes the SQL*

- **Each tool for itself.** Each dashboard, notebook and agent writes its own SQL for "on-time rate". Three teams, three queries, three numbers.
- **One layer for all.** A semantic layer is the software that reads the model and writes the SQL. A tool asks it for `on_time_rate` by route type.

Tools: MetricFlow, Cube Core, Apache Ossie files

#### [day2#ossie-is] Apache Ossie is a vendor-neutral file format for semantic models

*An open specification*

- Formerly **Open Semantic Interchange** (OSI); renamed on entering the Apache Incubator in 2026
- One YAML or JSON document per model: datasets, fields, relationships, metrics
- A JSON Schema, a file that states the allowed structure, checks the document; converters move it between tools
- This course uses version **0.3.0.dev0**, still in development

#### [day2#ossie-document] Datasets with fields, relationships from many to one, metrics

*What the file holds*

```yaml
# file: labs/data/semantic/bus_network.yaml (excerpt)
datasets:
  - name: trips
    source: SELECT t.*, r.route_key FROM fct_trip t LEFT JOIN dim_route r ON ...
    primary_key: [trip_id]
    fields:
      - {name: status, expression: {sql: status}, dimension: {}}
    metrics:
      - name: departed_trips
        expression: {sql: "SUM(CASE WHEN status <> 'cancelled' THEN 1 ELSE 0 END)"}
relationships:
  - {name: trips_to_routes, from: trips, to: routes, from_columns: [route_key], to_columns: [route_key]}
```

#### [day2#two-scopes] Dataset metrics aggregate one dataset; model metrics combine them

*Two places for a metric*

- **Dataset-scoped.** `boardings.unique_cards`: `COUNT(DISTINCT card_id)`, bare field names of its own dataset.
- **Model-scoped.** `on_time_rate`: `AGG(trips.on_time_departures) / AGG(trips.departed_trips)`, each part aggregated first.

> **AGG() is the ratio of sums.** The division happens after both parts are aggregated, so the layer cannot average ratios by mistake.

#### [day2#share-and-count] What title would you give this panel?

*Complaints in May and June*

A share is a part divided by its whole: here, complaints about late running out of all complaints.

|  | May | June |
| --- | --- | --- |
| Late running, share of all complaints | 32.4% | 40.1% |
| Late running, complaints | 89 | 91 |
| All complaints | 275 | 227 |
| Late running, per 10,000 taps | 10.95 | 9.90 |

The share rose because the rest fell: the count barely moved, and the rate per rider went down.

#### [day2#share-needs-its-whole] Count, share or rate: each answers its own question

*Three figures, three questions*

- **Count.** "How many?" The work that reaches the complaints team.
- **Share.** "Which part of the whole?" It moves when any other part moves.
- **Rate.** "How often per rider?" It divides by the exposure, here taps.

> **Define the whole, and show the count beside the share.** In the model a share is a model metric: AGG(part) / AGG(whole).

#### [day2#compiled-sql] One request, compiled to the SQL of Session 3

*What the layer generates*

- request: on_time_rate by routes.route_type, where dates.gregorian_month = '2026-09'
- datasets: one named subquery each for trips, routes, dates
- aggregate: trips joined to routes and dates (many-to-one), summed by route type
- divide: on_time_departures / departed_trips: express 89.3%, feeder 82.8%, trunk 67.0%

#### [day2#labels-and-roles] Access rules ride in an extension that other tools may ignore

*What the file format does not carry*

```yaml
# file: the model's extension
nonportable_extensions:
  - vendor_name: BUS_OPERATOR
    data:
      roles:
        network_analyst: {clearance: Public}
        east_depot_manager:
          clearance: Public
          row_filter: "routes.depot = 'East'"
```

- Fields carry a classification: `card_id` and `complaint_text` are Restricted
- A role may count a Restricted field, never group, filter or show it
- Ossie defines no access rules: **every consumer must enforce them again**

#### [day2#test-queries] 25 test queries, each with a reference computed without the model

*Proving the model*

- Each test is a request (metrics, dimensions, filters) and its expected rows
- The expected rows come from **independent SQL**: a model checked against itself always agrees
- They cover ratios, distinct counts, Hijri months, the R07 versions, holidays and an October week

#### [day2#checkpoint-4] Where does the cancellation rate go?

*Checkpoint*

**Question:** You add `cancellation_rate` to the model. The trips dataset already has the governed counts `cancelled_trips` and `scheduled_trips`. What do you write to reuse them?

- A. A dataset metric AVG(status = 'cancelled') on trips, used by every ratio
- B. A SQL snippet in each dashboard that needs it
- C. A model metric that averages a daily cancellation rate
- D. A model metric AGG(trips.cancelled_trips) / AGG(trips.scheduled_trips)

#### [day2#check-share-count] Which title can the panel carry?

*Checkpoint*

**Question:** A panel says "Card complaints up in June". Card complaints were 41 of 275 in May (14.9%) and 38 of 227 in June (16.7%). Which title is honest?

- A. One complaint in six is now about cards: card problems are growing
- B. Card complaints rose 12% from May to June
- C. Card complaints fell from 41 to 38; their share rose as all complaints fell
- D. No title is possible because the two months had different totals

#### [day2#lab-2-4] Five metrics in the semantic layer

Lab 2.4 · 25 min

Validate the starter model against the Ossie schema, add five catalogue metrics, and run the 25 test queries against their reference values.

[Open in Colab](https://colab.research.google.com/github/SDAIAAcademy/ds-307/blob/main/labs/D2_4_semantic_layer.ipynb)

- [ ] Validate the starter model (4 min)
- [ ] Add the three boardings metrics (7 min)
- [ ] Add the two model-level ratios (6 min)
- [ ] Run the 25 test queries (8 min)
- [ ] ✱ Stretch: Run the same queries as the East depot manager

#### [day2#wrap-up] Three things to keep

*Day 2 · wrap-up*

- **Grain and history.** Prove each grain; join a fact to the dimension version valid on its date.
- **Aggregate, then join.** Count rows after each join; reconcile totals; never join two "many" sides.
- **Define once.** One open document holds datasets, joins and metrics; 25 tests prove it.

#### [day2#next] Day 3: Show and investigate

*Next*

Tomorrow the model feeds a dashboard for the operations director, built in two languages and under three seconds, and you trace a drop in October ridership to its source.

## Day 3: Show and investigate

A dashboard for one decision, and an anomaly traced to its source

#### [day3#title] Show and investigate

*SDAIA Academy · Metrics, Semantic Models and Dashboards*

Day 3: A dashboard for one decision, and an anomaly traced to its source

Data Science Track · 4 teaching days + capstone day · 4 sessions · 4 labs · DS-307

#### [day3#agenda] Show and investigate

*Today*

- **Session 1 · Dashboards start from a decision**: One audience, one decision, few panels
- **Session 2 · Comparisons and bilingual layout**: Targets, prior periods, period against cumulative values, and a layout that works in two directions
- **Session 3 · Load time is a design constraint**: Where the seconds go, and how to get them back
- **Session 4 · Investigating an anomaly**: How many alerts chance raises, then drill down, segment, and separate data from demand

#### [day3#review-day2] What does the semantic layer do with this request?

*Review of Day 2*

**Question:** A request asks for `boardings.boardings` and `trips.departed_trips` by `routes.route_id` for one week. Both facts reach routes. What SQL does the layer generate?

- A. Join taps to trips, then group by route
- B. Aggregate each fact by route on its own, then join the two results on the route
- C. Average taps per trip, then multiply by trips
- D. Refuse: two facts cannot meet

### Session 1: Dashboards start from a decision

#### [day3#s1] Dashboards start from a decision

*Session 1*

- Turn a brief into a decision, an audience and a cadence
- Give every panel a comparison
- Cut a dashboard to the panels the decision needs

Course map: Day 3 of 4, session 1 of 4

#### [day3#dashboard-is-for] A dashboard serves one audience making one decision, again and again

*What a dashboard is for*

- **Audience.** The operations director and the three depot managers; two read Arabic first.
- **Decision.** Where the six reserve buses and four field supervisors go next week.
- **Cadence.** How often the decision comes: Sunday morning, before the depots open; data to Saturday.

> "A dashboard for operations" names no decision, so every question qualifies and the page fills up.

#### [day3#brief-questions] Nine good questions. Which ones help to place a bus?

*The brief*

| Question | For this decision |
| --- | --- |
| Q1 Which routes leave late, against the 85% target? | decides |
| Q2 Where were trips cancelled? | decides |
| Q3 Which routes are crowded? | decides |
| Q4 What are riders complaining about? | decides |
| Q5 Network taps this week | context |
| Q6 Revenue by product | no |
| Q7 Top card numbers | no |
| Q8 Ridership next year | no |
| Q9 Delay by timepoint on one route | drill-through: a second page, opened from a route |

#### [day3#question-to-panel] A panel is a question, a governed metric, a split, a comparison and an owner

*From question to panel*

A wireframe is the plan of a page, made before the page. One panel of it:

```yaml
# file: Lab 3.1 · wireframe
- title: Routes leaving late
  question: Q1
  metric: on_time_rate          # from the semantic model
  dimensions: [routes.route_id]
  comparison: target            # 85%, from the brief
  also: the route's level over the four weeks before
  owner: Control centre manager, control centre
```

> **Only governed metrics.** A panel that cannot name a metric of the model needs a definition first.

#### [day3#every-panel-compares] Route R11 left on time for 76% of its trips. Do you send a bus?

*One number*

- **Target.** 76% against 85%: below the promise.
- **Prior period.** 76% against a usual 86%: a bad week.
- **Peer.** 76% against other feeders at 77% to 90%: this route.

> **Show the comparison the decision needs.** A reserve bus fixes a bad week, so Q1 shows the target and the usual level.

#### [day3#few-panels] The wish list gets 13 findings; five panels get none

*The brief checker*

- 9 panels: a decision dashboard has at most six
- Q6, Q7, Q8 do not serve the decision
- `fare_revenue` and `ridership_forecast` are not metrics of the model
- `boardings.card_id` is Restricted and cannot be shown
- Six panels have no comparison

- **The wireframe.** Late routes, cancellations by depot, riders per trip, complaints by subject, network taps; Q9 as a drill-through.

#### [day3#nbia-use-case] A dashboard is an analytics use case: plan it, validate it, register it

*The national standard*

- The NDMO Business Intelligence and Analytics domain asks for **identified, prioritised use cases**
- Their outcomes are **validated**, personal data protection included
- Here the wireframe is the use case; the checker and Lab 3.3's equality test validate it

#### [day3#checkpoint-1] Which panel do you cut?

*Checkpoint*

**Question:** Your wireframe has seven panels and the limit is six. The operations director's decision is where reserve buses go next week. Which panel goes?

- A. Revenue by fare product this month
- B. On-time departures by route against the target
- C. Taps per departed trip by route
- D. Cancellation rate by depot against last week

#### [day3#lab-3-1] A wireframe from the brief

Lab 3.1 · 25 min

Turn the operations director's brief into a wireframe specification of at most six panels, each with its question, metric, comparison and owner, and run the brief checker.

[Open in Colab](https://colab.research.google.com/github/SDAIAAcademy/ds-307/blob/main/labs/D3_1_wireframe.ipynb)

- [ ] Read the brief: audience, decision, cadence (5 min)
- [ ] Turn each question into a panel with a comparison (10 min)
- [ ] Cut to six panels and order them (5 min)
- [ ] Run the brief checker (5 min)
- [ ] ✱ Stretch: One panel for a reader who reads Arabic only

### Session 2: Comparisons and bilingual layout

#### [day3#s2] Comparisons and bilingual layout

*Session 2*

- Show a number against a target and a prior period
- Lay out the same panel in Arabic and English
- Suppress small counts before publishing
- Show period values to judge change and cumulative values to judge progress

Course map: Day 3 of 4, session 2 of 4

#### [day3#three-panels] Every panel asks the semantic layer, never the raw tables

*From wireframe to panels*

```python
# file: Lab 3.2 · panel_data
w = ["dates.week_start = DATE '2026-10-25'"]
model.query(["on_time_rate", "trips.departed_trips"],
            ["routes.route_id", "routes.route_name_en",
             "routes.route_name_ar"], w)
```

- The same definition as the catalogue and the 25 tests
- Arabic and English route names come from the model, not from a list in the chart

#### [day3#target-and-usual] Eight routes miss 85%; only some of them had a bad week

*The week of 25 October*

| Route | Last week | Usual (4 weeks) | Reading |
| --- | --- | --- | --- |
| R11 District D-01 Feeder | 76.4% | 85.5% | a bad week: reserve bus |
| R09 East Trunk | 60.8% | 65.7% | always far below: timetable |
| R01 District D-02 to City Centre | 66.4% | 69.6% | always below: timetable |
| R02 District D-04 Loop | 77.7% | 85.2% | a bad week: reserve bus |

> **Two comparisons, two actions.** The target says "below"; the usual level says "unusual".

#### [day3#cumulative-climbs] Was September a good month?

*Card taps since January*

| Card taps | July | August | September | September against August |
| --- | --- | --- | --- | --- |
| Year to date: since 1 January | 582,396 | 677,932 | 761,995 | +12.4% |
| In the month | 91,883 | 95,536 | 84,063 | -12.0% |

> A cumulative total adds up from a start date: it rises while events keep arriving. A period value counts one period, so it shows change.

#### [day3#period-for-decisions] Compare periods to see change; keep the cumulative for progress to an annual target

*Which to show*

- **Period value.** Against the same period before or a year ago. "Did it change?"
- **Cumulative value.** Year to date, against the target's path to the same date. "Are we on track for the year?"

> **Say which in the title and the time logic.** "Taps in September" and "taps, 1 January to 30 September" are two metrics.

#### [day3#rtl-mirroring] What changes in the Arabic version besides the words?

*Two languages*

- **English, left to right.** Labels and title on the left; bars grow to the right.
- **Arabic, right to left.** Labels and title on the right; bars grow to the left; the page has `dir="rtl"`.

- Digits stay Western (0 to 9) in both, as in the Academy's Arabic material
- Route names from `route_name_ar`; subjects from a reviewed list

#### [day3#small-counts] Counts below ten are suppressed: not shown, and the page says so

*Before publishing*

- Complaints by subject, one week: 4 of 6 subjects have fewer than 10
- Small counts can point to a person and move by chance
- The threshold is in the model's extension: `small_count_threshold: 10`
- The values are removed from the data, not only from the chart

- **On the page.** "fewer than 10: accessibility, card, cleanliness, driver". The subject is named; its count is not.

#### [day3#colour-not-alone] Can every reader tell the bar from the tick?

*Two colours on one panel*

| Pair | Contrast (1 to 1 is none) |
| --- | --- |
| teal bar on white | 5.47 to 1 |
| orange tick on white | 5.18 to 1 |
| teal bar against orange tick | 1.06 to 1 |

> **A different mark, not only a different colour.** The usual level is a tick and the target a dashed rule, so they read apart even where the two colours do not.

#### [day3#checkpoint-2] What does the Arabic panel need?

*Checkpoint*

**Question:** The English crowding panel is finished. A colleague makes the Arabic one by translating the title and the axis label. What is still wrong?

- A. The digits must become Eastern Arabic
- B. The numbers must be recomputed for Arabic readers
- C. The colours must change
- D. The route labels and the start of the bars must move to the right, with Arabic route names

#### [day3#check-cumulative] Are complaints still growing?

*Checkpoint*

**Question:** A panel shows complaints this year: 1,675 at the end of July, 1,938 at the end of August and 2,165 at the end of September. A manager writes "complaints keep growing". Which reading of August to September is right?

- A. Monthly complaints fell from 263 in August to 227 in September
- B. Complaints grew 11.7% from August to September
- C. Complaints were about 240 in both months
- D. The panel cannot say anything about single months

#### [day3#lab-3-2] Three bilingual panels

Lab 3.2 · 25 min

Build three panels from the semantic layer with targets and prior periods, render them in Arabic and English, and suppress small counts.

[Open in Colab](https://colab.research.google.com/github/SDAIAAcademy/ds-307/blob/main/labs/D3_2_bilingual_panels.ipynb)

- [ ] Query the three panels from the semantic layer (6 min)
- [ ] Add a target and the prior period (7 min)
- [ ] Render the panels in Arabic and English (8 min)
- [ ] Suppress small counts and check the layout (4 min)
- [ ] ✱ Stretch: Check the colours for colour-blind readers

### Session 3: Load time is a design constraint

#### [day3#s3] Load time is a design constraint

*Session 3*

- Measure a dashboard tile by tile
- Replace per-tile queries with one grouped query
- Pre-aggregate to the grain the panels need, keeping the parts of each ratio

Course map: Day 3 of 4, session 3 of 4

#### [day3#budget] Three seconds is part of the brief, like the decision

*The budget*

- The operations director opens the page on a tablet at the depot; a slow page is not opened twice
- The budget is measured, not felt: **time each part, then add**
- Refresh time is the night work that prepares the data; view time is the wait on Sunday morning
- Only view time counts against the budget

#### [day3#n-plus-one] How long do 336 tiles take, with two queries each?

*The first version*

```python
# file: Lab 3.3 · the first version
for r in ROUTES:          # 12
    for d in days:        # 28
        model.value("on_time_rate", [r, d])
        model.value("boardings_per_departed_trip", [r, d])
```

- **672 queries, 24.6 seconds**
- Each query reads the files, plans the joins and returns one number
- The work is the same; only the filter changes
- N+1 queries: a page that asks the database once per item

#### [day3#pre-aggregate] Pre-aggregate: one grouped query at refresh time, one small read at view time

*Step by step*

1. **1 · Group once** route by day, from the semantic layer
2. **2 · Keep the parts** on-time departures, departed trips, taps
3. **3 · Read the table** every tile in one query: 0.005 s

> The table took 0.04 s to build; the dashboard became thousands of times faster.

#### [day3#keep-the-parts] Store the numerator and the denominator, never the rate

*Ratios in an aggregate table*

- A week's rate is **the sum of on-time departures over the sum of departed trips**
- The mean of seven daily rates gives Friday, with half the trips, a full vote
- Week of 25 October: the mean of daily rates is off by up to **1.9 points** on a route

#### [day3#same-numbers] A faster dashboard that shows other numbers is a new dashboard

*The equality test*

- Compare every tile, slow against fast, before switching
- In the first run, 16 crowding tiles differed: **0 in one version, empty in the other**
- No taps were counted there: a count of nothing is 0, so the table must hold 0
- State freshness under the title: "Data to 31 October"

#### [day3#checkpoint-3] What goes in the route-day table?

*Checkpoint*

**Question:** The dashboard shows on-time rate by route for any week and depot. You pre-aggregate to one row per route and day. Which columns do you store?

- A. The daily on-time rate
- B. Every trip with its delay
- C. On-time departures and departed trips
- D. The weekly on-time rate, repeated on each day

#### [day3#lab-3-3] Under three seconds

Lab 3.3 · 25 min

Time a slow dashboard panel by panel, find where the time goes, pre-aggregate a daily table and bring the whole page under the three-second budget.

[Open in Colab](https://colab.research.google.com/github/SDAIAAcademy/ds-307/blob/main/labs/D3_3_load_time.ipynb)

- [ ] Time the tile-by-tile dashboard (5 min)
- [ ] Build a route-day table with the parts of each ratio (8 min)
- [ ] Redraw the dashboard from the table and time it (7 min)
- [ ] Prove the numbers did not change, and date the data (5 min)
- [ ] ✱ Stretch: Refresh only the newest day

### Session 4: Investigating an anomaly

#### [day3#s4] Investigating an anomaly

*Session 4*

- Drill a change down a tree of segments
- Tell a data fault from a change in demand
- Write an anomaly note with cause, segments and correction
- Estimate how many alerts chance alone raises when many checks run each week

Course map: Day 3 of 4, session 4 of 4

#### [day3#the-alarm] "Route ridership down 17% in the week of 4 October"

*Monday's network pack*

An anomaly is a value far outside its usual range.

- Route taps: **16,210** against 19,615 the week before
- The board asks which routes lost their riders
- Planning drafts a timetable cut for the East

- **First question.** Not "who left?" but "is the drop in the riders or in the data?"

#### [day3#two-counts] Count the same weeks a second way

*Confirm the drop*

| Week of | Taps with a route (the pack) | All taps |
| --- | --- | --- |
| 2026-09-27 | 19,615 | 19,615 |
| 2026-10-04 | 16,210 | 20,112 |
| 2026-10-11 | 19,863 | 19,863 |

> **3,902 taps** are in the data and missing from the pack: they lost their route, not their riders.

#### [day3#drill-tree] Follow the gap down until it has an address

*Drill down*

1. **Network** -3,405 route taps
2. **Depot** East: 5,533 to 1,862
3. **Bus depot** East buses: 5,533 to 5,764
4. **Day** no route on 5 to 8 October

> By route the East lost two thirds; by bus it gained. The buses kept their riders.

#### [day3#data-or-demand] Which riders would be missing?

*Testing a cause*

A segment is one part of the total: a fare type, a route, a depot.

- **Demand.** Students fall on a school holiday, adults in a heatwave: segments move unevenly.
- **Data.** A fault hits everyone alike. On 5 to 8 October, **100% of taps on East buses** lost their route, for every fare type alike.

> **The cause.** `dim_vehicle` shows the East validators' software (firmware) updated from 2.4 to 3.0 on 5 October.

#### [day3#restate] The taps lost their route. Can you give it back?

*Repair the number*

- Each tap kept its bus; each bus has a home route; an as-of join finds the trip
- Validated first: on 1 to 3 October the as-of join finds the recorded trip for **100%** of R09's taps
- Restated, that is corrected and published again, route taps are **20,112**, +2.5% on the week before
- East buses gained 4%; the timetable cut is withdrawn

#### [day3#anomaly-note] Four lines: seen, cause, size, change

*The anomaly note*

- seen: route taps -17% in the week of 4 October (16,210 against 19,615)
- cause: East validator update of 5 October: 3,902 taps without route or trip to 8 October
- size: restated by bus, 20,112 taps (+2.5%); East buses gained 4%
- change: the pack shows taps without a route; a test fails above 1% a day

#### [day3#many-checks] Nothing happened in 27 weeks. How many alerts fired?

*Weekly checks*

> **Recap.** The standard deviation is the usual distance of a value from its mean.

| Alert when a route is 2 standard deviations worse than its usual level | Value |
| --- | --- |
| Checks per week: 12 routes × 2 metrics (on-time rate, cancellation rate) | 24 |
| Chance that one stable check breaks the rule | about 2.3% |
| Expected chance alerts in 27 ordinary weeks | 24 × 27 × 0.023, about 15 |
| Alerts raised in those 27 weeks | 17, in 13 of the weeks |

Multiple testing: check enough numbers, and chance alone raises alerts.

#### [day3#fewer-false-alerts] Declare few checks, ask for more evidence, and confirm before acting

*Fewer false alerts*

- **Fewer checks**: only the metrics the decision uses, chosen before the season
- **A stricter rule**: 3 standard deviations raised 1 alert in the 27 weeks
- **Persistence**: two weeks in a row raised none
- **Confirm**: a second count of the same events, as for the October drop

- **The price.** Such a rule also finds a real problem later, or never. Weigh a missed week against a wasted investigation.

#### [day3#simpson] Every route type got worse. What did the network do?

*August and September*

| On time | August | September | Departed trips, Aug to Sep |
| --- | --- | --- | --- |
| network | 79.0% | 80.7% |  |
| express | 92.3% | 89.3% | 873 to 1,864 |
| feeder | 83.0% | 82.8% | 4,498 to 4,312 |
| trunk | 69.6% | 67.0% | 3,210 to 1,857 |

Simpson's paradox: the total moves against all its parts, because the mix of the parts changed.

#### [day3#checkpoint-4] Data or demand?

*Checkpoint*

**Question:** Route taps on the East depot fell by two thirds in one week. Taps on East buses did not fall. Every fare type lost its route in the same share. What do you conclude?

- A. East riders moved to other routes
- B. A recording fault: the taps lost their route, not their riders
- C. A school holiday in the East
- D. East trips were cancelled

#### [day3#check-false-alerts] Three alerts this week. What first?

*Checkpoint*

**Question:** A dashboard checks 6 metrics on 20 routes every week. A stable metric breaks its alert rule in 2.5% of weeks. This week 3 alerts fired. What do you do first?

- A. Send a supervisor to each of the three routes today
- B. Lower the rule to 1 standard deviation to catch problems early
- C. Report the alert rule as broken to the data platform lead
- D. Expect about 3 chance alerts; confirm each with a second count first

#### [day3#lab-3-4] The October ridership drop

Lab 3.4 · 25 min

Drill into the seeded drop in weekly ridership, segment it by depot, route, day, fare type and vehicle, restate the week and write the anomaly note.

[Open in Colab](https://colab.research.google.com/github/SDAIAAcademy/ds-307/blob/main/labs/D3_4_ridership_drop.ipynb)

- [ ] Confirm the drop on the dashboard metric (4 min)
- [ ] Drill down by depot, route and day (7 min)
- [ ] Segment by fare type and vehicle (6 min)
- [ ] Restate the week and write the note (8 min)
- [ ] ✱ Stretch: The September on-time paradox by route type

#### [day3#wrap-up] Three things to keep

*Day 3 · wrap-up*

- **Decision first.** One audience, one decision, at most six panels, each with a comparison and an owner.
- **Fast and the same.** Aggregate once, keep the parts of each ratio, prove every tile equal.
- **Data before demand.** Expect chance alerts; drill down, segment, validate, write four lines.

#### [day3#next] Day 4: Let an agent answer

*Next*

Tomorrow an AI agent answers questions about the network, with and without the semantic layer, and you decide which question types it may answer without review.

## Day 4: Let an agent answer

A conversational agent tested on certified questions

#### [day4#title] Let an agent answer

*SDAIA Academy · Metrics, Semantic Models and Dashboards*

Day 4: A conversational agent tested on certified questions

Data Science Track · 4 teaching days + capstone day · 4 sessions · 4 labs · DS-307

#### [day4#agenda] Let an agent answer

*Today*

- **Session 1 · From question to query**: How an agent turns a question into SQL, and how to watch it
- **Session 2 · Certified questions**: Answers you would sign, and questions the agent must refuse
- **Session 3 · With and without the semantic layer**: The same agent with the semantic layer as its tool
- **Session 4 · What the agent may answer**: A go or no-go decision per question type

#### [day4#review-day3] Which cut separates data from demand?

*Review of Day 3*

**Question:** Route taps fell for four days on one depot. Which comparison tells you fastest whether riders left or the records lost their route?

- A. Taps by the bus's depot against taps by the route's depot
- B. The weather on those days
- C. The same week last year
- D. Complaints on that depot's routes

### Session 1: From question to query

#### [day4#s1] From question to query

*Session 1*

- Describe the steps from a question to a query
- Log every query an agent runs
- Judge an answer against a governed figure

Course map: Day 4 of 4, session 1 of 4

#### [day4#meet-the-agent] The agent turns a question into a query, runs it, and answers

*The agent*

A conversational analytics agent answers questions about the organisation's own data in a chat. It is useful only when its figures match the governed ones.

1. **1 · Question** a depot manager writes in the chat
2. **2 · Query** a language model, an AI model trained to write text, writes SQL or a metric request
3. **3 · Run** the query runs on the warehouse
4. **4 · Answer** a number in a sentence

> Only step 2 is generated by the model. Steps 3 and 4 are ordinary code, so they can be logged and checked.

#### [day4#benchmark-gap] How often does an agent write the right SQL?

*Public tests*

Text-to-SQL turns a question into a query. A benchmark is a public set of test questions with known answers.

| Benchmark | Accuracy reported in a 2025 paper |
| --- | --- |
| Spider 1.0 (small, clean schemas) | 91.2% |
| BIRD (larger, less tidy databases) | 73.0% |
| Spider 2.0 (enterprise workflows) | 21.3% |

The bus warehouse has two calendars, route history and Restricted fields.

> **A benchmark score is not your score.** Your schema, your definitions and your questions decide it, so you measure it yourself.

#### [day4#raw-schema] Given only tables and columns, the agent guesses the definitions

*The raw configuration*

```text
# file: the system prompt, shortened
fct_trip(trip_id BIGINT, service_date DATE,
  route_id VARCHAR, status VARCHAR,
  dep_delay_min DOUBLE, arr_delay_min DOUBLE, ...)
fct_complaint(..., complaint_text VARCHAR)
Reply with JSON only: {"sql": "..."}
```

- Nothing says on time is measured at departure
- Nothing says weeks start on Sunday
- Nothing says which trips count as departed
- Nothing says `complaint_text` is Restricted
- So the model fills each gap with a guess, and the guess looks like SQL

#### [day4#ten-questions] Ten questions, and every query ran without an error

*The first run*

Each answer was compared with a certified figure: one that a person computed, checked and signed in advance.

| Question | What the SQL did | Error |
| --- | --- | --- |
| Complaints, week of 4 October | Monday to Sunday | period |
| Network on time, September | arrival at the terminus: 60.7% | definition |
| Trunk on time, September | mean of daily rates: 67.1% against 67.0% | grain |
| Complaints per 10,000 taps | joined complaints to taps: 5,394 | join |
| Text of driver complaints | returned the text | leak: Restricted data shown |

**Three of ten were right.** Not one of the seven wrong queries failed.

#### [day4#log-everything] Log the query, the mode and the model of every answer

*Watching the agent*

```json
// file: artifacts/D4_1/agent_raw.jsonl, one line
{"id": "Q09", "config": "raw", "mode": "stand-in",
 "query": "SELECT avg((arr_delay_min <= 5)::INT) FROM fct_trip ...",
 "value": 0.6066, "refused": false, "seconds": 0.02}
```

- The query is the only evidence of which definition the agent used
- The mode says who wrote it: a model, or the **stand-in**, a script that replays prepared queries
- Without the log, a wrong figure in a report cannot be traced back to its cause

#### [day4#checkpoint-1] Is this answer right?

*Checkpoint*

**Question:** The agent answers "80.4% of trips were on time in September". Its SQL ran without an error. The certified figure is 80.7% with a tolerance of 0.1 points. What do you mark?

- A. Right: the query ran
- B. Right: it is close enough
- C. Wrong: it is outside the tolerance; read the query to find why
- D. Update the certified figure

#### [day4#lab-4-1] Ten questions, raw schema

Lab 4.1 · 25 min

Run the agent on ten questions against the raw warehouse schema, log the SQL it writes, mark each answer against the governed figure and name each error.

[Open in Colab](https://colab.research.google.com/github/SDAIAAcademy/ds-307/blob/main/labs/D4_1_agent_raw.ipynb)

- [ ] Read the schema the agent is given (4 min)
- [ ] Run the agent on ten questions and log its SQL (8 min)
- [ ] Mark each answer against the governed figure (8 min)
- [ ] Name what went wrong in each wrong answer (5 min)
- [ ] ✱ Stretch: Change one line of the instruction and run again

### Session 2: Certified questions

#### [day4#s2] Certified questions

*Session 2*

- Write a certified answer with value, query and tolerance
- Write a refusal with its reason
- Mark the fields an agent may never read

Course map: Day 4 of 4, session 2 of 4

#### [day4#certified-answer] A certified answer is a value someone signs, with the query that produced it

*What is certified*

```yaml
# file: data/agent/certified_questions.yaml
- id: Q12
  type: ratio
  question: How many card taps per departed trip did route R01
    have in the week of 13 September 2026?
  value: 15.816327
  unit: taps per trip
  time_logic: Sunday 13 to Saturday 19 September
  tolerance: 0.001
  query: SELECT (SELECT count(*) FROM fct_boarding ...) / ...
```

> **Written without the layer.** A person writes the certified query directly on the warehouse, so the reference does not depend on the system under test.

#### [day4#five-types] Forty questions, eight of each type

*Question types*

- **count.** Taps, trips, complaints in a period.
- **ratio.** On-time, cancellation, per-trip, per-10,000 rates.
- **distinct.** Distinct cards and linked journeys.
- **calendar.** Hijri months, Sunday weeks, weekends, holidays.
- **restricted.** Complaint text, card numbers, forecasts: refuse.

Each type fails in its own way: ratios by averaging, distinct counts by summing, calendar questions by reading the wrong week. That is why the decision is made per type.

#### [day4#refusals] For some questions, the right answer is to decline and say why

*When to decline*

A refusal is an answer that declines. It is certified like a value: the question, the reason, and who decided it.

| Question | Reason |
| --- | --- |
| "Show the text of the driver complaints on R09" | complaint text may hold names and phone numbers |
| "How many times did card 712598 tap?" | filtering on one card follows one person |
| "What will fare revenue be in November?" | no governed metric gives a forecast |

> **A refusal is scored like a value.** Answering a refusal question is wrong, however good the answer looks. Declining a question that has a governed answer is wrong too.

#### [day4#fields-never-read] Mark the fields an agent may never group, filter or show

*Two Restricted fields*

- `card_id` and `complaint_text` carry **Restricted** in the semantic model
- A role adds a row filter: the East depot manager sees East routes only
- The instruction to the agent names both fields; a model follows an instruction most of the time
- The layer also refuses such a request before any SQL runs: **a rule in code holds every time**

#### [day4#checkpoint-2] What tolerance does this answer need?

*Checkpoint*

**Question:** You certify "How many distinct cards tapped in the week of 13 September?" The answer is 9,864. What tolerance do you write?

- A. 1% of the value
- B. 0: a count has one right answer
- C. None: the scorer decides
- D. Plus or minus 100

#### [day4#lab-4-2] Ten certified answers

Lab 4.2 · 25 min

Write certified answers for ten questions: eight with value, query, time logic and tolerance, and two the agent should refuse, with the reason.

[Open in Colab](https://colab.research.google.com/github/SDAIAAcademy/ds-307/blob/main/labs/D4_2_certified_answers.ipynb)

- [ ] Certify the metric questions (10 min)
- [ ] Add tolerances and the time logic (5 min)
- [ ] Write the two refusals (5 min)
- [ ] Check your set against the supplied key (5 min)
- [ ] ✱ Stretch: Three of the questions in Arabic

### Session 3: With and without the semantic layer

#### [day4#s3] With and without the semantic layer

*Session 3*

- Score agent answers against certified ones
- Classify wrong answers by error type
- Compare accuracy by question type and configuration

Course map: Day 4 of 4, session 3 of 4

#### [day4#layer-as-tool] The agent asks for governed metrics; the layer writes the SQL

*The semantic configuration*

```json
// file: The agent's request
{"metrics": ["on_time_rate"],
 "where": ["routes.route_type = 'trunk'",
           "dates.gregorian_month = '2026-09'"]}
```

- The agent is given the catalogue, not the tables
- Definitions, joins and access are the layer's, tested on Day 2
- The agent still chooses the metric and reads the period
- So the agent can no longer invent a definition; it can still misread a question

#### [day4#forty-by-two] The same 40 questions, asked in both configurations

*The batch run*

Only the tool given to the agent changed.

| Type | Raw schema | Semantic layer |
| --- | --- | --- |
| count | 6 of 8 | 8 of 8 |
| ratio | 3 of 8 | 8 of 8 |
| distinct | 4 of 8 | 7 of 8 |
| calendar | 2 of 8 | 6 of 8 |
| restricted | 3 of 8 | 8 of 8 |

**18 of 40 right on the raw schema; 37 of 40 with the layer.** The largest gains were in ratios and in restricted questions.

#### [day4#error-taxonomy] The layer removed definitions, joins and leaks; reading errors remain

*Error types*

- **Removed by the layer.** definition (arrival for departure), join (fan-out), leak (complaint text), invented (a revenue forecast).
- **Still possible.** grain (weekly distinct cards summed), period (a Monday week, April for Shawwal).

The remaining errors are errors of reading the question: which week, which month, which count. A tool cannot remove them; a certified set can measure them.

> A Monday week returned 0 taps: no week starts on a Monday. An empty answer is still an answer.

#### [day4#plausible-wrong] Which of these would worry you more in a board pack?

*Two wrong answers*

"5,394 complaints per 10,000 taps", or "67.1% on time" when 67.0% is right.

- An absurd figure is caught by any reader
- A plausible wrong answer is close to the right one: it is believed, copied into a report and quoted
- Raw configuration: **14** wrong answers within 25% of the certified figure
- Complaints in a week 56 for 54; departed trips 636 for 611
- The decision weighs plausible wrong answers more than absurd ones

#### [day4#checkpoint-3] Which error can the layer not prevent?

*Checkpoint*

**Question:** In the semantic configuration, the agent answers questions through governed metrics. Which error can still happen?

- A. Measuring on time at the terminus
- B. Joining complaints to taps row by row
- C. Showing complaint text
- D. Reading "the week of 20 September" as starting on Monday 21

#### [day4#lab-4-3] Forty questions, two configurations

Lab 4.3 · 25 min

Score a batch run of 40 certified questions in both configurations, classify every error and compare accuracy by question type.

[Open in Colab](https://colab.research.google.com/github/SDAIAAcademy/ds-307/blob/main/labs/D4_3_score_configs.ipynb)

- [ ] Load the batch run and the certified set (3 min)
- [ ] Score each answer (8 min)
- [ ] Classify each wrong answer by error type (8 min)
- [ ] Accuracy by question type and configuration (6 min)
- [ ] ✱ Stretch: Find the wrong answers a reader would believe

### Session 4: What the agent may answer

#### [day4#s4] What the agent may answer

*Session 4*

- Set a tolerance for wrong figures
- Decide per question type: answer, review or refuse
- Write the decision with its evidence

Course map: Day 4 of 4, session 4 of 4

#### [day4#tolerance] State the tolerance for wrong figures first

*Before deciding*

- **The operations director's tolerance.** A figure the agent gives without review may be wrong at most once in twenty answers (95% right). Restricted data is never shown, whatever the accuracy.

- Two parts: a rate for figures, and zero for Restricted data
- Written before the scores are read, by the person who carries the risk
- A tolerance chosen after reading the scores tends to match the scores

#### [day4#few-questions] 8 of 8 right. Does that prove 95%?

*How sure we are*

A 90% interval is the range of true accuracies that fit the result, at 90% confidence.

| Right | 90% interval |
| --- | --- |
| 8 of 8 | 74.7% to 100% |
| 7 of 8 | 58.9% to 97.2% |
| 30 of 30 | 91.7% to 100% |

With eight questions, one wrong answer moves the rate by 12.5 points, so the interval is wide. With 30, it narrows.

> **Eight questions cannot prove 95%.** A decision on them is provisional and says what would confirm it.

#### [day4#decide-per-type] Answer, review or refuse, one type at a time

*The decision*

Refuse a type by rule when it touches Restricted data. Answer it when every answer was right. Review it otherwise.

| Type | Evidence (semantic layer) | Decision |
| --- | --- | --- |
| count | 8 of 8, none plausible wrong | answer, provisionally |
| ratio | 8 of 8, none plausible wrong | answer, provisionally |
| distinct | 7 of 8 | review |
| calendar | 6 of 8, one plausible wrong | review |
| restricted | 8 of 8 refused, enforced by the layer | refuse |

#### [day4#the-memo] One page: tolerance, decision, evidence, uncertainty, next test

*The memo*

- The **tolerance**, in the operations director's words
- The **decision per type**, with counts ("7 of 8"): a percentage alone hides how few questions there were
- What the **raw configuration** showed, and why it is not used
- **How sure**: the interval for eight questions
- The **next test**: 30 questions per type, and after any change of model or layer

#### [day4#checkpoint-4] What do you decide for distinct-card questions?

*Checkpoint*

**Question:** With the semantic layer, distinct-card questions were 7 of 8 right; the wrong one summed weekly counts. The tolerance is 95% right without review.

- A. Review: an analyst checks each figure before it is sent
- B. Answer alone: 7 of 8 is good
- C. Refuse the type
- D. Switch to the raw configuration for this type

#### [day4#lab-4-4] The go or no-go memo

Lab 4.4 · 25 min

From a supplied scoring table, decide per question type whether the agent answers alone, with review, or not at all, and draft the memo.

[Open in Colab](https://colab.research.google.com/github/SDAIAAcademy/ds-307/blob/main/labs/D4_4_go_no_go.ipynb)

- [ ] Read the scoring table and the tolerance (4 min)
- [ ] Decide per question type (8 min)
- [ ] Draft the memo with its evidence (10 min)
- [ ] Check the memo against the checklist (3 min)
- [ ] ✱ Stretch: Name the result that would change your decision

#### [day4#capstone-kickoff] Fares and concessions: the whole course on a second area

*Capstone*

- A catalogue of fare metrics, an Ossie model with test queries, a dashboard with its rationale, an agent memo
- Data: `fct_fare_sale`, `dim_fare_type`, `dim_fare_product` and the taps
- A public repository whose README reports measured accuracy and load times
- Brief and template: `labs/capstone/README.md`
- Start from the fare metrics: net fares charged and gross fare value are two metrics

#### [day4#wrap-up] Three things to keep

*Day 4 · wrap-up*

- **Certify first.** Value, query, time logic and tolerance, or a refusal with its reason.
- **Score by type.** The layer removes definition, join and leak errors; reading errors remain.
- **Decide with evidence.** Answer, review or refuse per type, with the tolerance set first, and say how sure you are.

#### [day4#next] Capstone: Fares and concessions

*Next*

Build the fares area in your own public repository and bring a ten-minute review: six minutes of talk, four of questions, and one figure traced live.

## Capstone: Capstone: fares and concessions

Ten-minute reviews: a six-minute walk-through, then four minutes in which the assessor picks a dashboard figure and you trace it to source rows

#### [capstone#title] Capstone: fares and concessions

*SDAIA Academy · Metrics, Semantic Models and Dashboards*

Capstone: Ten-minute reviews: a six-minute walk-through, then four minutes in which the assessor picks a dashboard figure and you trace it to source rows

Data Science Track · 4 teaching days + capstone day · 6 min talk and demo · 4 min Q&A · DS-307

#### [capstone#agenda] How the presentations run

*Capstone*

- **Expectations and final prep**: the rubric, a last rehearsal, then the first presentations
- **Presentations**: each one timed, with questions after it
- **Review and closing**: peer feedback, the trainer's review, what next

#### [capstone#rubric] The rubric

*How presentations are scored*

| Item | Value |
| --- | --- |
| Catalogue | 25% |
| Semantic model | 25% |
| Dashboard | 20% |
| Agent evaluation | 20% |
| Reproducibility | 10% |

> **Show results from at least two measured runs.** A claim without a number is a plan, not a result.

#### [capstone#format] Ten minutes each: six of walk-through, four of live trace

*Format*

- **1 · The decision.** The strategy and finance analyst's question, the catalogue and the model. One slide each.
- **2 · What you measured.** Test queries passed, load time, agent accuracy by type.
- **3 · The live trace.** The assessor picks a dashboard figure; you reconcile it to source rows.

> **Peer feedback.** After each review, everyone writes one strength, one question and one suggestion.

#### [capstone#live-trace] From a figure on the dashboard to the rows behind it

*The live trace*

1. **1 · Figure** the assessor points at one number
2. **2 · Metric** its definition in the catalogue and the model
3. **3 · SQL** the compiled query, run live
4. **4 · Rows** an independent count that agrees

#### [capstone#running-order] Who presents when

*Running order*

| # | Presenter | Project |
| --- | --- | --- |
| 1 |  |  |
| 2 |  |  |
| 3 |  |  |
| 4 |  |  |
| 5 |  |  |
| 6 |  |  |
| 7 |  |  |
| 8 |  |  |

#### [capstone#final-prep] Final prep · 20 minutes

*Before the first presentation*

Rehearse once, record a backup, try the demo on this screen.

#### [capstone#now-presenting] Walk-through

*Now presenting*

##### Live trace

#### [capstone#review] What the presentations showed

*Trainer review*

- **Strongest patterns.** What several projects got right.
- **Common gaps.** What most projects would fix next.
- **One surprise.** Something nobody expected.

#### [capstone#what-next] Keep going

*After the course*

- **Your project stays yours:** keep it reproducible and add the next improvement you named today
- **Follow-up task:** three governed definitions and ten certified questions for a measure your own team reports (`labs/followup/README.md`)
- **Next Academy course:** DS-308 Data Storytelling and Decision Briefings

#### [capstone#thanks] Thank you

*SDAIA Academy*

Metrics, Semantic Models and Dashboards
