# Problem 2: Sales Trend Analysis and Forecasting Using the Least Squares Method

## Objective

Find the linear trend of the given sales data for 2019--2023 using the
Least Squares Method, plot the actual sales and trend values, and
forecast sales for 2024.

## Given Data

Sales values are measured in crore.

    Year   Sales (crore)
  ------ ---------------
    2019              10
    2020              12
    2021              15
    2022              14
    2023              19

## Tools and Libraries

-   **Python:** Used to implement the calculations.
-   **Jupyter Notebook:** Used to write and execute the code.
-   **NumPy:** Used for array operations and numerical calculations.
-   **Matplotlib:** Used to visualize the actual sales, trend line, and
    forecast.

## What I Did

1.  Imported NumPy and Matplotlib.

2.  Stored the years and sales values in NumPy arrays.

3.  Converted the years into coded time values by taking the middle
    year, 2021, as the origin.

        Year   Coded time (X)
      ------ ----------------
        2019               -2
        2020               -1
        2021                0
        2022                1
        2023                2

4.  Used the linear trend equation:

    \[ Y = a + bX \]

    Since the coded X values sum to zero, the coefficients can be
    calculated using:

    \[ a = `\frac{\sum Y}{n}`{=tex} \]

    \[ b = `\frac{\sum XY}{\sum X^2}`{=tex} \]

5.  Calculated the trend values for the years 2019--2023.

6.  Assigned the coded time value (X = 3) to 2024 and used the trend
    equation to forecast its sales.

7.  Plotted the actual sales, calculated trend line, and forecasted 2024
    value using Matplotlib.

## Why I Did It

-   Coded time values make the trend calculations simpler because the
    middle year is assigned zero and the values are balanced around it.
-   The Least Squares Method finds a straight-line trend that minimizes
    the sum of squared differences between actual and trend values.
-   NumPy makes it easier to perform the required summations and
    calculations.
-   Matplotlib provides a visual comparison of actual sales and the
    calculated trend.
-   Applying the trend equation to the next coded year gives an estimate
    of sales for 2024.

## Result

The calculated trend equation is:

\[ `\boxed{Y = 14 + 2X}`{=tex} \]

For 2024, (X = 3):

\[ Y = 14 + 2(3) = 20 \]

Therefore, the forecasted sales for 2024 are **20 crore**.

## Graphical Representation

The notebook graph shows:

-   Actual sales for 2019--2023.
-   The calculated linear trend values.
-   The forecasted sales point for 2024.

