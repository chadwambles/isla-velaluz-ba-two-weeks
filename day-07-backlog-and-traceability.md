# Day 7: Decide what goes first

**Capabilities shown:** prioritize a backlog or competing requests (28% of 201 postings), maintain requirements traceability (20%).

**Deliverables:** an ordered backlog with a release line, a dependency map, and a traceability matrix ([`traceability-matrix.csv`](eplc/traceability-matrix.csv)).

## How the order was decided

Three rules, applied in this order.

1. **Dependencies first.** If B cannot be built or tested without A, A goes above B whatever its priority label says.
2. **Then MoSCoW.** Musts above Shoulds above Coulds, using the priorities agreed on day 5.
3. **Then evidence.** Between two items of the same priority, the one with more guests behind it goes first. The evidence column says where the number comes from.

Size is a T-shirt size and is my first guess only. The team that builds it owns the estimate.

## The backlog

| Order | Item | Priority | Size | Depends on | Evidence |
|---|---|---|---|---|---|
| 1 | EN-2 Name one source of truth for ride status | Must | S | A decision | Feed and log disagree 5% of the time (day 2) |
| 2 | EN-1 Capture the moment a ride starts loading | Must | L | EN-2 | 89% of reopening times are rounded (day 2) |
| 3 | US-7 Record requests and notifications | Must | M | None | Without it the pilot cannot be measured |
| 4 | US-1 Ask to be told when a ride reopens | Must | M | EN-2 | 2,021 complaints, 2,508 survey comments |
| 5 | US-2 Be told when the ride is taking guests again | Must | L | EN-1, US-1 | The request itself |
| 6 | US-3 Wait for every hold to clear | Must | M | US-2 | 72 overlapping fault and lightning closures (day 2) |
| 7 | US-5 Cancel a request, expire at park close | Must | S | US-1 | Scope, day 1 |
| 8 | US-6 Script, help article and complaint category | Must | S | US-1 | 26.5% of these complaints are forwarded with no owner |
| | **Release 1 ends here** | | | | |
| 9 | US-4 Tell me if it will not reopen today | Should | M | US-2 | Guest Services request. No count in the data |
| 10 | US-8 Follow more than one ride | Could | S | US-2 | 62% of closures start between 1pm and 4pm, when many rides close at once |
| 11 | US-9 Send alerts in waves | Could | M | US-2, US-7 | Day 4 found no rush. Kept as a safeguard |

### Not on the backlog yet

| Item | Why it is parked | What would move it |
|---|---|---|
| Status for El Faro Lighthouse Climb (DR-3) | 288 complaints, but no feed and no closures on record | Park Operations confirms how its closures are captured |
| Status for 11 other attractions (DR-4) | No feed, and no alert complaint names any of them | A source for their status, and a reason to want it |
| Expected reopening time (FR-10) | Lightning cannot be predicted | Nothing planned |

## Why this order, in plain words

**Two enablers and a logging story come before anything a guest sees.** That is the opposite of what a demo wants, and it is the main thing day 2 changed. If US-1 and US-2 were built first on today's data, the alert would be up to 15 minutes late and nobody could measure it.

**US-7 is third, not last.** Measurement stories tend to slide to the end and then get cut. Putting it before the feature means the first test alert is already being recorded.

**US-3 is a Must even though it affects few closures.** Only 12 of 2,568 closures in 2025 had overlapping holds. But when it goes wrong, a guest is sent across the park to a ride that is still shut, which is worse than no alert. Low frequency, high cost.

**US-4 is the first thing after the line.** It is the strongest Should. It was left out of release 1 because it needs Park Operations to start marking rides "closed for the day", which is a process change on their side, not only software.

## Dependencies

```mermaid
flowchart LR
    EN2[EN-2 Source of truth] --> EN1[EN-1 Capture loading time]
    EN2 --> US1[US-1 Ask to be notified]
    EN1 --> US2[US-2 Reopening alert]
    US1 --> US2
    US1 --> US5[US-5 Cancel and expire]
    US1 --> US6[US-6 Guest Services script]
    US2 --> US3[US-3 Wait for every hold]
    US7[US-7 Record events] --> US9[US-9 Waves]
    US2 --> US4[US-4 Closed for the day]
    US2 --> US8[US-8 Several rides]
    US2 --> US9
```

