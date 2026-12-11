

The analysis is implemented in a Jupyter Notebook using Python, Pandas, NumPy, and Matplotlib.

## Objectives

- Load and inspect the supplied CSV dataset.
- Check for missing values and duplicate records.
- Correct columns that have been interpreted as the wrong data type.
- Identify categorical and numerical columns.
- Explore district-level patterns using meaningful visualizations.

## Dataset

**File:** `District-wise-Number-of-Schools-and-Colleges-during-2020-21.csv`

The supplied dataset contains **13 rows and 8 columns**: 12 district records and one overall summary row labelled `Total`.

| Column | Description |
|---|---|
| `State` | State name |
| `District` | District name or the overall `Total` row |
| `Primary Schools` | Number of primary schools |
| `Middle Schools` | Number of middle schools |
| `High/Senior Secondary Schools` | Number of high/senior secondary schools |
| `Government Degree Colleges` | Number of government degree colleges |
| `Private Degree Colleges` | Number of private degree colleges |
| `Total (in Number)` | Total number of degree colleges, as labelled in the source dataset |

## Tools and Libraries

- **Python** — programming language
- **Jupyter Notebook** — interactive analysis environment
- **Pandas** — reading, inspecting, and cleaning tabular data
- **NumPy** — numerical operations and chart positioning
- **Matplotlib** — data visualization

## Steps Performed

### 1. Loading and Inspecting Data

- Loaded the CSV file using `pd.read_csv()`.
- Used `head()` to preview records.
- Used `shape` and `columns` to inspect dataset dimensions and column names.
- Used `info()` to inspect non-null counts and data types.
- Used `describe(include="all")` to review summary statistics.

### 2. Data Cleaning

#### Duplicate records
- Checked exact duplicate rows using `df.duplicated().sum()`.
- Removed duplicate rows using `drop_duplicates()`.
- **Result:** No duplicate rows were present in the supplied dataset.

#### Missing values
- Checked missing-value counts and percentages using `isnull().sum()`.
- Added conditional handling: missing numerical values are filled with the column median, while missing categorical values are filled with the most frequent category (mode).
- **Result:** The supplied dataset contained no missing values, so no values needed to be imputed.

#### Incorrect data types
- The `Primary Schools`, `Middle Schools`, and `High/Senior Secondary Schools` columns were initially read as text.
- The overall summary row contains comma-formatted values such as `10,574`, which caused Pandas to infer a text data type.
- Removed accidental leading/trailing whitespace from column headers so column names can be referenced consistently.
- Removed comma separators and converted these three columns to numeric values using `pd.to_numeric()`.

#### Categorical and numerical columns
- Identified categorical and numerical columns using `select_dtypes()` after type conversion.

### 3. Exploratory Data Analysis (EDA)

The summary row labelled `Total` is retained in the cleaned dataset but excluded from district-level charts, because it is an aggregate rather than an individual district.

The notebook includes:

1. **Grouped bar chart:** compares government and private degree colleges across districts.
2. **Grouped bar chart:** compares primary, middle, and high/senior secondary school counts across districts.
3. **Scatter plot:** explores the relationship between primary-school counts and government degree-college counts.

