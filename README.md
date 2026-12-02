# Project 02 — Iris Flower Classification

## Dataset
Kaggle Iris Dataset: https://www.kaggle.com/datasets/uciml/iris

## Objective
Predict Iris flower species from measured flower features and compare three classification algorithms.

## Models
- Logistic Regression
- Random Forest Classifier
- K-Nearest Neighbors (KNN)

## Workflow
1. Load and inspect the CSV.
2. Remove duplicate rows and identifier columns; impute missing feature values; remove rows with missing target labels.
3. Analyze feature correlation and permutation importance.
4. Split data into 80% training and 20% testing.
5. Train three classification pipelines.
6. Compare accuracy, weighted precision, weighted recall, and weighted F1.
7. Analyze the best model with a confusion matrix.
8. Generate a five-line conclusion from measured results.

## Run in Google Colab
1. Open https://colab.research.google.com/
2. Upload `Project02_Iris_ML_OneCell.ipynb`.
3. Run the single code cell.
4. Upload the Kaggle Iris CSV or ZIP when prompted.
5. Review the model comparison table, charts, feature importance, and conclusion.
6. Download `Project02_Iris_Results.zip`.

All scores are computed from the uploaded dataset and the notebook's fixed random 80/20 split. They are not prewritten.
