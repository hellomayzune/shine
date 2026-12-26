<p align="left">
• <a href="https://github.com/hellomayzune"><strong>GitHub</strong></a> •
<a href="https://orcid.org/0000-0003-0282-2633"><strong>ORCID</strong></a> •
<a href="https://scholar.google.com/citations?user=LmP8B_4AAAAJ&hl=en"><strong>Google Scholar</strong></a> •
<a href="https://www.researchgate.net/profile/May-Zune"><strong>ResearchGate</strong></a> •
<a href="https://www.linkedin.com/in/mayzune/"><strong>LinkedIn</strong></a> •
<a href="https://mayzune.com/"><strong>Blog</strong></a> •

</p>

> ℹ️ SHINE estimates how much electricity homes with heat pumps would need at the coldest time of winter, across ten areas of central and northern England. When the housing records are used as recorded, the choice between Energy Performance Certificates and a commercial building database changes the estimate by about a third, which is more than the difference between areas. Making the two datasets comparable reduces this to about 7%. Whole-house retrofit lowers the peak by about three quarters.

# 🏠 SHINE: Spatially Heterogeneous Infrastructure and Net-Zero Evaluation

This repository holds the Jupyter notebooks, settings, input-data descriptions and area-level outputs for **SHINE**, a framework for estimating coincident winter peak electricity demand from residential heat pumps across housing stocks. SHINE weights the hourly space-heating profiles of fourteen published housing archetypes by the archetype composition of each study area, adjusts them to local climate and converts delivered heat to electricity with a constant heat-pump coefficient of performance (COP).

The analysis compares three representations of the same housing stocks: Energy Performance Certificate (EPC) records, Verisk UKBuildings records as recorded, and Verisk records harmonised to an EPC-comparable floor-area basis with multi-address premises excluded. Each is evaluated under two retrofit scenarios: **system-only** (a heat pump replaces the gas boiler, existing fabric) and **whole-house** (fabric and ventilation retrofit as well). The dataset contrast is then compared with the contrasts associated with retrofit, regional housing composition and climate.

The study covers ten English study areas made up of 68 local authorities and about 7.3 million dwellings. All estimates cover space heating only, use typical-year weather and a constant COP, and are not compared with measured heat-pump peaks. They support preliminary demand assessment, not network hosting-capacity assessment.

