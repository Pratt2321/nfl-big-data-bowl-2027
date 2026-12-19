# Quantifying Edge Rusher Bend via 10 Hz Hoop Kinematics

This repository links 10 Hz NFL Scouting Combine tracking (`RUN_THE_HOOP_DRILL`) to regular-season NFL pass-rush outcomes for `DE` and `OLB` prospects across the 2023–2025 draft classes (`N = 66` Combine prospects, `56` active regular-season rushers, `14,619` pass-rush snaps). Using Savitzky-Golay curvature and centripetal acceleration alongside PCA, snap-weighted Elastic Net cross-validation, and a player-clustered snap-level logistic GLM, the pipeline evaluates how cornering bend complements linear burst to generate quarterback disruptions.

## Setup

Create a virtual environment and install the required Python packages:

```bash
python -m venv .venv
source .venv/bin/activate
pip install pandas numpy scipy scikit-learn matplotlib seaborn pyarrow jupyter
```

Place the 9 raw Kaggle competition CSV files from the NFL Big Data Bowl 2027 dataset directly in the repository root directory (raw CSVs, generated `.parquet` files, and `.venv/` are ignored by `.gitignore`).

## Run Order

Run the notebooks sequentially:

1. `01_eda_quickstart.ipynb` — Competition CSV schema audit, `nfl_id` cohort linkage across 2023–2025, and 3-Cone curvature baseline.
2. `02_edge_hoop_kinematics.ipynb` — Chunked `RUN_THE_HOOP_DRILL` kinematics extraction and regular-season pass-rush tracking pipeline (`edge_player_df.parquet`, `edge_snap_df.parquet`).
3. `03_modeling_and_writeup_figures.ipynb` — PCA/K-Means archetypes, 5-fold and leave-one-out CV model comparison, snap-level logistic GLM, and 300 DPI figures exported to `figures/`.
