Protein Classification with Machine Learning
Overview

This project explores supervised classification methods on a simulated bioinformatics protein dataset from Kaggle. Multiple machine learning models are trained and evaluated to compare performance on the same feature representation.

Dataset source:
https://www.kaggle.com/datasets/gallo33henrique/bioinformatics-protein-dataset-simulated

Methods

The following models are implemented and compared using consistent preprocessing pipelines:

Logistic Regression

Random Forest

Gradient Boosting

Support Vector Machine (RBF)

k-Nearest Neighbors

Multi-layer Perceptron (MLP)

Feature preprocessing is handled via scikit-learn pipelines, including scaling and label encoding for non-numeric targets.

Evaluation

Models are evaluated on a held-out test set using:

Accuracy

Precision, Recall, and F1-score

Classification report

Requirements

Python 3

NumPy

pandas

scikit-learn

Usage

Run the notebook(s) to:

Load the Kaggle dataset

Preprocess features and encode labels

Train and evaluate each model

Notes

This project focuses on model comparison and pipeline correctness rather than domain-specific biological interpretation.