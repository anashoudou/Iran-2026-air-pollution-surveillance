# Air-Pollution Surveillance During the 2026 Iran War
Code for "Conflict-related environmental exposures and the limits of air-pollution surveillance during the 2026 Iran war" — builds a CAMS-derived pollutant dataset for 25 sites and fits the interrupted time-series models reported in the paper.

Code accompanying:

> Houdou, A., Kioumourtzoglou, M.-A., Ritz, B., Grady, S., Menouni, A., Wells, E. M., Balaw, G.,
> Kogevinas, M., Al-Delaimy, W. K. Conflict-Related Environmental Exposures and the Limits of
> Air-Pollution Surveillance during the 2026 Iran War. 2026.
> [DOI once available]

## What this does

Two notebooks that together build and analyze a daily, site-level air-pollution dataset for 25 cities/sites in Iran and the Persian Gulf, comparing a 14-month pre-war baseline to the 28 February–30 April 2026 from the conflict period:

1. **`notebooks/01_create_dataframe.ipynb`** (Python) — reshapes raw CAMS NetCDF downloads onto a common `valid_time` axis, extracts the nearest grid cell(s) to each site, and assembles a long-format daily dataframe (`dataframe_all_cities.xlsx`).
2. **`notebooks/02_analysis.ipynb`** (R) — fits the interrupted time-series mixed-effects models (overall and per-city).

## Data

Raw CAMS atmospheric composition data are not redistributed here (large, and available directly from the source). Download the CAMS global atmospheric composition forecasts from the [Copernicus Atmosphere Data Store](https://ads.atmosphere.copernicus.eu/datasets/cams-global-atmospheric-composition-forecasts) (free registration required) and arrange as `YYYY-MM/data_sfc.nc` and `YYYY-MM/data_plev.nc` per month, matching the layout expected by `01_create_dataframe.ipynb`.

`sites.xlsx` (included) lists the 25 sites' coordinates and how many nearest CAMS grid cells
to extract for each.

## Requirements

**Python**: xarray, pandas, numpy, openpyxl

**R**: readxl, lme4, lmerTest, broom.mixed, dplyr, tidyr, ggplot2, writexl

## Running

1. Run `01_create_dataframe.ipynb` end to end to produce `dataframe_all_cities.xlsx`.
2. Run `02_analysis.ipynb` to fit the models and generate the figures.

## Citation


## License

MIT — see `LICENSE`.

## Contact

Anass Houdou, Herbert Wertheim School of Public Health and Human Longevity Science, University of California San Diego — [anhoudou@health.ucsd.edu]
