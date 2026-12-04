#  WEEK 12: Automobile Data Visualization, Performance & Pricing Trade-Offs

## Project Overview
This project focuses on analyzing automobile data using Python. It explores the relationship between vehicle performance, fuel efficiency, technical specifications, and pricing through different data visualization techniques.

The project also generates a competitive market positioning report to identify automobile industry trends and business opportunities.

##  Objectives
- Analyze automobile performance and pricing.
- Visualize horsepower vs price.
- Study engine size and fuel efficiency.
- Compare prices across different body styles.
- Analyze fuel type and engine type pricing.
- Identify correlations between technical specifications.
- Compare automobile manufacturers based on market positioning.
- Generate a competitive market positioning report.

##  Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

##  Dataset
**Input Dataset:** `automobile_cleaned.csv`

The dataset contains automobile information such as:
- Manufacturer
- Horsepower
- Price
- Engine Size
- Curb Weight
- City MPG
- Highway MPG
- Combined MPG
- Fuel Type
- Body Style
- Engine Type
- Technical Specifications

## 📊 Tasks Performed

### Task 1: Load the Preprocessed Dataset
- Load the cleaned automobile dataset.
- Display the first five records.
- Check dataset dimensions, column names, and data types.
- Convert required columns into numeric format.
- Remove records with missing analysis values.

### Task 2: Horsepower vs Price Analysis
- Visualize the relationship between horsepower and automobile price.
- Use a scatter plot.
- Differentiate fuel types using colors.

### Task 3: Engine Size vs City MPG Analysis
- Analyze the relationship between engine size and city fuel efficiency.
- Use a scatter plot categorized by fuel type.

### Task 4: Price Distribution Across Body Styles
- Compare automobile prices across different body styles.
- Use a box plot.
- Calculate average prices for each body style.

### Task 5: Fuel Type and Engine Type Pricing Analysis
- Compare average automobile prices by fuel type and engine type.
- Use a grouped bar chart.
- Generate a pricing summary using a pivot table.

### Task 6: Technical Specification Correlation Heatmap
- Calculate Pearson correlation between numerical features.
- Analyze relationships between technical specifications and price.
- Visualize correlations using a heatmap.

### Task 7: Brand-Level Market Positioning Analysis
- Calculate average price, horsepower, and combined MPG for each manufacturer.
- Rank manufacturers based on average price.
- Identify the most expensive and most affordable average-price brands.

### Task 8: Performance vs Fuel Efficiency Analysis
- Analyze horsepower against combined MPG.
- Use a bubble scatter plot.
- Represent vehicle weight using bubble size.
- Differentiate fuel types using colors.

### Task 9: Competitive Market Positioning Report
Analyze:
- Pricing Analysis
- Engine Performance
- Fuel Efficiency
- Technical Specifications
- Brand Positioning
- Performance Trade-Offs
- Market Opportunities

Generate a text report containing the analysis results and business recommendations.

##  Visualizations Generated

A total of **7 visualization charts** are generated:

1. Horsepower vs Automobile Price – Scatter Plot
2. Engine Size vs City MPG – Scatter Plot
3. Price Distribution Across Body Styles – Box Plot
4. Average Price by Fuel Type and Engine Type – Grouped Bar Chart
5. Technical Specification Correlation – Heatmap
6. Average Automobile Price by Manufacturer – Bar Chart
7. Performance vs Fuel Efficiency – Bubble Scatter Plot

##  Project Structure

```text
WEEK-12/
│
├── automobile_cleaned.csv
├── Week12_Automobile_Analysis.py
│
├── Week12_Charts/
│   ├── task2_horsepower_vs_price.png
│   ├── task3_engine_size_vs_city_mpg.png
│   ├── task4_price_by_body_style.png
│   ├── task5_fuel_engine_pricing.png
│   ├── task6_correlation_heatmap.png
│   ├── task7_brand_positioning.png
│   └── task8_performance_fuel_efficiency.png
│
└── Week12_Market_Positioning_Report.txt
```

##  How to Run the Project

### 1. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn
```

### 2. Place the Dataset

Keep `automobile_cleaned.csv` in the same directory as the Python script.

### 3. Run the Python Program

```bash
python Week12_Automobile_Analysis.py
```

### 4. View Generated Outputs

After successful execution:
- Seven charts will be saved inside the `Week12_Charts` folder.
- The market positioning report will be saved as `Week12_Market_Positioning_Report.txt`.

##  Expected Outcome

- Understand automobile performance and pricing relationships.
- Identify fuel efficiency patterns.
- Compare manufacturers and automobile categories.
- Understand technical specification correlations.
- Identify performance and pricing trade-offs.
- Generate data-driven market positioning recommendations.

##  Conclusion

This project demonstrates how Python-based data visualization and statistical analysis can be used to understand automobile performance, fuel efficiency, pricing strategies, and competitive market positioning.

**WEEK 12 PROJECT COMPLETED SUCCESSFULLY!** 
