---
editor_options: 
  markdown: 
    wrap: 72
---

# CAMELS-PE: Catchment Attributes and Meteorology for Large-sample Studies - Peru

## Overview

CAMELS-PE is a large-sample hydrological dataset for 136 catchments in
Peru (including transboundary catchments). It provides daily
hydrometeorological time series for 1981–2025, static catchment
attributes, and geospatial information for the catchments and gauging
stations. The dataset follows the structure of the CAMELS family of
datasets and is designed to support hydrological modelling,
regionalisation, and climate–streamflow analysis.

------------------------------------------------------------------------

## Dataset Structure

```         
CAMELS-PE/
│
├── 01_metadata/
│   ├── stations.csv
│   └── data_dictionary.csv
│
├── 02_attributes/
│   ├── topographic_attributes.csv
│   ├── climatic_indices.csv
│   ├── hydrological_signatures.csv
│   ├── hydrological_signatures_sim.csv
│   ├── land_cover_attributes.csv
│   ├── land_cover_class_annual.csv
│   ├── land_cover_subclass_annual.csv
│   ├── land_cover_classification.csv
│   ├── geologic_attributes.csv
│   ├── soil_attributes.csv
│   ├── soil_classes.csv
│   ├── soil_classification.csv
│   └── human_intervention_attributes.csv
│
├── 03_timeseries/
│   ├── timeseries.csv
│   └── by_catchment/
│       ├── PE_XXXX.csv
│       └── ...
│
└── 04_geospatial/
    ├── camels_pe_gauges.gpkg
    ├── camels_pe_catchments.gpkg
    └── by_catchment/
        ├── PE_XXXX/
        │   ├── PE_XXXX_outlet.gpkg
        │   └── PE_XXXX_catchment.gpkg
        └── ...
```

All files are indexed by `gauge_id` (PE_xxxxx). Missing values are
coded as `NA`.

------------------------------------------------------------------------

## Metadata (01_metadata)

-   **stations.csv**: gauge name, region (Pacific, Atlantic, Titicaca),
    coordinates, elevation, observation period and percentage of valid
    observations, and the nesting of the catchments
    (`is_nested`, `nested_group_id`, `downstream_gauge_id`,
    `upstream_gauge_id`). Gauge coordinates correspond to the catchment
    outlets, i.e. the gauge locations snapped to the drainage network
    derived from the 90 m SRTM DEM used to delineate the catchments;
    `gauge_elev` is the FABDEM elevation at that point.
-   **data_dictionary.csv**: description, unit and source of every
    variable in every file.

------------------------------------------------------------------------

## Catchment Attributes (02_attributes)

-   **Topography** (FABDEM v1.2): area and perimeter (geodesic),
    elevation statistics and mean slope.
-   **Climatic indices** (1981–2025; PISCOp v3.0 and PISCOt v1.2): mean
    precipitation, PET (Hargreaves–Samani, `pet_mean`), aridity index
    (`aridity`), precipitation seasonality, and high- and
    low-precipitation statistics. The indices are computed from the
    reference products only; the alternative precipitation and PET
    products are provided as time series (see below).
-   **Hydrological signatures**:
    -   `hydrological_signatures.csv`: computed from **observed**
        streamflow, using complete hydrological years (1 September–31
        August) with at least 90% of daily observations. Provided for
        catchments with at least five valid years (109 of 136); the
        period used is given in `q_obs_start`, `q_obs_end`,
        `q_obs_years` and `q_obs_frac`.
    -   `hydrological_signatures_sim.csv`: the same signatures computed
        from **simulated** streamflow (PISCO-ARNOVIC v1.1) for all 136
        catchments (1981–2025).
-   **Land cover** (MapBiomas Peru, Ecuador and Colombia):
    -   `land_cover_attributes.csv`: percentage of each class in 2024,
        including glaciers (`glacier_perc`) and water bodies without
        glaciers (`water_body_perc`).
    -   `land_cover_class_annual.csv` and
        `land_cover_subclass_annual.csv`: annual percentages for
        1985–2024 (6 classes and 29 subclasses, long format).
    -   `land_cover_classification.csv`: correspondence between the
        MapBiomas codes, the subclasses and the classes.
