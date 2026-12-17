[All projects](../../README.md)

# New York taxi fares

How accurately can we estimate a fare from pickup time, passenger count and the two endpoints?

## Notebook order

[01 · Sampling](notebooks/01_Data_Preparation_and_EDA.ipynb) reads the 5.70 GB training file in blocks and draws 111,189 trips with a fixed seed

[02 · Distance and zones](notebooks/02_Geospatial_Feature_Engineering.ipynb) estimates straight-line distance and uses BIRCH to group nearby endpoints from the training years

[03 · Fare prediction](notebooks/03_Fare_Prediction.ipynb) compares a mean fare, Ridge regression, a random forest and two XGBoost settings

## Where the estimates miss

The depth 5 model had the lowest validation RMSE in 2014 and reached USD 3.43 RMSE on 7,310 trips in 2015

Mean absolute error was USD 1.24 below two kilometers and USD 5.15 between ten and twenty kilometers, where straight-line distance can differ substantially from the route driven

The labeled comparison excludes very short trips and records outside the geographic and passenger limits, while the 9,914 competition rows remain separate

## Data

Place `train.csv`, `test.csv` and `sample_submission.csv` from [New York City Taxi Fare Prediction](https://www.kaggle.com/competitions/new-york-city-taxi-fare-prediction/data) in `data/`

Adapted taxi fare exercise · [Mastering XGBoost](https://towardsdatascience.com/mastering-xgboost-2eb6bce6bc76)
