# Energy Demand Forecasting Notebook

This repository is centered on a single Jupyter notebook:

- `Energy_Demand_Forecasting.ipynb`

The notebook demonstrates an end-to-end energy demand forecasting workflow for the PJM East hourly electricity consumption dataset.

## What the Notebook Covers

- data loading and preprocessing
- datetime parsing and time-index setup
- visual analysis of hourly, daily, and seasonal patterns
- stationarity testing with the Augmented Dickey-Fuller test
- data aggregation for daily forecasting
- SARIMA modeling and evaluation
- Prophet forecasting with holiday effects
- baseline comparisons (historical mean, seasonal naive)
- XGBoost regression for time-series prediction
- LSTM-based deep learning forecast
- anomaly detection using LSTM residuals

## Setup

1. Create a Python virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install the required packages:

```powershell
pip install -r requirements.txt
```

## Run the Notebook

- Open `Energy_Demand_Forecasting.ipynb` in Jupyter Notebook, JupyterLab, or VS Code.
- Execute the cells sequentially from top to bottom.

## Dataset

The notebook expects the dataset file `PJME_hourly.csv` to be available.

It currently uses `kagglehub` to load the data from the Kaggle dataset `robikscube/hourly-energy-consumption`.

If you want to run locally, place `PJME_hourly.csv` in the repository root and update the data-loading cell accordingly.

## Notes

- The notebook is the main artifact in this repository.
- `kagglehub` may require a configured Kaggle API token or credentials.
- Do not include raw dataset files in the GitHub repository unless they are permitted for public sharing.