-   **Geology** (GLiM v1.1 and GLHYMPS v2.0): percentage of each of the
    16 GLiM lithological classes (`glim_<code>_perc`), the two dominant
    classes, the percentage of carbonate rocks, and subsurface porosity
    and permeability.
-   **Soil** (DSOLMap, USDA Soil Taxonomy):
    -   `soil_attributes.csv`: percentage of each soil order, and the
        dominant soil order, suborder and great group, and the dominant
        texture class of each of the three horizons, with their
        percentages.
    -   `soil_classes.csv`: percentage of each suborder, great group
        and texture class of horizons 1–3 (`texture_h1` to
        `texture_h3`) in each catchment (long format; the classes of
        each level sum to 100 %).
    -   `soil_classification.csv`: hierarchy order > suborder > great
        group and the 12 USDA texture classes.
-   **Human intervention** (ANA): water availability accreditations
    (ADH) for surface water and groundwater (number, accredited volume
    in hm³ yr⁻¹ and mm d⁻¹, dominant use), reservoirs (number, storage
    capacity in hm³ and mm, degree of regulation, dominant use), number
    of tailings dams, and a near-natural catchment indicator
    (`near_natural`). ADH certify water availability for a project;
    they are not water use rights or abstractions.

------------------------------------------------------------------------

## Time Series (03_timeseries)

### timeseries.csv

Daily time series for all catchments in long format (one row per
catchment and day):

| Variable | Description | Unit | Source |
|----|----|----|----|
| `prec_pisco` | Precipitation (reference) | mm d⁻¹ | PISCOp v3.0 |
| `prec_sd_pisco` | Spatial standard deviation of precipitation within the catchment | mm d⁻¹ | PISCOp v3.0 |
| `prec_chirps` | Precipitation (alternative) | mm d⁻¹ | CHIRPS v3 |
| `prec_era5land` | Precipitation (alternative) | mm d⁻¹ | ERA5-Land |
| `pet_hs` | PET, Hargreaves–Samani (reference) | mm d⁻¹ | PISCOt v1.2 |
| `pet_pt` | PET, Priestley–Taylor | mm d⁻¹ | PISCOt v1.2, ERA5-Land |
| `pet_ou` | PET, Oudin | mm d⁻¹ | PISCOt v1.2 |
| `tmin`, `tmean`, `tmax` | Air temperature | °C | PISCOt v1.2 |
| `srad` | Surface solar radiation | MJ m⁻² d⁻¹ | ERA5-Land |
| `vprp` | Vapour pressure | hPa | ERA5-Land |
| `flow_obs` | Observed streamflow after quality control | mm d⁻¹ | SENAMHI |
| `flow_obs_m3s` | Observed streamflow after quality control | m³ s⁻¹ | SENAMHI |
| `flow_obs_raw` | Observed streamflow before quality control | mm d⁻¹ | SENAMHI |
| `flow_obs_flag` | Quality-control flag (1 pass, 3 suspect, 4 fail, 9 missing) | \- | Derived |
| `flow_obs_qc_test` | Test that flagged the value (flags 3 and 4 only) | \- | Derived |
| `flow_sim` | Simulated streamflow | mm d⁻¹ | PISCO-ARNOVIC v1.1 |
| `flow_sim_m3s` | Simulated streamflow | m³ s⁻¹ | PISCO-ARNOVIC v1.1 |

To obtain one column per catchment for a given variable (wide format):

``` r
library(data.table)
ts <- fread("03_timeseries/timeseries.csv")
prec_wide <- dcast(ts, date ~ gauge_id, value.var = "prec_pisco")
```

``` python
import pandas as pd
ts = pd.read_csv("03_timeseries/timeseries.csv", parse_dates=["date"])
prec_wide = ts.pivot(index="date", columns="gauge_id", values="prec_pisco")
```

### by_catchment/

One CSV file per catchment with the same variables (without
`gauge_id`).

### Quality control of the observed streamflow

