# Problem 1: Straight-Line Fitting Using the Least Squares Method

## Objective

Fit a straight line of the form

\[ y = a + bx \]

to the given X and Y values using the Least Squares Method, and plot the
original data points together with the fitted line.

## Given Data

    X   Y
  --- ---
    1   2
    2   4
    3   5
    4   4
    5   6

## Tools and Libraries

-   **Python:** Used to implement the calculations.
-   **Jupyter Notebook:** Used to write and execute the code.
-   **NumPy:** Used to store the data and calculate the regression
    coefficients.
-   **Matplotlib:** Used to plot the data points and fitted line.

## What I Did

1.  Imported NumPy and Matplotlib.
2.  Stored the given X and Y values in NumPy arrays.
3.  Used `np.polyfit(x, y, 1)` to calculate the coefficients of a
    straight-line fit. The value `1` specifies a first-degree polynomial
    (a straight line).
4.  Used the calculated intercept and slope to obtain the fitted Y
    values.
5.  Created a graph using `plt.scatter()` for the actual observations
    and `plt.plot()` for the fitted line.

## Why I Did It

-   NumPy arrays make it convenient to store the data and perform
    numerical calculations.
-   `np.polyfit()` finds the straight line that minimizes the sum of the
    squared differences between the observed Y values and the values
    predicted by the line.
-   The fitted values show what the regression line predicts at each
    given X value.
-   The graph makes it easier to compare the original observations with
    the fitted straight line.

## Result

The fitted regression equation is:

\[ `\boxed{y = 1.8 + 0.8x}`{=tex} \]

The graph displays the actual data points and the least-squares fitted
line.


