# Day 10: Report back

**Capabilities shown:** communicate to technical and non-technical audiences (17% of 201 postings), present findings to leadership.

**Deliverables:** a one-page readout for the sponsor, the same news written for Engineering, and a decision log.

## Why two versions

The Product Manager and the App Engineering Lead need the same facts and will act on different ones. The sponsor needs to know what he is being asked to decide. Engineering needs to know what has to exist before they can start. Sending one document to both means each has to dig for their part.

## Readout for the sponsor

**To:** Product Manager, Guest App
**Subject:** Ride reopening alerts: ready to build, three decisions needed

**Where we are.** Two weeks ago you asked for the reopening alert to be made deliverable. It is. There is an ordered backlog of eight items for a first release, with acceptance criteria, a test plan and a baseline to measure against.

**What we learned that changes the plan**

1. **The alert cannot be built on today's data.** Reopening times are logged to the nearest half hour and the status feed is 15 minutes old. Two pieces of groundwork come first. This is the main reason the first release is eight items and not three.
2. **The rush Park Operations worried about does not show up.** In the hour after a ride reopens it carries 67% of its normal riders, with a 7 minute wait against a normal 21. Guests are not coming back. That is a second benefit of the alert, on top of fewer complaints.
3. **The third most requested ride cannot be covered yet.** El Faro Lighthouse Climb has 288 of these complaints, no status feed, and no closures on record.

**What you are getting in release 1**

- Guests can tap "Notify me" on a closed ride and get a push notification when it is taking guests again.
- The alert waits until every hold is cleared, so nobody is sent to a ride that is still shut.
- Guest Services gets a script and a complaint category for this.
- Every request and alert is recorded, so the two KPIs that do not exist yet can be measured from day one.

**How we will know it worked**

| Measure | Today | After launch |
|---|---|---|
| Alert complaints per 1,000 closures | 165 | Should fall |
| Share of these complaints forwarded to another team | 28.7% | Should fall |
| Riders in the first hour after reopening | 67% of normal | Should rise |
| Notifications sent within 2 minutes | Not measured | New |
| Requests per closure | Not measured | New |

