[All projects](../../README.md)

# Ranking customer churn

Of the 212 highest-ranked accounts, 162 had left the service

That put the churn rate in the top tenth at 76.4%, compared with 26.55% across all 2,113 test accounts

[Open the churn analysis](notebooks/01_Customer_Churn_Prediction.ipynb)

The model uses service plans, billing, tenure, demographic and household information, excluding identifiers, locations, the supplied churn score and reasons for leaving

The test accounts were held out during this comparison but had served as validation cases in the earlier exercise

The records come from one snapshot, so the ranking cannot establish how many departures a retention call would prevent

## Data

The course workbook is `data/Telco_customer_churn.xlsx`, with 7,043 accounts on the `Telco_Churn` sheet

[IBM Telco Customer Churn on Kaggle](https://www.kaggle.com/datasets/yeanzc/telco-customer-churn-ibm-dataset) describes the dataset, which may vary by workbook edition