The observed streamflow was screened with tests adapted from QARTOD
(U.S. IOOS, 2018): gross range, spike (precipitation-supported spikes
are kept and flagged as suspect), flat line (7–30 days suspect, more
than 30 days removed) and linearly interpolated values. The time series
include the series before quality control (`flow_obs_raw`), the daily
flag (`flow_obs_flag`) and the test that flagged each value
(`flow_obs_qc_test`), so that users can apply their own criteria. The
number of suspect and removed values per gauge is given in
`stations.csv` (`flow_obs_n_suspect`, `flow_obs_n_fail`,
`flow_obs_perc_fail`).

### Day definitions

-   Precipitation, temperature and PET (PISCO): Peruvian meteorological
    day, 07:00–07:00 local time (UTC−5). The value of day *d* is
    accumulated from 07:00 on day *d* to 07:00 on day *d* + 1.
-   Simulated streamflow (PISCO-ARNOVIC): driven by PISCOp and PISCOt,
    and therefore follows the same meteorological day.
-   Observed streamflow: calendar day, 00:00–24:00 local time. It
    therefore overlaps the PISCO day by 17 h, and precipitation lags
    streamflow by 7 h; this offset matters mainly in small,
    fast-responding catchments.
-   ERA5-Land variables (`srad`, `vprp`, `prec_era5land`): UTC day
    (19:00–19:00 local time).
-   CHIRPS v3 (`prec_chirps`): daily totals as distributed by the
    Climate Hazards Center. Daily values are obtained by disaggregating
    pentadal totals, so the day boundary is less precise than for the
    gauge-based PISCOp product.

### Notes on the alternative products

-   The alternative precipitation and PET products are provided to
    characterise the uncertainty of the water balance. The reference
    products are `prec_pisco` (PISCOp v3.0) and `pet_hs` (Hargreaves–Samani).
-   ERA5-Land precipitation has a wet bias in the Andes and is
    considerably higher than the gauge-based products (PISCOp,
    CHIRPS); it should be used with care in water-balance studies.

### Known issues and expected missing values

-   Observed streamflow is missing outside the record of each gauge and
    where values were removed by quality control (`flow_obs_flag` = 4
    or 9). Meteorological forcings and simulated streamflow have no
    gaps.
-   Observed hydrological signatures are `NA` for the 27 catchments with
    fewer than five valid hydrological years. `adh_ratio` and
    `reservoir_dor` are `NA` where the observed mean streamflow is not
    available, and reservoir volumes are `NA` (or lower bounds) where
    dams have no registered capacity.
-   `high_prec_timing` is `NA` in 5 catchments, because two or more
    seasons have the same number of high-precipitation days (tie rule
    of Addor et al., 2017).
-   `slope_fdc` of the simulated signatures is `NA` in 2 catchments
    (PE_113, PE_201201).
-   In a few catchments (e.g. PE_47E13530, PE_230712) the mean observed
    streamflow exceeds the mean precipitation (runoff ratio > 1). This
    may reflect an underestimation of precipitation in hyper-arid areas,
    groundwater or inter-basin inflows; these catchments should be used
    with care in water-balance studies.
-   The MapBiomas annual series show jumps of 10–14 percentage points
    in 1987 in catchments PE_220201, PE_220205, PE_220206, PE_220213 and
    PE_472210B6, which are likely classification artefacts of the
    source product.
-   In a few high-Andean catchments, notably PE_221309 and PE_230801,
    the annual land-cover series fluctuate by several percentage points
    from one year to the next between pasture (`agricul_perc`) and
    grassland (`non_forest_perc`). These fluctuations likely reflect the
    difficulty of separating both classes in the source product rather
    than actual land-cover change; multi-year averages are recommended
    for trend analyses.
-   The soil suborders and great groups follow the legend of DSOLMap,
    which uses names of the USDA Soil Taxonomy prior to 1999 (e.g.
    Ochrepts, Cryochrepts, Tropudults; Ochrepts are now split into
    Ustepts, Udepts and Xerepts). For the horizons, only the USDA
    texture class of each of the three horizons is provided, from the
    shallowest (h1) to the deepest (h3).
