# Simple Linear Regression: Salary Prediction

This project demonstrates a basic implementation of **Simple Linear Regression** using `scikit-learn`. The goal is to predict an individual's salary based on their years of experience using a provided dataset.

## Dataset
The model is trained on a dataset containing two main features:
* **YearsExperience**: The independent variable (input).
* **Salary**: The dependent variable (target/output).

## Project Workflow
1. **Data Loading**: Importing the dataset using `pandas`.
2. **Data Visualization**: Using `matplotlib` to visualize the relationship between experience and salary.
3. **Model Training**: Implementing `LinearRegression` from `sklearn`.
4. **Prediction**: Testing the model with sample data.
5. **Evaluation**: Calculating the slope (`coef_`), intercept (`intercept_`), and model score.
6. **Result Plotting**: Visualizing the regression line over the data points.

## Prerequisites
To run this notebook, you need the following Python libraries installed:
- `numpy`
- `pandas`
- `matplotlib`
- `scikit-learn`

You can install them via pip:
```bash
pip install numpy pandas matplotlib scikit-learn