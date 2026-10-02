# Air-Pollution Surveillance During the 2026 Iran War

Code accompanying:

> Houdou, A., Kioumourtzoglou, M.-A., Ritz, B., Grady, S., Menouni, A., Wells, E. M., Balaw, G.,
> Kogevinas, M., Al-Delaimy, W. K. Conflict-related environmental exposures and the limits of air-pollution surveillance during the 2026 Iran war. 2026.
> [DOI once available]

## What this does

Two notebooks that together build and analyze site-level air-pollution dataset for 25 cities/sites in Iran and the Persian Gulf, comparing a 14-month pre-war baseline to the 28 February–30 April 2026 from the conflict period:

1. **`notebooks/01_create_dataframe.ipynb`** (Python) — reshapes raw CAMS NetCDF downloads onto a common `valid_time` axis, extracts the nearest grid cell(s) to each site, and assembles a long-format daily dataframe (`dataframe_all_cities.xlsx`).
2. **`notebooks/02_analysis.ipynb`** (R) — fits the interrupted time-series mixed-effects models (overall and per-city).

## Data

Download the CAMS global atmospheric composition forecasts from the [Copernicus Atmosphere Data Store](https://ads.atmosphere.copernicus.eu/datasets/cams-global-atmospheric-composition-forecasts) in compliance with the CAMS and the Copernicus license agreements (https://atmosphere.copernicus.eu/sites/default/files/repository/CAMS_data_license.pdf and (https://apps.ecmwf.int/datasets/licences/copernicus/).


## Requirements

**Python**: xarray, pandas, numpy, netCDF4, openpyxl

**R**: readxl, lme4, lmerTest, broom.mixed, dplyr, tidyr, ggplot2, writexl

## Running

1. Run `01_create_dataframe.ipynb` (Writing in Python) end to end to produce `dataframe_all_cities.xlsx`.
2. Run `02_analysis.ipynb` (Writing in R) to fit the models.

## License

MIT — see `LICENSE`.

## Contact

Anass Houdou, Herbert Wertheim School of Public Health and Human Longevity Science, University of California San Diego — [anhoudou@health.ucsd.edu]