The baseline is on the [dashboard](https://public.tableau.com/app/profile/chad.wambles/viz/IslaVelaluzRideReopeningAlertsBaseline/Dashboard1).

**Three decisions I need from you or through you**

| Decision | Who decides | Why it cannot wait |
|---|---|---|
| Which system is the source of truth for ride status | Engineering and Park Operations | Everything else depends on it |
| Is El Faro in the first release | You, once Park Operations says whether its closures can be captured | 14% of the demand is for this ride |
| Does "closed for the day" move into the first release | You | 144 closures last year ran until the park shut, about 1 in 18 |

**Risks**

- The 2 minute target depends on a faster status feed. If Engineering cannot deliver it, the alert will be late often enough for guests to notice.
- The complaint measure will keep counting El Faro while it is not covered. I recommend reporting it with and without El Faro.
- The rider recovery is a ceiling, not a forecast. Lightning sends some guests home, and no alert brings them back.

**What I am not able to tell you.** What it costs. That needs an estimate from Engineering, and the backlog is ready for them to size.

## The same news for Engineering

**To:** App Engineering Lead
**Subject:** Reopening alerts: backlog ready for sizing, two prerequisites

**Prerequisites, in order**

1. **EN-2, source of truth.** `wait_snapshots` and `ride_downtime` disagree on 5% of 2025 snapshots taken during a logged closure. One has to be authoritative. This is a decision, not a build, and it blocks everything.
2. **EN-1, loading-resumed timestamp.** 89% of `ended_at` values in `ride_downtime` fall on :00 or :30. The alert needs a to-the-minute event for "ride is loading guests", which is later than "hold cleared" because of empty test cycles.

**Things the data says you should design for**

- **Overlapping holds.** 301 pairs across eight years, 12 merged closures in 2025. The trigger is "no open holds and loading resumed", not "this closure row ended".
- **Bursts.** 62% of closures start between 1pm and 4pm, and up to 14 rides in one park share a logged reopening time. The load test is 14 rides with 200 requests each inside one minute.
- **Latency.** The feed is a 15 minute snapshot. NFR-1 asks for a notification within 2 minutes of loading resuming.
- **Coverage.** 12 of 49 attractions have no feed. Only El Faro matters to guests so far.
- **A data anomaly.** About 71,000 boardings in 2025 are timestamped inside a logged closure, three quarters of them in the first 30 minutes. Worth understanding before these timestamps drive anything.

**What is ready for you**

- Stories and acceptance criteria: [day 6](day-06-user-stories.md)
- Order and dependencies: [day 7](day-07-backlog-and-traceability.md)
- Test cases and replayable closures: [day 9](day-09-uat.md)
- The queries behind every number above: the notebooks for [day 2](day-02-data-profile.ipynb), [day 4](day-04-sizing-the-problem.ipynb), [day 8](day-08-build-the-measure-of-success.ipynb) and [day 9](day-09-closures.ipynb)

**What I need from you.** T-shirt sizes checked, a view on the 2 minute target, and half an hour with Park Operations on EN-2.

## Decision log

Decisions made in these two weeks, and the ones still open. A log like this is what stops the same question being reopened in week six.

### Made

| # | Day | Decision | Decided by | Why |
|---|---|---|---|---|
| 1 | 1 | Alerts are opt-in for one ride, not a broadcast | Product Manager | A broadcast to the whole park creates the crowd it is meant to avoid |
| 2 | 1 | Predicting a reopening time is out of scope | Product Manager | Lightning cannot be predicted, and a wrong estimate is worse than none |
| 3 | 2 | Planned refurbishments are excluded from all analysis | Business analyst | A different kind of closure. 129 rows lasting weeks |
| 4 | 4 | Overlapping closures are merged before counting | Business analyst | A ride is back only when every hold is cleared |
| 5 | 5 | The alert fires on loading resumed, not hold cleared | Product Manager, on Park Operations' advice | Empty test cycles come between the two |
| 6 | 5 | Alerts in waves is a Could, off by default | Product Manager | Day 4 found no rush at reopening |
| 7 | 7 | Enablers and logging are built before the guest feature | Product Manager | The feature cannot be on time or measured without them |
| 8 | 8 | The dashboard shows a baseline with no targets | Product Manager | Usage is unknown until the first month of data |
| 9 | 9 | Severity 1 means a guest is told something false | Business analyst, agreed with Product Manager | Sending a guest to a closed ride is worse than no alert |

### Open

| # | Decision | Owner | Needed by | Blocking |
|---|---|---|---|---|
| A | Source of truth for ride status | Engineering and Park Operations | Before sprint 1 | Everything |
| B | El Faro in or out of release 1 | Product Manager | Before sprint 1 | Scope |
| C | "Closed for the day" in release 1 | Product Manager | Before sprint 2 | US-4 |
| D | Is the 2 minute target achievable | Engineering | Before sprint 1 | NFR-1 |
| E | Why boardings are logged during closures | Park Operations | Before UAT | Test data |
| F | How accessibility is measured after launch | Accessibility Services Lead | Before launch | No KPI today |

## What two weeks produced

| Day | Deliverable | Capability | Postings |
|---|---|---|---|
| 1 | Stakeholder map, problem statement | Elicit requirements | 44% |
| 2 | SQL data profile | Query data with SQL, validate data quality | 35%, 19% |
| 3 | Current-state process map | Map processes | 33% |
| 4 | SQL baseline | Identify process improvements | 46% |
| 5 | 22 requirements, future-state map | Translate business needs | 36% |
| 6 | 9 user stories with acceptance criteria | Write user stories, acceptance criteria | 33%, 30% |
| 7 | Prioritized backlog, traceability matrix | Prioritize, maintain traceability | 28%, 20% |
| 8 | Tableau KPI dashboard | Build dashboards | 26% |
| 9 | UAT plan, 30 test cases | Plan UAT, design test cases | 34%, 25% |
| 10 | Two readouts, decision log | Communicate to technical and non-technical audiences | 17% |

## What a new analyst gets wrong on day 10

My first readout walked through the two weeks in order: day 1 we did this, day 2 we found that. It was accurate and it buried the three decisions on the last page. The sponsor does not need the story of the work. He needs to know what is ready, what changed, and what he has to decide, in that order, in the first half page.
