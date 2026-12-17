[All projects](../../README.md)

# Student outcomes after two semesters

Of the 176 students CatBoost classified as still enrolled, 78 actually were, while 35 had dropped out and 63 had graduated

[Student outcome classification](notebooks/01_Student_Dropout_Prediction.ipynb)

That distinction was harder than identifying graduates or dropouts, even though the model achieved a macro F1 of 0.7119 overall

The analysis compares two gradient boosting settings, a random forest and CatBoost on the same five folds, with class weights recalculated for each fit where applicable

I used the same 708 students for validation in an earlier analysis, performance on a later cohort is still unknown

## Data

The local `data/train.csv` contains 3,539 students, 36 predictors, `Id` and `Target`

The 885 external records in `data/test.csv` have no target, so the exported predictions follow the original codes of 0 for Dropout, 1 for Enrolled and 2 for Graduate

The features include second-semester grades, so this analysis cannot be used at admission

The original course files are required to rerun the notebook
