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
<a href="./ADR.md"><strong>ADR.md</strong></a>
</p>

# 🧮 SHINE — ALGORITHMS

This document lists the rules, equations and settings used by the **SHINE** (Spatially Heterogeneous Infrastructure and Net-Zero Evaluation) notebooks, grouped by stage. Numerical settings are those of `2_data/settings/settings.csv`; the datasets are described in `DATASHEET.md`, and the reasons for each choice are in `ADR.md`. SHINE uses no statistical or machine-learning model fitted to data: every result follows from deterministic rules applied to the stock records and the archetype simulation profiles, except the random groups of Notebook 09.

| Stage | Methods | Notebooks |
|---|---|---|
| **Stock preparation** | Certificate deduplication, premise screening, address counts | 01, 02 |
| **Record linkage and harmonisation** | UPRN link test, floor-area conversion ratios, multi-address exclusion | 04, 05 |
| **Archetype classification** | Fourteen-archetype rules, storey split, unlabelled terraces, dissimilarity index | 05, 06 |
| **Demand estimation** | Climate factors, dwelling-size factor, annual heat, coincident winter peak, diversity factor | 03, 07, 08 |
| **Comparison and sensitivity** | Influence contrasts, planning measures, random groups, uniform redistribution, sensible cooling | 09, S1 |

📖 Contents

