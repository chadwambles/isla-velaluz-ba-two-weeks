# Day 6: Write the work up for the team

**Capabilities shown:** write user stories (33% of 201 postings), write acceptance criteria (30%).

**Deliverable:** nine user stories and two enabler items, each with acceptance criteria and a link back to the requirements from day 5.

## From requirements to stories

A requirement says what must be true. A story says who wants it and why, in a piece small enough to build and test in one sprint. The 22 requirements from day 5 become 9 stories and 2 enablers, because several requirements describe the same moment from different angles. The reopening alert, for example, carries four requirements on its own.

Each story follows the same pattern:

- **As a** (who), **I want** (what), **so that** (why).
- **Acceptance criteria** in Given, When, Then form, so a tester can turn each one into a test case on day 9.
- **Traces to** the requirement IDs it satisfies.

## Epic: Ride reopening alerts

### Enablers first

Two things have to exist before any story can be built. They are not user stories, because no guest ever sees them, but the work is real and day 2 is the reason they are known.

**EN-1. Capture the moment a ride starts loading guests**
The closure log rounds reopening times to the half hour. The alert needs the real minute.
- Done when: every closure in the test environment records a loading-resumed time to the minute, and it is later than or equal to the time the last hold cleared.
- Traces to: DR-1, FR-4.

**EN-2. Name one source of truth for ride status**
The status feed and the closure log disagree 5% of the time.
- Done when: Engineering and Park Operations have agreed in writing which system the alert listens to, and the other is reconciled to it daily.
- Traces to: DR-2.

### US-1. Ask to be told when a ride reopens

**As a** guest looking at a ride that is temporarily closed,
**I want** to ask the app to notify me when it reopens,
**so that** I can go and do something else without missing it.

Acceptance criteria:
1. **Given** a ride shows as temporarily closed, **when** I open its page, **then** I see a "Notify me" control.
2. **Given** a ride is operating, **when** I open its page, **then** I do not see the control.
3. **Given** I tap "Notify me", **when** the request is saved, **then** the control changes to show that I will be notified, and I can see this the next time I open the page.
4. **Given** I have not allowed notifications for the app, **when** I tap "Notify me", **then** I am asked to allow them and told the alert cannot be sent without it.
5. **Given** I use a screen reader, **when** I reach the control, **then** it is announced with the ride name and its state.

Traces to: FR-1, NFR-2, BR-1. Priority: Must.

### US-2. Be told when the ride is taking guests again

**As a** guest who asked to be notified,
**I want** a push notification when the ride is loading guests,
**so that** I can head back knowing it is open.

Acceptance criteria:
1. **Given** I asked to be notified for a ride, **when** that ride starts loading guests, **then** I receive a push notification within 2 minutes.
2. **Given** the lightning hold has lifted but the ride is still running empty test cycles, **when** I check my phone, **then** I have not been notified yet.
3. **Given** the notification arrives, **when** I read it, **then** it names the ride and shows the current posted wait.
4. **Given** the notification arrives, **when** I tap it, **then** the app opens on that ride's page.
5. **Given** my phone is silenced, **when** the notification arrives, **then** it is still shown on screen and does not rely on sound.
6. **Given** I have been notified, **when** the ride closes again later, **then** I am not notified a second time unless I ask again.

Traces to: FR-2, FR-4, FR-6, NFR-1, NFR-2, BR-1. Priority: Must.

### US-3. Do not tell me it is open while another hold is active

**As a** guest who asked to be notified,
**I want** the alert to wait until every reason for the closure is cleared,
**so that** I am not sent to a ride that is still closed.

Acceptance criteria:
1. **Given** a ride has a mechanical fault and a lightning hold at once, **when** the lightning hold lifts but the fault is open, **then** no notification is sent.
2. **Given** the same ride, **when** the last open hold is cleared and the ride starts loading, **then** one notification is sent.
3. **Given** a second hold starts before the first has ended, **when** the first ends, **then** the ride still shows as temporarily closed in the app.

Traces to: FR-3. Priority: Must.

### US-4. Tell me if it will not reopen today

**As a** guest who asked to be notified,
**I want** to be told if the ride is closed for the rest of the day,
**so that** I can stop waiting and plan around it.

Acceptance criteria:
1. **Given** I asked to be notified, **when** Park Operations marks the ride closed for the day, **then** I receive a notification saying so within 2 minutes.
2. **Given** I received that notification, **when** I open the ride's page, **then** it shows closed for today and the "Notify me" control is gone.
3. **Given** a ride is marked closed for the day, **when** it reopens after all, **then** guests who had asked are not notified, and the page shows it as operating.

Traces to: FR-5, BR-2. Priority: Should.

*Criterion 3 is a question as much as a rule. Park Operations should say whether a ride marked closed for the day ever reopens. If it does, this needs another look.*

### US-5. Cancel a request, and do not carry it into tomorrow

