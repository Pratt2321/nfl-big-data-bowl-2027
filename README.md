# Beyond the Stopwatch: Quantifying Edge Rusher "Bend" via 10 Hz Hoop Kinematics

**NFL Big Data Bowl 2027** | **Author:** Pratham Pradhan

An end-to-end sports analytics and statistical modeling pipeline linking **10 Hz NFL Scouting Combine sensor tracking** (`RUN_THE_HOOP_DRILL`) to **regular-season NFL pass-rush performance** across the 2023–2025 draft classes.

---

## Executive Summary & Key Findings

Traditional NFL Combine evaluation relies on static stopwatch times (40-yard dash, 10-yard split, 3-cone) that conflate straight-line sprint recovery with functional cornering agility—or **"bend."** Crucially, the Combine's positional `RUN_THE_HOOP_DRILL` records **no official stopwatch metric**, leaving high-frequency tracking as the only objective way to measure how tightly and rapidly an edge rusher corners the arc.

Analyzing **66 pure edge rushers (`DE` and `OLB`)** across **14,619 regular-season pass-rush snaps** (2023–2025), our pipeline establishes four core findings:

1. **Two Distinct Winning Archetypes (PCA + $K$-Means):** Standardized Combine anthropometrics and Hoop kinematics decompose into orthogonal axes separating **Explosive Speed-Burst Rushers** (e.g., Chop Robinson, Byron Young, Jared Verse) from **Finesse Bend Rushers** (e.g., Laiatu Latu, Javon Solomon, Marshawn Kneeland).
2. **Archetype Interaction Outperforms Static Baselines:** Hoop kinematics alone underfit power rushers, and raw interaction models overfit at $N = 53$. However, compressing features via PCA and modeling the **`PC1 × PC2` archetype interaction** via snap-weighted Elastic Net (`Model 4B`) achieves the strongest 5-fold cross-validated $R^2$ (**+0.2538** vs. +0.2347 for static Combine baselines) and lowest MAE (**0.0168**), with normally distributed weighted residuals (Shapiro-Wilk $W = 0.9683, p = 0.1696$).
3. **Play-Level Validation ($N = 13,306$ Snaps):** In a binomial logistic GLM controlling for down, distance, play-action, and season with player-clustered standard errors, the **`PC1 × PC2` interaction is statistically significant** ($\text{OR} = 1.080, p_{\text{cluster}} = 0.0223$), confirming that elite Hoop cornering force rescues heavier or slower-split rushers.
4. **Biomechanical Transfer & Day-3 Market Inefficiency:** Pure geometric Hoop curvature ($\kappa_{\max}$) transfers significantly to regular-season in-game cornering trajectories ($\rho = +0.307, p = 0.0253$). Because teams lack a stopwatch metric for the Hoop Drill, Day 3 selections (Rounds 4–7, $N = 25$) actually averaged higher Hoop centripetal force ($6.60\text{ yd/s}^2$) than Day 1–2 picks ($6.53\text{ yd/s}^2$)—flagging late-round sleepers like **Javon Solomon** (Round 5 #168, #1 in Hoop centripetal acceleration at $8.19\text{ yd/s}^2$, $16.63\%$ EB disruption rate).

---

## Repository Structure

```text
nfl-big-data-bowl-2027/
├── 01_eda_quickstart.ipynb                # Chunked schema audit, cohort overlap & 3-Cone baseline kinematics
├── 02_edge_hoop_kinematics.ipynb          # Savitzky-Golay filtering, Hoop arc metrics & 2023–2025 snap linkage
├── 03_modeling_and_writeup_figures.ipynb  # PCA, K-Means, Elastic Net CV, snap-level GLM & diagnostics
├── figures/
│   ├── fig1_hoop_trajectories.png         # High-Bend (Laiatu Latu) vs. Power (Jared Verse) Hoop paths
│   ├── fig2_combine_to_pro_linkage.png    # Hoop force vs. pro disruption & 3.0s backfield depth validation
│   ├── fig3_pca_archetypes.png            # Combine PCA biplot & K-Means archetype profiles
│   ├── fig4_model_diagnostics.png         # Out-of-fold CV comparison, Elastic Net weights & Q-Q diagnostics
│   └── fig5_scouting_matrix.png           # NFL draft sleeper matrix & two-path logistic win curves
├── .gitignore                             # Excludes raw Kaggle CSVs, intermediate parquets & .venv
└── README.md
```

---

## Methodology Overview

* **Signal Processing:** Raw 10 Hz RFID coordinates $(x_t, y_t)$ are smoothed using a Savitzky-Golay polynomial filter ($W = 9$, polynomial order $p = 3$, $\Delta t = 0.1\text{ s}$) to suppress sensor jitter while preserving local turning peaks. Instantaneous curvature $\kappa(t)$ and centripetal acceleration $a_\perp(t) = v(t)^2 \kappa(t)$ are extracted across the sustained middle-60% arc of the Hoop Drill.
* **Target Stabilization:** Regular-season pass-rush snaps (`lined_up_position == 'EDGE'`, `blitzing == True`) are aggregated into a Weighted Disruption Rate ($1.0$ per pressure/hurry + $1.0$ sack bonus) stabilized via Empirical-Bayes shrinkage ($\alpha_0 = 100$ prior snaps) to prevent low-snap rookies from skewing player-level regressions.
* **Statistical Modeling:** In-fold `KNNImputer(n_neighbors=5)` and `StandardScaler` feed PCA dimensionality reduction, snap-weighted `ElasticNetCV`, Leave-One-Out / 5-Fold Cross-Validation, and a player-clustered binomial logistic GLM.

---

## Reproducing the Pipeline

1. **Clone the repository and set up the environment:**

```bash
git clone https://github.com/Pratt2321/nfl-big-data-bowl-2027.git
cd nfl-big-data-bowl-2027
python -m venv .venv
source .venv/bin/activate
pip install pandas numpy scipy scikit-learn statsmodels matplotlib seaborn pyarrow jupyter
```

2. **Download Competition Data:**
   Download the 9 competition CSV files from the [NFL Big Data Bowl 2027 Kaggle Competition](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027/data) into the project root (automatically ignored by `.gitignore`).

3. **Execute Notebooks in Order:**
   Run `01_eda_quickstart.ipynb` $\rightarrow$ `02_edge_hoop_kinematics.ipynb` $\rightarrow$ `03_modeling_and_writeup_figures.ipynb`. All tracking parsers use chunked streaming (`chunksize=250_000`) to keep peak RAM usage low.
