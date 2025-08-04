# Titanic Data Preprocessing Project

## Overview

This project involves preprocessing the Titanic dataset to prepare it for further analysis or machine learning. The goal was to clean the data, handle missing values, convert categorical features, scale numerical values, and remove outliers.

## Tasks Completed

1. Imported and explored the Titanic dataset.
2. Checked for missing values and data types.
3. Handled missing values:
   - Age was imputed with random values within one standard deviation of the mean.
   - Embarked was filled using the most common value.
   - Cabin was dropped, but a binary feature was created to indicate missing cabins.
4. Converted categorical features (`Sex` and `Embarked`) into numerical form.
5. Normalized the `Age` and `Fare` columns using StandardScaler.
6. Visualized outliers using boxplots.
7. Removed outliers using the mean ± standard deviation method.
8. Added engineered features like `Family`, `Is_Alone`, and `Fare_Category`.
9. Saved the cleaned dataset to a CSV file.

## Tools Used

- Python
- pandas
- numpy
- seaborn
- matplotlib
- scikit-learn

## Files Included

- `Assignment8.ipynb` – Jupyter notebook containing all preprocessing steps.
- `titanic.csv` – Original dataset.
- `README.md` – Project documentation.

## Author

Jessica Antony
