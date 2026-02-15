# ML Assignment 2 -- Classification Models & Streamlit Application

## Problem Statement

The purpose of this assignment is to design and implement multiple
supervised classification algorithms on a single medical dataset,
systematically evaluate their predictive performance using established
statistical metrics, and present the results through an interactive
Streamlit-based interface. The work demonstrates a complete machine
learning lifecycle including data preparation, model construction,
validation, visualization, and deployment.

------------------------------------------------------------------------

## Dataset Description

The study utilizes the UCI Heart Disease dataset, which contains
structured clinical information describing patient health conditions
such as age, sex, chest pain category, cholesterol level, resting blood
pressure, electrocardiographic measurements, and other diagnostic
indicators.

-   Number of records: approximately 800+
-   Number of features: 14 attributes
-   Target variable definition:
    -   `num = 0` → absence of heart disease
    -   `num > 0` → presence of heart disease (converted into binary
        classification)

The dataset contains a mixture of numerical and categorical attributes
and includes missing observations, making it suitable for demonstrating
preprocessing strategies such as imputation and encoding.

------------------------------------------------------------------------

## Models Implemented

The following classification techniques were trained and evaluated on
the dataset:

1.  Logistic Regression
2.  Decision Tree Classifier
3.  K‑Nearest Neighbors (KNN)
4.  Gaussian Naive Bayes
5.  Random Forest Classifier (ensemble learning)
6.  XGBoost Classifier (gradient boosting ensemble)

------------------------------------------------------------------------

## Evaluation Metrics

To ensure comprehensive performance assessment, each model was evaluated
using multiple statistical metrics:

-   Accuracy
-   Area Under the Receiver Operating Characteristic Curve (ROC‑AUC)
-   Precision
-   Recall
-   F1‑Score
-   Matthews Correlation Coefficient (MCC)

The combined use of these measures enables reliable evaluation of
predictive ability, particularly for binary classification problems
where class balance must be considered.

------------------------------------------------------------------------

## Model Performance Observations

-   Ensemble approaches, particularly Random Forest and XGBoost,
    achieved superior predictive performance across most evaluation
    measures.
-   Logistic Regression and Naive Bayes provided stable baseline results
    and offered greater interpretability.
-   KNN demonstrated competitive performance but required appropriate
    feature scaling for optimal results.
-   The Decision Tree classifier exhibited comparatively weaker
    generalization capability, indicating potential overfitting.
-   The Matthews Correlation Coefficient proved valuable for assessing
    balanced classification performance across both classes.

------------------------------------------------------------------------

## Streamlit Web Application

An interactive web application was developed using Streamlit to
facilitate model comparison and visualization.

Functionalities include:

-   Uploading custom CSV datasets
-   Previewing dataset contents
-   Selecting classification algorithms
-   Displaying evaluation metrics
-   Visualizing confusion matrices

The interface enables users to dynamically choose models and immediately
observe their performance outcomes.

------------------------------------------------------------------------

## Repository Structure

ML_Assignment_2/ ├── app.py ├── requirements.txt ├── README.md ├── data/
│ └── heart_disease_dataset.csv └── model/ └── model_train.ipynb

------------------------------------------------------------------------

## Deployment

The application is deployed via Streamlit Community Cloud. The
accompanying repository provides all necessary source files, dataset
resources, and dependency specifications required to reproduce the
experimental results.

------------------------------------------------------------------------

## Conclusion

This assignment presents a complete end‑to‑end machine learning
implementation, beginning with preprocessing and model development and
extending through evaluation, visualization, and deployment. The project
offers practical exposure to real‑world predictive modeling and
interactive application development using Python and Streamlit.
