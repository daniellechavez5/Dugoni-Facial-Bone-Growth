
# Dugoni Facial Bone Growth Prediction

## Project Overview

This project uses the Dugoni Facial Bone Growth dataset to predict future ANB and SN-MP angle measurements for individual subjects. Two models, LASSO regression (`glmnet`) and Random Forest (`randomForest`), are developed and compared based on their predictive performance.

## Dataset

The Dugoni dataset contains coordinates of various facial bone landmarks, with the Sella bone serving as the origin. It includes 33 subjects with little to no major dental work, each having between 4 and 10 recorded timepoints.

## Objectives and Methods

The goal of this project is to predict the next recorded ANB and SN-MP angle measurements for each subject using their previous measurements.

ANB and SN-MP are used as the outcome variables, while current angle measurements and other measurements, including SNA and SNB, are used as predictors.

The dataset is organized by subject and age to preserve the chronological order of measurements. The data is split into training and testing sets by subject to evaluate how well the models predict measurements for individuals not included in the training data.

Two models are developed:

- **LASSO Regression:** Uses regularization to identify important predictors and reduce model complexity.
- **Random Forest:** Uses an ensemble of decision trees to model relationships between predictors and future angle measurements.

Model performance is evaluated using Root Mean Squared Error (RMSE) on the test data. Lower RMSE values indicate better predictive performance.

## Results

| Model | ANB RMSE | SN-MP RMSE |
|---|---:|---:|
| LASSO Regression | 0.9531 | 1.1551 |
| Random Forest | 1.2452 | 1.6208 |

LASSO regression achieved lower RMSE values than Random Forest for both ANB and SN-MP predictions, indicating better predictive performance on the test data.
