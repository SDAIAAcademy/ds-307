---
course: "Metrics, Semantic Models and Dashboards"
code: "DS-307"
version: "2027.2.1"
deck: "day1"
day: 1
language: "en"
view: "trainee"
source: "https://sdaiaacademy.github.io/ds-307/slides/day1.html"
---

# Metrics, Semantic Models and Dashboards

## Day 1: Define the numbers

Three reports, one warehouse: definitions someone else can compute

#### [day1#title] Define the numbers

*SDAIA Academy · Metrics, Semantic Models and Dashboards*

Day 1: Three reports, one warehouse: definitions someone else can compute

Data Science Track · 4 teaching days + capstone day · 4 sessions · 4 labs · DS-307

#### [day1#four-days-one-operator] Four days from a disputed number to an agent you can trust with it

*The course at a glance*

- **Day 1 · Define.** Why reports disagree, definitions, ratios, metric trees.
- **Day 2 · Model.** Star schemas, history, fan-out, each metric defined once.
- **Day 3 · Show.** A dashboard for one decision; an anomaly traced.
- **Day 4 · Test.** An agent on certified questions, and a go or no-go.

> **Day 5 · Capstone.** The same four pieces for fares and concessions, defended in a ten-minute review.

#### [day1#how-we-work] Every number you show this week can be traced to its definition and its rows

*How this course works*

- **Reproduce first.** Compute a number again from its written rule before you argue about it.
- **Define once.** One name, one formula, one owner.
- **Test it.** Hand values, source totals and reference queries.

> **AI policy.** AI off in the first lab of each day and in the supervised check. Elsewhere a tutor explains errors; it does not write definitions.

#### [day1#bus-operator] A public city bus operator: twelve bus routes, three depots, three on-time figures

*One case study all week*

The case organisation (مشغّل عام للنقل بالحافلات), fictional, with synthetic data for January to October 2026. You are its new performance analyst.

- **Operations director.** Decides each Sunday where reserve buses go.
- **Three report owners.** Control centre, network planning, and strategy and finance (the board pack).
- **Platform and governance.** The data platform lead and the data governance officer.

#### [day1#the-warehouse] Five facts, six dimensions, one embedded analytical database

*What you work on*

| Fact table | Rows | One row is |
| --- | --- | --- |
| `fct_trip` | 85,010 | a scheduled trip |
| `fct_timepoint` | 329,188 | a trip at one of four timepoints |
| `fct_boarding` | 848,501 | a card tap at a validator |
| `fct_complaint` | 2,400 | a complaint |
| `fct_fare_sale` | 121,133 | a pass sold (capstone) |

- **DuckDB in the notebook.** `W.db()` opens the Parquet files as read-only views.
- **Dimensions.** Dates in two calendars, routes with history, vehicles, depots, fares.

#### [day1#setup-check] Run the setup check before the first lab

*Lab environment*

1. **Google Colab**: open a lab from the course page
2. On a laptop: install **uv**, then the commands on the right
3. Run `00_setup_check.ipynb` first

```bash
# file: terminal (local option)
git clone https://github.com/SDAIAAcademy/ds-307
cd ds-307/labs
uv sync
uv run jupyter lab
```

#### [day1#agenda] Define the numbers

*Today*

- **Session 1 · Why three reports disagree**: What makes three reports on one warehouse give three numbers
- **Session 2 · Anatomy of a metric definition**: The eight parts of a definition someone else can compute, and gross and net amounts as two metrics
- **Session 3 · Ratios, distinct counts and time logic**: Ratios, distinct counts and the calendar inside a metric
- **Session 4 · Metric trees**: From one goal metric to the drivers a team can move, with each KPI agreed with the team that runs the service

### Session 1: Why three reports disagree

#### [day1#s1] Why three reports disagree

*Session 1*

- Name the four places two definitions of one measure can differ
- Reproduce a published figure from its written rule
- Explain a gap between two figures one rule at a time

Course map: Day 1 of 4, session 1 of 4

#### [day1#three-figures] One warehouse, one month, three on-time figures

*The problem you inherit*

- **80.7%** Operations report, September
- **66.0%** Planning service review, September
- **58.4%** Board pack, September meeting

Nobody made an arithmetic error. Each figure is right for its own rule.

#### [day1#rules-as-written] The three owners wrote three different rules under one name

*Read the rules, not the totals*

| Report | Counts | On time means | Cancelled trips | Period |
| --- | --- | --- | --- | --- |
| Operations (control centre) | trips | left the first stop 1 min early to 5 late | left out | September |
| Planning (network planning) | timepoint arrivals | 1 min early to 5 late, at every timepoint | no arrivals to count | September |
| Board (strategy and finance) | trips | reached the terminus at most 5 min late | count as late | Rabi al-Thani 1448 |

Source: `labs/data/reports/three_reports.yaml`, the sentence under each report.

#### [day1#four-places] Two definitions of one measure differ in four places

*Where definitions differ*

