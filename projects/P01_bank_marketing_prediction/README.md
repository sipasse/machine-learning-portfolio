[All projects](../../README.md)

# Bank marketing

A call’s duration is a strong clue about its outcome, but the team has to choose whom to call before the conversation starts

[01 · Contact history](notebooks/01_Exploratory_Data_Analysis.ipynb) checks missing values, excludes call length and distinguishes earlier contacts from an unknown time interval

[02 · Ranking and interpretation](notebooks/02_Modeling_and_Interpretability.ipynb) uses expanding time windows to compare XGBoost settings and measures how the ranking changes when each field is shuffled

## Reading the result

The share of subscriptions rose from 16.14% in validation to 45.95% in the final period, so the relevant baseline for test average precision is 0.4595

XGBoost reached 0.5871, while a fixed cutoff of 0.5 captured only 16% of subscribers

The data preserves contact order but lacks customer IDs and complete dates, so repeat contacts cannot be separated with certainty

## Data

Extract `bank-additional-full.csv` from [UCI Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing) into `data/`

[Moro, Cortez and Rita, 2014](https://doi.org/10.1016/j.dss.2014.03.001) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

The saved run used `OMP_NUM_THREADS=2` before starting the kernel, changing that setting can alter the stopping round
