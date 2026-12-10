# Northern Dusky Salamander Habitat Suitability: Climate Change vs. Urbanization

## Project Overview

This project investigates the relative impacts of climate change and urbanization on the projected habitat suitability of the northern dusky salamander (*Desmognathus fuscus*) by 2050.

Species distribution modeling and GIS-based spatial analyses were used to evaluate changes in habitat suitability across eastern North America, with additional analyses examining the vulnerability of currently suitable habitat and documented salamander occurrence locations.

Completed as a graduate GIS research project at the Georgia Institute of Technology.

## Objectives

- Develop a baseline habitat suitability model for the northern dusky salamander.
- Project habitat suitability under three future environmental scenarios.
- Compare the magnitude and spatial distribution of climate-driven and urbanization-driven suitability changes.
- Determine whether projected habitat suitability losses are disproportionately concentrated in currently suitable habitat and documented occurrence locations.
- Statistically compare projected suitability changes among scenarios.

## Software and Tools

- **ArcGIS Pro** — raster processing, spatial analysis, data extraction, and cartographic visualization.
- **MaxEnt 3.4.1** — species distribution modeling and environmental predictor evaluation.
- **Microsoft Excel** — data processing, statistical analysis, and visualization.

## Data Sources

| Dataset | Source | Description |
|---|---|---|
| Species occurrences | GBIF | Northern dusky salamander occurrence records, 2000–2026 |
| Historical climate | WorldClim | Bioclimatic variables, 1970–2000 |
| Projected climate | WorldClim | MRI-ESM2-0, SSP2-4.5, 2041–2060 |
| Urban land fraction | Gao & Pesaresi (2021) | Baseline 2020 and projected 2050 urbanization under SSP2 |

## Methodology

### Data Preparation

- Filtered GBIF occurrence records based on geographic location, coordinate uncertainty, occurrence status, and geospatial quality.
- Obtained 2,884 filtered occurrence records representing 1,493 unique environmental raster cells.
- Integrated historical and projected environmental raster datasets at approximately 1 km resolution.
- Selected four bioclimatic variables and urban land fraction as environmental predictors.

### Species Distribution Modeling

A MaxEnt habitat suitability model was trained using historical climate conditions and baseline urbanization data, with a 75% training and 25% testing split.

Four environmental scenarios were evaluated:

| Scenario | Climate | Urbanization |
|---|---|---|
| Baseline | Historical | 2020 |
| Climate-only | 2050 | 2020 |
| Urbanization-only | Historical | 2050 |
| Combined | 2050 | 2050 |

Model performance was evaluated using AUC, percent contribution, permutation importance, and environmental response curves.

### Spatial Analysis

Future habitat suitability rasters were compared with baseline suitability using ArcGIS Pro's Raster Calculator.

Suitability changes were classified into three categories:

- Substantial loss: decrease greater than 0.10.
- Little change: between −0.10 and +0.10.
- Substantial gain: increase greater than 0.10.

Additional analyses evaluated projected changes within areas of high baseline suitability and at documented occurrence locations using raster classification, conditional raster operations, and Extract Multi Values to Points.

### Statistical Analysis

Projected suitability changes were compared across 1,493 unique occurrence cells using:

- Friedman test.
- Kendall's W effect size.
- Paired Wilcoxon signed-rank tests.
- Holm correction for multiple comparisons.

## Results

### Habitat Suitability Projections

![Habitat Suitability Maps](figures/Multipanel_Map.png)

Climate change was projected to cause widespread decreases in habitat suitability throughout the central and southern Appalachian Mountains, with increases farther north.

Urbanization alone produced comparatively minor, localized suitability changes. The combined scenario closely resembled the climate-only scenario.

### Model Performance and Predictor Importance

The MaxEnt model achieved training and testing AUC values of 0.838.

