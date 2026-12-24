# Chasing the Ghost Stopwatch: Quantifying Edge Rusher "Bend" and "Burst"

[![Kaggle Notebook](https://img.shields.io/badge/Kaggle-Public_Notebook-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/code/pratt2321/nflbowl2027-notebook)
[![NFL Big Data Bowl 2027](https://img.shields.io/badge/NFL_Big_Data_Bowl-2027_Submission-013369)](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027/writeups/chasing-the-ghost-stopwatch)

Linking un-timed 10 Hz NFL Scouting Combine tracking (`RUN_THE_HOOP_DRILL` and `PASS_RUSH_DRILL`) to **14,619 regular-season `EDGE` pass-rush snaps** across **56 active defenders** (2023–2025 draft classes) to guide weekly NFL gameplans and uncover Day-3 draft sleepers.

![Sunday Pass-Rush Translation: Finesse Hoop Bend vs. Explosive Burst](figures/fig_kaggle_sunday_arcs.png)

## Key Findings

* **Dual 0–100 Telemetry Scores:** Savitzky-Golay cubic filtering ($W=9, p=3$) converts un-timed Combine drills into **Ghost Bend** (`RUN_THE_HOOP_DRILL`, $N=62/66$; led by **Javon Solomon** at `100.0` and **Laiatu Latu** at `94.95`) and **Ghost Burst** (`PASS_RUSH_DRILL`, $N=66/66$; led by **Will Anderson** at `100.0` and **Chop Robinson** at `92.61`).
* **Archetype Interaction Lift (`PC1 × PC2`):** Modeling the interaction between body mass/linear burst (`PC1`) and Hoop cornering force (`PC2`) outperforms static Combine stopwatch baselines in both cohorts and holds at the snap level across **13,306 snaps** ($\text{OR} = 1.080$, $p_{\text{cluster}} = 0.0223$).
* **Monday-to-Sunday Deployment Flip ($p < 0.0001$):** Out of **Shotgun / Empty**, Explosive Speed-Burst edges lead (`13.77%` vs. `10.21%` disruption), but against **Under-Center (`Singleback` / `I-Form`)** looks they drop `-3.58 pp` (`10.19%`) while Finesse Bend edges climb to **`11.57%`** (`Under-Center × Ghost Bend` $\text{OR} = 1.3324$, 95% CI `[1.163, 1.526]`, $p_{\text{cluster}} < 0.0001$).
* **Day-3 Draft Value:** Without an official Hoop stopwatch grade, NFL teams underdraft elite bend in Rounds 4–7 (averaging `6.60 yd/s²` Hoop force vs. `6.53 yd/s²` in Rounds 1–3), leaving high-volume sleepers like **Javon Solomon** (Rd 5 #168, `139` snaps, `16.63%` EB disruption) and **Cedric Johnson** (Rd 6 #214, `162` snaps, `15.55%` EB).

## Model Benchmarks

| Cohort | Specification | CV $R^2$ | LOO RMSE | LOO MAE |
| :--- | :--- | :---: | :---: | :---: |
| Hoop-Linked ($N = 53$) | Static Combine Baseline (`RidgeCV`) | 5F: `+0.2347` | 0.0210 | 0.0167 |
| Hoop-Linked ($N = 53$) | **Hoop-Cohort M4 (`PC1–3 + PC1×PC2`, `ElasticNetCV`)** | **5F: `+0.2538`** | 0.0218 | 0.0175 |
| Full Active ($N = 56$) | Static Combine Baseline (`RidgeCV`) | Rep5F `+0.1618` / LOO `+0.1678` | 0.0289 | 0.0205 |
| Full Active ($N = 56$) | **Full-Cohort Ghost Model (`PC1–2 + PC1×PC2`, `RidgeCV`)** | **Rep5F `+0.1930` / LOO `+0.2340`** | **0.0277** | 0.0212 |

![NFL Scouting Matrix and Two-Path Interaction Curves](figures/fig5_scouting_matrix.png)

## Repository Structure

```text
├── kaggle_submission.ipynb   # Self-contained end-to-end Kaggle submission pipeline (~46s CPU)
├── figures/                  # Publication-grade 300-DPI figures used in the writeup
│   ├── fig1_hoop_trajectories.png
│   ├── fig2_combine_to_pro_linkage.png
│   ├── fig3_pca_archetypes.png
│   ├── fig_kaggle_sunday_arcs.png
│   └── fig5_scouting_matrix.png
└── notebooks/                # Iterative exploration & development notebooks (01–04)