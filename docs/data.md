# Data

All real inputs come from Data.Rio, the City of Rio de Janeiro's open data portal (BigQuery dataset `datario.dados_mestres`, exported on 27 November 2026), plus the IBGE 2022 census counts by bairro that Data.Rio republishes. The workspace desktop has no internet, so the user supplies the CSV files. They go in `data/` (ignored by git) and stay out of the repository until their license is recorded in this file.

## Tables used

### `logradouro`: street segments (132,000 rows)

| Column | Used for |
|---|---|
| `id_trecho` | Edge identifier; joins address points to the network |
| `id_logradouro`, `nome_completo`, `tipo_logradouro_abreviado` | Labels in reports and on the map |
| `id_bairro`, `nome_bairro` | Assigning edges and nodes to bairros; per-bairro coverage reports |
| `hierarquia` | Road class (Estrutural, Arterial primária, Arterial secundária, Coletora, Local): default speed when none is set, congestion profile, and synthetic traffic volume |
| `sentido_unico` | Direction: `B` gives two arcs, `FT` and `TF` give one arc in the stated direction, `N` (alleys and stairways, no vehicles) is dropped from the driving graph but kept for walking access of demand |
| `velocidade_kmh` | Free-flow speed (10 to 100 km/h); 0 means not set |
| `tipo_trecho` | Normal, Vila, Praças, Viaduto, Ponte, Túnel, Alças e Retornos: speed adjustments and the check that tunnels and bridges stay connected |
| `comprimento_m` | Edge length for travel time |
| `geometry_wkt` | LINESTRING: end points become graph nodes (snapped to a tolerance); full shape is drawn on the map |
| address ranges per side (`inicio`/`final` `numero_porta` `par`/`impar`) | Optional: placing address points along the edge when coordinates look wrong |

Known gaps: `hierarquia` is empty for 30,617 segments and `velocidade_kmh` is 0 for 20,004. Both are filled by rules (from neighbouring segments of the same street, then from `tipo_trecho` and length), and every filled value is flagged. Segment end points are not guaranteed to meet exactly, so node snapping needs a tolerance and a report of disconnected pieces.

### `numero_porta` / `edificacoes`: address points (785,825 rows)

| Column | Used for |
|---|---|
| `id_numero_porta` | Demand point identifier |
| `latitude`, `longitude` | Position; snapped to the nearest drivable edge |
| `id_trecho`, `id_logradouro` | Preferred edge for snapping; fallback is the nearest edge |
| `id_uso`, `id_tipologia`, `id_utilizacao` | Separating likely residential points from others when spreading population; charger demand weights |
| `id_bairro` via the segment, `id_quadra`, `id_lote`, `id_face`, `cep` | Grouping points into demand nodes and checking joins |
| `numero_porta` | Labels only |

Known gaps: the meanings of the 10 `id_uso` codes are not published, so the residential rule is a stated assumption that can be changed in config. `numero_pavimentos` is empty for every row, so there are no building heights and no floor counts; one tall building and one house count the same unless the census correction applies. Favelas are badly covered (Rocinha has 5 points), so population in AEIS-type areas would be under-placed; the plan spreads a bairro's leftover population over synthetic points along the drivable and walkable edges in those areas and marks them as synthetic.

### `bairro` (167 rows)

| Column | Used for |
|---|---|
| name, code | Joining census population; reports |
| planning area (AP1 to AP5), planning region, administrative region, subprefeitura | Grouping results and regional instances |
| area, perimeter | Density |
| polygon | Point-in-polygon checks; the map |

### IBGE 2022 census by bairro (preliminary)

| Column | Used for |
|---|---|
| bairro name or code | Join to `bairro` |
| population | Demand weight, spread over the bairro's address points |
| households | Alternative weight for charger demand |

Known gaps: preliminary figures; bairro names may not match Data.Rio names exactly, so the join uses a reviewed mapping table and fails loudly on any unmatched name.

### `zoneamento_urbano` (optional, 2,216 rows)

Used only to exclude candidate charger sites where a rule makes them implausible. Column use to be decided.

### `aeis` (optional, 1,380 rows)

Used to locate informal settlements where address coverage is poor, for the synthetic demand points described above.

## What is synthetic

- Hour-dependent speeds: a multiplier per road class and hour, seeded and stored in config.
- Traffic volumes per segment (for charger demand), from road class and a seeded draw.
- Charging session arrival rates and durations.
- Existing SAMU bases and fire stations, unless the user supplies their locations.
- Demand points in poorly covered areas (see above).

Every synthetic value is generated from a seed and labelled synthetic in outputs.

## Licensing

The CSV files are supplied by the user and are not committed. When the license of each table is confirmed, it is recorded here with the date, and only then may small derived fixtures be added to the repository.
