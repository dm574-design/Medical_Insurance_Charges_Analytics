# Medical Insurance Charges Analytics

## Overview
A Python analytics project exploring 2,772 medical insurance records.

## Methods
- Data cleaning and exploratory data analysis
- Linear regression and OLS feature selection
- 80/20 validation and five-fold cross-validation
- Decision tree regression and SHAP interpretation

## Results
| Model | Testing R-squared | Testing MSE |
| --- | ---: | ---: |
| Refined linear regression | 0.7119 | 44,216,958.76 |
| Decision tree | 0.8494 | 23,119,913.34 |

Smoking status was the strongest individual predictor. The decision tree
also uses BMI, so the comparison does not isolate the algorithm effect.
Feature selection used the full dataset before validation.

## Run the project
Install the dependencies, open the notebook, select a Python kernel,
and run all cells. Place the CSV in the same folder as the notebook.

## Data source
Modified version of Medical Insurance Price Prediction (Kaggle).
https://www.kaggle.com/datasets/harishkumardatalab/medical-insurance-price-prediction
Original dataset license: CC0 1.0.
