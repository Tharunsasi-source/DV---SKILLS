#  WEEK 14: Hotel Booking Visualization, Revenue Management & Hospitality Insights

##  Project Overview

This project focuses on analyzing hotel booking demand using Python data analysis and visualization techniques. It explores reservation cancellations, monthly arrival trends, Average Daily Rate (ADR), lead time distribution, and revenue management opportunities.

The project generates meaningful hospitality insights and an executive revenue management report to support hotel pricing strategies, reservation planning, and operational decisions.

##  Objectives

- Analyze hotel booking and cancellation patterns.
- Compare cancellation percentages across market segments.
- Study cancellation rates between City Hotels and Resort Hotels.
- Identify monthly hotel arrival trends.
- Analyze Average Daily Rate (ADR) fluctuations.
- Compare lead time between canceled and non-canceled reservations.
- Identify peak and low-demand months.
- Generate revenue management recommendations.
- Create an executive revenue management report.

##  Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- OS Module

##  Dataset

**Input Dataset:** `hotel_bookings_cleaned.csv`

**Alternative Input Dataset:** `hotel_bookings.csv`

The project uses hotel reservation information, including:

- Hotel Type
- Cancellation Status
- Lead Time
- Arrival Date and Month
- Market Segment
- Average Daily Rate (ADR)
- Reservation Details
- Guest Information

##  Tasks Performed

### Task 1: Comparative Cancellation Analysis
- Calculate cancellation percentages by market segment and hotel type.
- Identify the market segment with the highest cancellation percentage.
- Compare cancellation rates between City Hotel and Resort Hotel.
- Generate comparative bar charts.
- Export cancellation analysis into CSV files.

**Visualizations:**
- Cancellation Percentage by Market Segment.
- Cancellation Percentage by Hotel Type.

### Task 2: Monthly Arrival Trends
- Analyze non-canceled reservations to represent actual arrivals.
- Calculate monthly arrivals by year and hotel type.
- Visualize monthly arrival trends using line charts.
- Identify peak and low arrival months.
- Generate monthly arrival summary.

**Visualization:**
- Monthly Hotel Arrival Trends – Line Chart.

### Task 3: Average Daily Rate (ADR) Analysis
- Analyze ADR using non-canceled reservations.
- Calculate monthly average ADR by hotel type.
- Identify the highest and lowest ADR months.
- Compare seasonal pricing patterns.
- Generate monthly ADR summary.

**Visualization:**
- Monthly Average Daily Rate Trends – Line Chart.

### Task 4: Lead Time Distribution
- Compare lead time between canceled and non-canceled reservations.
- Calculate descriptive statistics.
- Identify median lead time.
- Visualize reservation lead time distribution.

**Visualization:**
- Canceled vs Not Canceled – Box Plot.

### Task 5: Revenue Management Insights
Analyze important hospitality business factors:

- Cancellation Risk Reduction.
- Pricing Optimization.
- Reservation Management.
- Overbooking Protection.
- Customer Booking Behavior.

Generate data-based findings and recommendations for improving hotel revenue management and operational planning.

##  Visualizations Generated

A total of **6 visualization charts** are generated:

1. Market Segment Cancellation – Bar Chart.
2. Hotel Type Cancellation – Bar Chart.
3. Monthly Hotel Arrival Trends – Line Chart.
4. Monthly ADR Trends – Line Chart.
5. Lead Time Distribution – Box Plot.

##  Project Structure

```text
WEEK-14/
│
├── hotel_bookings_cleaned.csv
│   OR
├── hotel_bookings.csv
│
├── Week14_Hotel_Analysis.py
│
├── Week14_Charts/
│   ├── task1_market_segment_cancellation.png
│   ├── task1_hotel_cancellation.png
│   ├── task2_monthly_arrival_trends.png
│   ├── task3_monthly_adr_trends.png
│   ├── task4_lead_time_boxplot.png
│   │
│   ├── market_segment_cancellation.csv
│   ├── hotel_cancellation_summary.csv
│   ├── monthly_arrival_summary.csv
│   ├── monthly_adr_summary.csv
│   └── lead_time_summary.csv
│
└── Week14_Executive_Revenue_Management_Report.txt
```

##  How to Run the Project

### 1. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn
```

### 2. Place the Dataset

Place either `hotel_bookings_cleaned.csv` or `hotel_bookings.csv` in the same directory as the Python script.

### 3. Run the Python Program

```bash
python Week14_Hotel_Analysis.py
```

### 4. View Generated Outputs

After successful execution:

- Visualization charts will be saved inside `Week14_Charts/`.
- CSV analysis summaries will be generated.
- `Week14_Executive_Revenue_Management_Report.txt` will contain the executive analysis and recommendations.

##  Expected Outcome

- Understand hotel booking and cancellation behavior.
- Identify high-cancellation market segments.
- Analyze seasonal hotel arrival patterns.
- Understand monthly ADR fluctuations.
- Compare advance booking behavior.
- Identify revenue management opportunities.
- Generate useful hospitality business recommendations.

##  Conclusion

This project demonstrates how Python-based data analysis and visualization techniques can help the hospitality industry understand booking demand, cancellation behavior, seasonal arrivals, and pricing patterns.

The generated insights support better revenue management, pricing optimization, reservation planning, and hotel operational decisions.

**WEEK 14 ASSIGNMENT COMPLETED SUCCESSFULLY!** 