-   The dominant suborder and great group are determined independently
    of the dominant order, so they may belong to a different order. This
    occurs in PE_204504, PE_212500 and PE_213500, where Entisols are the
    dominant order but are split among several suborders, none of which
    exceeds the Ochrepts (Inceptisols).
-   The suborder percentages of `soil_classes.csv` were computed with
    the same DSOLMap raster as the order percentages of
    `soil_attributes.csv`, in a separate zonal analysis; summed by
    order, they differ from them by less than 0.1 percentage points.

------------------------------------------------------------------------

## Geospatial Data (04_geospatial)

-   **camels_pe_gauges.gpkg**: gauge locations, with the COMID of the
    PISCO-ARNOVIC river reach.
-   **camels_pe_catchments.gpkg**: catchment boundaries. Adjacent
    catchments share identical borders, and nested catchments are fully
    contained within their downstream catchments.
-   **by_catchment/**: outlet point and catchment polygon of each
    catchment.

All geospatial data are provided in WGS84 (EPSG:4326).

------------------------------------------------------------------------

## Data Sources

-   **PISCOp v3.0**: Precipitation (reference)
-   **PISCOt v1.2**: Air temperature; PET (Hargreaves–Samani, Oudin)
-   **CHIRPS v3**: Precipitation (alternative)
-   **ERA5-Land**: Solar radiation, vapour pressure, precipitation
    (alternative); PET (Priestley–Taylor, with PISCOt)
-   **SENAMHI**: Observed streamflow
-   **PISCO-ARNOVIC v1.1**: Simulated streamflow
-   **SRTM (90 m)**: Catchment delineation
-   **FABDEM v1.2**: Gauge and catchment elevation, slope
-   **MapBiomas Peru, Ecuador and Colombia** (Collection 4): Land
    cover (1985–2024)
-   **GLiM v1.1 / GLHYMPS v2.0**: Lithology, porosity and permeability
-   **DSOLMap**: Soil orders, suborders, great groups and horizon
    textures
-   **ANA (Peru)**: Water availability accreditations and dams

------------------------------------------------------------------------

## Version

CAMELS-PE v2.0\
Period: 1981–2025

Main changes with respect to v1.0.1:

-   Corrected catchment boundaries (no overlaps or gaps between adjacent
    catchments); gauges snapped to the DEM-derived drainage network; all
    attributes and catchment-averaged series recomputed.
-   Time series for 1981–2025 re-extracted with PISCOp v3.0, plus
    alternative precipitation (CHIRPS v3, ERA5-Land) and PET
    (Priestley–Taylor, Oudin) products.
-   Revised quality control of the observed streamflow, with the series
    before quality control and daily flags; streamflow also in m³ s⁻¹.
-   Hydrological signatures computed from observed streamflow; signatures
    from simulated streamflow in a separate file.
-   Annual land-cover series (1985–2024), glaciers as a separate
    attribute, areal percentages of all geological classes, ADH and
    reservoir volumes in mm, degree of regulation, tailings dams and
    near-natural catchment indicator.
-   Soil suborders, great groups and the texture classes of three
    horizons (DSOLMap), in addition to the soil orders.
-   Mean slope recomputed at the native FABDEM resolution.

-   DOI of this version (v2.0): https://doi.org/10.5281/zenodo.23890227
-   Concept DOI (all versions; always resolves to the latest version):
    https://doi.org/10.5281/zenodo.20058778

------------------------------------------------------------------------

## Citation

If you use this dataset, please cite:

> Llauca, H., Montesinos-Caceres, C., Gutierrez-Reynaga, M., and
> Lavado-Casimiro, W. (2026). CAMELS-PE: Catchment Attributes and
> Meteorology for Large-sample Studies in Peru (v2.0) [Data set].
> Zenodo. https://doi.org/10.5281/zenodo.23890227

------------------------------------------------------------------------

## License

This dataset is distributed under the terms of the CC-BY 4.0 license.

------------------------------------------------------------------------

## Contact

For questions or collaborations:

Harold Llauca
[hllauca\@senamhi.gob.pe](mailto:hllauca@senamhi.gob.pe){.email}\
Servicio Nacional de Meteorología e Hidrología del Perú (SENAMHI)
