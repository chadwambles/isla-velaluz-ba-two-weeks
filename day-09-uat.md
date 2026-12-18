# Day 9: Plan how it gets tested

**Capabilities shown:** plan and coordinate UAT (34% of 201 postings), design test cases and scripts (25%), query data with SQL (35%).

**Deliverables:** a UAT plan, 30 test cases ([`test-cases.csv`](test-cases.csv)), and SQL that picks real closures to test against ([`sql/day-09-test-data.sql`](../sql/day-09-test-data.sql)).

## What UAT is for here

System testing asks whether the software does what the stories say. User acceptance testing asks a different question: do the people who have to live with it agree it solves their problem? So the testers are not engineers. They are Guest Services staff, a Park Operations duty manager, and guests who use accessibility services.

## Scope

| In UAT for release 1 | Not in this round |
|---|---|
| US-1, US-2, US-3, US-5, US-6, US-7 | US-8 Follow several rides (Could) |
| EN-1 and EN-2, the two enablers | US-9 Alerts in waves (Could) |
| NFR-3, many rides reopening at once | El Faro and the 11 attractions with no feed (parked) |
| US-4 Closed for the day, if it is built in time | |

US-4 has test cases written so it can be added without replanning.

## Who tests what

| Tester | Test cases | Why them |
|---|---|---|
| Two Guest Services team members | US-1, US-2, US-5, US-6 | They will explain it to guests every day |
| Park Operations duty manager | US-3, US-4, EN-1 | Only Operations can say when a ride is really loading |
| Two guests who use accessibility services, with the Accessibility Services Lead | TC-1.5, TC-2.5, and all of US-1 and US-2 with their own devices | The complaints show these guests are hit hardest |
| Product Manager | US-7 | He owns the KPIs the records feed |
| App Engineering | TC-L.1, EN-2 | Load and system agreement need their tools |
| Business analyst | Runs the sessions, logs results, triages defects | |

## Entry and exit criteria

**UAT starts when:**
- EN-2 is decided and EN-1 is working in the test environment.
- System testing has passed for every release 1 story.
- The test environment can open and close rides on demand.
- Testers have the test app on their own phones.

**UAT is finished when:**
- Every Must test case has been run.
- No severity 1 or severity 2 defect is open.
- The Product Manager and the Director of Park Operations have signed off.

| Severity | Meaning | Example |
|---|---|---|
| 1 | A guest is told something false | An alert says a ride is open when it is not |
| 2 | The feature does not do its job | No alert arrives, or it arrives after 10 minutes |
| 3 | It works, with friction | The alert opens the home page and not the ride |
| 4 | Cosmetic | A typo in the notification |

Severity 1 is defined by harm to the guest, not by how hard the bug is to fix. An alert that sends someone across the park to a closed ride is worse than no alert.

## Test data: real closures, picked with SQL

Made-up scenarios test what the team imagined. Real closures test what happens. The queries in [`day-09-test-data.sql`](../sql/day-09-test-data.sql) pull five kinds of closure from 2025 to replay in the test environment.

| Scenario | Real example from 2025 | Tests | How often in 2025 |
|---|---|---|---|
| Two holds at once | Ojo de la Tormenta, 3 June. Lightning from 4:20pm to 7:30pm, and a mechanical fault from 6:28pm to 7:48pm | TC-3.1 to 3.3 | 12 closures |
| Many rides reopening together | Punta Tormenta, 14 rides at the same logged time, on several days | TC-L.1 | 135 times with 10 or more rides |
| A very short closure | Song of the Sirena, 17 August, 2 minutes | TC-2.1, TC-2.6 | 130 closures under 30 minutes |
| A very long closure | El Remolino, 31 December, 7 hours 37 minutes | TC-2.1, TC-5.1 | 182 closures of 3 hours or more |
| Closed until the park shut | El Remolino, 11 February, down from 5:27pm to a 7pm close | TC-4.1, TC-5.2 | 144 closures |

Three things these turned up.

**The Ojo de la Tormenta closure is the exact case US-3 exists for.** The lightning hold ended at 7:30pm. The ride was still down for a fault until 7:48pm. An alert tied to the lightning hold would have sent guests back 18 minutes early.

**144 closures ran until the park closed.** On day 7 the evidence for US-4 (tell me it will not reopen today) was "no count in the data". There is one now: about 1 closure in 18. That strengthens the case for moving US-4 into release 1, and the backlog note has been updated.

**"Fourteen rides at once" needs a caveat.** Day 2 showed reopening times are rounded to the half hour, so rides logged as reopening together may really have reopened a few minutes apart. The load test uses fourteen anyway. Testing the worst case the data allows is the safe reading.

## The test cases

30 test cases, each one acceptance criterion from day 6 turned into something a tester can do and check. The IDs are the ones reserved in the traceability matrix on day 7.

| Group | Test cases | Type |
|---|---|---|
| EN-1, EN-2 | TC-E.1, TC-E.2 | Data |
| US-1 Ask to be notified | TC-1.1 to 1.5 | Functional, accessibility |
| US-2 Reopening alert | TC-2.1 to 2.6 | Functional, accessibility |
| US-3 Wait for every hold | TC-3.1 to 3.3 | Functional |
| US-5 Cancel and expire | TC-5.1 to 5.3 | Functional |
| US-6 Guest Services | TC-6.1 to 6.3 | Process |
| US-7 Records | TC-7.1 to 7.4 | Data |
| Load | TC-L.1 | Load |
| US-4 Closed for the day | TC-4.1 to 4.3 | Functional, if built |

Four written out in full. The rest are in the CSV in the same form.

**TC-2.1 Alert arrives within 2 minutes** (US-2, Must)
- Given: the guest has an active request for a closed ride.
- When: the ride starts loading guests.
- Then: a push notification arrives within 2 minutes of the recorded loading time.
- Data: replay the Song of the Sirena and El Remolino closures, so both a 2 minute and a 7 hour closure are covered.

**TC-2.2 No alert during empty test cycles** (US-2, Must)
- Given: the guest has an active request and the lightning hold has lifted.
- When: the ride is running empty cycles and is not yet loading.
- Then: no notification has been sent.
- Tester: Park Operations duty manager, who confirms when loading really starts.

**TC-3.1 No alert while a second hold is open** (US-3, Must)
- Given: a ride has a lightning hold and a mechanical fault open at once, and the guest has an active request.
- When: the lightning hold is cleared but the fault is still open.
- Then: no notification is sent and the app still shows temporarily closed.
- Data: replay Ojo de la Tormenta, 3 June.

**TC-L.1 Fourteen rides reopen at once** (NFR-3, Must)
- Given: fourteen rides in one park are closed, each with 200 active requests.
- When: all fourteen start loading within the same minute.
- Then: every notification is sent within 2 minutes and none is duplicated.
- Why 200: the most guests in line at a single closure in 2025 was 224.

## Schedule

| Day | Session | Who |
|---|---|---|
| 1 | Walkthrough of the feature and the test app. Dry run of three test cases | Everyone |
| 2 | US-1, US-2, US-5 on testers' own phones | Guest Services, accessibility testers |
| 3 | US-3, EN-1, US-4 with replayed closures | Park Operations |
| 4 | US-6 role play, US-7 record checks, load test | Guest Services, Product Manager, Engineering |
| 5 | Retest of fixed defects, sign-off meeting | Everyone |

## What a new analyst gets wrong on day 9

I wrote every test case with a made-up ride and a tidy 30 minute closure. They all would have passed. The cases worth running came from asking the data for its awkward days: two holds at once, a 2 minute closure, a ride that never came back. If the test data is easier than real life, UAT only proves the demo works.
