# Projects

| Project | Question | Result on held-out records |
| --- | --- | --- |
| [Bank marketing](projects/P01_bank_marketing_prediction/README.md) | Which contacts should get a call first? | Average precision of 0.5871 against a baseline of 0.4595 |
| [Gamma particle classification](projects/P02_gamma_particle_classification/README.md) | How much signal does PCA retain? | The SVM using all ten features reached 83.14% balanced accuracy |
| [Retail sales](projects/P03_retail_sales_forecasting/README.md) | Can boosting beat each store’s sales history? | The store baseline reached 14.29% RMSPE over 48 days |
| [Medical insurance](projects/P04_medical_insurance_cost_analysis/README.md) | Does fitting separate regressions by smoking status help? | Mean absolute error fell from 4,273 to 3,023 charge units |
| [New York taxi fares](projects/P05_nyc_taxi_fare_prediction/README.md) | How much can pickup time and trip endpoints tell us about fares? | XGBoost averaged USD 1.92 in absolute error over 7,310 trips |
| [Australian rainfall](projects/P06_australian_rainfall_prediction/README.md) | Which model identified more rainy days in complete station records? | The balanced forest achieved 74.12% recall and 51.21% precision |
| [Customer churn](projects/P07_customer_churn_prediction/README.md) | How concentrated was churn near the top of the ranking? | 162 of the 212 highest-ranked accounts had left |
| [Rare events with LightGBM](projects/P08_rare_events_lightgbm/README.md) | How many more events did the lower cutoff catch? | Eight more events and fourteen more false alarms |
| [Student outcomes](projects/P09_student_outcomes/README.md) | Which students were hardest to classify? | CatBoost correctly identified 78 of the 127 students still enrolled |

## Data and setup

The notebooks include saved figures and summary tables, so you can read the results directly on GitHub

For a local run, use Python 3.10 with a Jupyter notebook editor and install the [packages used here](requirements.txt)

```bash
python -m pip install -r requirements.txt
```

Each project guide lists the required files and their sources

Place the files in a `data/` folder next to `notebooks/` and run the notebooks in order from inside `notebooks/`

The code writes intermediate tables and predictions to `results/reviewed/` within each project

Some exercises use course materials, each project lists its data sources and the files needed for a local run
