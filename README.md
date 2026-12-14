# Boston Housing Price Regression

This notebook predicts median home values from the Boston Housing data. It starts with exploratory analysis, then trains Linear Regression at three training sizes and Polynomial Regression with cross validation. It compares them with error measures and residual plots.

## Dataset

The data has 506 rows and 14 columns. Thirteen columns are predictive features and MEDV is the target, the median home value in thousands of US dollars. There are no missing values and no duplicate rows.

The data is not included in this repository. The original source is the UCI Housing page at http://archive.ics.uci.edu/ml/datasets/Housing.

A note on the data. One feature, B, is built from the proportion of Black residents. Scikit learn removed this dataset from its built in loaders in version 1.2 because of ethical concerns. This project uses it only to practice the regression workflow and does not draw conclusions about housing.

## What the notebook does

1. Checks data types, feature statistics, the target distribution and missing values.
2. Plots the correlation between features and between each feature and MEDV.
3. Investigates why RAD and TAX correlate so strongly. They correlate at 0.910. After removing the 132 records where RAD equals 24, the correlation drops to 0.188. One block of records drives most of the relationship.
4. Trains Linear Regression on 40, 60 and 80 percent of the data with random seed 42.
5. Trains Polynomial Regression of degree 2 and 3 with 5 fold and 15 fold cross validation. Feature creation, scaling and the model sit inside one pipeline so the validation fold never leaks into training.
6. Plots residuals for every experiment.

## Results

Linear Regression on a single test split

At 40 percent training data the test errors were MAE 3.418, RMSE 4.925 and R squared 0.703.

At 60 percent they were MAE 3.301, RMSE 4.675 and R squared 0.712.

At 80 percent they were MAE 3.192, RMSE 4.931 and R squared 0.668.

More training data did not improve every measure. MAE fell steadily while RMSE and R squared did not.

Polynomial Regression with cross validation

Degree 2 with 15 folds gave an RMSE of 3.571 and an R squared of 0.846. Degree 3 became unstable. It produced very large errors and negative R squared values, which means it predicted worse than the average home value.

## Limits of the comparison

Linear Regression was scored on one test split and Polynomial Regression was scored with cross validation. The numbers are not a like for like comparison. A fair test would score both models on the same folds. Degree 2 looks promising but this notebook does not prove it is better.

## How to run

1. The notebook reads a pickle file that stores a dictionary with two keys. The key dataframe holds the data as a pandas DataFrame and the key description holds the dataset description text. To build one, load the 506 rows into a DataFrame and save the dictionary with pickle.
2. Put the file in the Google Drive folder Lab2/datasets. The notebook also lets you upload the file when the folder is empty.
3. Open the notebook in Google Colab. Choose File, then Open notebook, then the GitHub tab, and paste this repository address.
4. Run the cells from top to bottom.

To run locally, install the packages in requirements.txt with pip and change the Google Drive path in the data loading cell.

## Repository layout

```
Boston_Housing_Regression
    notebooks
        boston_housing_regression.ipynb
    README.md
    requirements.txt
```

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn and scikit learn, run in Google Colab.

## Author

Nadeen Ahmad N.A