- **Grain.** What is counted: trips, timepoint arrivals, cards.
- **Rule.** Where it is measured, and the tolerance.
- **Filter.** What enters: cancelled trips, partial trips, holidays.
- **Period.** Gregorian or Hijri month, Sunday or ISO week.

> **A checklist.** Two figures that disagree differ in at least one of these four. Find which before you look for a bug.

#### [day1#reconciliation-walk] Change one rule at a time and the gap explains itself

*A reconciliation walk*

| Item | Value |
| --- | --- |
| Operations rules | 80.7% |
| Measured at the terminus | 50.4% |
| Early arrivals allowed | 59.7% |
| Cancelled trips count as late | 58.0% |
| Hijri month, not September | 58.4% |

#### [day1#grain-changes-question] Counting timepoints, not trips, asks a different question

*The biggest step*

- **Per trip, at the first stop.** "Did the bus leave when the timetable said?"
- **Per timepoint arrival.** "Was the bus on time along the way?" Delays build up, so later timepoints pull the figure down.

> **Neither is wrong.** The fault is the shared name.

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

#### [day1#ridership-four-numbers] "Ridership last week" is four different numbers

*One word, four numbers*

| Item | Value |
| --- | --- |
| Card taps | 19,826 |
| Linked journeys | 16,231 |
| Card-days | 13,992 |
| Different cards | 9,864 |

The week of 13 to 19 September 2026, from Lab 1.2.

#### [day1#taps-cards-journeys] A tap, a journey and a card count different things

*Counting units in transit*

1. **Tap** one card at one validator, every boarding
2. **Journey** taps of one card within 60 minutes linked as one trip
3. **Card-day** one card that travelled on a day
4. **Card** one card seen in the period

> **The trap.** Card-days add across days; cards do not.

#### [day1#eight-parts] A definition someone else can compute has eight parts

*Anatomy of a definition*

1. **Name** and the **question** it answers
2. **Formula**: one aggregate, or a ratio of two
3. **Grain**: what one counted row is
4. **Filters**: what is in and out

5. **Time logic**: which date, which calendar, which week
6. **Unit** of the result
7. **Owner**: a person and their role
8. **Limits**: what it must not be used for

> **The test.** A colleague computes your number without asking you anything.

#### [day1#one-definition] The journeys definition, as the catalogue holds it

*An entry of the catalogue*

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

#### [day1#owner-and-change] An owner decides what the metric means; a change gets a new version

*Owners and change control*

- The **owner** answers questions about the definition and approves changes
- A change that moves the number is announced, dated and versioned
- A second meaning is a **second metric** with its own name
- The board's measure stays as `terminal_on_time_rate`

#### [day1#reconcile-to-source] A definition reconciles when its formula, run as written, gives the source total

*Proof, not belief*

```python
# file: Lab 1.2 · reconcile
for d in defs:
    got = W.measure(con, d, *WEEK)
    W.check(got == counts[d["name"]], d["name"])
```

- Run the formula as written, for the period
- Compare with a count taken directly from the source
- Sum test: **taps by route plus taps without a route equal all taps**

#### [day1#dictionary-classification] The dictionary marks what a metric may count but never show

*Responsible use, from the first definition*

- `card_id` is pseudonymous personal data: **Restricted**
- Counting distinct cards is allowed; listing them is not
- The PDPL limits personal data to what the purpose needs

- **Four levels.** The NDMO Data Classification Policy has four: Top Secret, Secret, Restricted, Public. Label every field the catalogue uses.

#### [day1#fare-two-figures] September single-trip fares: SAR 181,563 gross, SAR 131,094 net

*Money has the same problem*

| Item | Value |
| --- | --- |
| Every tap at the adult fare (gross) | 181,563 |
| After concession fares | 145,322 |
| After free transfers (net, charged) | 131,094 |

60,521 single-trip taps, 1 to 30 September 2026, in SAR. From the look-at cell of Lab 1.2.

#### [day1#gross-net-deductions] Gross is before deductions, net is after: the definition lists each deduction

*Gross and net*

- **gross_fare_value.** Every tap at the adult fare: "what would these taps pay at full fare?"
- **net_fare_revenue.** The fare charged: "what did riders pay?" Concessions and free transfers are taken off.

> **What goes wrong.** "Revenue" that does not say gross or net is two numbers.

#### [day1#checkpoint-2] Which definition can a colleague compute without asking?

*Checkpoint*

**Question:** Four drafts of "weekly riders". Which one gives a colleague your number for any week?

- A. Distinct cards in fct_boarding per week
- B. COUNT(DISTINCT card_id)
- C. Riders who used the network last week, owned by planning
- D. COUNT(DISTINCT card_id) on fct_boarding, by service_date, weeks Sunday to Saturday

#### [day1#check-net-gross] Why do the two fare figures differ?

*Checkpoint*

**Question:** October had 58,400 single-trip taps. Finance reports SAR 124,700 of fare revenue; the concessions office reports SAR 175,200 for the same taps. The adult fare is SAR 3. What explains the gap?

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

#### [day1#ratio-of-sums] A network rate is a ratio of sums, not a mean of route rates

