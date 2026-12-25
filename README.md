# Exploratory Statistics and Inference

Analysis project for **sample project**. It reports Pearson scatter-trend correlation, numeric skewness, and one-way ANOVA, then saves scatter and grouped box plots. Design choice: use a deterministic, local CSV and SciPy's one-way ANOVA so results are reproducible and do not depend on a remote data source.

## Setup and run

```sh
python -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python analysis.py sample_metrics.csv --output-dir charts
```

Input CSVs need `x`, `metric`, and `group` columns. Values must be valid, and ANOVA needs at least two groups with at least two observations each.

## Test

```sh
python -m unittest discover -v
```
