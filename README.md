# Operationalising England's inclusive cycling design standards at network scale: code and open data

Code and shareable outputs for a study that applies the link and junction criteria of Local Transport Note 1/20 to the whole cyclable network of the
West Midlands Combined Authority (WMCA). It classifies which user groups can use each link and junction movement, then
measures network reach and origin–destination connectivity for each group.

## Contents

```
code/            Method notebooks (S00–S04, S06–S07); environment.yml (direct dependencies) and
                 environment-lock-osx-arm64.yml (exact environment used for the paper, macOS Apple silicon)
Data/Cleaned/    Shareable outputs (see below); the notebooks read and write this folder
Data/Raw/        Empty; see Data/Raw/README.md for where to obtain each input
```

Each notebook starts with a header block giving the **Paper** section it supports, its **Run order**, **Inputs** and
**Outputs**. Run every notebook with `code/` as the working directory, so that `../Data/Raw` and `../Data/Cleaned`
resolve.

| Notebook | What it does | Paper |
|---|---|---|
| `S00_cyclable_network_extraction` | Directed cyclable network from OS NGD; eight facility types | §3, App. A.2, Table 1 |
| `S01a_minor_road_aadt_estimation` | Minor-road AADT model (Poisson GLM on routing importance) | §4.1 |
| `S01b_postcode_prep` | Residential postcodes: routing origins and population weights | §4.3 |
| `S01c_traffic_signals` | Signal nodes from OpenStreetMap | §4.2 |
| `S02_volume_projection` | AADT on every road edge | §4.1 |
| `S03_link_suitability` | Link levels: access, safety, gradient | §4.1, Table 1 |
| `S04_junction_suitability` | Movement levels at crossings and roundabouts | §4.2, Table 2 |
| `S06_reach_5mi`, `S06b`, `S06c` | Reach within 5 miles, by user group and criteria step | §4.3, §6.2 |
| `S07a`–`S07e` | OD connectivity: primary school, rail station, journey to work (Census 2021) | §4.3, §6.3, Table 4 |

The release covers the method pipeline only. The authors' notebooks for the comparison with Active Travel England
audits (§5, which needs confidential audit documents), the results figures and the Section 6 summary statistics are
not included.

User groups are coded as levels: 1 All potential cyclists (disabled cyclists: level 1 and `access_ok`), 2 Most
adults, 3 Confident cyclists, 4 Fearless cyclists (unrestricted baseline).

## What is included

No file in `Data/Cleaned/` contains OS NGD Transport or OS Code-Point records or geometry. The reach, OD and link-length
tables are aggregate results computed from OS NGD and carry the Ordnance Survey attribution below.

| File(s) | Content | Produced by | Licence |
|---|---|---|---|
| `reach_5mi_integrated_table.csv`, `reach_5mi_loss_attribution.csv`, `reach_5mi_summary.csv`, `reach_5mi_linkonly_summary.csv`, `reach_5mi_confined_cause.csv` | Reach results aggregated by user group and criteria step | S06, S06b, S06c | CC BY 4.0 |
| `od_integrated_table.csv`, `od_integrated_long.csv`, `od_{school,station,commute}_summary.csv` | OD connectivity results aggregated by test, user group and step (Table 4) | S07a–S07e | CC BY 4.0 |
| `link_suitability_cause_km.csv` | Inadmissible network length by user group and cause | S03 | CC BY 4.0 |
| `commute_od_2021_wm_5mi.csv`, `msoa21_wm_pop_centroids.gpkg` | Census 2021 journey-to-work flows between WMCA MSOAs within 5 miles (straight line), and population-weighted MSOA centroids from ONSPD | S07c | OGL v3.0 (attribution below) |
| `wm_minor_road_predicted_aadt.gpkg` | Estimated AADT on minor roads (OpenStreetMap geometry) | S01a | ODbL 1.0 |
| `cycling_network_processed.parquet` | OpenStreetMap ways open to cycling in the WMCA (`pyrosm` cycling network of the Geofabrik West Midlands extract of 4 May 2026, clipped to the seven authorities); S00 uses it to confirm cycling access on paths without a Highway Dedication record | authors (pyrosm) | ODbL 1.0 |
| `traffic_signals.gpkg` | Traffic-signal nodes in the WMCA (OpenStreetMap) | S01c | ODbL 1.0 |

`S07e` can be re-run from the released files alone. The other notebooks need the licensed inputs listed below.

## What is not included, and why

- **OS NGD Transport** (Road, Path and Connecting Links; Cycle Lane; Highway Dedication; Average and Indicative Speed;
  Road Nodes) was supplied by Transport for West Midlands under the Public Sector Geospatial Agreement (PSGA). The
  authors cannot redistribute it. Eligible users can obtain it from Ordnance Survey. For the same reason, the
  link- and junction-level outputs that carry OS NGD geometry or attributes (`cycleable_directed_network.parquet`,
  `network_with_volume.gpkg`, `network_link_suitability.gpkg`, `network_suitability_*`) and the postcode- and
  pair-level routing results are not released.
- **OS Code-Point with Polygons**, used in S01b for postcode map units, is licensed through EDINA Digimap for
  educational use and is not redistributable.
- **Active Travel England review documents** (Route Check workbooks, Critical Issues Logs and engineers' Junction
  Assessment Tool scores) used for the comparison in §5 were provided by Transport for West Midlands and are not
  public.

Notebooks S00, S01b and S02 are saved without outputs, because their outputs display OS data.

## Reproducing the analysis

```bash
conda env create -f code/environment.yml
conda activate ltn120-network
```

- `S01a` Sections 2–7 need a PostgreSQL/PostGIS database `routing_england` with pgRouting, holding the England
  OpenStreetMap road network imported with osm2po. Connection uses the libpq defaults (`PGUSER`, `PGHOST`, …).
- The reach and OD notebooks (S06, S06b, S07a, S07b, S07d) take tens of minutes to a few hours on a laptop. Set
  `N_SAMPLE` to a small number for a test run.

## Citation

If you use the code or data, please cite the archived release on Zenodo and the accompanying article (Xu and
Smith, under review). Citation metadata are in `CITATION.cff`; GitHub shows them under "Cite this repository".

## Licences and attribution

- Code: MIT Licence (`LICENSE`).
- Results derived by the authors: CC BY 4.0. Tables computed from OS NGD: Contains OS data © Crown copyright and
  database rights 2026.
- OpenStreetMap-derived files: © OpenStreetMap contributors, Open Database Licence 1.0. Derivatives must remain
  under ODbL.
- Census- and ONS-derived files: Source: Office for National Statistics, licensed under the Open Government Licence
  v3.0. Contains OS data © Crown copyright and database right 2025. Contains Royal Mail data © Royal Mail copyright
  and database right 2025. Contains GeoPlace data © Local Government Information House Limited copyright and
  database right 2025.
- Department for Transport road traffic statistics and Department for Education Get Information about Schools:
  Open Government Licence v3.0.

## Acknowledgements

This research was conducted in collaboration with Transport for West Midlands (TfWM), part of the West Midlands
Combined Authority, which provided the Ordnance Survey data and the Active Travel England review documents.