*Ratios*

| Route | Departed | On time | Rate |
| --- | --- | --- | --- |
| A | 100 | 90 | 90% |
| B | 10 | 5 | 50% |
| C | 40 | 30 | 75% |
| Network | 150 | 125 | 83.3% |

**71.7%** mean of the three route rates

- **Not the network.** It gives route B's 10 trips the weight of route A's 100.

#### [day1#when-mean-of-ratios] A mean of ratios answers "how does a typical route do?"

*When the mean is right*

- Network performance: **ratio of sums**, each trip counted once
- The typical route: **mean of route ratios**, each route counted once
- Both are legitimate: **two metrics**, two names
- Averaging a column of percentages chooses the second without saying so

#### [day1#distinct-not-additive] Weekly distinct cards do not add up to a month

*Distinct counts*

| Week starting | Distinct cards |
| --- | --- |
| 2026-09-06 | 9,909 |
| 2026-09-13 | 9,864 |
| 2026-09-20 | 9,257 |
| 2026-09-27 | 9,734 |

- **38,764** the four weeks added
- **22,962** distinct over the four weeks

#### [day1#snapshots-and-flows] Flows add over time; snapshots do not

*Flows and snapshots*

- **Flow.** Taps, trips, complaints: events in a period. A month is the sum of its days.
- **Snapshot.** Active passes, open complaints: a state on a date. A month is a chosen day or a mean of days, never a sum.

> **State the rule.** The time logic of a snapshot names the day it is taken.

#### [day1#time-logic] Which date, which week, which calendar

*Time logic*

| Choice | At the bus operator | What goes wrong otherwise |
| --- | --- | --- |
| The date that places a row | the service date of the trip | a trip after midnight lands on the next day |
| The week | Sunday to Saturday | ISO weeks start on Monday and split the working week |
| The month | Gregorian unless a Hijri month is named | Ramadan and the Eids move eleven days a year |
| Like with like | compare holiday timetables with holidays | National Day looks like a fall in demand |

#### [day1#test-a-metric] Test a metric on an example you computed by hand, then on the source

*Testing a metric*

1. **1 · By hand** a toy of three routes, on paper
2. **2 · Same rows** the toy as a table
3. **3 · Equal** the function returns the hand value
4. **4 · Network** September, against a reference

> **Also test what it must not equal.** A test that would pass with the wrong formula proves nothing.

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

#### [day1#tree-shape] A metric tree links one goal to the drivers that teams can move

*Metric trees*

1. **Goal** weekly card taps
2. **Timetable** scheduled trips
3. **Delivery** 1 − cancellation rate
4. **Demand** taps per departed trip

> **Guardrail.** Complaints per 10,000 taps watch for harm, such as crowding.

#### [day1#tree-kinds] Multiply for rates and volumes, add for segments

*Two kinds of tree*

- **Multiplicative.** Taps = trips × (1 − cancelled) × taps per trip. Log changes add.
- **Additive.** Taps = North + Central + East. Day 3 drills down this way.

> **Use both.** Multiply to find which driver moved; add to find where.

#### [day1#tree-two-weeks] Taps fell 8.5%: the timetable explains almost all of it

*The tree on two weeks*

| Node | Week of 13 Sep | Week of 20 Sep | Change |
| --- | --- | --- | --- |
| Taps (goal) | 19,826 | 18,146 | -8.5% |
| Scheduled trips | 1,950 | 1,794 | -8.0% |
| 1 − cancellation rate | 97.0% | 97.7% | +0.8% |
| Taps per departed trip | 10.48 | 10.35 | -1.3% |

#### [day1#guardrail-and-owners] Every node has an owner, and the guardrail has a direction

*Owners on the nodes*

| Node | Owner |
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
- Without a guardrail, a tree rewards crowding or cut-short trips

#### [day1#agree-with-domain] A KPI is agreed with the team that runs the service, then published

*Agreeing a KPI*

1. **1 · Draft** the analyst writes the eight parts
2. **2 · Domain review** the control centre tests the rule against how buses run
3. **3 · Agree** the owner signs; a disagreement becomes two metrics
4. **4 · Register** who agreed, when, next review

> **What goes wrong.** A KPI the analyst publishes alone becomes a fourth on-time figure.

#### [day1#nbia-kpis] The NDMO standards ask for analytics KPIs, measured and registered

*The national standard*

- The Business Intelligence and Analytics domain has **5 controls** and **10 specifications**
- It asks for prioritised use cases, validated outcomes, KPIs and a register
- The governed catalogue is that register

- **For this course.** Each dashboard is a use case: validate it and record its metrics with their owners.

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

- **Diagnose before you debug.** Grain, rule, filter or period, before a bug.
- **One name, one meaning.** Eight parts, agreed with the owner; gross and net are two metrics.
- **Ratios and distinct counts.** Ratio of sums; distinct counts are never summed.

#### [day1#next] Day 2: Model once

*Next*

Tomorrow the catalogue becomes a star schema and a semantic model. Day 2 starts from the supplied catalogue.