**As a** guest who asked to be notified,
**I want** to cancel the request, and for it to end by itself at park close,
**so that** I do not get an alert I no longer want.

Acceptance criteria:
1. **Given** I asked to be notified, **when** I tap the control again, **then** the request is cancelled and I am not notified.
2. **Given** I asked to be notified and the ride has not reopened, **when** the park closes, **then** the request expires and nothing is sent.
3. **Given** a request expired yesterday, **when** the ride closes and reopens today, **then** I am not notified.

Traces to: FR-7. Priority: Must.

### US-6. Give Guest Services something to say

**As a** Guest Services team member,
**I want** a short script and a help article about reopening alerts,
**so that** I can tell a guest what to do instead of "check back later".

Acceptance criteria:
1. **Given** the feature is live, **when** a guest asks about a closed ride, **then** the team member has an approved line that points to "Notify me".
2. **Given** a ride has no status feed, **when** a guest asks about it, **then** the script says alerts are not available for that attraction and gives the alternative.
3. **Given** a complaint is about not knowing a ride reopened, **when** it is logged, **then** there is a category for it, so it is no longer filed under four different ones.

Traces to: BR-3. Priority: Must.

*This story has no code in it. It is here because the process map on day 3 showed the complaint desk is part of the problem, and a feature the front line does not know about will not change what guests are told.*

### US-7. Record enough to know if it worked

**As the** Product Manager for the guest app,
**I want** every request, notification and cancellation recorded with a timestamp,
**so that** I can see whether guests use it and whether alerts arrive on time.

Acceptance criteria:
1. **Given** a guest makes, cancels or lets a request expire, **when** it happens, **then** one record is written with the ride, the action and the time.
2. **Given** a notification is sent, **when** it is sent, **then** a record holds the time the ride started loading and the time the notification went out.
3. **Given** a month of records, **when** I query them, **then** I can calculate requests per closure and the share of notifications sent within 2 minutes.
4. **Given** these records, **when** they are stored, **then** they hold no more about the guest than the app already keeps.

Traces to: NFR-4, BR-4. Priority: Must.

### US-8. Follow more than one ride

**As a** guest on a stormy afternoon,
**I want** to ask for alerts on several rides at once,
**so that** I can go to whichever reopens first.

Acceptance criteria:
1. **Given** I have a request on one ride, **when** I tap "Notify me" on another closed ride, **then** both requests are active.
2. **Given** two of my rides reopen within the same minute, **when** I am notified, **then** I receive one notification that names both.

Traces to: FR-8. Priority: Could.

### US-9. Let Operations send alerts in waves

**As a** Park Operations duty manager,
**I want** to switch a ride's alerts to go out in groups a few minutes apart,
**so that** I can slow arrivals if a reopening ever does cause a crowd.

Acceptance criteria:
1. **Given** waves are switched off for a ride, **when** it reopens, **then** every guest who asked is notified within 2 minutes.
2. **Given** waves are switched on, **when** it reopens, **then** guests are notified in groups, in the order they asked, and the last group within 15 minutes.
3. **Given** waves are on, **when** a notification is recorded, **then** the record shows which wave it was in.

Traces to: FR-9. Priority: Could.

*Day 4 found rides running at 67% of normal in the hour after reopening, so this is a safeguard and is off by default.*

## What is not a story

- **An expected reopening time** (FR-10). Out of scope since day 1.
- **Status for El Faro Lighthouse Climb and the 11 other attractions with no feed** (DR-3, DR-4). These wait on a decision from the Product Manager and an answer from Park Operations. Writing stories for them now would be guessing.
- **Handling every ride in a park reopening at once** (NFR-3). This is a test condition on US-2, and it goes into the UAT plan on day 9.

## Coverage check

Every Must and Should requirement from day 5 should land in a story or an enabler.

| Requirement | Covered by |
|---|---|
| BR-1 | US-1, US-2 |
| BR-2 | US-4 |
| BR-3 | US-6 |
| BR-4 | US-7 |
| FR-1 | US-1 |
| FR-2, FR-4, FR-6 | US-2 |
| FR-3 | US-3 |
| FR-5 | US-4 |
| FR-7 | US-5 |
| NFR-1 | US-2, US-4 |
| NFR-2 | US-1, US-2 |
| NFR-3 | Day 9 test condition |
| NFR-4 | US-7 |
| DR-1 | EN-1 |
| DR-2 | EN-2 |
| DR-3 | Awaiting decision |

The full traceability matrix, with priorities and test cases, is built on day 7.

## What a new analyst gets wrong on day 6

My first version of US-2 had one acceptance criterion: "the guest is notified when the ride reopens". It sounded complete. Then I tried to imagine testing it and could not say what "reopens" meant, how fast was fast enough, or what should happen the second time. The six criteria it has now all came from asking how I would prove it failed.
