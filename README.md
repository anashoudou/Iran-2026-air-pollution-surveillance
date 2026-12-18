# Air-Pollution Surveillance During the 2026 Iran War

Code accompanying:

> Houdou, A., Kioumourtzoglou, M.-A., Ritz, B., Grady, S., Menouni, A., Wells, E. M., Balaw, G.,
> Kogevinas, M., Al-Delaimy, W. K. Conflict-related environmental exposures and the limits of air-pollution surveillance during the 2026 Iran war. 2026.
> [DOI once available]

## What this does

Notebooks that build and analyze a daily CAMS air-pollution dataset for 29 sites in Iran and Kuwait, comparing the pre-war baseline (from 1 January 2022) with the conflict period (28 February–30 April 2026):

1. **`notebooks/01_create_dataframe.ipynb`** (Python): builds the daily dataframes (`dataframe_all_grids.xlsx` and `dataframe_unique_grids.xlsx`).
2. **`notebooks/02_analysis_with_DK.ipynb`** (R): fits the interrupted time-series models (overall and per site), with Driscoll–Kraay standard errors for the overall model.
3. **`notebooks/02_analysis_with_no_DK.ipynb`** (R): same models without the Driscoll–Kraay correction (sensitivity analysis).

## Data

Download the CAMS global atmospheric composition forecasts from the [Copernicus Atmosphere Data Store](https://ads.atmosphere.copernicus.eu/datasets/cams-global-atmospheric-composition-forecasts) in compliance with the CAMS and the Copernicus license agreements (https://atmosphere.copernicus.eu/sites/default/files/repository/CAMS_data_license.pdf and https://apps.ecmwf.int/datasets/licences/copernicus/).

The processed data used in the analysis are also available in the `data` folder.

## Interactive maps

- [Overall analysis](https://anashoudou.github.io/Iran-2026-air-pollution-surveillance/interactive-maps/map-grids-overall-analysis.html)
- [Per-site analysis](https://anashoudou.github.io/Iran-2026-air-pollution-surveillance/interactive-maps/map-grids-per-site-analysis.html)

## Requirements

**Python**: xarray, pandas, numpy, netCDF4, openpyxl

**R**: readxl, writexl, nlme, dplyr, tidyr, ggplot2

## Running

1. Run `01_create_dataframe.ipynb` (Python) to produce the two dataframes, or use those in the `data` folder.
2. Run `02_analysis_with_DK.ipynb` and `02_analysis_with_no_DK.ipynb` (R) to fit the models.

## License

MIT — see `LICENSE`.
