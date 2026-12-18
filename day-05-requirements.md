+# Day 5: Turn needs into requirements

**Capabilities shown:** translate business needs into technical requirements (36% of 201 postings), model current state, future state and the gap (20%).

**Deliverables:** a requirements list with a source for every line, a future-state process map, and a gap table.

## From four days of input to one list

Every requirement below traces to something: a stakeholder conversation (day 1, simulated), a data finding (days 2 and 4), or the process map (day 3). A requirement with no source is an opinion, and those are left out.

Priority uses MoSCoW: Must, Should, Could, Won't (this release).

## Business requirements

| ID | Requirement | Source |
|---|---|---|
| BR-1 | Guests can find out a closed ride has reopened without returning to it | Complaints, 2,021 guests. Day 3 pain point 1 |
| BR-2 | Guests can find out a ride will not reopen that day, so they stop waiting | Director of Guest Services, day 1 |
| BR-3 | Guest Services has an answer to give when a guest asks about a closed ride | Director of Guest Services. Day 3 pain point 6 |
| BR-4 | The resort can measure whether the feature is used and whether complaints fall | Product Manager, day 1 |

## Functional requirements

| ID | Requirement | Priority | Source |
|---|---|---|---|
| FR-1 | On a ride shown as temporarily closed, the guest can choose to be notified when it reopens | Must | BR-1. Product Manager: opt-in, not a broadcast |
| FR-2 | The guest receives a push notification when that ride is taking guests again | Must | BR-1 |
| FR-3 | The notification is sent only when every hold on the ride is cleared | Must | Day 2 finding 2: closures overlap |
| FR-4 | The notification is sent when the ride is loading guests, not when the hold lifts | Must | Director of Park Operations: empty test cycles come first |
| FR-5 | If the ride is closed for the rest of the day, guests who asked are told so | Should | BR-2 |
| FR-6 | The notification includes the current posted wait | Should | Day 4: waits after reopening are under 10 minutes |
| FR-7 | The guest can cancel a request, and requests expire at park close | Must | Scope, day 1 |
| FR-8 | The guest can follow more than one ride at a time | Could | Complaints name several rides on stormy days |
| FR-9 | Operations can switch alerts to go out in waves for a given ride | Could | Director of Park Operations. Day 4 does not support the surge risk, so this is a safeguard, not a default |
| FR-10 | An expected reopening time is shown | Won't | Scope, day 1. Lightning cannot be predicted |

## Non-functional requirements

| ID | Requirement | Priority | Source |
|---|---|---|---|
| NFR-1 | A notification reaches the guest within 2 minutes of the ride loading guests | Must | Day 2 finding 5: today's feed is up to 15 minutes old. Complaints mention reopenings missed by ten minutes |
| NFR-2 | Notifications work with screen readers and do not rely on sound alone | Must | Accessibility Services Lead |
| NFR-3 | The service handles every open ride in a park reopening within the same few minutes | Must | Day 4: 62% of closures start between 1pm and 4pm, and lightning closes many rides at once |
| NFR-4 | Each request, notification and cancellation is recorded with a timestamp | Must | BR-4. Day 2 finding 1: today's log cannot measure timeliness |

## Data requirements

These came out of day 2, and none of them were in the original request.

| ID | Requirement | Priority | Source |
|---|---|---|---|
| DR-1 | The moment a ride starts loading guests after a closure is captured to the minute | Must | Day 2 finding 1: 89% of logged end times are rounded to the half hour |
| DR-2 | One system is named as the source of truth for ride status | Must | Day 2 finding 5: the feed and the log disagree 5% of the time |
| DR-3 | Ride status is available for El Faro Lighthouse Climb | Should | Day 2 finding 4: 288 complaints, no feed, no closures logged |
| DR-4 | Ride status is available for the other 11 attractions without a feed | Could | Day 2 finding 3 |

## Future state

```mermaid
flowchart TD
    subgraph OPS[Park Operations]
        A[Lightning hold or fault] --> B[Ride stops loading]
        B --> C[Closure logged]
        C --> D{All holds cleared?}
        D -- no --> X{Reopening today?}
        X -- yes --> D
        X -- no --> Y[Marked closed for the day]
        D -- yes --> E[Empty test cycles]
        E --> F[Ride takes guests again]
        F --> G[Loading time captured to the minute]
    end

    subgraph APP[Guest app]
        H[Status shows temporarily closed, with Notify me]
        N1[Request saved]
        N2[Push: open now, with posted wait]
        N3[Push: closed for the rest of today]
    end

    subgraph GUEST[Guest]
        J[Sees ride is closed]
        K[Taps Notify me]
        M[Does something else]
        P[Returns and rides]
        Q[Plans around it]
    end

    subgraph GS[Guest Services]
        S[Tells guests to use Notify me]
    end

    C -. within 2 minutes .-> H
    H --> J
    J --> K
    K --> N1
    N1 --> M
    G -. within 2 minutes .-> N2
    Y -.-> N3
    N2 --> P
    N3 --> Q
    S -.-> K
```

## The gap

| Step | Today | Future | Requirement |
|---|---|---|---|
| Learning a ride reopened | Walk back and look | Push notification | FR-1, FR-2 |
| Learning it will not reopen | Never told | Push notification | FR-5 |
| Status freshness | Up to 15 minutes | Within 2 minutes | NFR-1 |
| Reopening time on record | Rounded to the half hour | To the minute | DR-1 |
| Overlapping holds | Each logged separately | Alert waits for all of them | FR-3 |
| Guest Services answer | "Check back later" | "Tap Notify me in the app" | BR-3 |
| Measuring it | Complaints, misfiled | Requests and notifications logged | NFR-4, BR-4 |

## Decisions needed before day 6

Requirements are not finished until someone with authority agrees to them. Three cannot be settled by an analyst.

1. **Source of truth for ride status** (DR-2). Engineering and Park Operations.
2. **El Faro in or out of the first release** (DR-3). Product Manager, once Park Operations says whether its closures can be captured.
3. **The 2 minute target** (NFR-1). Engineering, on whether the feed can run that often.

## What a new analyst gets wrong on day 5

The request was one sentence: tell guests when a ride reopens. I expected about five requirements. There are 22, and the four data requirements are the ones most likely to decide whether this ships. None of them would exist without day 2.
