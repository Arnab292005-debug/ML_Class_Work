# README_3 — Multiple Linear Regression 

## What this notebook does
This notebook implements **multiple linear regression from scratch** on a small, hand-entered dataset. It models a dependent variable `Y` as a linear function of three independent variables `X1`, `X2`, and `X3`, then checks how well the fitted model explains the observed data.



## Dataset
The data is defined directly in the notebook as four NumPy arrays with **20 observations**:

| Variable | Role | Description |
|---|---|---|
| `Y` | Dependent | Target value being predicted |
| `X1` | Independent | First predictor |
| `X2` | Independent | Second predictor |
| `X3` | Independent | Third predictor |

The values are hard-coded so the notebook is fully self-contained and does not depend on an external CSV file.

## Method and code explanation

### 1. Importing libraries
```python
import numpy as np
import matplotlib.pyplot as plt
```
- `numpy` is used to store the data, build the design matrix, and solve the regression using linear algebra.
- `matplotlib.pyplot` is used to visualize model performance.

### 2. Building the design matrix
```python
X = np.column_stack((np.ones(len(Y)), X1, X2, X3))
```
A column of ones is added as the first column so that the intercept term is estimated along with the three slopes. The resulting matrix has shape `(20, 4)`: one intercept plus three predictors.

### 3. Estimating coefficients with least squares
```python
a, b1, b2, b3 = np.linalg.lstsq(X, Y, rcond=None)[0]
```
`np.linalg.lstsq` solves the least-squares problem and returns the coefficient vector that minimizes the sum of squared errors. The four coefficients are unpacked as:

- `a` — intercept
- `b1` — coefficient for `X1`
- `b2` — coefficient for `X2`
- `b3` — coefficient for `X3`

This approach was used instead of a high-level library such as scikit-learn to demonstrate the underlying linear algebra of regression.

### 4. Generating predictions
```python
Y_pred = X @ np.array([a, b1, b2, b3])
```
Each observation's predicted value is computed as the dot product of its feature row and the coefficient vector. This is equivalent to applying the fitted regression equation to every row.

### 5. Displaying the regression equation
```python
print("Regression Equation:")
print(f"Y = {a:.2f} + {b1:.2f}X1 + {b2:.2f}X2 + {b3:.2f}X3")
```
The coefficients are rounded to two decimal places for readability.

### 6. Calculating R-squared
```python
r2 = 1 - np.sum((Y - Y_pred)**2) / np.sum((Y - np.mean(Y))**2)
```
R-squared measures the proportion of variance in `Y` explained by the model. A value close to 1 indicates a strong fit.

### 7. Plotting actual vs. predicted values
```python
plt.scatter(Y, Y_pred, color='blue', label='Predicted Values')
plt.plot([min(Y), max(Y)], [min(Y), max(Y)], color='red', label='Perfect Prediction')
```
- Blue points show each observation's actual value against its predicted value.
- The red diagonal line represents perfect prediction.
- Points close to the red line indicate accurate predictions.

## Results
The notebook outputs:

```text
Regression Equation:
Y = 14.68 + 1.46X1 + 1.16X2 + -2.26X3
R-squared = 0.9166
```

### Interpretation
- **Intercept (14.68):** The estimated value of `Y` when all predictors are zero.
- **X1 (1.46):** A one-unit increase in `X1` is associated with an increase of about 1.46 in `Y`, holding other variables constant.
- **X2 (1.16):** A one-unit increase in `X2` is associated with an increase of about 1.16 in `Y`, holding other variables constant.
- **X3 (-2.26):** A one-unit increase in `X3` is associated with a decrease of about 2.26 in `Y`, holding other variables constant.
- **R-squared (0.9166):** About 91.66% of the variation in `Y` is explained by the three predictors, indicating a strong linear fit.


## Requirements
- Python 3
- NumPy
- Matplotlib
