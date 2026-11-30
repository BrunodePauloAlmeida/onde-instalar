# Roadmap

## Where this is going

One engine that takes Rio's street network, the city's population and a siting question, and returns a plan with its travel-time coverage, its average distance or its queue waits, and a proof of how far it can be from the best plan. Small instances are solved exactly; the whole city is solved with heuristics whose gap to an LP or Lagrangian bound is always reported. This takes many sessions; one session should finish one phase or part of one.

## Constraints

- No internet on the workspace desktop. The Data.Rio CSV files, the census table and the OR-Library p-median files are supplied by the user and kept in `data/`, out of git.
- Synthetic data where real data does not exist: hour-dependent speeds, traffic volumes, charging demand, and existing station locations unless supplied.
- Python 3.12 with NumPy and SciPy (HiGHS) only for the core; no commercial solver.
- Every random draw is seeded, and every result file records its seed, inputs and solver settings.

## Phases

### 1. Network
- [ ] Load `logradouro`, build nodes from segment end points with snapping, and report disconnected pieces
- [ ] Directed arcs from `sentido_unico`; drop `N` segments from the driving graph
- [ ] Fill missing speeds and road classes by rule, and flag every filled value
- [ ] Hour-dependent speed profiles per road class (synthetic, seeded)
- [ ] Largest strongly connected component, with a report of what falls outside it

### 2. Travel times
- [ ] Reference Dijkstra on the directed graph, one hour at a time
- [ ] Fast many-to-many (bucket or multi-source approach) from candidate sites to demand nodes
- [ ] Tests: random pairs equal the reference to the second, for several hours
- [ ] Compact on-disk cache of travel-time matrices per hour

### 3. Demand
- [ ] Snap address points to drivable edges
- [ ] Spread 2022 bairro populations over address points, with a configurable residential rule
- [ ] Synthetic points for poorly covered informal areas, labelled synthetic
- [ ] Aggregate to demand nodes; test that population is conserved per bairro

### 4. Exact models
- [ ] One problem interface: demand, candidates, travel times, budget, objective
- [ ] MILPs for maximal covering, p-median and capacitated placement, solved with HiGHS
- [ ] Brute-force enumerator for tiny instances; MILP equals it on hundreds of random cases
- [ ] OR-Library p-median reader and the 40-instance comparison against `pmedopt`

### 5. Heuristics and bounds
- [ ] Greedy and interchange (vertex substitution) start solutions
- [ ] Lagrangian relaxation with subgradient optimisation for p-median and covering, giving bounds and good solutions
- [ ] Large neighbourhood search: free a region, re-solve it as a small MILP, keep improvements
- [ ] Gap report for every run: value, bound, gap, time

### 6. Queues for chargers
- [ ] Erlang C and M/M/c measures; table of maximum arrival rate per plug count for a wait target
- [ ] Charger demand from address points and synthetic traffic, by hour
- [ ] Capacitated placement using the capacity table, exact and heuristic
- [ ] Discrete-event simulation of chosen sites; agreement with the formulas within tolerance

### 7. City runs and reports
- [ ] SAMU and fire station covering at 8 minutes (and 5, 10, 12), by hour of day
- [ ] p-median for the same p, and comparison of the two plans
- [ ] Charger plan for a budget of plugs
- [ ] Per-bairro and per-planning-area tables of who is covered and who is not

### 8. Map
- [ ] Local FastAPI page drawing streets, chosen sites and coverage by colour
- [ ] Switch hour of day and target time; show uncovered population

## Done means

- The MILP matches brute force on 500 random instances with up to 30 candidates, with zero mismatches.
- The p-median heuristic is within 1% of the published optimum on all 40 OR-Library instances, and exactly optimal on at least 30 of them.
- On the full city (at least 2,000 candidate sites and 20,000 demand nodes), every run reports a gap: under 1% for maximal covering and under 2% for p-median, at three different hours.
- Many-to-many travel times equal the reference Dijkstra on 10,000 random pairs at 4 different hours, with zero differences beyond rounding to one second.
- Simulated charger queues match Erlang C mean wait within 3% and probability of waiting within 0.01 on a grid of at least 100 (λ, μ, c) cases.
- Population assigned to demand nodes equals the census total for all 167 bairros, to the person.

## Open decisions

- Which address use codes count as residential, given that their meanings are unpublished.
- Whether turn restrictions are needed; the data has none, so the first version ignores turns.
- Coverage of a demand node: nearest site only, or count backup coverage (two sites within the target).
- How to model uncertainty in travel time: one value per hour, or a percentile.
- Where candidate sites come from: every graph node, a sample of nodes, or lots from `lote`.

## Later

- Real station locations if the user supplies them
- Busy-fraction (probabilistic) covering models where an ambulance may already be out
- Relocation across the day as speeds change
- Walking access to chargers from address points
