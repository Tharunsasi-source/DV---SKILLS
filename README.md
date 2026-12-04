#  WEEK 13: Hotel Booking Demand Understanding, Cleaning & Reservation Analytics

##  Project Overview

This project focuses on understanding, cleaning, and analyzing hotel booking demand using Python. It explores hotel reservation patterns, cancellation behavior, lead time, customer details, and booking-related outliers.

The project applies data cleaning, feature engineering, reservation analytics, and statistical techniques to generate meaningful insights from hotel booking data.

##  Objectives

- Explore the hotel booking dataset.
- Identify and handle missing values.
- Detect and remove duplicate records.
- Identify invalid and inconsistent values.
- Create new features using feature engineering.
- Analyze hotel reservation and cancellation patterns.
- Compare cancellation rates between hotel types.
- Detect outliers using the IQR method.
- Generate visualizations and a findings report.
- Save the cleaned hotel booking dataset.

##  Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

##  Dataset

**Input Dataset:** `hotel_bookings.csv`

The dataset contains hotel reservation information, including:

- Hotel
- Is Canceled
- Lead Time
- Arrival Date
- Country
- Adults
- Children
- Babies
- Stays in Weekend Nights
- Stays in Week Nights
- ADR (Average Daily Rate)
- Agent
- Company
- Is Repeated Guest

##  Tasks Performed

### Task 1: Dataset Exploration
- Load the hotel booking dataset.
- Display the first and last five records.
- Check dataset dimensions and column names.
- Identify data types and dataset information.
- Generate descriptive statistics.
- Analyze cancellation and repeated guest status.
- Study lead time distribution using a histogram.

### Task 2: Data Cleaning
- Identify missing values and their percentages.
- Replace missing country, agent, and company values with `Unknown`.
- Replace missing children values with `0`.
- Identify and remove duplicate records.
- Check invalid cancellation and repeated guest values.
- Check negative lead time, stay-night, and ADR values.
- Replace negative ADR values with NaN.

### Task 3: Feature Engineering
Create two new features:

1. **Total Stay Duration**
   - Sum of weekend nights and weekday nights.

2. **Total Guests**
   - Sum of adults, children, and babies.

### Task 4: Reservation Analytics
- Calculate total reservations.
- Identify canceled and non-canceled reservations.
- Calculate overall cancellation percentage.
- Compare cancellation percentages between hotel types.
- Analyze booking patterns.
- Group reservations by lead time:
  - 0–30 Days
  - 31–90 Days
  - 91–180 Days
  - 181–365 Days
  - Above 365 Days
- Visualize cancellation patterns using bar charts.

### Task 5: Outlier Detection Using IQR
- Apply the Interquartile Range (IQR) method.
- Detect outliers in lead time.
- Detect outliers in ADR.
- Calculate Q1, Q3, IQR, lower bound, and upper bound.
- Generate an outlier detection summary.
- Visualize outliers using box plots.
- Save outlier results into a CSV file.

##  Visualizations Generated

A total of **5 visualization charts** are generated:

1. Lead Time Distribution – Histogram
2. Cancellation Percentage by Hotel Type – Bar Chart
3. Cancellation Percentage by Lead Time – Bar Chart
4. Lead Time Outlier Detection – Box Plot
5. ADR Outlier Detection – Box Plot

##  Project Structure

```text
WEEK-13/
│
├── hotel_bookings.csv
├── Week13_Hotel_Analysis.py
│
├── lead_time_distribution.png
├── cancellation_by_hotel.png
├── cancellation_by_lead_time.png
├── lead_time_outliers.png
├── adr_outliers.png
│
├── hotel_outlier_results.csv
├── hotel_bookings_cleaned.csv
└── Week13_Findings_Report.txt
```

##  How to Run the Project

### 1. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn
```

### 2. Place the Dataset

Keep `hotel_bookings.csv` in the same directory as the Python script.

### 3. Run the Python Program

```bash
python Week13_Hotel_Analysis.py
```

### 4. View Generated Outputs

After successful execution:

- Five visualization charts will be generated.
- `hotel_outlier_results.csv` will contain outlier detection results.
- `hotel_bookings_cleaned.csv` will contain the cleaned dataset with newly engineered features.
- `Week13_Findings_Report.txt` will contain the findings and recommendations.

##  Expected Outcome

- Understand hotel booking demand patterns.
- Identify missing and duplicate records.
- Analyze reservation cancellation behavior.
- Understand the relationship between lead time and cancellations.
- Calculate total stay duration and total guests.
- Identify unusual lead time and ADR values.
- Generate useful hotel reservation insights.

##  Conclusion

This project demonstrates how Python-based data analysis and visualization techniques can be used to understand hotel booking demand, improve data quality, analyze reservation cancellations, and identify outliers.

The analysis helps understand customer booking patterns and provides useful insights for improving hotel booking policies and room allocation.

**WEEK 13 ASSIGNMENT COMPLETED SUCCESSFULLY!** 🚀
