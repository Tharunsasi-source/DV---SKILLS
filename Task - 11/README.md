#  WEEK 11: Automobile Data Understanding, Cleaning & Technical Preparation

##  Project Overview

This project focuses on understanding, cleaning, processing, and preparing an Automobile dataset using Python. It uses Pandas and NumPy for data manipulation and statistical analysis.

The main objective is to handle missing values, convert incorrect data types, perform feature engineering, and generate statistical summaries to prepare the dataset for further data analysis.

##  Objectives

- Load and explore the Automobile dataset.
- Understand dataset structure and dimensions.
- Identify and handle non-standard missing values.
- Replace missing values using category-wise median.
- Convert columns into appropriate numerical data types.
- Perform feature engineering.
- Generate statistical summaries.
- Validate and export the cleaned dataset.

##  Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization library |
| Seaborn | Statistical visualization library |

##  Project Structure

```text
WEEK-11-AUTOMOBILE/
│
├── Automobile_data.csv
├── automobile_analysis.py
├── automobile_cleaned.csv
└── README.md
```

## 📋 Tasks Performed

### Task 1: Import Libraries and Load Dataset
- Imported required Python libraries.
- Loaded the Automobile CSV dataset.
- Displayed the first five and last five records.
- Checked dataset dimensions and column names.

### Task 2: Understand Dataset Structure
- Used `df.info()` to understand dataset information.
- Used `df.describe(include="all")` to generate statistical summaries.

### Task 3: Detect and Replace Missing Values
- Identified non-standard missing values represented by `?`.
- Replaced `?` with NumPy `NaN`.
- Calculated missing values and their percentages.

### Task 4: Handle Missing Values
- Converted selected columns into numerical format.
- Filled missing values using category-wise median.
- Used overall median to fill remaining missing values.

### Task 5: Data Type Conversion
Converted the following columns into appropriate numerical data types:

- horsepower
- peak-rpm
- price
- bore
- stroke

### Task 6: Feature Engineering – Power-to-Weight Ratio

Created a new feature called `power_to_weight_ratio`.

**Formula:**

Power-to-Weight Ratio = (Horsepower / Curb Weight) × 1000

This feature helps understand the relationship between engine power and vehicle weight.

### Task 7: Feature Engineering – Combined Fuel Consumption

Created a new feature called `combined_mpg`.

**Formula:**

Combined MPG = (City MPG + Highway MPG) / 2

This provides an average of city and highway fuel economy.

### Task 8: Statistical Summary by Body Style

Grouped automobile records based on body style and calculated the average of:

- Horsepower
- Engine Size
- Curb Weight
- Price
- Combined MPG

### Task 9: Statistical Summary by Engine Location

Grouped automobile records based on engine location and calculated average:

- Horsepower
- Engine Size
- Curb Weight
- Price

### Task 10: Final Data Validation and Export

- Checked remaining missing values.
- Verified final data types.
- Identified duplicate records.
- Validated newly created features.
- Checked final dataset dimensions.
- Exported the cleaned dataset as `automobile_cleaned.csv`.

##  Features Created

| Feature | Description |
|---|---|
| power_to_weight_ratio | Horsepower relative to vehicle weight |
| combined_mpg | Average city and highway MPG |

##  How to Run the Project

**Step 1:** Install Python on your system.

**Step 2:** Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn
```

**Step 3:** Keep `Automobile_data.csv` and the Python script in the same folder.

**Step 4:** Run the Python program.

```bash
python automobile_analysis.py
```

**Step 5:** After successful execution, the cleaned dataset will be generated.

```text
automobile_cleaned.csv
```

##  Output

The project generates a cleaned Automobile dataset containing:

- Processed numerical values.
- Handled missing values.
- Corrected data types.
- Newly engineered features.
- Statistical summaries.
- Validated dataset records.

##  Conclusion

This project demonstrates the complete process of automobile data understanding, data cleaning, missing value handling, data type conversion, feature engineering, statistical analysis, and dataset export using Python.

The final cleaned dataset is ready for further exploratory data analysis and machine learning applications.

---

**Project:** Week 11 – Automobile Data Understanding, Cleaning & Technical Preparation  
**Language:** Python  
**Dataset:** Automobile_data.csv
