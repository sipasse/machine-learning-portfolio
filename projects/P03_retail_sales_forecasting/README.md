[All projects](../../README.md)

# Forecasting sales at Rossmann stores

For each open store, the reference forecast uses the average sales for that weekday and promotion status

[01 · Sales and store calendars](notebooks/01_Sales_Analysis_and_Feature_Engineering.ipynb) joins each store to its daily records and builds the promotion calendar

[02 · Forecasts and errors](notebooks/02_Sales_Forecasting.ipynb) compares the reference with two XGBoost models over consecutive 48-day windows

## Which model won?

| Validation model | RMSE in sales units | RMSPE |
| --- | ---: | ---: |
| Store history | 1,105.05 | 15.95% |
| Boosted trees | 999.02 | 16.41% |
| Linear booster | 2,538.09 | 43.34% |

I used root mean squared percentage error to select the forecast, so a miss of 100 sales units matters more on a slow day than on a busy one

Days with zero sales are excluded from the percentage calculation, while the error in sales units includes them

The store reference reached 14.29% RMSPE over the final 48 labeled days

## Data

Place `train.csv`, `test.csv`, `store.csv` and `sample_submission.csv` from [Rossmann Store Sales](https://www.kaggle.com/competitions/rossmann-store-sales/data) in `data/`

The boosted models use a single snapshot of store attributes, so the dates when some promotion and competitor details became known are uncertain

The selected reference uses none of those snapshot fields

Adapted from a course exercise on gradient boosting
