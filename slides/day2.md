---
course: "Metrics, Semantic Models and Dashboards"
code: "DS-307"
version: "2027.5.0"
deck: "day2"
day: 2
language: "en"
view: "trainee"
source: "https://sdaiaacademy.github.io/ds-307/slides/day2.html"
---

# Metrics, Semantic Models and Dashboards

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
