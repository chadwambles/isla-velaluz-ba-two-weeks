# Two weeks as a business analyst at Isla Velaluz

A day-by-day walkthrough of what a new business analyst does in their first two weeks on one piece of work, from "here is a problem" to "here is something the team can build, test and measure".

Ten working days, ten deliverables, using SQL, Tableau and plain writing.

> **Isla Velaluz is a fictional resort.** The data is real in the sense that matters: 64 connected tables you can query, published at [islavelaluz.com](https://www.islavelaluz.com). The people are invented, and every interview note in this repo is marked as simulated.
>
> **Spoiler note.** This builds on the answer to question 22 of the Isla Velaluz dataset.

## The piece of work

Guests keep asking to be told when a closed ride reopens. An earlier analysis, the [guest app backlog](https://github.com/chadwambles/isla-velaluz-guest-app-backlog), found that request in 2,021 complaints, most of them filed where the app team never looks.

That project found the requirement. This one makes it deliverable.

## The ten days

Each day maps to something business analyst job postings ask for. The percentages are the share of 201 postings that name the capability, from my [jobfit study](https://github.com/chadwambles/jobfit-engine).

| Day | Work | Deliverable | Capability | Postings |
|---|---|---|---|---|
| [1](day-01-stakeholders-and-problem/) | Learn the business, map the stakeholders | Stakeholder map, problem statement | Elicit requirements from stakeholders | 44% |
| [2](day-02-data-profile/) | Find and check the data | SQL data profile, data quality notes | Query data with SQL | 35% |
| [3](day-03-current-state/) | Map how it works today | Current-state process map | Map processes and build flow diagrams | 33% |
| [4](day-04-baseline/) | Size the problem | SQL baseline analysis | Identify and deliver process improvements | 46% |
| [5](day-05-requirements/) | Turn needs into requirements | 22 requirements, future-state map | Translate business needs into technical requirements | 36% |
| [6](day-06-user-stories/) | Write the work up for the team | 9 user stories with acceptance criteria | Write user stories, write acceptance criteria | 33%, 30% |
| [7](day-07-backlog-and-traceability/) | Decide what goes first | Prioritized backlog, traceability matrix | Prioritize a backlog, maintain traceability | 28%, 20% |
| [8](day-08-kpi-dashboard/) | Build the measure of success | Tableau KPI dashboard | Build dashboards | 26% |
| [9](day-09-uat/) | Plan how it gets tested | UAT plan, 30 test cases | Plan and coordinate UAT, design test cases | 34%, 25% |
| [10](day-10-readout/) | Report back | Sponsor readout, decision log | Communicate to technical and non-technical audiences | 17% |

## What the two weeks found

- **The feature cannot be built on today's data.** 89% of reopening times in the closure log are rounded to the half hour, and the status feed behind the app is 15 minutes old. Two pieces of groundwork have to come before anything a guest sees. (Day 2)
- **There is no rush when a ride reopens.** Park Operations worried an alert would send a crowd. The data shows the opposite: rides carry 67% of their normal riders in the first hour back, with a 7 minute wait against a normal 21. (Day 4)
- **The third most requested ride cannot be covered yet.** El Faro Lighthouse Climb has 288 of these complaints, no status feed and no closures on record. (Day 2)
- **One request became 22 requirements.** Four of them are data requirements nobody asked for, and they are the ones most likely to decide whether it ships. (Day 5)
- **A real closure shows why the edge case matters.** On 3 June 2025 a ride's lightning hold ended 18 minutes before a mechanical fault did. An alert tied to the first would have sent guests to a closed ride. (Day 9)

## The dashboard

[Isla Velaluz: Ride Reopening Alerts Baseline](https://public.tableau.com/app/profile/chad.wambles/viz/IslaVelaluzRideReopeningAlertsBaseline/Dashboard1) on Tableau Public. Five KPIs before launch, two of them left empty on purpose because they cannot be measured until the feature exists.

## What is in this repo

| Path | Contents |
|---|---|
| `day-01` to `day-10` | One write-up per day. Each ends with what a new analyst gets wrong that day |
| `day-07-backlog-and-traceability/traceability-matrix.csv` | 22 requirements traced to stories, test cases and KPIs |
| `day-08-kpi-dashboard/data/` | The four tables the dashboard reads |
| `day-09-uat/test-cases.csv` | 30 test cases, ready to use as a run sheet |
| `sql/` | The queries for days 2, 4, 8 and 9 |
| `two-weeks-sql.ipynb` | The same queries as one notebook |
| `run.py` | Runs every SQL file from the command line |

The process maps on days 3, 5 and 7 are written in Mermaid, so GitHub draws them on the page.

## Run the SQL

On Kaggle, open `two-weeks-sql.ipynb` with the [Isla Velaluz dataset](https://www.kaggle.com/datasets/chadwambles/isla-velaluz-resort) attached and choose Run All.

Locally:

```
pip install duckdb pandas
python run.py "path/to/isla-velaluz/full"
```

## Tools

SQL (DuckDB) for the data work, Tableau Public for the dashboard, Markdown and Mermaid for everything written.

## How it was made

I chose the use case, the two-week structure and the deliverables, ran the SQL, and built the dashboard. I worked with Claude, Anthropic's AI model, which drafted the write-ups and queries under my direction. The stakeholder conversations are simulated and labelled as such.

Made by [Chad Wambles](https://www.chadtheanalyst.com). Data licensed CC BY 4.0.
