<p align="left">
• <a href="https://github.com/hellomayzune"><strong>GitHub</strong></a> •
<a href="https://orcid.org/0000-0003-0282-2633"><strong>ORCID</strong></a> •
<a href="https://scholar.google.com/citations?user=LmP8B_4AAAAJ&hl=en"><strong>Google Scholar</strong></a> •
<a href="https://www.researchgate.net/profile/May-Zune"><strong>ResearchGate</strong></a> •
<a href="https://www.linkedin.com/in/mayzune/"><strong>LinkedIn</strong></a> •
<a href="https://mayzune.com/"><strong>Blog</strong></a> •

</p>

<p align="left">
📄 Companion to <a href="../README.md"><strong>README.md</strong></a> •
<a href="./DATASHEET.md"><strong>DATASHEET.md</strong></a> •
<a href="./ALGORITHMS.md"><strong>ALGORITHMS.md</strong></a>
</p>

# 🗺️ SHINE — Architecture Decision Records

This document records the main design decisions underlying the **SHINE** (Spatially Heterogeneous Infrastructure and Net-Zero Evaluation) notebooks, using a lightweight **MADR** (Markdown Architectural Decision Records) format. Each record documents the **Context**, the **Decision**, the **Alternatives considered** and the **Consequences**. Repository-wide decisions come first, followed by the decisions for each notebook in run order.

📖 Contents

