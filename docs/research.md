# Research notes

Facts checked on 30 November 2026. Each section lists the pages it rests on. Where a detail could not be confirmed it is left out.

## Maximal covering location problem

The maximal covering location problem (choose p sites to cover as much demand as possible within a service distance or time) was introduced by Richard Church and Charles ReVelle: "The maximal covering location problem", *Papers of the Regional Science Association* 32 (1974), pages 101-118, DOI 10.1007/BF01942293. This is the base model for the SAMU and fire station problem type.

Sources: Springer Link record for DOI 10.1007/BF01942293; UCSB Geography copy of the paper (legacy.geog.ucsb.edu, MAX_COVER_RLC_CSR.pdf).

## p-median benchmark and Lagrangian relaxation

- OR-Library hosts 40 uncapacitated p-median test problems, pmed1 to pmed40, from J.E. Beasley, "A note on solving large p-median problems", *European Journal of Operational Research* 21 (1985), 270-273.
- Each file starts with the number of vertices, the number of edges and p, followed by one line per edge (two end vertices and a cost). Floyd's algorithm (all-pairs shortest paths) must be run to get the full cost matrix. If an edge appears more than once, only the last cost counts.
- The optimal values are published in a separate OR-Library file, `pmedopt`.
- Beasley's 1985 note describes a tree search that uses Lagrangian relaxation and subgradient optimisation; it solved problems with up to 900 vertices to optimality, up from 200 in his earlier paper. This is the approach planned for city-scale lower bounds.
- OR-Library also has capacitated p-median instances (pmedcap), a possible later benchmark.

Plan consequence: the p-median solver must read this format, apply the "last cost wins" rule, and report its gap to `pmedopt` for all 40 instances. The files are supplied by the user, since the workspace has no internet.

Sources: OR-Library p-median page (people.brunel.ac.uk/~mastjjb/jeb/orlib/pmedinfo.html); OR-Library capacitated p-median page (pmedcapinfo.html); abstract of Beasley 1985 (people.brunel.ac.uk/~mastjjb/jeb/abstracts/ejor85.html).

## Response-time targets

The 8-minute default comes from NFPA 1710 as summarised by the International Association of Fire Fighters (2022 summary):

- Turnout time: 80 seconds or less for fire, 60 seconds or less for EMS.
- First engine on scene within 240 seconds (4 minutes).
- Initial full alarm within 480 seconds (8 minutes) for low and medium hazard; 610 seconds for high hazard and high-rise.
- Advanced life support unit within 480 seconds (8 minutes).

These are United States standards, used here only as a configurable default. The project does not claim they are the targets of SAMU Rio or the Rio de Janeiro fire department. The summary consulted does not state the share of incidents that must meet each time, so the project reports coverage at several thresholds rather than one pass/fail line.

Sources: IAFF, "NFPA 1710 standards DFSR Summary 2022" (iaff.org, English_Version_-_NFPA_1710_standards_DFSR_Summary_2022_new.pdf).

## M/M/c queues and the Erlang C formula

- In an M/M/c queue with arrival rate λ, service rate μ per server and c servers, the utilisation is ρ = λ/(cμ), and the queue is stable only when ρ < 1.
- Erlang's C formula C(c, λ/μ) is the probability that an arriving customer finds all servers busy and has to wait.
- The standard results used for the charger model, with offered load a = λ/μ:
  - C(c, a) = [a^c / c! · c/(c − a)] / [Σ_{k=0}^{c−1} a^k / k! + a^c / c! · c/(c − a)]
  - Mean wait in queue W_q = C(c, a) / (cμ − λ); mean time in system W = W_q + 1/μ.
- The average response time is the same for every work-conserving service order, so the choice of queue discipline at a charger does not change W.

Plan consequence: for each site and plug count c, compute the largest λ such that W_q stays under the target. That table turns the queue constraint into a linear capacity in the MILP. The simulation tests compare against these formulas.

Sources: Wikipedia, "M/M/c queue"; Wolfram Language documentation, "ErlangC".

## Rio de Janeiro population

The 2022 census counted 6,211,223 residents in the city of Rio de Janeiro. Later IBGE estimates are 6,729,894 (2024) and 6,730,729 (2025). The project uses the 2022 census by bairro, because that is what Data.Rio publishes per neighbourhood. The bairro totals must add up to the city total as published; any difference is reported.

Sources: Diário do Rio, "População do Rio cresce só 835 pessoas em um ano, aponta IBGE"; IBGE Cidades page for code 3304557.

## Solver

HiGHS is used through SciPy: `scipy.optimize.milp` is documented as a wrapper of the HiGHS linear optimisation software, and its result reports the solver's dual bound and `mip_gap`, which the project records for every exact run. `scipy.optimize.linprog` gives the LP relaxations. No commercial solver is needed.

Sources: docstring of `scipy.optimize.milp` in SciPy 1.18.1 (checked locally).
