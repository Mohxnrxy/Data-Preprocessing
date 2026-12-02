# Data Preprocessing and Visualization

A Jupyter notebook demonstrating a reproducible introductory data-cleaning workflow using Pandas and scikit-learn.

## Workflow

1. Load `dataset.csv` and inspect shape, types and descriptive statistics.
2. Impute numeric missing values with the mean and categorical missing values with the mode.
3. Remove duplicate rows and label-encode categorical columns.
4. Create a standardized copy using StandardScaler.
5. Visualize distributions, potential outliers and correlations using histograms, box plots and a heatmap.
6. Export the cleaned, encoded (not standardized) data to `cleaned_dataset.csv`.

## Run locally

```bash
pip install jupyter pandas numpy matplotlib seaborn scikit-learn
jupyter notebook Data_Preprocessing.ipynb
```

Run all cells from the repository directory. The input and exported CSV files are included.

## Limitations

Label encoding introduces an artificial ordering for nominal categories. For predictive modeling, fit imputers and scalers on training data only to prevent leakage. Box plots identify potential outliers; the notebook does not remove them.