- [Stock preparation](#-stock-preparation)
- [Record linkage and harmonisation](#-record-linkage-and-harmonisation)
- [Archetype classification](#️-archetype-classification)
- [Demand estimation](#-demand-estimation)
- [Comparison and sensitivity](#️-comparison-and-sensitivity)
- [Settings](#️-settings)

[Back to README](../README.md#-shine-spatially-heterogeneous-infrastructure-and-net-zero-evaluation)

---

# 🧹 Stock preparation

| Method | Rule | Notebook |
|---|---|---|
| **Dwelling identifier (EPC)** | UPRN; where the UPRN is missing, the address and postcode with spaces and punctuation removed | 01 |
| **Latest certificate (EPC)** | The certificate with the latest lodgement date and time is kept for each dwelling | 01 |
| **Houses and bungalows (EPC)** | Property type house or bungalow on the latest certificate; flats, maisonettes and park homes removed | 01 |
| **Repeat-certificate check (EPC)** | For dwellings with several certificates: share with the same postcode on every certificate (limit `min_repeat_same_postcode`), same built form, and floor areas within 10% and 25% | 01 |
| **Residential premises (Verisk)** | `map_simple_use` residential; domestic outbuildings removed; `premise_floor_count` from 1 to 3 | 02 |
| **Bungalow (Verisk)** | A one-storey premise of a recognised built form | 02, 04, 05 |
| **Terrace labels (Verisk)** | Enclosed end- and mid-terraces grouped with end- and mid-terraces | 02 |
| **Address count (Verisk)** | `uprn_count` = 0: no recorded address; 1: one address; 2 or more: several addresses | 02 |

[Back to top](#-shine--algorithms)

---

# 🔗 Record linkage and harmonisation

| Method | Rule | Notebook |
|---|---|---|
| **Linked home** | An EPC dwelling whose UPRN matches a Verisk premise with exactly one recorded address | 04 |
| **Control pairings** | *Neighbour:* each linked EPC dwelling paired with the Verisk premise of another linked dwelling in the same postcode. *Random:* each linked EPC dwelling paired with a randomly permuted Verisk premise of the same area | 04 |
| **Agreement measures** | Share of pairs with the same built form; correlation of log EPC floor area with log Verisk gross area; share with the same number of habitable rooms | 04 |
| **UPRN link test** | Passes when Verisk premises without a UPRN ≤ `max_verisk_without_uprn`, built-form agreement of linked homes ≥ `min_form_agreement`, and agreement of linked homes exceeds the neighbour pairing by ≥ `min_gain_over_neighbour` percentage points | 04 |
| **Linkage coverage** | Share of EPC dwellings linked, by local authority, reported where a local authority has at least `min_homes_per_group` dwellings | 04 |
| **Floor-area conversion ratio** | Median of Verisk gross area ÷ EPC internal floor area for linked homes with the same built form in both datasets, by area and built form; interquartile range reported. Unlabelled terraces use the mean of the end- and mid-terrace ratios | 04, 05 |
| **Ratio without the link** | Median Verisk gross area ÷ median EPC floor area for all homes of a built form, excluding multi-address premises; used as a sensitivity case | 04, 05 |
| **Harmonised Verisk** | Gross area divided by the conversion ratio of its area and built form; premises with several addresses excluded; premises without a recorded address retained | 05 |

The intermediate Verisk versions are: floor area converted only; multi-address premises excluded only; harmonised with exactly one address; and harmonised with the ratio without the link.

[Back to top](#-shine--algorithms)

---

# 🏘️ Archetype classification

| Built form | Floor area (m²) | Archetype |
|---|---|---|
| Bungalow, detached | — | `B-DT` |
| Bungalow, any other built form | — | `B-SD` |
| Detached house | ≤ 150 | `DT-R` |
| Detached house | > 150, two storeys | `DT-L` |
| Detached house | > 150, three storeys | `DT-V` |
| Semi-detached house | ≤ 100; > 100 to 200; > 200 | `SD-R`; `SD-S`; `SD-V` |
| End-terrace house | ≤ 110; > 110 to 200; > 200 | `T-RE`; `T-VE`; `T-GE` |
| Mid-terrace house | ≤ 110; > 110 to 200; > 200 | `T-RM`; `T-VM`; `T-GM` |

| Method | Rule | Notebook |
|---|---|---|
| **Classification** | Built form first, then floor area (EPC internal area, Verisk gross or converted area); dwellings that fit no rule are unclassified | 05 |
| **Storey split, Verisk** | Large detached premises with two storeys are `DT-L` and with three storeys `DT-V`; rooms in the roof are not counted as a storey | 05 |
| **Storey split, EPC** | Large detached EPC dwellings are divided between `DT-L` and `DT-V` in the proportion of three-storey premises among large detached harmonised Verisk premises of the same area (`05_detached_storey_split`) | 05 |
| **Unlabelled terraces** | Verisk terraces without an end or mid label are split equally between the two positions; for median floor areas each counts as half a dwelling in each position | 05 |
| **Archetype share** | pₐ = homes in archetype *a* ÷ classified homes, by area and stock version | 05 |
| **Dissimilarity index** | D = ½ Σₐ \|pₐ(Verisk) − pₐ(EPC)\|, in per cent; 0 = same mix, 100 = no overlap. Calculated for the fourteen archetypes and for the five built-form groups; the built-form value is the lowest the archetype value could take | 06 |
| **Applicability check** | For each area relative to South Yorkshire: share of EPC dwellings classified; dissimilarity of EPC archetype mixes; ratio of archetype-specific median floor areas | 06 |

[Back to top](#-shine--algorithms)

---

# 🔥 Demand estimation

| Method | Rule | Notebook |
|---|---|---|
| **Archetype profile** | Hourly delivered heating (W) summed over the rooms of each archetype, for the existing (`base`) and retrofitted (`retrofit`) states | 03 |
| **Heating degree days** | HDD = Σₜ max(0, 15.5 − Tₜ) ÷ 24 over the 8,760 hours of a weather file | 03, 07 |
| **First-percentile temperature** | T₁ = the hourly outdoor temperature exceeded in 99% of the year (`coldest_hours`) | 03, 07 |
| **Annual climate factor** | F_annual = HDD_area ÷ HDD_simulation | 07 |
| **Peak climate factor** | F_peak = (20 − T₁,area) ÷ (20 − T₁,simulation), with the 20 °C heating set-point (`indoor_temperature`) | 07 |
| **Dwelling-size factor** | sₐ = 1 for the simulated house; or median floor area of the assigned dwellings ÷ simulated floor area (`archetype_models.csv`) | 07, 08 |
| **Annual heat per home** | H = F_annual Σₐ pₐ sₐ Hₐ, with Hₐ the simulated annual heat of archetype *a* | 07 |
| **Energy input** | Gas = H ÷ `boiler_efficiency`; electricity = H ÷ `cop` | 07, 08 |
| **Simulated-to-metered ratio** | Simulated gas input per dwelling (existing fabric) ÷ metered domestic gas per meter, by area | 07 |
| **Coincident winter peak** | q(t) = F_peak Σₐ pₐ sₐ [w₋ qₐ(t − 1) + w₀ qₐ(t) + w₊ qₐ(t + 1)]; the peak is the maximum of q(t) over the 2,160 hours of December–February, divided by `cop` for electricity. The weights are the shares of homes whose demand is one hour earlier, as simulated, or one hour later | 08 |
| **Climate method (sensitivity)** | The peak calculated with F_annual in place of F_peak | 08 |
| **COP (sensitivity)** | Electricity peak = heat peak ÷ `cop_cold_day` | 08, 09 |
| **Diversity factor** | Σₐ pₐ sₐ F_peak max_winter qₐ(t) ÷ peak of q(t); 1 means all archetypes peak at the same hour | 08 |
| **Harmonisation steps** | The Verisk–EPC peak difference recalculated for each intermediate Verisk version, and with Verisk built-form shares applied to the EPC size mix within each built form | 08 |

The time shift wraps from the last hour of the year to the first. The weighted profile gives the expected demand of a large group directly; no random sampling is used in Notebook 08.

[Back to top](#-shine--algorithms)

---

# ⚖️ Comparison and sensitivity

| Method | Rule | Notebook |
|---|---|---|
| **Retrofit contrast** | System-only EPC peak − whole-house EPC peak, in each area (10 comparisons) | 09 |
| **Dataset contrast** | \|Verisk peak − EPC peak\| at a fixed retrofit scenario, in each area (10 comparisons), as recorded and harmonised | 09 |
| **Housing-composition contrast** | EPC peaks with the climate factor of every area set to the mean factor; absolute difference over all 45 unordered pairs of areas | 09 |
| **Climate contrast** | Mean stock-weighted EPC peak before climatic scaling multiplied by each area's peak factor; absolute difference over all 45 pairs | 09 |
| **Summary of a contrast** | Mean, smallest and largest absolute difference (kW per home), and the same as a percentage of the lower value (of the system-only value for retrofit). Ranges describe differences between areas or pairs; they are not uncertainty intervals | 09 |
| **Planning measures** | Peak per home; peak avoided = system-only peak − whole-house peak; homes per MW = 1,000 ÷ peak per home (kW), also at `cop_cold_day`; means of the area values | 09 |
| **Random groups** | For each area and group size (20, 100, 500 and 2,000 homes), 2,000 groups drawn by multinomial sampling of archetype and timing (one hour earlier, as simulated, one hour later) from the EPC shares and the timing weights; the group peak is the highest winter hour of the group mean; 5th, 50th and 95th percentiles reported, also as a percentage of the area EPC peak and averaged over areas. Seed `random_seed` | 09 |
| **Uniform redistribution** | Each day's delivered heat of the weighted profile spread evenly over its 24 hours; the reduction is the difference between the winter peak as simulated and with even daily heat. A theoretical bound under unchanged daily heat, constant COP and no storage, comfort or heat-loss effects | 09 |
| **Sensible cooling bands** | Annual sensible cooling of the EPC-weighted average home by outdoor temperature of the simulation weather: below 10, 10–15, 15–20, 20–22, 22–26 and 26 °C or above (lower bound included, upper bound excluded) | S1 |
| **Hottest day** | The day with the highest daily mean outdoor temperature of the simulation weather | S1 |

[Back to top](#-shine--algorithms)

---

# ⚙️ Settings

| Setting | Value | Unit | Meaning |
|---|---|---|---|
| `random_seed` | 42 | — | Seed for every random draw |
| `indoor_temperature` | 20 | °C | Heating set-point of the simulations; used in the peak climate factor |
| `degree_day_base` | 15.5 | °C | Base temperature for heating degree days |
| `coldest_hours` | 1 | % | Share of the year used to define the cold temperature T₁ |
| `boiler_efficiency` | 0.85 | — | Gas boiler, for gas input |
| `cop` | 3.0 | — | Heat-pump COP, main case |
| `cop_cold_day` | 2.44 | — | Heat-pump COP, sensitivity case (median on the coldest day of the Electrification of Heat demonstration project) |
| `shift_one_hour_earlier` | 0.1875 | — | Share of homes whose demand is one hour earlier than simulated |
| `shift_none` | 0.625 | — | Share of homes with the simulated timing |
| `shift_one_hour_later` | 0.1875 | — | Share of homes whose demand is one hour later than simulated |
| `min_homes_per_group` | 100 | homes | Fewest homes needed to report a local authority or built-form group |
| `min_repeat_same_postcode` | 99 | % | Repeat EPC certificates of one UPRN that share a postcode |
| `max_verisk_without_uprn` | 10 | % | Verisk premises without a UPRN |
| `min_form_agreement` | 85 | % | Linked homes with the same built form in both datasets |
| `min_gain_over_neighbour` | 20 | percentage points | Built-form agreement of linked homes above that of the neighbour pairing |
| `max_ratio_difference` | 10 | % | Difference between the floor-area ratios with and without the UPRN link |

[Back to top](#-shine--algorithms)
