# Multiple Linear Regression

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/prasanna2008-cse/multiple-linear-regression/blob/main/prasanna_MULTIPLE_LINEAR_REGRESSION.ipynb)

A Google Colab notebook that walks through exploratory data analysis and a multiple linear regression model using scikit-learn.

## Notebook

[`prasanna_MULTIPLE_LINEAR_REGRESSION.ipynb`](prasanna_MULTIPLE_LINEAR_REGRESSION.ipynb)

## What it covers

- Loading and exploring the dataset (head, tail, shape, dtypes, describe)
- Checking duplicates and missing values
- Encoding categorical columns with `LabelEncoder`
- Splitting the data into train and test sets
- Fitting a `LinearRegression` model and inspecting coefficients
- Evaluating with MAE, MSE and R² score

## Running it

The quickest option is the **Open in Colab** badge above — the notebook is written
for Google Colab and asks you to upload the CSV dataset when it runs.

To run it locally instead:

```bash
pip install jupyter pandas numpy scikit-learn
jupyter notebook prasanna_MULTIPLE_LINEAR_REGRESSION.ipynb
```

You will need to replace the Colab-only `files.upload()` cell with a local
`pandas.read_csv(...)` path.

## Requirements

pandas, numpy, scikit-learn
