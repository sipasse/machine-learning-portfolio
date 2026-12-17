[All projects](../../README.md)

# Rainfall at Australian weather stations

The balanced forest caught more rainy days than logistic regression, but nearly half of its positive predictions were false alarms

| Model | Precision | Recall | F1 |
| --- | ---: | ---: | ---: |
| Logistic regression | 71.12% | 51.31% | 0.5961 |
| Balanced random forest | 51.21% | 74.12% | 0.6057 |

[01 · Weather records and logistic regression](notebooks/01_Rainfall_Logistic_Regression.ipynb) fits the transformations on dates before 2015 and saves the same three partitions for both notebooks

[02 · Trees and random forests](notebooks/02_Rainfall_Tree_Models.ipynb) compares the models on the same stations and checks an individual prediction against the batch

## Timing matters

Both models use complete daily records, including maximum temperature and peak wind gusts that can be finalized after the afternoon observations

The scores describe retrospective classification of `RainTomorrow`

An afternoon forecast would require inputs available at a specific time and a new evaluation

[Australian Bureau of Meteorology measurement windows](https://www.bom.gov.au/climate/dwo/IDCJDW0000.shtml)

## Data

Use `data/weatherAUS.csv` from [Rain in Australia](https://www.kaggle.com/datasets/jsphyg/weather-dataset-rattle-package), matching the 145,460 rows of the course copy

Run the first notebook locally to produce the preprocessing pipeline before opening the second
