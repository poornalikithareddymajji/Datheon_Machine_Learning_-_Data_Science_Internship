# Datheon_Machine_Learning_-_Data_Science_Internship

TASK-1: 
# Task 1: Iris Multi-Class Classification
Supervised classification on the Iris dataset (`iris.txt`) comparing Logistic Regression and Decision Tree models.

* Exploratory data analysis with Seaborn pairplots
* 80/20 train-test split with `StandardScaler` normalization
* Accuracy, precision, recall, and F1-score benchmarking
* Confusion matrix heatmaps and 2D decision boundary plots

## Files
* `iris_classification.ipynb` — Notebook with code, metrics, and plots
* `iris.txt` — Iris dataset (`sepal_length`, `sepal_width`, `petal_length`, `petal_width`, `species`)

## How to Run
Upload `iris_classification.ipynb` and `iris.txt` to Google Colab (or open in Jupyter), then run all cells from top to bottom.


TASK 2: 
# Task 2: California Housing Price Prediction & RegularizationSupervised regression on the California Housing dataset 
* Comparing OLS (Linear Regression), Ridge (L2), and Lasso (L1) models with hyperparameter tuning.
* Missing value imputation (SimpleImputer) and interaction feature engineering
* Correlation heatmap to inspect feature multicollinearity
* StandardScaler normalization and categorical encoding (OneHotEncoder) inside a preprocessing pipeline
* GridSearchCV tuning over alpha for Ridge and Lasso
* RMSE, MAE, and $R^2$ benchmarking with predicted vs. actual scatter plots and residual distribution curves
### Files
* 'california_housing_regularization.ipynb' — Notebook with preprocessing, tuning, metrics, and diagnostic plots
* 'housing.txt' — Housing dataset (optional local starter file; falls back to Scikit-Learn's California Housing dataset if absent)
### How to Run
Upload california_housing_regularization.ipynb (and housing.txt if using a local file) to Google Colab or open in Jupyter, then run all cells from top to bottom.