| Environmental predictor | Percent contribution | Permutation importance |
|---|---:|---:|
| Maximum temperature of warmest month (BIO5) | 51.9% | 31.0% |
| Precipitation seasonality (BIO15) | 20.1% | 35.7% |
| Annual precipitation (BIO12) | 15.8% | 11.3% |
| Precipitation of warmest quarter (BIO18) | 11.1% | 21.0% |
| Urban land fraction | 1.1% | 1.0% |

### Overall Projected Suitability Changes

![Overall Suitability Changes](figures/Overall_Suitability_Changes.png)

Across approximately 3.93 million valid raster cells, climate change produced substantially greater suitability changes than urbanization.

### Vulnerability of Currently Suitable Habitat

![Substantial Suitability Loss](figures/Substantial_Suitability_Loss.png)

| Spatial subset | Climate-only loss | Urbanization-only loss | Combined loss |
|---|---:|---:|---:|
| All modeled cells | 27.77% | 0.29% | 27.74% |
| Baseline suitability ≥0.50 | 64.46% | 1.26% | 64.35% |
| Baseline suitability ≥0.70 | 75.89% | 1.41% | 75.74% |
| Documented occurrence cells | 68.79% | 0.33% | 68.92% |

Projected climate-driven suitability losses were disproportionately concentrated within currently suitable habitat and documented occurrence locations.

### Statistical Results

Projected suitability changes differed among the three scenarios:

- Friedman test: χ²(2) = 818.80, p < 0.001.
- Kendall's W = 0.274.
- All pairwise Wilcoxon comparisons were statistically significant following Holm correction.

Despite their statistical differences, the climate-only and combined scenarios produced nearly identical ecological patterns. Statistical significance should be interpreted cautiously due to potential spatial autocorrelation.

## Key Findings

- Climate change had a substantially greater projected impact on modeled habitat suitability than urbanization.
- Currently suitable habitat was disproportionately affected by projected climate-driven losses.
- Documented occurrence cells experienced substantial projected climate-driven losses at approximately 2.48 times the proportion observed across the broader study region.
- Localized patches of increased suitability within the Appalachian Mountains may warrant further investigation as potential elevational refugia.

## Limitations and Future Research

- Urban land fraction is a coarse proxy for urbanization-related impacts on stream and riparian habitats.
- Only one climate model and emissions scenario were evaluated.
- Potential spatial autocorrelation may influence model evaluation and statistical significance.
- Habitat suitability does not directly represent population abundance or demographic trends.
- Elevation, dispersal, and landscape connectivity were not explicitly modeled.

Future research could incorporate finer-resolution land-use data, stream quality, impervious surface coverage, multiple climate scenarios, and habitat connectivity analyses.

## Technical Skills Demonstrated

- Species distribution modeling
- Environmental raster integration and preprocessing
- Raster Calculator and conditional raster operations
- Spatial data extraction
- Raster classification and quantitative spatial analysis
- Biodiversity occurrence data processing
- Nonparametric statistical analysis
- Scientific cartography and data visualization
- Climate change vulnerability assessment

## Project Documentation

- [Full Research Report](https://github.com/MattAnderson426/Northern-Dusky-Salamander-Habitat-Suitability/blob/main/report/GIS%20Final.pdf).
- [Research Presentation](https://github.com/MattAnderson426/Northern-Dusky-Salamander-Habitat-Suitability/blob/main/report/GIS%20Final%20Presentation.pdf).
## Data References

- [GBIF Occurrence Download](https://doi.org/10.15468/dl.xmm762)
- [WorldClim Historical Climate Data](https://www.worldclim.org/data/worldclim21.html)
- [WorldClim Future Climate Projections](https://www.worldclim.org/data/cmip6/cmip6climate.html)
- [Gao & Pesaresi (2021) — Global 1-km Urban Land Projections]([https://doi.org/10.7927/1Z4R-EZ63](https://data.nasa.gov/dataset/global-1-km-downscaled-urban-land-extent-projection-and-base-year-grids-by-ssp-scenar-2000))

## Author

**Matthew Anderson**

M.S. Biology — Georgia Institute of Technology

Ecology, Evolution, and Behavior
