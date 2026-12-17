[All projects](../../README.md)

# Estimating medical insurance charges

A single regression lets smoking status shift the estimated bill by a fixed amount, while fitting two regressions also lets age and BMI affect each estimate differently

[Open the comparison](notebooks/01_Medical_Insurance_Cost_Analysis.ipynb)

Both approaches use the same 267 test records, with identical predictor profiles kept in the same partition

| Mean absolute error | Pooled | Separate fits |
| --- | ---: | ---: |
| All records | 4,273 | 3,023 |
| Nonsmokers | 2,955 | 2,506 |
| Smokers | 8,922 | 4,845 |

The largest improvement came from the smoking group, although this comparison cannot establish a causal effect

## Data

The ACME Insurance course exercise used the same 1,338 records as [insurance.csv from Machine Learning with R by Brett Lantz](https://github.com/stedy/Machine-Learning-with-R-datasets/blob/master/insurance.csv)

Save the comma-separated file as `data/medical_charges.txt`, keeping the original header

Only grouped results are displayed here, the individual scatterplots run locally