- **Project**: SHINE — Spatially Heterogeneous Infrastructure and Net-Zero Evaluation
- **Author**: [May Zune](https://orcid.org/0000-0003-0282-2633)
- **Funding**: CIBSE 2026 President's Award (Brian Moss Fan Makers Award). The work extends research undertaken within the South Yorkshire Sustainability Centre (Project 1.1: Development of a Regional Retrofit Optimisation Platform), funded by Research England through the University of Sheffield.
- **Associated publication**: *Effects of housing-stock data and retrofit on winter peak electricity demand from residential heat pumps across ten English study areas* — submitted to *Building Services Engineering Research & Technology*; final citation and repository DOI will be added when available.
- **Related studies using the same archetypes**: [Zune (2025), *BSER&T*](https://doi.org/10.1177/01436244251403042); [Zune, Arbabi and Densley Tingley (2026), *Environmental Research: Infrastructure and Sustainability*](https://doi.org/10.1088/2634-4505/ae9984); [Zune, Arbabi and Densley Tingley (2026), *Scientific Reports*](https://doi.org/10.1038/s41598-026-83296-7); [A Rule-Based Method for Classifying Housing Archetypes](https://github.com/hellomayzune/A-Rule-Based-Method-for-Classifying-Housing-Archetypes-)

📬 Contact: please open an issue, or use the links above.

🆚 Version: v1.0

©️ Licence: code under the *MIT Licence*; the author's area-level outputs (tables and figures) under *CC BY 4.0*. EPC and Verisk records, home-level files derived from them and third-party weather inputs are not redistributed (see [Data access and what is included](#-data-access-and-what-is-included)).

📖 Contents

- [Research questions](#-research-questions)
- [Repository information](#️-repository-information)
- [Notebooks](#️-notebooks)
- [Stock representations and retrofit scenarios](#️-stock-representations-and-retrofit-scenarios)
- [Software requirements & setup](#-software-requirements--setup)
- [Reproducibility steps](#-reproducibility-steps)
- [Project documentation](#-project-documentation)
- [Manuscript and Supplementary display items](#-manuscript-and-supplementary-display-items)
- [Data access and what is included](#-data-access-and-what-is-included)

---

# ❓ Research questions

| | Question | Notebooks |
|---|---|---|
| **RQ1** | To be updated | 04, 05, 06, 08 |
| **RQ2** | To be updated | 07, 08, 09 |

Notebooks 01–03 prepare the inputs for both questions. Notebook S1 supports the Supplementary material only.

[Back to top](#-shine-spatially-heterogeneous-infrastructure-and-net-zero-evaluation)

---

# 🗂️ Repository information

- Contents: Jupyter notebooks (`.ipynb`), settings and area-level data files (`.csv`), and generated tables and figures (`.csv`, `.png`)
- Programming language: `Python` (`pandas`, `numpy`, `matplotlib`, `pillow`)
- No new building simulations are run; the hourly thermal profiles come from published dynamic simulations of the fourteen archetypes.
- README created: 24 December 2026
- README modified: 24 December 2026

📌 Repository map

```
├── README.md                                   # Project overview (this file)
├── LICENSE                                     # MIT Licence (code)
├── requirements.txt                            # Python packages
├── 1_source/                                   # Original files, never edited (NOT distributed; see DATASHEET)
│   ├── epc/CSV_EPC_<Area>.csv                  # EPC register extracts, ten files
│   ├── verisk/CSV_UKBe16_<Area>.csv            # Verisk UKBuildings Edition 16 extracts, ten files
│   ├── energy/<Archetype>_W30_<state>_hourly_energy.csv   # Room-level hourly heating and cooling, 28 files
│   ├── weather/                                # Seven TMYx 2011–2025 files (.epw) and the simulation weather
│   ├── empirical/                              # Dwelling stock (2025) and subnational gas consumption (2024)
│   └── archetype_to_notebooks/                 # Archetype drawings used in Figure 3
├── 2_data/
│   ├── settings/
│   │   ├── settings.csv                        # Every numerical setting of the run, with units and descriptions
│   │   ├── study_areas.csv                     # Ten study areas, area keys and assigned weather files
│   │   ├── local_authorities.csv               # The 68 local authorities in each study area
│   │   └── archetype_models.csv                # Floor area of each simulated archetype
│   ├── epc/epc_homes_<Area>.csv                # One row per home (NOT distributed)
│   ├── verisk/verisk_premises_<Area>.csv       # One row per premise (NOT distributed)
│   ├── energy/                                 # Archetype-level hourly heating and cooling profiles; annual heat and winter peak per home
│   ├── weather/                                # Climate factors by area
│   ├── archetypes/                             # Homes and floor area by area, stock version and archetype
│   └── statistics/                             # Official dwellings and metered gas by area
├── 3_output/
│   ├── manuscript/
│   │   ├── figures/                            # Figures 3–5 of the article
│   │   └── tables/                             # Source tables of Tables 2 and 3
│   └── supplementary/
│       ├── figures/                            # Figures S1–S6
│       └── tables/                             # Source tables of Tables S1–S17 and other outputs
├── 4_documentation/
│   ├── DATASHEET.md                            # Dataset documentation (Gebru et al., 2021)
│   ├── ADR.md                                  # Architecture decision records
│   └── ALGORITHMS.md                           # Rules, equations and settings, grouped by type
└── 5_notebooks/
    ├── 01_clean_epc.ipynb
    ├── 02_clean_verisk.ipynb
    ├── 03_prepare_energy_weather_statistics.ipynb
    ├── 04_check_uprn_and_floor_area.ipynb
    ├── 05_classify_archetypes.ipynb
    ├── 06_compare_stock.ipynb
    ├── 07_heat_demand.ipynb
    ├── 08_peak_demand.ipynb
    ├── 09_compare_influences.ipynb
    └── S1_cooling.ipynb
```

`<Area>` is the `area_key` in `2_data/settings/study_areas.csv`.

[Back to top](#-shine-spatially-heterogeneous-infrastructure-and-net-zero-evaluation)

---

# ⚙️ Notebooks

Notebooks are numbered in run order. Each notebook finds the project folder from `2_data/settings/study_areas.csv`, reads its settings from `2_data/settings/settings.csv`, and stops with a message if an input file is missing.

### 📊 Notebook 01 — Clean the EPC register (enabling)
*See `DATASHEET.md` Dataset A, `ADR-006`–`ADR-007`.*

| Purpose | Key inputs | Produces |
|---|---|---|
| One certificate per home (latest by lodgement date and time, identified by UPRN or by address and postcode); houses and bungalows selected; check that repeat certificates of one UPRN share a postcode | `1_source/epc/` | `2_data/epc/epc_homes_<Area>.csv`; `01_epc_cleaning_summary`, `01_epc_repeat_certificates` |

### 📊 Notebook 02 — Clean the Verisk UKBuildings data (enabling)
*See `DATASHEET.md` Dataset B, `ADR-008`.*

| Purpose | Key inputs | Produces |
|---|---|---|
| Residential premises with one to three storeys; domestic outbuildings removed; number of recorded addresses in each premise | `1_source/verisk/` | `2_data/verisk/verisk_premises_<Area>.csv`; `02_verisk_cleaning_summary`; `02_verisk_addresses` figure |

### 📊 Notebook 03 — Prepare energy, weather and statistics (enabling)
*See `DATASHEET.md` Datasets C–E, `ADR-009`–`ADR-010`.*

| Purpose | Key inputs | Produces |
|---|---|---|
| Room-level heating and cooling summed to one hourly profile per archetype and retrofit state; hourly outdoor temperature of the simulation and local weather files; heating degree days and first-percentile temperatures; official dwellings and metered gas summed over the local authorities of each area | `1_source/energy/`, `weather/`, `empirical/` | `2_data/energy/hourly_<heating or cooling>_<base or retrofit>_W.csv`, `2_data/weather/hourly_temperature_C.csv`, `2_data/statistics/dwellings_and_gas_by_area.csv`; `03_archetype_annual_energy`, `03_weather_summary` |

### 📊 Notebook 04 — Check the UPRN link and floor area (RQ1)
*See `ALGORITHMS.md` Record linkage, `ADR-011`–`ADR-012`.*

| Purpose | Key inputs | Produces |
|---|---|---|
| Built-form agreement of UPRN-linked homes against within-postcode and random pairings; linkage coverage by local authority; ratio of Verisk gross floor area to EPC internal floor area by built form and area, with and without the link | `2_data/epc/`, `2_data/verisk/` | `04_uprn_test`, `04_uprn_coverage`, `04_floor_area_ratio`; `04_uprn_test` and `04_floor_area_ratio` figures |

### 📊 Notebook 05 — Classify homes into archetypes (RQ1)
*See `ALGORITHMS.md` Archetype classification, `ADR-013`–`ADR-015`.*

| Purpose | Key inputs | Produces |
|---|---|---|
| The same fourteen-archetype rules applied to EPC and to each Verisk version; large detached homes split by storeys; homes, shares and floor areas by area, stock version and archetype | `2_data/epc/`, `2_data/verisk/`, `04_floor_area_ratio` | `2_data/archetypes/archetype_homes_by_area.csv`, `unclassified_homes_by_area.csv`; `05_archetype_rules`, `05_detached_storey_split` |

### 📊 Notebook 06 — Compare the housing stock (RQ1)
*See `ALGORITHMS.md` Stock comparison, `ADR-016`.*

| Purpose | Key inputs | Produces |
|---|---|---|
| Retained records relative to official dwelling counts; built-form and archetype shares; dissimilarity between EPC and each Verisk version; applicability of the archetypes across areas relative to South Yorkshire | `2_data/archetypes/`, `2_data/statistics/`, `02_verisk_cleaning_summary` | `06_coverage`, `06_built_form_shares`, `06_archetype_shares`, `06_stock_difference`, `06_south_yorkshire_comparison`; `06_housing_stock` figure |

### 📊 Notebook 07 — Heat demand and climate (RQ2)
*See `ALGORITHMS.md` Climatic adjustment, `ADR-017`–`ADR-018`.*

| Purpose | Key inputs | Produces |
|---|---|---|
| Annual and peak climate factors for each area; dwelling-size factors from median floor areas; annual heat per home by stock version; comparison of simulated annual gas input with metered gas consumption | `2_data/energy/`, `2_data/weather/`, `2_data/archetypes/`, `2_data/statistics/` | `2_data/weather/climate_factors.csv`, `2_data/energy/annual_heat_per_home.csv`; `07_climate_factors`, `07_annual_heat`, `07_metered_gas_comparison`, `07_house_size`; `07_metered_gas_comparison` figure |

### 📊 Notebook 08 — Winter peak demand (RQ1, RQ2)
*See `ALGORITHMS.md` Peak estimation, `ADR-019`–`ADR-021`.*

| Purpose | Key inputs | Produces |
|---|---|---|
| Coincident winter peak per home for every area, stock version and retrofit scenario; sensitivity to the climate method, dwelling size and COP; harmonisation steps and their effect on the dataset difference; modelled diversity factor | `2_data/energy/`, `2_data/archetypes/`, `2_data/weather/climate_factors.csv` | `2_data/energy/winter_peak_per_home.csv`; `08_winter_peak` (table and figure), `08_dataset_gap_tests`, `08_gap_causes`, `08_diversity_factor` |

### 📊 Notebook 09 — Compare the influences on winter peak demand (RQ2)
*See `ALGORITHMS.md` Comparison of influences, `ADR-022`–`ADR-024`.*

| Purpose | Key inputs | Produces |
|---|---|---|
| Absolute contrasts for retrofit, dataset (as recorded and harmonised), housing composition and climate; planning measures (peak per home, peak avoided, homes per MW); group-size sensitivity from random groups of 20–2,000 homes; idealised uniform redistribution of daily heat | `2_data/energy/`, `2_data/archetypes/`, `2_data/weather/climate_factors.csv` | `09_influences` (table and figure), `09_planning_measures`, `09_group_size` (table and figure), `09_heat_pump_control` |

### 📊 Notebook S1 — Cooling and ventilation (Supplementary)
*See `ALGORITHMS.md` Sensible cooling, `ADR-025`.*

| Purpose | Key inputs | Produces |
|---|---|---|
| Annual sensible thermal cooling by archetype, month and outdoor-temperature band before and after whole-house retrofit; hourly profile on the day with the highest daily mean outdoor temperature | `2_data/energy/hourly_cooling_*`, `2_data/weather/hourly_temperature_C.csv`, `2_data/archetypes/` | `S1_cooling_by_archetype`, `S1_cooling_by_month`, `S1_cooling_by_outdoor_temperature`; `S1_cooling` figure |

[Back to top](#-shine-spatially-heterogeneous-infrastructure-and-net-zero-evaluation)

---

# 🏘️ Stock representations and retrofit scenarios

| Stock representation | Records | Floor area | Multi-address premises |
|---|---|---|---|
| **EPC** | Latest certificate of each house and bungalow | Internal floor area, as recorded | Not applicable (one certificate per dwelling) |
| **Verisk, as recorded** | Residential premises of one to three storeys | Gross floor area (footprint × storeys) | Included |
| **Verisk, harmonised** | As above | Gross area divided by the median gross-to-internal ratio of UPRN-linked homes of the same built form and area | Excluded |

Intermediate Verisk versions (floor area converted only; multi-address premises excluded only; exactly one address; ratio without the UPRN link) are sensitivity cases, not additional stock representations.

| Retrofit scenario | Fabric and ventilation | Heating |
|---|---|---|
| **System-only** | Existing construction | Heat pump, constant COP 3.0 (2.44 as a sensitivity case) |
| **Whole-house** | Fabric retrofit with mechanical ventilation with heat recovery (Table 1 of the article) | Heat pump, constant COP 3.0 (2.44 as a sensitivity case) |

**Interpretation.** The relative difference between stock representations within an area does not depend on the climate factor or the COP, because both apply equally to every representation of that area. The absolute peaks do depend on these and on the simulated dwelling sizes, the typical-year weather and the assumed timing of demand. The four contrasts in Notebook 09 are descriptive sensitivities under common assumptions, not independent causal effects or a variance decomposition (`ADR-022`).

**Scope.** The fourteen archetypes were developed for South Yorkshire. Notebook 06 checks their classification coverage and relative dwelling sizes in the other nine areas; this does not establish that fabric, occupancy or heating practice are the same (`ADR-016`). The ten areas are comparative cases, not a representative sample of England.

[Back to top](#-shine-spatially-heterogeneous-infrastructure-and-net-zero-evaluation)

---

# 💻 Software requirements & setup

**Notebook environment:**
- Python 3.11 or later, Jupyter Notebook or JupyterLab (the reported run used Python 3.13.9)
- `pandas`, `numpy`, `matplotlib` and `pillow` (see `requirements.txt`)
- No GPU and no building-simulation software are needed.

```bash
conda create -n shine python=3.13
conda activate shine
pip install -r requirements.txt
jupyter lab
```

Notebooks 01 and 02 read the full EPC and Verisk extracts and take several minutes each; the other notebooks read area-level files and run in a few minutes or less.

[Back to top](#-shine-spatially-heterogeneous-infrastructure-and-net-zero-evaluation)

---

# 🔁 Reproducibility steps

Place the source files in `1_source/` with the names shown in the repository map. Every numerical setting (set-point, degree-day base, boiler efficiency, COP, timing shares, random seed and the linkage test limits) is set once in `2_data/settings/settings.csv` (`ADR-002`). Source files are never modified (`ADR-001`).

Run order, from a fresh kernel for each notebook, top to bottom:

1. `01_clean_epc.ipynb`
2. `02_clean_verisk.ipynb`
3. `03_prepare_energy_weather_statistics.ipynb`
4. `04_check_uprn_and_floor_area.ipynb`
5. `05_classify_archetypes.ipynb` (needs `04_floor_area_ratio`)
6. `06_compare_stock.ipynb`
7. `07_heat_demand.ipynb` (writes the climate factors used by Notebooks 08 and 09)
8. `08_peak_demand.ipynb` (writes the winter peaks used by Notebook 09)
9. `09_compare_influences.ipynb`
10. `S1_cooling.ipynb`

**What can be re-run from the public files.** Notebooks 01–05 start from the EPC and Verisk records, which are not distributed (`ADR-003`). Notebooks 06, 08 and 09 run from the area-level files in `2_data/` and `3_output/`, including the climate factors in `2_data/weather/climate_factors.csv`. Notebooks 03, 07 and S1 also need the weather files (Dataset D). The results of the reported run are provided as saved tables and figures in `3_output/`.

Random draws in Notebook 09 use a fixed seed (`random_seed: 42`). Reported values are taken from the saved tables of a complete run (`ADR-004`). Use *Kernel → Restart & Clear Output* before running a notebook again.

[Back to top](#-shine-spatially-heterogeneous-infrastructure-and-net-zero-evaluation)

---

# 📖 Project documentation

| Document | Framework | Covers |
|---|---|---|
| [`DATASHEET.md`](./4_documentation/DATASHEET.md) | Gebru et al. (2021) | Motivation, composition, collection, preprocessing, uses, distribution and maintenance for the EPC register, Verisk UKBuildings, the archetype simulation profiles, the weather files and the official statistics, and for the derived data products |
| [`ADR.md`](./4_documentation/ADR.md) | Lightweight MADR | The design decisions behind each notebook, with the alternatives considered and their consequences |
| [`ALGORITHMS.md`](./4_documentation/ALGORITHMS.md) | — | Every rule, equation and setting, with its notebook |

[Back to top](#-shine-spatially-heterogeneous-infrastructure-and-net-zero-evaluation)

---

# 🧾 Manuscript and Supplementary display items

The figures of the article are uploaded with the manuscript, and its tables are typeset in the manuscript file; the files below are their source. The Supplementary material is submitted as a single document. Tables are in `3_output/<manuscript or supplementary>/tables/` and figures in `3_output/<manuscript or supplementary>/figures/`.

**Article**

| Item | Output file | Notebook |
|---|---|---|
| Figure 1 | Prepared outside the notebooks (framework drawing) | — |
| Figure 2 | Prepared outside the notebooks (map of the study areas) | — |
| Figure 3 | `06_housing_stock.png` | 06 |
| Figure 4 | `08_winter_peak.png` | 08 |
| Figure 5 | `09_influences.png` | 09 |
| Table 1 | Existing specifications and retrofit scenarios (no data file) | — |
| Table 2 | `08_winter_peak.csv` | 08 |
| Table 3 | `09_planning_measures.csv` | 09 |

**Supplementary tables**

| Item | Output file | Notebook | Supplementary section |
|---|---|---|---|
| S1 | `01_epc_cleaning_summary.csv`, `02_verisk_cleaning_summary.csv` | 01, 02 | S1 Housing-stock data preparation and screening |
| S2 | `04_uprn_test.csv`, `04_uprn_coverage.csv` | 04 | S2 Record linkage and floor-area harmonisation |
| S3 | `04_floor_area_ratio.csv` | 04 | S2 |
| S4 | `05_archetype_rules.csv`, `05_detached_storey_split.csv` | 05 | S3 Archetype classification and housing-stock composition |
| S5 | `06_archetype_shares.csv` | 06 | S3 |
| S6 | `06_coverage.csv`, `06_stock_difference.csv` | 06 | S3 |
| S7 | (a) `06_south_yorkshire_comparison.csv`; (b) `07_house_size.csv` | 06, 07 | S3 |
| S8 | Existing constructions and operating assumptions (no data file) | — | S4 Building simulation assumptions and thermal demand |
| S9 | `03_archetype_annual_energy.csv` | 03 | S4 |
| S10 | `03_weather_summary.csv`, `07_climate_factors.csv` | 03, 07 | S5 Regional climatic adjustment |
| S11 | `07_metered_gas_comparison.csv` | 07 | S6 Comparison with metered domestic gas consumption |
| S12 | `08_gap_causes.csv` | 08 | S7 Sensitivity of estimated winter peak electricity demand |
| S13 | `08_dataset_gap_tests.csv` | 08 | S7 |
| S14 | `09_influences.csv` | 09 | S7 |
| S15 | `09_group_size.csv` | 09 | S8 Group-size sensitivity, demand diversity and idealised load shifting |
| S16 | `09_heat_pump_control.csv` | 09 | S8 |
| S17 | `S1_cooling_by_outdoor_temperature.csv` | S1 | S9 Sensitivity of modelled thermal cooling demand to whole-house retrofit |

**Supplementary figures**

| Item | Output file | Notebook | Supplementary section |
|---|---|---|---|
| S1 | `02_verisk_addresses.png` | 02 | S1 Housing-stock data preparation and screening |
| S2 | `04_uprn_test.png` | 04 | S2 Record linkage and floor-area harmonisation |
| S3 | `04_floor_area_ratio.png` | 04 | S2 |
| S4 | `07_metered_gas_comparison.png` | 07 | S6 Comparison with metered domestic gas consumption |
| S5 | `09_group_size.png` | 09 | S8 Group-size sensitivity, demand diversity and idealised load shifting |
| S6 | `S1_cooling.png` | S1 | S9 Sensitivity of modelled thermal cooling demand to whole-house retrofit |

Tables 1 and S8 are written by the author and have no data files.

**Other outputs.** `3_output/supplementary/tables/` also holds outputs that are not numbered in the article or the Supplementary material: the repeat-certificate check (`01_epc_repeat_certificates`), built-form shares (`06_built_form_shares`), annual heat by area and stock version (`07_annual_heat`), the modelled diversity factor by area (`08_diversity_factor`), and cooling by archetype and month (`S1_cooling_by_archetype`, `S1_cooling_by_month`).

[Back to top](#-shine-spatially-heterogeneous-infrastructure-and-net-zero-evaluation)

---

# 📦 Data access and what is included

The repository supports inspection of the methods and verification of the reported outputs. A complete rerun from the source records requires the EPC and Verisk extracts, which identify individual addresses and, for Verisk, are licensed. Both are withheld. Every file in the repository is aggregated to archetype, area or local-authority level.

**Included:**
- The notebooks and `requirements.txt` (MIT Licence).
- `2_data/settings/`, and the area-level files in `2_data/archetypes/`, `2_data/energy/`, `2_data/statistics/` and `2_data/weather/climate_factors.csv`.
- The tables and figures in `3_output/` (CC BY 4.0).

**Not included:**
- **EPC register extracts and home-level EPC files** (`1_source/epc/`, `2_data/epc/`): published by the Ministry of Housing, Communities and Local Government under terms that restrict reuse of address data. They are available from the [Energy Performance of Buildings Data](https://get-energy-performance-data.communities.gov.uk/) service after registration. The required columns are listed in `DATASHEET.md` (Dataset A).
- **Verisk UKBuildings extracts and premise-level files** (`1_source/verisk/`, `2_data/verisk/`): licensed data that cannot be redistributed. The required columns are listed in `DATASHEET.md` (Dataset B).
- **Room-level simulation outputs** (`1_source/energy/`): the archetype-level hourly profiles derived from them are included in `2_data/energy/`.
- **Weather files** (`1_source/weather/` and `2_data/weather/hourly_temperature_C.csv`): the TMYx files are available from [Climate.OneBuilding](https://climate.onebuilding.org/), and the PROMETHEUS future weather files from the [University of Exeter](https://engineering.exeter.ac.uk/research/cee/research/prometheus/termsandconditions/futureweatherfiles/) under their own terms of use.
- **Official statistics** (`1_source/empirical/`): the MHCLG live tables on dwelling stock (Table 125) and the DESNZ subnational gas consumption data are available from GOV.UK under the Open Government Licence; the area totals used here are included in `2_data/statistics/`.
- Any information identifying an individual address, premise or household.

[Back to top](#-shine-spatially-heterogeneous-infrastructure-and-net-zero-evaluation)