- [Cross-cutting decisions](#-cross-cutting-decisions) (ADR-001–005)
- [Notebook 01 — Clean the EPC register](#-notebook-01--clean-the-epc-register) (ADR-006–007)
- [Notebook 02 — Clean the Verisk UKBuildings data](#-notebook-02--clean-the-verisk-ukbuildings-data) (ADR-008)
- [Notebook 03 — Prepare energy, weather and statistics](#-notebook-03--prepare-energy-weather-and-statistics) (ADR-009–010)
- [Notebook 04 — Check the UPRN link and floor area](#-notebook-04--check-the-uprn-link-and-floor-area) (ADR-011–012)
- [Notebook 05 — Classify homes into archetypes](#-notebook-05--classify-homes-into-archetypes) (ADR-013–015)
- [Notebook 06 — Compare the housing stock](#-notebook-06--compare-the-housing-stock) (ADR-016)
- [Notebook 07 — Heat demand and climate](#-notebook-07--heat-demand-and-climate) (ADR-017–018)
- [Notebook 08 — Winter peak demand](#-notebook-08--winter-peak-demand) (ADR-019–021)
- [Notebook 09 — Compare the influences on winter peak demand](#-notebook-09--compare-the-influences-on-winter-peak-demand) (ADR-022–024)
- [Notebook S1 — Cooling and ventilation](#-notebook-s1--cooling-and-ventilation) (ADR-025)

[Back to README](../README.md#-shine-spatially-heterogeneous-infrastructure-and-net-zero-evaluation)

---

# 🌐 Cross-cutting decisions

### ADR-001 — `1_source/` → `2_data/` → `3_output/` Folder Convention

**Context.**

Ten notebooks share large source extracts and pass intermediate files down the pipeline.

**Decision.**

Original files are kept in `1_source/` and never edited. Files made from them and used in the analysis are written to `2_data/`, and tables and figures to `3_output/manuscript/` or `3_output/supplementary/`. Each notebook lists its inputs and outputs in its first cell and stops with a message if an input is missing.

**Alternatives considered.**

Editing source files in place, or writing all outputs to one folder, was rejected because both make the origin of a value unclear.

**Consequences.**

Every table and figure can be traced to the notebook and source files that produced it, and a notebook can be re-run without repeating the earlier ones once its inputs exist.

---

### ADR-002 — One Settings File

**Context.**

The same numerical settings (set-point, degree-day base, boiler efficiency, COP, timing shares, test limits) are used by several notebooks.

**Decision.**

Every numerical setting is written once in `2_data/settings/settings.csv`, with its unit and description. Study areas, their weather files, their local authorities and the simulated floor areas are in separate files in `2_data/settings/`.

**Alternatives considered.**

Setting values within each notebook was rejected because a change could then be applied inconsistently.

**Consequences.**

A sensitivity run changes one file. The notebooks check that the three timing shares add up to 1.

---

### ADR-003 — Withholding Home-Level Records

**Context.**

EPC and Verisk records contain addresses and UPRNs that identify individual dwellings, and Verisk data are licensed.

**Decision.**

The source extracts and the home- and premise-level files in `2_data/epc/` and `2_data/verisk/` are not distributed. Every distributed file is aggregated to archetype, area or local-authority level.

**Alternatives considered.**

Publishing pseudonymised home-level files was rejected because floor area, built form and age band, combined with a small area, can still identify a dwelling, and because the Verisk licence does not permit redistribution.

**Consequences.**

Notebooks 01–05 cannot be re-run from the public files. Notebooks 06, 08 and 09 can, from the distributed area-level files; Notebooks 07 and S1 also need the weather files, which are obtained from their providers.

---

### ADR-004 — Reported Values From Saved Tables

**Context.**

Results are reported in the article, the Supplementary material and this documentation.

**Decision.**

Every reported number is taken from a table saved by a complete run of the notebooks. Numbers are not typed into the notebooks.

**Alternatives considered.**

Copying values from notebook displays was rejected because displays can be rounded or out of date.

**Consequences.**

A change of settings or data propagates to every table on re-running the notebooks.

---

### ADR-005 — Published Archetype Simulations, No New Simulations

**Context.**

Comparing stock representations requires the same thermal assumptions for every representation, area and scenario.

**Decision.**

The hourly profiles of the fourteen published archetypes are used unchanged for every area and stock representation. No new building simulations are run; areas differ only in archetype shares, climate factors and, in the dwelling-size test, size factors.

**Alternatives considered.**

Simulating each area with its own weather and dwelling geometries was rejected because the differences between stock representations would then be mixed with differences in modelling.

**Consequences.**

The differences between stock representations come only from archetype weighting. Absolute peaks depend on the simulated dwellings, which do not represent regional variation in fabric, occupancy or heating practice.

[Back to top](#️-shine--architecture-decision-records)

---

# 📍 Notebook 01 — Clean the EPC register

### ADR-006 — Latest Certificate for Each Dwelling

**Context.**

A dwelling can have several certificates, lodged at each sale or letting.

**Decision.**

Each dwelling is identified by its UPRN, or by its address and postcode where the UPRN is missing, and only the certificate with the latest lodgement date and time is kept. Houses and bungalows are selected after deduplication, so a dwelling whose latest certificate is for another property type is removed.

**Alternatives considered.**

Keeping all certificates was rejected because it counts dwellings more than once. Selecting houses before deduplication was rejected because an earlier certificate could then represent a dwelling now recorded as another type.

**Consequences.**

EPC counts are of dwellings, not certificates. The repeat-certificate check (`01_epc_repeat_certificates`) shows how consistently one dwelling is recorded.

---

### ADR-007 — EPC as the Reference, Not the Truth

**Context.**

Relative differences need a common denominator, but no dataset gives the true stock.

**Decision.**

EPC estimates are the reference for relative differences. EPC is not treated as a definitive account of the stock: it covers only assessed dwellings and records internal floor area as assessed.

**Alternatives considered.**

Averaging the two datasets was rejected because the effect of the choice of dataset would then be hidden.

**Consequences.**

Differences are reported as Verisk relative to EPC. The remaining harmonised difference is not attributed to error in either dataset.

[Back to top](#️-shine--architecture-decision-records)

---

# 📍 Notebook 02 — Clean the Verisk UKBuildings data

### ADR-008 — Premises of One to Three Storeys

**Context.**

The archetypes are bungalows and houses of up to three storeys. Verisk records premises, which may be buildings or parts of buildings.

**Decision.**

Residential premises of one to three storeys are kept and domestic outbuildings are removed. One-storey premises can be bungalows; two- and three-storey premises can be houses. Premises of four or more storeys are not used. Premises are kept whatever their number of addresses, and the number is recorded for later harmonisation.

**Alternatives considered.**

Removing multi-address premises at this stage was rejected because the as-recorded representation must keep them for the dataset comparison.

**Consequences.**

The as-recorded representation includes converted houses and small blocks of flats counted as single premises; their effect is quantified in Notebook 08.

[Back to top](#️-shine--architecture-decision-records)

---

# 📍 Notebook 03 — Prepare energy, weather and statistics

### ADR-009 — Archetype Profiles Summed Over Rooms

**Context.**

The simulation outputs give heating and cooling for each room.

**Decision.**

Room values are summed into one hourly heating profile and one hourly cooling profile for each archetype and fabric state, after checking that every file has the same 8,760 hours, values in W and no partial gaps.

**Alternatives considered.**

Working with room-level profiles was rejected because the stock analysis needs one profile per archetype.

**Consequences.**

Room-level detail is not used beyond this notebook.

---

### ADR-010 — Area Totals From Local Authorities

**Context.**

Official statistics are published by local authority, while the study areas are groups of local authorities.

**Decision.**

Official dwellings and metered gas are summed over the local authorities of each area listed in `2_data/settings/local_authorities.csv`. The notebook stops if a listed local authority is not found.

**Alternatives considered.**

Using published county or regional totals was rejected because their boundaries do not match all study areas.

**Consequences.**

Each area total is reproducible from the list of local authorities.

[Back to top](#️-shine--architecture-decision-records)

---

# 📍 Notebook 04 — Check the UPRN link and floor area

### ADR-011 — Floor-Area Conversion From UPRN-Linked Homes

**Context.**

EPC records internal floor area. Verisk records gross area, the footprint multiplied by the number of storeys, which is larger. The archetype limits are defined on an internal basis.

**Decision.**

The conversion ratio is the median of Verisk gross area ÷ EPC floor area for linked homes with the same built form in both datasets, calculated by area and built form. The link is accepted only when linked homes agree on built form much more often than neighbour and random pairings.

**Alternatives considered.**

A single national ratio was rejected because ratios vary between built forms and areas. A ratio of separate dataset medians, without the link, is kept as a sensitivity case.

**Consequences.**

Conversion is the main step of harmonisation (`08_gap_causes`). Agreement between linked records shows correspondence of attributes, not their accuracy, because the datasets may share sources.

---

### ADR-012 — Linked Homes Not Used as a Sample

**Context.**

Linkage coverage varies between local authorities.

**Decision.**

Linked homes are used only to estimate conversion ratios. Stock compositions are derived from all eligible classified records of each representation.

**Alternatives considered.**

Classifying only linked homes was rejected because uneven coverage would bias the composition of some areas.

**Consequences.**

The stock representations are not restricted to linked homes, and their compositions are not affected by linkage coverage.

[Back to top](#️-shine--architecture-decision-records)

---

# 📍 Notebook 05 — Classify homes into archetypes

### ADR-013 — One Rule Set for Every Representation

**Context.**

Differences between representations should come from the data, not from the rules.

**Decision.**

The same fourteen-archetype rules, built form first and then floor area, are applied to EPC and to every Verisk version, following the published rule-based method. Dwellings that fit no rule are counted as unclassified.

**Alternatives considered.**

Dataset-specific thresholds were rejected because they would confound the dataset comparison.

**Consequences.**

Floor-area definition moves records across thresholds; this is the main source of the as-recorded difference.

---

### ADR-014 — Shared Storey Allocation for Large Detached Homes

**Context.**

Large detached archetypes `DT-L` and `DT-V` differ in storeys, which Verisk records and the EPC register does not.

**Decision.**

Verisk large detached premises are split by storeys. Large detached EPC dwellings are divided between `DT-L` and `DT-V` in the proportion of three-storey premises among large detached harmonised Verisk premises of the same area.

**Alternatives considered.**

Assigning every large detached EPC dwelling to one archetype was rejected because it would impose an arbitrary composition.

**Consequences.**

The two representations are not fully independent for these archetypes. Large detached homes are 4.4% of classified EPC homes and 6.7% of harmonised Verisk homes, which limits the influence of the shared allocation.

---

### ADR-015 — Unlabelled Terraces Split Equally

**Context.**

Some Verisk terraces have no end or mid label.

**Decision.**

They are split equally between the end and mid positions of the same size class.

**Alternatives considered.**

Leaving them unclassified was rejected because it would understate terraces in some areas.

**Consequences.**

End and mid shares carry an assumption for unlabelled terraces.

[Back to top](#️-shine--architecture-decision-records)

---

# 📍 Notebook 06 — Compare the housing stock

### ADR-016 — Applicability Checked Against South Yorkshire

**Context.**

The archetypes were developed for South Yorkshire and are applied to nine other areas.

**Decision.**

Each area is compared with South Yorkshire on the share of EPC dwellings classified, the dissimilarity of archetype mixes and the ratio of archetype-specific median floor areas. Each area keeps its own archetype shares for each representation.

**Alternatives considered.**

Applying the South Yorkshire composition to every area was rejected because housing composition is one of the influences compared.

**Consequences.**

High coverage and similar sizes show that the classification transfers. They do not show that fabric, occupancy or heating practice are the same in every area.

[Back to top](#️-shine--architecture-decision-records)

---

# 📍 Notebook 07 — Heat demand and climate

### ADR-017 — Separate Annual and Peak Climate Factors

**Context.**

The archetypes were simulated with one weather file, and the study areas have different climates.

**Decision.**

Annual heat is scaled by the ratio of heating degree days, and peak demand by the ratio of first-percentile temperature differences from the 20 °C set-point, each relative to the simulation file. Each area applies one factor to all of its stock representations.

**Alternatives considered.**

One degree-day factor for both was rejected because the peak depends on how cold it gets, not on the length of the heating season. Re-simulating with local weather was rejected under `ADR-005`.

**Consequences.**

Climate changes absolute peaks but not the relative differences between representations within an area. The factors change the magnitude of the profiles but not their timing or regional thermal response.

---

### ADR-018 — Metered Gas as a Magnitude Check

**Context.**

No measured heat-pump peaks are available for the study areas.

**Decision.**

Simulated annual gas input for the existing fabric is compared with metered domestic gas per meter, as a check of the magnitude of annual demand. The comparison is repeated with demand scaled to median floor areas.

**Alternatives considered.**

Calibrating the archetypes to metered gas was rejected because metered gas includes hot water and cooking and covers all homes with a gas meter, including flats.

**Consequences.**

The comparison does not validate winter peaks, post-retrofit demand or the stock representations.

[Back to top](#️-shine--architecture-decision-records)

---

# 📍 Notebook 08 — Winter peak demand

### ADR-019 — Expected Coincident Peak With One-Hour Timing Shifts

**Context.**

Every home of an archetype follows the same simulated day, so a pure sum of profiles assumes that all homes peak at the same hour. 

**Decision.**

Each archetype profile is combined with copies shifted one hour earlier and one hour later, weighted by the timing shares in `settings.csv`. The peak is the maximum of the weighted area profile over December–February.

**Alternatives considered.**

Random sampling of homes was rejected for the main estimate because the weighted profile gives the expected demand of a large group directly. Random groups are used in Notebook 09 to examine smaller groups.

**Consequences.**

The modelled diversity factors are low and should not be used as empirical diversity factors for network design. The timing weights are an assumption; they have not been validated or varied.

---

### ADR-020 — Constant COP

**Context.**

Heat-pump type, flow temperature and emitters are not modelled.

**Decision.**

Delivered heat is converted to electricity with a constant COP of 3.0, with 2.44 as a sensitivity case.

**Alternatives considered.**

A temperature-dependent COP was rejected because the heat-pump systems of the stock are unknown.

**Consequences.**

The COP changes absolute peaks but not the relative differences between representations.

---

### ADR-021 — Harmonisation Steps Tested in Both Orders

**Context.**

Floor-area conversion and the exclusion of multi-address premises both change the Verisk composition.

**Decision.**

The Verisk–EPC difference is recalculated with each step alone, with both, with exactly one address, with the ratio without the link, and with Verisk built-form shares applied to the EPC size mix.

**Alternatives considered.**

Reporting only the fully harmonised result was rejected because the contribution of each step would be unknown.

**Consequences.**

The steps show which harmonisation choice matters most; they are not an additive decomposition.

[Back to top](#️-shine--architecture-decision-records)

---

# 📍 Notebook 09 — Compare the influences on winter peak demand

### ADR-022 — Contrasts on a Common kW-per-Home Basis

**Context.**

The influence of the stock representation is judged against retrofit, housing composition and climate.

**Decision.**

Each influence is measured as an absolute difference in peak per home with everything else fixed: retrofit and dataset within each area, housing composition and climate over all 45 pairs of areas. The mean, smallest and largest difference are reported.

**Alternatives considered.**

A variance decomposition or regression was rejected because the comparisons share areas and assumptions, and ten areas do not support independent effect estimates.

**Consequences.**

The contrasts are descriptive sensitivities under common assumptions, not causal effects. The climate contrast reflects the range of typical-year factors of the assigned stations; pairs of areas that share a weather file have no climate difference.

---

### ADR-023 — Demand-Based Planning Measures

**Context.**

Planning needs measures that relate retrofit to electrical demand.

**Decision.**

Peak per home, peak avoided by whole-house retrofit and homes per MW allocated to space heating are reported for each representation, at COP 3.0 and 2.44.

**Alternatives considered.**

Estimating network hosting capacity was rejected because it requires local network data, concurrent loads and equipment ratings.

**Consequences.**

Homes per MW expresses demand only; it is not the number of installations a network can accommodate.

---

### ADR-024 — Random Groups and Uniform Redistribution as Sensitivity Analyses

**Context.**

Area averages hide variation between smaller groups of homes, and the timing of heat within a day affects the peak.

**Decision.**

Groups of 20–2,000 homes are drawn at random from each area's EPC composition and timing shares (2,000 draws per size, fixed seed), and the 5th–95th percentile range of group peaks is reported. Separately, each day's heat is spread evenly over 24 hours to give a theoretical lower bound on the peak with the same daily heat.

**Alternatives considered.**

Simulating heat-pump controls and thermal storage was rejected because they are not represented in the archetype simulations.

**Consequences.**

The group ranges do not describe real neighbourhoods, where similar dwellings cluster and household operation is correlated. The redistribution result is not an achievable control strategy.

[Back to top](#️-shine--architecture-decision-records)

---

# 📍 Notebook S1 — Cooling and ventilation

### ADR-025 — Sensible Thermal Cooling, Not Cooling Electricity

**Context.**

Whole-house retrofit changes cooling demand as well as heating demand.

**Decision.**

The EnergyPlus output `Zone Air System Sensible Cooling Rate` is reported by month, outdoor-temperature band and archetype, and for the day with the highest daily mean outdoor temperature, using the EPC-weighted average home.

**Alternatives considered.**

Converting cooling to electricity was rejected because no cooling system is specified.

**Consequences.**

The results describe sensible thermal cooling, which can include the effect of supplied outdoor air. They do not quantify cooling electricity, latent cooling, overheating risk or summer network demand.

[Back to top](#️-shine--architecture-decision-records)
