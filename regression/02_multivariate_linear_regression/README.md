\# Simple Linear Regression: Salary Prediction



This project demonstrates a basic implementation of \*\*Multivariate Linear Regression\*\* using `scikit-learn`. The goal is to predict an individual's salary based on their years of experience using a provided dataset.



\## Dataset

The model is trained on a dataset containing two main features:

\* \*\*YearsExperience\*\*: The independent variable (input).

\* \*\*Salary\*\*: The dependent variable (target/output).



\## Project Workflow

1\. \*\*Data Loading\*\*: Importing the dataset using `pandas`.

2\. \*\*Data Visualization\*\*: Using `matplotlib` and Seaborn to visualize the relationship between input features and output label.

3\. \*\*Model Training\*\*: Implementing `LinearRegression` from `sklearn`.

4\. \*\*Prediction\*\*: Testing the model with sample data.

5\. \*\*Evaluation\*\*: Calculating the slope (`coef\_`), intercept (`intercept\_`), and model score.

6\. \*\*Result Plotting\*\*: Visualizing the regression line over the data points.

7\. \*\*Data Preprocessing\*\*: Handing missing values, encoding categorical variables, and feature scaling. 



\## Prerequisites

To run this notebook, you need the following Python libraries installed:

\- `numpy`

\- `pandas`

\- `matplotlib`

\- `scikit-learn`

\- `seaborn`



You can install them via pip:

```bash

pip install numpy pandas matplotlib scikit-learn seaborn

