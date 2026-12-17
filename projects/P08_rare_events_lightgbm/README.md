[All projects](../../README.md)

# Rare events with LightGBM

Only 1,000 of the 60,000 labeled records were positive, so predicting the majority class every time would have reached 98.33% accuracy and missed every event

[LightGBM and decision thresholds](notebooks/01_Imbalanced_Classification.ipynb)

I compared class weighting on validation data and used a separate sample of 100 positives and 5,900 negatives to choose a cutoff

| Rule on the internal test set | Events detected | False alarms | F1 |
| --- | ---: | ---: | ---: |
| Default threshold | 147 | 19 | 0.8033 |
| Selected threshold | 155 | 33 | 0.7990 |

The lower cutoff recovered eight additional events, but the course files give no cost for a missed event or a false alarm

## Data

`data/train.csv` contains 170 anonymous predictors, `Id` and the binary target `Predicted`

The 16,000 rows of `data/test.csv` have the same predictors and an ID, with scores and decisions written separately

The internal test set includes records used for validation in the earlier analysis

The original course files are required to rerun the notebook
