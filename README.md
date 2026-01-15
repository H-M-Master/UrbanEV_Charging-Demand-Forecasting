# UrbanEV Charging Demand Forecasting (Project Extension)

**Dataset reference:** UrbanEV (Shenzhen EV charging dataset) — see the original project at https://github.com/IntelligentSystemsLab/UrbanEV.

This repository contains our reproduction and extensions of the UrbanEV benchmark for charging-demand forecasting. The centerpiece is an English-annotated notebook `UrbanEV_Final_English version.ipynb` that walks through data preparation, model training, and evaluation. The focus is to document what we added on top of the reference project and provide a lighter entry point for experimentation.

## What we built on top of UrbanEV
- End-to-end notebook in English that consolidates data loading, preprocessing, model training, and evaluation in one place.
- Re-organized data access steps to download/load the UrbanEV zone-level data directly inside the notebook (no shell scripts required).
- Cleaned/preprocessed the raw series with explicit handling for missing values/outliers (forward/backward fill + IQR-based filtering) to match the paper’s protocol in a reproducible way.
- Implemented baseline time-series models for quick benchmarking (e.g., AR/ARIMA, FCNN/LSTM) and one graph-based model variant adapted to the notebook workflow.
- Unified metrics and cross-validation splits (time-based folds) to compare models consistently.
- Added visualization cells (temporal trends, spatial distributions, error plots) to interpret predictions and residuals.
- Logged experimental hyperparameters in the notebook so runs are self-documented.

> If you made additional, specific contributions (new features, new models, or ablations), list them here explicitly so readers see the delta from the reference project.

## Repository structure
- `UrbanEV_Final_English version.ipynb`: Main notebook (data prep → modeling → evaluation → visualization).
- `README.md`: This guide.
- *(Add any other files you include, e.g., exported CSVs, figures, or requirements.txt.)*

## Data
The original UrbanEV dataset (zone-level EV charging demand in Shenzhen, Sep 1 2022 – Feb 28 2023) is hosted by the authors. You can download it from any of these mirrors (pick one):
- Dryad: https://doi.org/10.5061/dryad.np5hqc04z
- Google Drive: https://drive.google.com/drive/folders/1VUgdb8uNgmtvO93BHBK_OrSxjndrF-48?usp=sharing
- Baidu Netdisk: https://pan.baidu.com/s/1__-IjG39tz9VIhHVK3XpQw?pwd=1234

In the notebook, set the data directory path to where you store the downloaded CSVs (e.g., `data/`), including:
- `adj.csv`, `distance.csv`
- `occupancy.csv`, `duration.csv`, `volume.csv` (or `volume-11kW.csv`), `e_price.csv`, `s_price.csv`
- `inf.csv`, `poi.csv`
- `weather_airport.csv`, `weather_central.csv`, `weather_header.txt`

## Environment
- Python ≥3.9 (recommended).
- Core Python stack: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`.
- Deep learning: `torch`, optionally `torch_geometric` if you run graph models.

Quick setup (example):
```bash
# from project root
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install pandas numpy scikit-learn matplotlib seaborn torch
# Optional (graph models): pip install torch_geometric
```
If you already use conda:
```bash
conda create -n urbanev python=3.9 -y
conda activate urbanev
pip install -r requirements.txt  # if you add one
```

## How to run the notebook
1. Place the UrbanEV dataset CSVs under a data folder (or update the paths in the notebook).
2. Start Jupyter (or VS Code with Jupyter extension):
   ```bash
   jupyter notebook UrbanEV_Final_English\ version.ipynb
   ```
3. Run cells top-to-bottom. Key sections:
   - Data loading and preprocessing (handles missing values and outliers).
   - Train/validation split by time folds.
   - Baselines and graph-based model(s).
   - Metrics (MAE/RMSE/MAPE) and plots (prediction vs. ground truth, residuals, spatial visuals).

## Reproducibility
- Random seeds are set in the notebook where supported by the libraries.
- Time-based cross-validation folds are fixed; adjust in the notebook if you change the horizon/sequence length.
- Hyperparameters for each run are logged inline in the notebook.

## Results (sample template)
Fill in your actual numbers from the notebook runs.

| Model | Horizon | MAE | RMSE | MAPE | Notes |
| --- | --- | --- | --- | --- | --- |
| ARIMA | 1h ahead | … | … | … | baseline |
| LSTM | 1h ahead | … | … | … | seq_len=12, hidden=… |
| GCN-LSTM | 1h ahead | … | … | … | uses adj.csv |

Add plots (exported from the notebook) for quick comparison if desired.

## How this differs from the original UrbanEV repo
- Single notebook workflow instead of multiple scripts, making it easier to reproduce and extend.
- English documentation and inline explanations for data fields, preprocessing, and model choices.
- Harmonized evaluation (same folds/metrics across models) for clearer comparisons.
- Lightweight setup (pip/venv) without needing the full shell scripts from the reference repo.
- Visualization-first: added exploratory and error analysis plots for interpretability.

> Add any other concrete differences you introduced (e.g., new feature engineering, alternative loss functions, sensitivity studies, or deployment-oriented artifacts).

## Acknowledgements
- UrbanEV dataset and baseline code: IntelligentSystemsLab/UrbanEV (CC0 1.0).
- Please cite the UrbanEV papers if you use the dataset or build upon this work (see the original repo for BibTeX entries).

## License
- Align with the dataset license (UrbanEV is CC0 1.0). If you add code under a different license, state it here.
