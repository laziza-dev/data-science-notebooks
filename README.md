# data-science-notebooks
# Data Science & Machine Learning Notebooks

A structured collection of end-to-end exploratory data analysis (EDA), statistical modeling, and classical machine learning pipelines built in Python.

## Projects Overview

| Project | Problem Type | Dataset | Key Techniques | Performance |
| :--- | :--- | :--- | :--- | :--- |
| **[Housing Market Analysis](./housing-market-data-analysis)** | EDA & Price Modeling | 5,000 apartment listings | Data cleaning, outlier handling, feature engineering, visual correlation analysis | District & room-based price drivers identified |
| **[Titanic Survival Prediction](./titanic-eda)** | Binary Classification | Kaggle Titanic (`891` passengers) | Missing value imputation, categorical encoding, Random Forest / Logistic Regression | `~82%` Validation Accuracy |
| **[Weather Forecasting](./weather-logistic-regression)** | Binary Classification | Historical Weather Dataset | Feature scaling, train/test split, Logistic Regression, confusion matrix & ROC analysis | `~85%` Accuracy |
| **[Insurance Cost Prediction](./insurance-linear-regression)** | Regression | Medical Cost Personal Dataset | Exploratory visualization, dummy encoding, Linear Regression, residual diagnostics | $R^2 \approx 0.78$ |

## Tech Stack

* **Data Manipulation:** Python, NumPy, Pandas
* **Visualization:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-Learn, Statsmodels
* **Environment:** Jupyter Notebook, Google Colab

## Repository Structure

```text
data-science-notebooks/
├── housing-market-data-analysis/   # real estate EDA & visualizations
├── titanic-eda/                    # Titanic demographic analysis & survival classifier
├── weather-logistic-regression/    # Weather classification pipeline
├── insurance-linear-regression/    # Healthcare cost linear regression model
└── README.md