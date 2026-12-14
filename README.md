# Boston Housing Price Regression

This project explores how well regression models can estimate Boston-area home values. The notebook takes you through the data, builds a few models, and looks at where their predictions go wrong.

## Get started

The notebook is set up for Google Colab. You can [open it in Colab](https://colab.research.google.com/github/nanopiano/Boston_Housing_Regression/blob/main/notebooks/boston_housing_regression.ipynb) or browse the [notebook on GitHub](notebooks/boston_housing_regression.ipynb).

The dataset is not stored in this repository. The notebook expects a `.pickle` file containing a Python dictionary with:

- `dataframe`: the housing data as a pandas DataFrame
- `description`: the dataset's description as text

In Colab, the notebook looks for that file in `MyDrive/Lab2/datasets`. If it is not there, it asks you to upload one and saves it to that folder. Keep just one `.pickle` file in the folder. The original dataset is available from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/53/housing).

To run the project:

1. Open the notebook in Colab using the link above.
2. Make the dataset available as described above.
3. Run the cells from top to bottom.

For local use, install the packages listed in `requirements.txt` with `pip`. The notebook uses Google Colab's Drive and upload features, so replace those data-loading steps with a local file path before running it outside Colab.

## What you'll explore

- Inspect the data, check for missing values, and visualize the target and feature relationships.
- Look at the unusually strong relationship between `RAD` and `TAX`. Their correlation is 0.910; excluding the 132 rows where `RAD` is 24 reduces it to 0.188.
- Compare Linear Regression models trained on 40%, 60%, and 80% of the data.
- Try degree-2 and degree-3 Polynomial Regression with 5-fold and 15-fold cross-validation. The feature creation, scaling, and model are kept together in a pipeline to avoid data leakage between folds.
- Use residual plots to see how each model's predictions differ from actual values.

## Machine-learning workflow

The notebook uses the following common stages of a regression workflow:

| Notebook steps | Common name | What happens |
| --- | --- | --- |
| 2-4 | Environment setup and data loading | Import the tools, locate or upload the dataset, and load it as a DataFrame. |
| 5-11 | Exploratory Data Analysis (EDA) | Check missing values and duplicates, review data types and statistics, visualize distributions and correlations, and investigate relationships between features. |
| 12 | Data splitting | Divide the observations into training and testing sets. |
| 13-14 | Baseline modeling and evaluation | Train Linear Regression models and measure MAE, RMSE, and R². |
| 15 | Feature engineering, preprocessing, and pipeline modeling | Create polynomial features, scale them, and combine the preprocessing and Linear Regression model in a scikit-learn pipeline. |
| 15 | Cross-validation | Use K-fold cross-validation to assess Polynomial Regression across multiple folds. |
| 14B and 16 | Residual analysis | Plot residuals to diagnose prediction errors and check whether model assumptions appear reasonable. |

## Results at a glance

Linear Regression was evaluated on one test split:

| Training data | MAE | RMSE | R² |
| --- | ---: | ---: | ---: |
| 40% | 3.418 | 4.925 | 0.703 |
| 60% | 3.301 | 4.675 | 0.712 |
| 80% | 3.192 | 4.931 | 0.668 |

Using more training data lowered MAE, but did not improve every metric. Degree-2 Polynomial Regression scored an RMSE of 3.571 and an R² of 0.846 with 15-fold cross-validation. Degree 3 was unstable, with very large errors and negative R² scores.

These results are not a direct apples-to-apples comparison: Linear Regression used a single test split, while Polynomial Regression used cross-validation. A fair comparison would evaluate both models on the same folds, so the results here do not prove that degree 2 is the better model.

## A note about the data

The dataset has 506 rows and 14 columns: 13 features and `MEDV`, the median home value in thousands of dollars. It has no missing values or duplicate rows.

This project uses the dataset only to practice a regression workflow; it should not be used to draw conclusions about housing or people.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, and scikit-learn.

## Author

Nadeen Ahmad (N.A.)
