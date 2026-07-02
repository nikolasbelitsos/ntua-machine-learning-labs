# Lab 1: Supervised Classification

## Objective

Lab 1 is organized as a supervised binary classification project on tabular weather data. The target variable is `RainTomorrow`, and the workflow builds models that predict this target from numerical and categorical weather features.

## Workflow

1. Load the local training/validation dataset from `data/raw/lab1/train-val.csv`.
2. Explore shape, feature types, labels, value counts, missing values, correlations, descriptive statistics, and feature distributions.
3. Engineer aggregate weather features, including temperature difference, cloud mean, pressure mean, and combined wind speed.
4. Build a preprocessing pipeline with:
   - mean imputation and standard scaling for numerical features
   - most-frequent imputation and one-hot encoding for categorical features
   - a `ColumnTransformer` to apply transformations consistently
5. Split the data into train and validation sets.
6. Fit baseline classifiers:
   - Gaussian Naive Bayes
   - K-nearest neighbors
   - logistic regression
   - MLP classifier
   - support vector classifier
   - decision tree
   - random forest
7. Evaluate models with F1 score and classification reports.
8. Tune models with `GridSearchCV` and five-fold cross-validation.
9. Generate local prediction files in `outputs/`.

## Notes

The notebook keeps the model-development flow intact while replacing private submission handling with local, reproducible file paths. Generated submission CSV files are excluded from version control and can be recreated by running the notebook with the expected local data.
