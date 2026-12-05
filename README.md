<div align="center">

# The 8 a.m. tide: shared bicycles in Xiamen

**Reconstructing 212,680 bike-share trips to measure tidal imbalance, rebalancing cost,
community structure and next-day demand.**

[![Python](https://img.shields.io/badge/python-3.11-3776ab?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Data](https://img.shields.io/badge/data-Zenodo%2010.5281%2Fzenodo.17415891-1a5fb4?style=flat-square)](https://doi.org/10.5281/zenodo.17415891)
[![Licence](https://img.shields.io/badge/licence-CC%20BY--NC%204.0-lightgrey?style=flat-square)](https://creativecommons.org/licenses/by-nc/4.0/)

[Portfolio case study](https://miowengkei.github.io/data-science-portfolio/project.html) ·
[Full report (PDF)](report/CISC7204-ClassB-Team02-FinalReport.pdf)

</div>

---

## Research question

A free-floating bike-share system in Xiamen, China, over five weekday mornings in December
2020. Bicycles drift from residential edges towards commercial centres during the morning
peak, and the operator must drive vans around to push them back. The project asks four
linked questions:

1. How is net inflow and outflow distributed across the city's electronic fences, and how
   does the pattern evolve through the morning?
2. How much further must a rebalancing van drive than the straight line between a pickup and
   a drop-off — and is that penalty constant across the city and the morning?
3. Which fences belong together, so that one van route can serve a whole group?
4. Can next-day demand per fence be forecast from history, time of day and weather?

## Dataset and permissions

| | |
|---|---|
| **Source** | *Shared bicycle data* (Xiamen, December 2020), Zenodo, DOI [10.5281/zenodo.17415891](https://doi.org/10.5281/zenodo.17415891) |
| **Licence** | CC BY-NC 4.0 — use with attribution, non-commercial only |
| **Size** | About 1 GB, shipped as `Shared bicycle data.zip` |
| **Contents** | 441,350 order (lock) events · 10,517 electronic fence polygons · 2,849,243 GPS fixes over five days · 144 hourly weather rows |

**The raw archive is not redistributed in this repository.** It is licensed CC BY-NC 4.0,
it is large, and this repository is public; download it from Zenodo instead. No personal
data, credentials, API keys or restricted material is uploaded here — the dataset is
anonymised at source (bicycle identifiers only, no rider identifiers).

Derived tables and figures *are* included, under the same CC BY-NC terms, because they are
the evidence for the findings below.

## Methods and tools

Everything is implemented from scratch in `src/xm_core.py`; nothing is imported from a
project-local package. The scientific Python stack only:

| Stage | Function | Output |
|---|---|---|
| M0 | `find_dataset_zip`, `extract_dataset`, `discover_data_files`, `classify_table` | `docs/data_inventory.md` |
| M1 | `write_quality_report` | `docs/data_quality_report.md`, `results/data_quality_metrics.json` |
| M2 | `build_od`, `write_od` | OD trip table |
| M3 | `FenceIndex`, `assign_points_to_fence` | `results/fence_match_rate.json` |
| M4 | `prep_weather`, `link_weather` | weather columns on the panel |
| M5 | `panel_fence_halfhour`, `tidal_table` | fence × half-hour panel |
| M6 | `validate_pipeline` | `results/validation.json` |
| M7 | `fence_summary`, `fence_slot_summary`, `morans_i` | `results/morans_i.json`, `results/tidal_top_fences.csv` |
| M8 | `compute_omega`, `ols_hc1`, `omega_group_tests` | `results/omega_overall.json`, `results/omega_by_zone.csv` |
| M9 | `build_fence_network`, `louvain_partition` | `results/community_comparison.csv` |
| M10 | `build_prediction_frame`, `run_prediction` | `results/model_metrics.json` |
| M11 | `make_folium_map` | interactive tidal map |

Tools: Python 3.11, pandas, NumPy, SciPy (`cKDTree` for the fence index), scikit-learn
(`HistGradientBoostingRegressor`), networkx (Louvain), matplotlib, folium. Statistical
methods: polygon containment with a 50 m snap, Moran's I with 999 permutations, OLS with
HC1 robust errors, bootstrap confidence intervals, and date-grouped (leave-one-day-out)
cross-validation.

## Key findings

**1 · The tide is real, and it reverses at half past eight.** Of the 2,905 fences with at
least 20 morning movements, **1,075 are net sources** and **1,049 net sinks**; 781 are close
to balanced. Moran's I on a 500 m band is **0.123** (999 permutations, p = 0.001): sources
and sinks sit next to each other rather than forming two halves of the city.

![Morning tidal index by fence](figures/fig_tidal_map.png)

*Red fences lose bicycles, blue fences gain them; radius scales with total flow.*

**2 · A rebalancing van drives about 1.5× the straight-line distance — and the constant the
study borrowed is wrong for most rides.** Measured on 29,668 rides, the detour factor ω has
mean **1.493** (95% CI 1.487–1.500) and median **1.299**. The published study assumed
ω = 1.529 from earlier work; **73.5% of rides fall below that value**.

![Distribution of the detour factor](figures/fig_omega_dist.png)

*Measured ω against the borrowed 1.529 (red) and the measured mean (green).*

**3 · Seven communities that beat the published partition.** Louvain on the symmetrised OD
graph gives 7 communities at modularity **0.716** (baseline 0.642), and mean absolute
net-flow imbalance inside a community falls from 0.087 to **0.023**.

![Louvain communities](figures/fig_community_map.png)

*Ours (left) against the study's affinity-plus-K-means baseline (right), same 2,761 fences.*

**4 · Tomorrow can be forecast, with a visible gap between train and held-out scores.**
Leave-one-day-out MAE **3.730** (R² 0.430, r 0.670); on a held-out future day, MAE **2.734**
and R² 0.704. History dominates: the historical mean for the same cell carries almost all
the signal, and weather contributes almost nothing once time of day is controlled.

![Predicted versus actual](figures/fig_pred_scatter.png)

*Left: out-of-fold on the four training days. Right: the future day, 25 December.*

## Limitation

**The 67% endpoint-to-fence match is the weakest link in the chain.** A trip endpoint is
assigned to a fence by polygon containment, or by snapping to the nearest fence within 50 m;
about a third of endpoints match nothing at that tolerance and are assigned to the nearest
plausible fence. Every downstream count — net flow, tidal index, community edges, even the
forecast target — inherits that error, and a proper solution would snap along the street
graph rather than to the nearest polygon.

Three smaller caveats, stated so they are not discovered later: five mornings is not a
season (and one of them was rainy, so weather is a control variable only); ω is measured on
the geometry of GPS traces, not on the route a van would actually drive; and the 25 December
score is a single draw, with a fold-to-fold MAE spread of 2.73 to 6.23.

## Running the analysis

**1. Environment**

```bash
python3.11 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

**2. Data**

Download `Shared bicycle data.zip` from [Zenodo](https://doi.org/10.5281/zenodo.17415891)
and put it beside the pipeline module:

```
src/xm_core.py
src/Shared bicycle data.zip      ← the archive, unextracted
src/raw/                          ← created by the first stage
```

**3. Run the stages in order.** The pipeline is a library, not a single script: each stage
is a function that returns a DataFrame and writes its own JSON/CSV artefact, and the
intermediate objects carry over from one stage to the next.

```python
import xm_core as X

# M0 - find, extract and inventory the archive
zip_path = X.find_dataset_zip(".")
X.extract_dataset(zip_path)
files = X.discover_data_files()
X.write_data_inventory(files, "figures/data_inventory.md")

# M1 - quality report
X.write_quality_report()

# M2-M5 - load, pair lock events into trips, match endpoints, build the panel
fences  = X.load_fences()
orders  = X.load_orders()
traj    = X.load_trajectories()
trips   = X.build_od(orders)
trips, match = X.assign_points_to_fence(trips, fences)
weather = X.prep_weather(X.load_weather())
panel   = X.panel_fence_halfhour(trips, weather)
```

Stages M6-M11 follow the same pattern: one function per stage, returning a DataFrame or a
dict and writing its artefact under `results/` or `figures/`. The stage table above gives the
order; each function's docstring documents its arguments.

A warm cache (`.cache/`) makes a full run take about **0.9 minutes**; a cold run re-parses
the workbooks once and takes several minutes longer. Every artefact in `results/` is written
by one of these stages, so a reproduction check is simple: delete `results/`, run the stages,
and compare. All randomness is seeded (`RANDOM_SEED = 42`), so permutation tests and
bootstrap intervals reproduce exactly.

## Repository layout

```
.
├── src/
│   ├── xm_core.py          # the pipeline, M0-M11
│   └── requirements.txt
├── results/                # every number in the report, as JSON/CSV
├── figures/                # report figures (PNG)
├── docs/                   # data inventory, data dictionary, codebook, quality report
└── report/                 # final report (PDF)
```

## Team and attribution

CISC7204 Data Science, Class B, Team 02, University of Macau (2026). Six authors.

| Member | Role |
|---|---|
| QU YING | Coordinator |
| LIU ZIXUAN | Analyst · streaming |
| HUANG ZIQI | Tracker · parsing |
| TIAN ZINING | Modeller · RQ4 |
| ZHOU YUYI | Quality reviewer |
| **MIO WENGKEI** | Reporter · liaison |

The pipeline was developed jointly; this repository is maintained by MIO WENGKEI for the
portfolio.

## Licence

Code: MIT. Derived tables, figures and report: CC BY 4.0. Underlying data: CC BY-NC 4.0,
© the dataset authors, via Zenodo.
