# Air-Pollution Surveillance During the 2026 Iran War

Code accompanying:

> Houdou, A., Kioumourtzoglou, M.-A., Ritz, B., Grady, S., Menouni, A., Wells, E. M., Balaw, G.,
> Kogevinas, M., Al-Delaimy, W. K. Conflict-related environmental exposures and the limits of air-pollution surveillance during the 2026 Iran war. 2026.
> [DOI once available]

## What this does

Three notebooks that build and analyze a daily air-pollution dataset from CAMS for 29 sites with media-reported strikes in Iran and Kuwait, comparing the pre-war baseline (1 January 2022 – 27 February 2026) with the conflict period (28 February – 30 April 2026):

1. **`notebooks/01_create_dataframe.ipynb`** (Python): extracts the daily CAMS pollutants and meteorological covariates at the nearest CAMS grid cell of each site, and writes the two dataframes used in the analysis (`dataframe_all_grids.xlsx` and `dataframe_unique_grids.xlsx`).
2. **`notebooks/02_analysis_with_DK.ipynb`** (R): main analysis. Interrupted time-series linear regression models with a fixed intercept per grid cell and AR(1) residuals, fitted by generalized least squares (GLS), for the overall model (25 sites, 22 unique grid cells, with Driscoll–Kraay standard errors) and the site-specific models (29 sites, model-based standard errors).
3. **`notebooks/02_analysis_with_no_DK.ipynb`** (R): same models with model-based standard errors only (sensitivity analysis without the Driscoll–Kraay correction).

In both analysis notebooks, `baseline_start` (Section 2) selects the baseline: 2022 (main analysis) or 2025 (sensitivity analysis).

## Data

Download the CAMS global atmospheric composition forecasts from the [Copernicus Atmosphere Data Store](https://ads.atmosphere.copernicus.eu/datasets/cams-global-atmospheric-composition-forecasts) in compliance with the CAMS and the Copernicus license agreements (https://atmosphere.copernicus.eu/sites/default/files/repository/CAMS_data_license.pdf and https://apps.ecmwf.int/datasets/licences/copernicus/).

The processed data used in the analysis are also available in the `data` folder:

- `dataframe_all_grids.xlsx`: one daily series per site (29 sites), for the site-specific models.
- `dataframe_unique_grids.xlsx`: one daily series per unique grid cell of the 25 sites in the overall analysis (22 grid cells), for the overall model.

## Interactive maps

The sites and their CAMS grid cells are shown in the `interactive-maps` folder:

- Overall analysis: https://anashoudou.github.io/Iran-2026-air-pollution-surveillance/interactive-maps/map-grids-overall-analysis.html
- Per-site analysis: https://anashoudou.github.io/Iran-2026-air-pollution-surveillance/interactive-maps/map-grids-per-site-analysis.html

## Requirements

**Python**: xarray, pandas, numpy, netCDF4, openpyxl

**R**: readxl, writexl, nlme, dplyr, tidyr, ggplot2

## Running

1. Run `01_create_dataframe.ipynb` (Python) to produce `dataframe_all_grids.xlsx` and `dataframe_unique_grids.xlsx`, or use the processed files in the `data` folder.
2. Place the two files in the same folder as the analysis notebooks (or change the file paths in Section 3), then run `02_analysis_with_DK.ipynb` and `02_analysis_with_no_DK.ipynb` (R) to fit the models and produce the tables and figures.

## License

MIT — see `LICENSE`.
