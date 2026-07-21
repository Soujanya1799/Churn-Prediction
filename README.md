# Churn-Prediction

Notebook-based exploratory analysis and time series forecasting experiments.

## Repository contents

- `Churn Data - EDA Notebook.ipynb`
  Exploratory data analysis (EDA) for IBM Telco churn data.
- `Prophet_ARIMA_Holt_Winters_Timeseries_Flight_Mar2020.ipynb`
  Forecasting experiments with Prophet, ARIMA, and Holt-Winters on the `flights` dataset.

## Quickstart

### 1) Create and activate a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate
```

### 2) Install dependencies

```bash
pip install -r requirements.txt
```

### 3) Launch Jupyter

```bash
jupyter lab
```

## Datasets

### Churn notebook input

`Churn Data - EDA Notebook.ipynb` expects this file in the repository root:

- `WA_Fn-UseC_-Telco-Customer-Churn.csv`

This is the IBM sample Telco churn dataset used for customer churn analysis.

### Time series notebook input

`Prophet_ARIMA_Holt_Winters_Timeseries_Flight_Mar2020.ipynb` primarily uses:

- `seaborn.load_dataset("flights")`

No manual download is required for this dataset when internet access is available.

## Generated artifacts

The forecasting notebook may export CSV outputs such as:

- `forecast.csv`
- `fligts.csv`
- `seaonal.csv`

These are ignored in version control to keep the repository clean.

## Notes

- The repository is currently notebook-first (no packaged Python module).
- For reproducible runs, keep all notebook execution in the same virtual environment.
