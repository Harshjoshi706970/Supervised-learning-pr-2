# Robust Regression Engine

A machine learning project that builds and compares regression models
for predicting residential house prices using property, location, and
neighborhood features. The project focuses on regularization,
cross-validation, tree-based models, Support Vector Regression (SVR),
and model evaluation.

## Project Overview

The notebook uses the **Advanced Regression HousePrice** dataset, which
contains:

-   **3,800 records**
-   **12 columns**
-   Sales transactions dated from **January 1, 2010 to December 1,
    2023**
-   No missing values, according to the notebook's dataset overview

The target variable is `house_price_inr`, representing residential
property prices in Indian Rupees.

## Problem Statement

A real estate analytics company uses a basic regression model to
estimate house prices, but its predictions can be affected by
overfitting and instability across datasets. This project explores
multiple regression approaches and validation strategies to compare
predictive performance and generalization.

## Models Implemented

  -----------------------------------------------------------------------
  Model family                        Models
  ----------------------------------- -----------------------------------
  Regularized linear regression       Ridge Regression (L2), Lasso
                                      Regression (L1)

  Tree-based regression               Decision Tree, Controlled Decision
                                      Tree, Random Forest

  Support Vector Regression           Linear SVR, RBF SVR
  -----------------------------------------------------------------------

## Project Workflow

1.  Import Python libraries and load the dataset.
2.  Inspect dataset dimensions, data types, and missing values.
3.  Select input features and the target variable.
4.  Split data into training and testing sets.
5.  Apply feature scaling using `StandardScaler` where used in the
    notebook.
6.  Fit Ridge and Lasso regression models.
7.  Tune Ridge regularization strength (`alpha`) using 5-fold Grid
    Search CV.
8.  Compare cross-validation strategies:
    -   K-Fold
    -   Stratified K-Fold using binned target values
    -   Leave-One-Out
    -   Time Series Split
9.  Train and compare Decision Tree and Random Forest models.
10. Train Linear and RBF Support Vector Regression models.
11. Tune SVR hyperparameters (`C`, `gamma`, and `epsilon`) using Grid
    Search CV.
12. Evaluate model predictions using regression metrics.
13. Review possible signs of overfitting and underfitting.

## Features Used

The notebook uses the following predictors:

-   `area_sqft`
-   `bedrooms`
-   `bathrooms`
-   `location_score`
-   `property_age`
-   `distance_city_km`
-   `near_school`
-   `near_metro`
-   `crime_rate_index`

Target:

-   `house_price_inr`

The dataset also contains `sale_date`, which is used to order
observations for Time Series Split.

## Evaluation Metrics

Models are evaluated using:

-   **MSE (Mean Squared Error):** average squared prediction error;
    lower is better.
-   **MAE (Mean Absolute Error):** average absolute prediction error;
    lower is better.
-   **RMSE (Root Mean Squared Error):** square root of MSE, expressed in
    the target's units; lower is better.
-   **R² Score:** proportion of target variance explained by the model;
    higher is generally better.

## Technologies and Libraries

-   Python
-   Jupyter Notebook
-   pandas
-   NumPy
-   scikit-learn

## Repository Structure

``` text
.
├── pr2(1).ipynb       # Main project notebook
├── README.md          # Project documentation
└── Advanced_Regression_HousePrice_Dataset_3800.xlsx  # Input dataset (not included)
```

The dataset file is not included in this repository. Add it to your
project folder or update the file path in the notebook before running
it.

## Installation

Create and activate a virtual environment if desired, then install the
required packages:

``` bash
pip install pandas numpy scikit-learn openpyxl jupyter
```

## How to Run

1.  Clone or download this repository.
2.  Place `Advanced_Regression_HousePrice_Dataset_3800.xlsx` in the
    location you intend to load it from.
3.  Open `pr2(1).ipynb` in Jupyter Notebook or VS Code.
4.  Update the Excel file path in the data-loading cell. The notebook
    currently contains a local Windows path, which will not work on
    another computer without modification.
5.  Run the notebook cells in order.

Example dataset-loading code when the Excel file is in the same folder
as the notebook:

``` python
import pandas as pd

df = pd.read_excel("Advanced_Regression_HousePrice_Dataset_3800.xlsx")
```

## Results and Interpretation

The notebook's written observations report the following test R² values:

  ------------------------------------------------------------------------
  Model                 Test R² reported in notebook Notebook observation
  --------------------- ---------------------------- ---------------------
  Ridge                                       0.9187 Good fit; no obvious
                                                     overfitting

  Lasso                                       0.9187 Not conclusive;
                                                     prediction code needs
                                                     correction

  Decision Tree                              -3.7595 Very poor test
                                                     performance

  Controlled Decision                        -3.2523 Very poor test
  Tree                                               performance

  Random Forest                               0.8825 Good performance;
                                                     likely good
                                                     generalization

  Linear SVR                                  0.0983 Possible underfitting

  RBF SVR                                    -0.0001 Possible underfitting
  ------------------------------------------------------------------------

These values are transcribed from the notebook's written observations;
rerun and verify the notebook before treating them as final results.

## Important Notes Before Publishing or Re-running

The notebook contains a few implementation details that should be
checked before relying on the comparison:

-   The Lasso prediction section calls the Ridge model (`mr.predict`)
    instead of the fitted Lasso model (`ml.predict`).
-   The controlled Decision Tree prediction section calls `DTR.predict`
    rather than `DTR_c.predict` when creating its initial prediction
    variable.
-   The Decision Tree cells fit models on the full feature/target data
    before later evaluating predictions against the test set. For a fair
    holdout evaluation, fit those models on `X_train` and `y_train`.
-   The notebook scales the training and test data for some models,
    while other sections use the original feature data. Keep
    preprocessing consistent and fit transformations on training data
    only.
-   The dataset path is specific to the original computer and must be
    changed for other environments.

## Future Improvements

-   Correct the implementation issues listed above and rerun all
    evaluations.
-   Use consistent train/test splits and preprocessing pipelines for
    every model.
-   Compare training and testing metrics to diagnose overfitting and
    underfitting more reliably.
-   Report the best hyperparameters and final verified metrics in this
    README.
-   Consider saving the final fitted model and documenting its intended
    use.

## Author

Add your name, GitHub profile, or contact information here.

