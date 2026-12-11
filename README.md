# Call Center Performance Analytics \| Power BI

> **From raw call records to operational insight.**\
> An end-to-end Power BI project exploring call volume, answer
> performance, resolution, agent performance, customer satisfaction, and
> team benchmarking.

![Power
BI](https://img.shields.io/badge/Power%20BI-Analytics-F2C811?logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/ETL-Power%20Query-217346)
![DAX](https://img.shields.io/badge/Measures-DAX-512BD4)
![Dataset](https://img.shields.io/badge/Records-5%2C000-118DFF)

------------------------------------------------------------------------

## Project overview

This project analyzes a call-center dataset containing **5,000 call
records** from **January 1 to March 31, 2021**.

The objective was to build a practical business-intelligence solution
for two audiences:

1.  **Management:** monitor call-center demand, accessibility,
    resolution outcomes, agent performance, topic-level patterns, and
    customer satisfaction.
2.  **Agents:** review individual performance and compare selected KPIs
    with the call-center benchmark.

The project was built as a learning and portfolio exercise using Power
BI Desktop. The report files are intended to be opened locally;
publishing and cloud-based sharing were not part of the delivered
workflow.

## Business questions

The analysis was designed around questions such as:

-   How many calls entered the center, and how did volume change over
    time?
-   What proportion of calls were answered versus unanswered?
-   Are there particular dates or hours with weaker answer rates?
-   Which topics generate the highest call volume?
-   Which topics have the lowest resolution performance?
-   How do resolution outcomes change over time?
-   Which agents resolve the greatest number of calls?
-   Which agents have the strongest resolution rate?
-   Which agents have the fastest and slowest average answer speed?
-   What are the fastest and slowest recorded answer times, and where
    did they occur?
-   How long do answered calls typically last?
-   Which topics have the lowest customer satisfaction?
-   Does answer speed appear associated with satisfaction?
-   Does resolution status appear associated with satisfaction?
-   Are longer conversations associated with better resolution?
-   Do agent rankings change over the reporting period?
-   What does the upper tail of customer waiting time look like?
-   Where should management investigate first?

## Dataset

**Source file:** `PWC Dataset.xlsx`\
**Worksheet:** `Source Data` (the source worksheet name includes a
trailing space)

  Attribute                               Value
  ------------------ --------------------------
  Call records                            5,000
  Unique Call IDs                         5,000
  Agents                                      8
  Topics                                      5
  Reporting period     2021-01-01 to 2021-03-31
  Answered calls                          4,054
  Unanswered calls                          946

### Fields used

  Field                          Description
  ------------------------------ ---------------------------------
  `Call Id`                      Unique identifier for a call
  `Agent`                        Agent assigned to the call
  `Date`                         Call date
  `Time`                         Call time
  `Topic`                        Call topic/category
  `Answered (Y/N)`               Whether the call was answered
  `Resolved`                     Resolution outcome
  `Speed of answer in seconds`   Recorded wait before answer
  `AvgTalkDuration`              Call talk duration
  `Satisfaction rating`          Customer rating on a 1--5 scale

### Data preparation notes

-   Confirmed the call-level grain: one row represents one call.
-   Checked that `Call Id` is unique across the 5,000 records.
-   Prepared date, time, hour, agent, and topic fields for analysis.
-   Converted the talk-duration field into a usable
    duration/numeric-seconds representation for calculations and
    visuals.
-   Preserved missing answer-speed, talk-duration, and satisfaction
    values for unanswered calls as **not applicable** rather than
    replacing them with zero.
-   Validated row counts and key categories after transformation.

**Important:** the three fields above are blank for the 946 unanswered
calls. Their blanks are expected from the source data and should not be
interpreted as zero-second waits, zero-length conversations, or zero
satisfaction.

## Data model

The model uses a star-schema approach for the call-level analysis.

### Core tables

-   `fact_calls` --- call-level fact table; one row per call.
-   `dim_date` --- date attributes for time-based analysis.
-   `dim_agent` --- agent lookup.
-   `dim_topic` --- topic lookup.
-   `dim_clock` --- hour/time attributes for time-of-day analysis.
-   `fact_callcenter_benchmark` --- pre-aggregated all-team benchmark
    values used by the agent report to compare an individual agent with
    the call center.

### Model design principles

-   Dimension tables filter the call-level fact table.
-   Keep the call-level fact grain intact for individual call analysis.
-   Use a separate benchmark aggregation for team-wide comparison in the
    employee report, rather than calculating a team benchmark from a
    fact table already filtered by agent-level RLS.
-   Apply the same date and topic selections to the agent metric and the
    corresponding benchmark metric so the comparison is like-for-like.
-   Validate relationships, filter direction, and benchmark aggregation
    grain before relying on the comparison.

The benchmark table is an aggregate, not a replacement for the original
call-level fact table. It supports team comparisons; detailed call-level
analysis remains on `fact_calls`.

## Dashboard previews

### Management dashboard

<p align="center">
  <img src="screenshots/management-dashboard.png" alt="Call Center Management Dashboard" width="100%">
</p>

### Agent dashboard

<p align="center">
  <img src="screenshots/agent-dashboard.png" alt="My Agent Performance Hub Dashboard" width="100%">
</p>

## Report pages

### 1. Management --- Call Center Performance Command Center

The management report brings together:

-   Total, answered, and unanswered/rejected call volume.
-   Answer rate and resolution measures.
-   Average answer speed and average talk duration.
-   Customer satisfaction and rating distribution.
-   Daily call-volume trends.
-   Call outcomes.
-   Topic-level call volume and performance.
-   Agent performance table and OVR-style performance index.

### 2. Employee --- My Agent Performance Hub

The employee report is designed around an agent's own performance:

-   Personal call volume and answered/unanswered calls.
-   Answer rate and resolution measures.
-   Average answer speed.
-   Average talk duration.
-   Average satisfaction.
-   Daily call-volume trend.
-   Monthly resolution trend.
-   Answer-speed distribution, including average, median, and P90.
-   Fastest and slowest recorded call examples.
-   Personal performance versus call-center benchmark.
-   Time-of-day patterns.
-   Customer satisfaction distribution.

The employee experience is intended to use dynamic Row-Level Security
(RLS), so each agent sees their own call-level data. The benchmark
values are sourced separately so that agent-level filtering does not
accidentally turn the team benchmark into the same agent's numbers.

> **Security note:** hiding a report page is not a security boundary.
> RLS must be configured and tested against real user identities in the
> Power BI environment before distributing employee-level reports. This
> repository documents the intended design; it does not claim that cloud
> RLS deployment has been completed.

## KPI definitions

The project distinguishes between call accessibility and resolution
outcomes. These denominators matter.

  -----------------------------------------------------------------------
  KPI                                 Definition
  ----------------------------------- -----------------------------------
  Total Calls                         Count of unique call IDs

  Answered Calls                      Count of calls marked answered

  Unanswered Calls                    Count of calls not answered

  Answer Rate                         Answered Calls ÷ Total Calls

  Unanswered Rate                     Unanswered Calls ÷ Total Calls

  Resolved Calls                      Count of calls marked resolved

  Resolution Share of All Calls       Resolved Calls ÷ Total Calls

  Resolution Rate Among Answered      Resolved Calls ÷ Answered Calls
  Calls                               

  Average Answer Speed                Average recorded answer speed, in
                                      seconds

  P90 Answer Speed                    90th percentile of recorded answer
                                      speed

  Average Talk Duration               Average talk duration for calls
                                      with a duration observation

  Average Satisfaction                Average customer rating on a 1--5
                                      scale
  -----------------------------------------------------------------------

### A denominator distinction worth calling out

The dashboard's displayed **Resolved Rate** in the supplied screenshots
is calculated as:

`Resolved Calls / Total Calls`

This is the share of all incoming calls that ended resolved. With the
dataset, this is **72.92%**.

For evaluating resolution effectiveness among calls that actually
reached an agent, use:

`Resolved Calls / Answered Calls`

This is **89.94%**.

Both are valid measures, but they answer different questions. Label them
clearly and do not compare one against the other as if they were the
same KPI.

## Key findings

The following findings are calculated from the supplied dataset.

### Overall performance

  Metric                                                                Result
  -------------------------------------- -------------------------------------
  Total calls                                                            5,000
  Answered calls                                                         4,054
  Unanswered calls                                                         946
  Answer rate                                                           81.08%
  Unanswered rate                                                       18.92%
  Resolved calls                                                         3,646
  Resolution share of all calls                                         72.92%
  Resolution rate among answered calls                                  89.94%
  Average answer speed                                           67.52 seconds
  P90 answer speed                                                 114 seconds
  Average talk duration                    224.92 seconds (about 3 min 45 sec)
  Average satisfaction                                                3.40 / 5

### Topic-level signals

-   **Technical Support** had the lowest answer rate at **79.00%**.
-   **Streaming** had the highest topic call volume at **1,022 calls**
    and the lowest resolution rate among answered calls at **88.43%**.
-   **Contract related** had the lowest average satisfaction at
    approximately **3.38 / 5**.

These are investigation signals, not proven root causes. The dataset
does not explain why these differences occurred.

### Agent-level signals

-   **Jim** handled the highest call volume: **666 calls**.
-   **Greg** had the highest resolution rate among answered calls:
    approximately **90.64%**.
-   **Stewart** had the lowest resolution rate among answered calls:
    approximately **88.89%**.

Agent comparisons should be interpreted with call volume, topic mix, and
sample size in mind. A high resolved-call count is a measure of volume,
not automatically a measure of efficiency.

## Tools and skills practiced

-   **Power BI Desktop** --- report development and data modeling.
-   **Power Query** --- data cleaning, transformation, data types, and
    duration handling.
-   **DAX** --- KPI measures, filter context, ranking, time-based
    analysis, and benchmark comparisons.
-   **Data modeling** --- fact/dimension design, grain, relationships,
    and aggregation strategy.
-   **Row-Level Security concepts** --- dynamic agent-level filtering
    and benchmark separation.
-   **Data visualization** --- KPI cards, trend charts, distribution
    charts, comparison visuals, and tables.
-   **Business analysis** --- turning stakeholder questions into
    measurable analysis and recommendations.

## Limitations and responsible interpretation

The source dataset does not contain all the operational context needed
to explain performance differences.

It does **not** provide:

-   Agent staffing schedules or shift rosters.
-   Queue-entry timestamps or full queue-event history.
-   Service-level targets or formal SLA definitions.
-   Occupancy or utilization inputs.
-   Repeat-contact identifiers or case complexity.
-   Customer comments or verbatim feedback.

Therefore, this analysis cannot prove understaffing, agent utilization,
SLA compliance, root causes, or causal relationships. For example, a
relationship between answer speed and satisfaction should be described
as an association, not causation.



## How to explore the project

1.  Download or clone this repository.
2.  Open the `.pbix` report in Power BI Desktop.
3.  If the source workbook is included, update the source path in Power
    Query to its local location.
4.  Refresh the queries and confirm the row count and KPI totals.
5.  Review the model relationships and measure definitions.
6.  Test employee RLS roles with **View as** before distributing the
    employee report.

The original workbook may be subject to its own licensing or sharing
restrictions. If you do not have permission to redistribute it, keep the
source file out of the public repository and provide instructions for
obtaining an authorized copy.

## Future improvements

-   Add staffing schedules and shift-level capacity analysis.
-   Add queue-entry and answer timestamps for more detailed waiting-time
    analysis.
-   Add repeat-contact and case-outcome data.
-   Add customer comments to understand low satisfaction.
-   Validate the performance-rating weights and minimum sample-size
    rules.
-   Complete end-to-end RLS testing in a properly configured Power BI
    environment.
-   Add automated data-quality checks and refresh validation.

## Final note

This project was built through iteration: checking assumptions,
correcting calculations, reworking the model, testing RLS behavior, and
improving the report design.

The most important outcome was not just the dashboards. It was learning
to protect data grain, define KPIs correctly, understand filter context,
and connect analysis to business questions.

------------------------------------------------------------------------

**Author:** Achraf Noui \
**Project:** Call Center Performance Analytics\
**Tools:** Power BI Desktop · Power Query · DAX · Excel