EN-2 sits at the root. It is a decision, not a build, and everything waits on it. That makes it the first thing to chase on Monday.

## Traceability matrix

One row per requirement, read left to right: why it exists, what delivers it, how it will be tested, and how success is measured. Test case IDs are reserved here and written on day 9.

| Requirement | Source | Priority | Delivered by | Test cases | KPI |
|---|---|---|---|---|---|
| BR-1 Know a ride reopened without returning | Complaints, day 3 | Must | US-1, US-2 | TC-1.x, TC-2.x | K1, K4 |
| BR-2 Know a ride will not reopen | Guest Services | Should | US-4 | TC-4.x | K1 |
| BR-3 An answer for Guest Services | Guest Services, day 3 | Must | US-6 | TC-6.x | K5 |
| BR-4 Measure use and effect | Product Manager | Must | US-7 | TC-7.x | K2, K3 |
| FR-1 Opt in on a closed ride | Product Manager | Must | US-1 | TC-1.1 to 1.4 | K3 |
| FR-2 Push when taking guests | Complaints | Must | US-2 | TC-2.1 | K1 |
| FR-3 Wait for every hold | Day 2, query 5 | Must | US-3 | TC-3.1 to 3.3 | K2 |
| FR-4 Alert on loading, not hold lifted | Park Operations | Must | EN-1, US-2 | TC-2.2 | K2 |
| FR-5 Closed for the day | Guest Services | Should | US-4 | TC-4.1 to 4.3 | K1 |
| FR-6 Include posted wait | Day 4, query 6 | Should | US-2 | TC-2.3 | K4 |
| FR-7 Cancel and expire | Scope | Must | US-5 | TC-5.1 to 5.3 | K3 |
| FR-8 Several rides | Complaints | Could | US-8 | TC-8.x | K3 |
| FR-9 Waves | Park Operations | Could | US-9 | TC-9.x | K4 |
| FR-10 Expected reopening time | Scope | Won't | None | None | None |
| NFR-1 Within 2 minutes | Day 2, query 6 | Must | US-2, US-4 | TC-2.1, TC-4.1 | K2 |
| NFR-2 Accessible | Accessibility Services | Must | US-1, US-2 | TC-1.5, TC-2.5 | None |
| NFR-3 Many rides reopening at once | Day 4, query 2 | Must | US-2 | TC-L.1 | K2 |
| NFR-4 Timestamped records | Day 2, query 4 | Must | US-7 | TC-7.1 to 7.4 | K2, K3 |
| DR-1 Loading time to the minute | Day 2, query 4 | Must | EN-1 | TC-E.1 | K2 |
| DR-2 One source of truth | Day 2, query 8 | Must | EN-2 | TC-E.2 | None |
| DR-3 Status for El Faro | Day 2, query 9 | Should | Parked | None | K1 |
| DR-4 Status for 11 other attractions | Day 2, query 7 | Could | Parked | None | None |

### The KPIs the last column points to

| ID | KPI | 2025 baseline | Source |
|---|---|---|---|
| K1 | Alert complaints per 1,000 closures | 165 | Backlog analysis |
| K2 | Share of notifications sent within 2 minutes | Not measured. Needs US-7 | New |
| K3 | Requests per closure | Not measured. Needs US-7 | New |
| K4 | Riders in the hour after reopening, as % of normal | 67% | Day 4, query 6 |
| K5 | Share of alert complaints forwarded to another team | 26.5% | Backlog analysis |

These five are what the Tableau dashboard shows on day 8.

## What the matrix caught

Building it found two gaps, which is what it is for.

- **NFR-2 (accessibility) has no KPI.** It is tested but never measured after launch. Worth raising with the Accessibility Services Lead.
- **DR-3 (El Faro) has a KPI but no delivery.** K1 will keep counting El Faro complaints while nothing is being built to reduce them. If El Faro stays parked, K1 should be reported with and without it, or release 1 will look less effective than it is.

## What a new analyst gets wrong on day 7

I ordered the backlog by priority label and put the two enablers at the bottom, because nobody had called them a Must out loud. The dependency map fixed that in about a minute. Drawing what blocks what is quicker than arguing about what matters most.
