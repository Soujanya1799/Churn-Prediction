# Churn-Prediction

Data-science / exploratory-analysis repository. It is **not** a deployable service — it consists of two standalone Jupyter notebooks:

- `Churn Data - EDA Notebook.ipynb` — EDA on the IBM Telco Customer Churn dataset (pandas, `dabl`, seaborn, matplotlib, scipy, scikit-learn).
- `Prophet_ARIMA_Holt_Winters_Timeseries_Flight_Mar2020.ipynb` — time-series forecasting (Prophet, ARIMA via `pmdarima`, Holt-Winters via statsmodels) on seaborn's built-in `flights` dataset.

## Cursor Cloud specific instructions

### How to run (the "app" is JupyterLab)

The update script installs dependencies into the **system Python user site** (`pip install --user --break-system-packages`), so use the system `python3` (do NOT expect a virtualenv). The Jupyter CLI lands in `~/.local/bin`, which is not on `PATH` — invoke it as a module:

- Start the dev server: `python3 -m jupyterlab --no-browser --ip=127.0.0.1 --port=8888 --ServerApp.token="" --ServerApp.password=""`
- Execute a notebook headlessly: `python3 -m jupyter nbconvert --to notebook --execute "<notebook>.ipynb"`

There is no build step, lint config, or automated test suite in this repo.

### Data dependencies (not committed; `.gitignore`d)

- The churn notebook reads `WA_Fn-UseC_-Telco-Customer-Churn.csv` from the repo root. It is **not** in the repo — download it (e.g. the IBM Telco Customer Churn CSV) into the repo root before running that notebook, otherwise the `pd.read_csv(...)` cell raises `FileNotFoundError`.
- The flight notebook calls `sns.load_dataset('flights')`, which downloads from GitHub at runtime, so it needs network access.

### Known pre-existing code issues (not environment problems)

These are bugs in the committed notebooks, exposed by modern library versions — do not "fix" them as part of environment setup:

- `Churn Data - EDA Notebook.ipynb` contains a cell with a Python `SyntaxError` (`ax.c vcounts, ...`), so a full "Run All" stops there. The ~22 cells before it run fine and produce the full `dabl`/seaborn EDA output.
- `Prophet_ARIMA_Holt_Winters_Timeseries_Flight_Mar2020.ipynb` uses `DataFrame.pivot('month','year','passengers')` (positional args), which was removed in pandas 2.0+, so it errors on current pandas.

### Gotcha

Running notebooks in JupyterLab writes execution outputs back into the `.ipynb` files. Revert with `git checkout -- "<notebook>.ipynb"` before committing to avoid diff noise.
