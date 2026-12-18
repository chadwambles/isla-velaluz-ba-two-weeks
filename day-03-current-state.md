# Day 3: Map how it works today

**Capabilities shown:** map processes and build flow diagrams (33% of 201 postings), model current state (20%).

**Deliverable:** the current-state process map below, with the pain points marked and evidence for each.

## How I built it

From three sources: the conversations on day 1 (simulated, see the note there), the closure log and status feed profiled on day 2, and what guests wrote in complaints. Where a step comes from a conversation and not from data, the map says so.

## What happens when a ride closes today

```mermaid
flowchart TD
    subgraph OPS[Park Operations]
        A[Lightning hold or fault] --> B[Ride stops loading]
        B --> C[Closure logged]
        C --> D{All holds cleared?}
        D -- no --> D
        D -- yes --> E[Empty test cycles]
        E --> F[Ride takes guests again]
        F --> G[End of closure logged, rounded to the half hour]
    end

    subgraph APP[Guest app]
        H[Status shows temporarily closed]
        I[Status shows operating]
    end

    subgraph GUEST[Guest]
        J[Sees ride is closed]
        K{Wait nearby or leave?}
        L[Waits near the ride]
        M[Leaves the area]
        N[Walks back to check]
        O{Running again?}
        P[Rides]
        Q[Gives up on the ride]
        R[Complains]
    end

    subgraph GS[Guest Services]
        S[Logs complaint under a category]
        T[Apology or explanation]
        U[Forwarded to another team]
        V[No action]
    end

    C -. within 15 minutes .-> H
    F -. within 15 minutes .-> I
    H --> J
    J --> K
    K -- wait --> L
    K -- leave --> M
    L --> O
    M --> N
    N --> O
    O -- yes --> P
    O -- no --> K
    M --> Q
    Q --> R
    N --> R
    R --> S
    S --> T
    S --> U
    S --> V
```

Solid arrows are steps. Dotted arrows are information passing from one lane to another. Notice that nothing crosses from the app back to a guest who has left: the only way to learn a ride has reopened is to look.

## Pain points

| # | Where | What goes wrong | Evidence |
|---|---|---|---|
| 1 | Guest: "walks back to check" | The loop has no exit except walking. Guests repeat it or give up | "We walked back three times to see if it was running again." 2,021 complaints describe this |
| 2 | App: status | It says closed, with nothing about when or whether it will return | "The app only said temporarily closed, with no idea of when." |
| 3 | App: status | Up to 15 minutes behind, and missing for 12 of 49 attractions | Day 2, queries 2.6 and 2.7 |
| 4 | Operations: end of closure | The real reopening moment is not captured | Day 2, query 2.4: 89% of end times are on the half hour |
| 5 | Guest Services: complaint | No category fits, so it is filed under four different ones | 77% of these complaints are outside Mobile App |
| 6 | Guest Services: resolution | Nobody owns the problem | 26.5% forwarded to another team, against 0.1% for other complaints |
| 7 | Guest: "gives up" | Guests leave and do not return, even though most closures are short | 71% of 2025 closures ended within two hours. Day 4 measures what happens after |

## Two things the map made visible

**The gap between "holds cleared" and "taking guests".** Park Operations described empty test cycles before a ride reopens. That step is on the map because of a conversation, and it has no timestamp in any table. If an alert fires on the wrong one of those two moments, guests arrive at a ride that is not loading.

**The complaint is the only feedback path.** Follow the arrows from "gives up": the resort only hears about it if the guest complains, and then the complaint is misfiled. Most guests who give up will not complain at all. So 2,021 is a floor, not a count.

## Open questions carried forward

- How long do the empty test cycles take? No data. Needs Park Operations.
- How many guests give up without complaining? Day 4 tries to size it from ride data.

## What a new analyst gets wrong on day 3

My first draft had one lane: the guest. It was a fine picture of the complaint and no use to anyone who has to change something. Adding the lanes for Operations, the app and Guest Services is what showed where the information stops.
