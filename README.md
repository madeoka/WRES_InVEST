# WRESI assessment in the Saba Watershed

This repository contains the notebook workflow and a curated archived run for the assessment of water-related ecosystem service supply and demand in the Saba Watershed, Bali, Indonesia, for 2016, 2020, and 2025.

## Repository layout

```text
.
├── README.md
├── .gitignore
├── notebooks/
│   └── WRES_Watershed_Saba.ipynb
└── outputs/
    └── wresi_run_20261105_105646/
        ├── demand/
        ├── invest_ready/
        ├── invest_runs/
        ├── lulc/
        ├── priority_zones/
        ├── supply_demand_balance/
        ├── tables/
        ├── wresi/
        ├── zonal_summary/
        ├── batch_status_2016_2020_2025.csv
        ├── population_input_preflight.json
        └── run_manifest.json
```

The archived run folder follows the notebook's timestamped output convention. The pipeline version remains recorded in the run manifest for provenance.

## Running the workflow

1. Use Python 3.11 and install the dependencies listed in Section 0 of the notebook.
2. Start Jupyter from the repository root, or set the `WRES_PROJECT_DIR` environment variable to the repository root so the notebook writes data and outputs to the intended locations.
3. Set `EE_PROJECT` to a Google Cloud project enabled for Earth Engine and authenticate Earth Engine.
4. Place the local training/validation vector in `data_raw/lulc/local_samples/`. If the watershed polygon is not in that vector, provide a watershed boundary under `data_raw/watersheds/` or set the notebook's watershed path.
5. Run the notebook cells in order. New results are written to `outputs/wresi_run_YYYYMMDD_HHMMSS/`.

The notebook includes the verified GHS-POP subsets used for the Saba analysis. Earth Engine exports and local training/validation vectors still require the configured environment and source files described in the notebook.

## Archived results

The archived folder contains model-ready inputs, InVEST AWY/SDR/NDR run products, demand and population QA outputs, LULC metrics, WRESI components and annual rasters, and zonal summaries. The cleanup harmonizes folder and file names with the WRESI terminology and removes local machine paths from metadata. Raster and tabular numeric results are preserved.

## Interpretation and scope

Annual Water Yield (AWY) values in this workflow are model estimates of annual water-generation potential. They are not observed streamflow, calibrated local discharge, or guaranteed water available for abstraction. The notebook and archived provenance files document spatial coverage and other assumptions.
