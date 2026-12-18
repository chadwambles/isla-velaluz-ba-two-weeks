# Day 1: Learn the business, map the stakeholders

**Capability shown:** elicit requirements from stakeholders (named in 44% of 201 business analyst postings).

**Deliverables:** a stakeholder map, interview notes, a problem statement, and a list of what is in and out of scope.

## The brief

The Product Manager for the guest app has a requirement he wants delivered: let guests ask the app to tell them when a closed ride reopens. He has the evidence that guests want it. What he does not have is anything a delivery team can build from. That is the job for these two weeks.

On day 1 a new analyst knows nothing about how the parks run, so the day is for reading and listening, not solving.

## What I read first

| Source | What it told me |
|---|---|
| The earlier backlog analysis | 2,021 complaints ask for this, 77% filed outside the Mobile App category |
| `complaints`, a sample of 50 rows | Guests name the ride, and often say they walked back more than once |
| `ride_downtime`, column list only | Closures have a start, an end and a cause. Worth a proper look on day 2 |
| The resort website, parks and attractions pages | Which rides are outdoors, and so close for lightning |

## Stakeholder map

Who is affected, what they care about, and how much say they have.

| Stakeholder | Role in this work | What they care about | Influence | Interest |
|---|---|---|---|---|
| Product Manager, Guest App | Sponsor. Owns the backlog | A requirement from guests, delivered and measurable | High | High |
| Director of Park Operations | Owns ride status. His teams close and reopen rides | Safety first. No crowd rushing a ride the second it reopens | High | Medium |
| Director of Guest Services | Her teams take the complaints | Something to tell guests besides "check back later" | Medium | High |
| Accessibility Services Lead | Speaks for guests who cannot easily walk back | These guests are hit hardest and must be in testing | Medium | High |
| App Engineering Lead | Builds it | Clear scope, a reliable status signal, no surprise load | High | Medium |
| Guests | Use it | Not wasting the afternoon | Low | High |

How I will work with each:

- **High influence, high interest** (Product Manager): work with daily. He signs off the requirements.
- **High influence, medium interest** (Park Operations, Engineering): keep satisfied. Each can stop this, so their constraints go in early.
- **Medium influence, high interest** (Guest Services, Accessibility): keep informed and use as sources. They know the guests.
- **Guests**: heard through complaints and surveys, since they are not in the room.

## Interview notes

> **Simulated.** Isla Velaluz is fictional, so these conversations did not happen. They are written to be consistent with the data and are here to show how elicitation shapes requirements. Guest quotes further down are real rows from the `complaints` table.

**Product Manager, Guest App. 30 minutes.**
- Wants an opt-in alert, not a broadcast. "If we ping everyone in the park, we have built a stampede."
- Success for him is fewer of these complaints and guests using the feature. He has no target number yet.
- Does not know how ride status reaches the app today. Sent me to Engineering.

**Director of Park Operations. 20 minutes.**
- A ride is not "open" the moment the lightning hold lifts. Crews run empty cycles first. Any alert must wait for the ride to be taking guests.
- Worried about a surge at reopening. Asked whether alerts could go out in waves.
- Mechanical closures are different from weather. Sometimes they do not know when it will come back, or if it will that day.

**Director of Guest Services. 20 minutes.**
- Her staff forward these complaints because there is nobody to send them to. She would like a line they can say.
- Asked for the alert to say something when a ride will not reopen that day, so guests stop waiting.

**Accessibility Services Lead. 15 minutes.**
- For a guest using a wheelchair, "walk back and check" can be a twenty-minute round trip.
- Notifications must work with screen readers and not rely on sound alone.

**App Engineering Lead. 20 minutes.**
- The app already shows open or closed for each ride, so a status signal exists. He is not sure how fresh it is.
- Push notifications are already used for dining reservations. That part is not new.

## What guests say

Three rows from `complaints`, with greetings and sign-offs trimmed:

- "Staff told us to check back later for Tradewind Swings. Check back how? The app only said temporarily closed, with no idea of when."
- "My son uses a wheelchair and we cannot keep crossing the park to check whether Ojo de la Tormenta has reopened. An alert on the phone would solve this."
- "El Faro Lighthouse Climb closed, we left the area, and found out later it reopened ten minutes after."

## Problem statement

When a ride closes temporarily, guests have no way to find out that it has reopened except by walking back to look. Most closures end within two hours, so guests who leave often miss a ride that came back the same day. The request for an alert now appears in 4.6% of all complaints, up from 1.6% in 2018, and nobody in the resort owns it.

## Scope

| In scope | Out of scope |
|---|---|
| Opt-in alert for one ride when it reopens | Predicting when a ride will reopen |
| Telling the guest when a ride will not reopen that day | Virtual queues or a place in line |
| Weather and mechanical closures | Planned refurbishments |
| The guest app, on phones | Signs in the park, staff devices |

## What I do not know yet

Each of these becomes a task for the days ahead.

1. How fresh is the ride status the app shows? (Day 2, with Engineering)
2. How long between a hold lifting and a ride taking guests? (Day 3, with Park Operations)
3. How many guests are near a ride when it closes? That sizes the audience. (Day 4)
4. Is a surge at reopening a real risk, or a worry? (Day 4)

## What a new analyst gets wrong on day 1

I wanted to start writing user stories this afternoon. The requirement looked finished. Twenty minutes with Park Operations added two things the complaint data could never show: a ride is not open when the hold lifts, and a reopening can cause its own problem. Both change what gets built.
