# Linear Regression using Gradient Descent

## Overview

This experiment implements Simple Linear Regression using Gradient Descent from scratch, without using any built-in machine learning algorithms. The objective is to determine the optimal weights by minimizing the Mean Squared Error (MSE).

## Dataset

| X | Y |
|---|---|
| 1 | 3 |
| 2 | 5 |
| 3 | 7 |

## Mathematical Approach

The linear regression hypothesis is:

`ŷ = w0 + w1 × x`

Where:
- `w0` — Intercept
- `w1` — Slope
- `ŷ` — Predicted value

### Cost Function

Mean Squared Error (MSE) is used to measure the overall prediction error.

`MSE = (1/n) × Σ(ŷ − y)²`

### Gradient Descent

The weights are updated iteratively using partial derivatives of the cost function.

```text
dw0 = (2/n) × Σ(ŷ − y)
dw1 = (2/n) × Σ(x × (ŷ − y))

w0 = w0 − learning_rate × dw0
w1 = w1 − learning_rate × dw1
```

## Hyperparameters

| Parameter | Value |
|---|---|
| Initial w0 | 0 |
| Initial w1 | 0 |
| Learning Rate | 0.1 |
| Epochs | 500 |
| Cost Function | MSE |
| Optimization Algorithm | Batch Gradient Descent |

## Implementation Steps

1. Initialize and visualize the dataset.
2. Initialize weights and learning rate.
3. Calculate predicted values.
4. Compute the Mean Squared Error.
5. Calculate partial derivatives.
6. Update weights using Gradient Descent.
7. Repeat until convergence.
8. Visualize the final regression line and loss curves.

## Visualizations

- Original dataset scatter plot
- Error vs w0
- Error vs w1
- Error vs iterations
- U-shaped loss function curves
- Final regression line

## Results

| Parameter | Converged Value |
|---|---|
| Intercept (w0) | ≈ 1 |
| Slope (w1) | ≈ 2 |
| Mean Squared Error | ≈ 0 |

**Final Regression Equation:** `y = 1 + 2x`

## Technologies Used

- Python
- NumPy
- Matplotlib
- Google Colab

