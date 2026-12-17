[All projects](../../README.md)

# Gamma particle classification

Four principal components retained 88.14% of the variation in the training data, but the SVM lost more than five percentage points of balanced accuracy on validation

[Open the classification and PCA comparison](notebooks/01_Gamma_Particle_Classification.ipynb)

The notebook compares four classifiers on the same profiles using seven features, all ten features and four principal components

Identical measurements stay together during splitting and the training sample is balanced only after fitting the scaler and PCA

## Data and interpretation

Download `magic04.data` and the field notes from [UCI MAGIC Gamma Telescope](https://archive.ics.uci.edu/dataset/159/magic+gamma+telescope) into `data/`

The simulation contains more signal events than a telescope would normally observe, so the false positive rate matters when interpreting the 83.14% balanced accuracy

Adapted classification exercise · R K Bock and P Savicky · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
