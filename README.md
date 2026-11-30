# Onde Instalar

**A facility location engine on Rio de Janeiro's real street network: where to put ambulance bases, fire stations and electric vehicle chargers, with exact answers on small cases, good answers for the whole city, and a stated gap to the best possible.**

Onde Instalar ("where to install") answers one kind of question in several forms: given the streets of Rio, where people live, and how fast you can drive at a given hour, which sites should a service use? It runs on the city's 132,000 street segments from Data.Rio, with their one-way directions and speed limits, and on 785,825 address points weighted by IBGE 2022 census populations per bairro.

It is meant for analysts and students in urban operations research who want to compare siting plans on a real network, and for anyone who wants to see what a stated response-time target such as "8 minutes" means street by street.

Three problem types sit behind one interface (demand points, candidate sites, a travel-time matrix, a budget, an objective):

- **Maximal covering.** Choose p sites to maximise the population reachable within a response time (SAMU ambulance bases and fire stations, 8-minute target by default), with optional backup coverage.
- **p-median.** Choose p sites to minimise the population-weighted average travel time.
- **Capacitated placement with queues.** Choose sites and the number of plugs per site for electric vehicle chargers. Each site is an M/M/c queue; arrivals come from address points and synthetic traffic; a site may only take as much demand as keeps its expected wait under a target.

## The hard problem

Five parts that must work together and agree with each other:

1. **Network and travel times.** Build a directed graph from the street segments: one-way streets (`sentido_unico`), no-vehicle segments removed, missing speed limits filled from road class, and hour-dependent speeds from synthetic congestion profiles. Compute many-to-many travel times between tens of thousands of demand nodes and thousands of candidate sites, fast enough to repeat for several hours of the day, and exactly equal to a plain Dijkstra on the same graph.
2. **Demand.** Spread each bairro's 2022 census population over its address points (with corrections for residential versus non-residential codes and for poorly covered favelas), then aggregate to demand nodes on the network without losing population.
3. **Exact models.** MILP formulations for all three problem types, solved with HiGHS, for instances small enough to prove optimality. These are the reference answers.
4. **City-scale heuristics with bounds.** Lagrangian relaxation with subgradient optimisation, and large neighbourhood search that repairs with small MILPs, for the whole city. Every city-scale answer comes with a lower (or upper, for covering) bound from the LP relaxation or the Lagrangian dual, so the report always states the optimality gap.
5. **Queues inside the location model.** For each charger site and plug count, the Erlang C formula gives the largest arrival rate that keeps the expected wait under the target. That turns the nonlinear queue constraint into a capacity table the MILP and the heuristics can use, and a discrete-event simulation checks the result.

## How it is checked

- **Exact optimum on small instances.** On hundreds of random instances with up to 30 candidate sites, the MILP must equal brute-force enumeration exactly, and the heuristics must reach that optimum on most of them.
- **Published benchmark.** The p-median solver runs on the 40 OR-Library instances (pmed1 to pmed40, Beasley 1985), whose optimal values are published; the heuristic's gap to them is reported per instance.
- **Gap to the bound at city scale.** For each city-scale run (thousands of candidates, tens of thousands of demand nodes) the report states the heuristic value, the LP or Lagrangian bound and the gap in percent. Target: under 1% for covering and under 2% for p-median.
- **Queues against analytic formulas.** Simulated M/M/c waits, probabilities of waiting and utilisations must agree with Erlang C and Little's law within a stated tolerance over a grid of arrival rates, service rates and plug counts.
- **Travel times against Dijkstra.** Thousands of random origin-destination pairs at several hours must give the same time as a straightforward Dijkstra on the same directed graph, to the second.
- **Conservation of demand.** The population assigned to demand nodes must add up to the census total for every bairro.

## Data

From Data.Rio (`datario.dados_mestres`, exported 27 November 2026), supplied by the user as CSV files:

- `logradouro`: 132,000 street segments with direction, speed limit, road class, segment type, length and geometry.
- `numero_porta`: 785,825 address points with coordinates, segment and use codes.
- `bairro`: 167 neighbourhood polygons with planning areas.
- IBGE 2022 census population and households by bairro (preliminary), as published on Data.Rio.
- `zoneamento_urbano` (optional): to rule out charger sites in zones where they make no sense.

Synthetic: hour-dependent speed profiles, traffic volumes used for charger demand, charging session rates and durations, and the locations of existing SAMU bases and fire stations (unless the user supplies a list). See [docs/data.md](docs/data.md).

## Rules this project follows

- No personal data. Address points are used only as weights; no names or owners.
- Everything runs offline on the supplied CSV files. Raw data stays out of git until its license is recorded.
- Synthetic inputs are labelled as such in every report, and every random draw comes from a seed.
- Every reported city-scale result states its bound and gap; no "optimal" claim without a proof.

## Status

Starting point only. The package, the license and the plan are here; the engine is built session by session. See [ROADMAP.md](ROADMAP.md) and the research notes in [docs/research.md](docs/research.md).

## Built with

- Python 3.12, NumPy and SciPy (sparse graphs, and HiGHS through `scipy.optimize.milp` and `linprog`)
- FastAPI and Uvicorn for a small local map of sites, coverage and gaps
- pytest

## Setup

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
pytest
```

## License

MIT, see [LICENSE](LICENSE). Uses public data from the City of Rio de Janeiro via Data.Rio and IBGE census figures. Not affiliated with the City of Rio de Janeiro, SAMU, the fire department or IBGE.
