# ☕ Cafe Sales Data Cleaning & Analysis (Excel)

1. Project Overview

This project focuses on cleaning, analyzing, and visualizing a cafe sales dataset using Microsoft Excel.

The main objective is to transform messy transaction data into meaningful business insights by performing data cleaning, data validation, KPI analysis, and dashboard creation.

Business Question:
How can cafe sales data be analyzed to understand product performance, customer payment preferences, sales trends, and data quality?

---

2. Business Problems

The project aims to answer the following questions:

- Which products generate the most sales?
- Which payment methods are most commonly used?
- How do in-store and takeaway sales compare?
- How do sales change over different months?
- How many records contain missing or invalid information?
- How much of the original data can be recovered?

---

3. Dataset Information

Detail| Description
Dataset Name| dirty_cafe_sales.csv
Total Records| 10,000
Total Columns| 14
Data Period| January 2023 – December 2023
File Format| CSV
Data Source| Kaggle
Tool Used| Microsoft Excel

Dataset Link: [Add the original Kaggle dataset URL here]

The dataset contains transaction information such as:

- Transaction ID
- Item
- Quantity
- Price Per Unit
- Total Spent
- Payment Method
- Location
- Transaction Date

It also contains helper columns used for data validation and recovery.

---

4. Tools and Techniques

Tool: Microsoft Excel

Excel Features Used

- Excel Tables
- Sorting and Filtering
- Conditional Formatting
- Data Cleaning and Validation
- Formula-based Summary Tables
- KPI Calculations
- Charts and Dashboard Design

Excel Functions Used

Function| Purpose
SUM| Calculate total sales
COUNTA| Count transaction records
AVERAGE| Calculate average values
IF| Apply conditional logic
IFERROR| Handle formula errors
COUNTIF| Count records based on conditions
SUMIF| Calculate conditional sales
COUNTBLANK| Identify missing values
TRIM| Remove unnecessary spaces
VALUE| Convert text into numbers

---

5. Project Approach

The project was completed in five major steps.

Step 1: Data Understanding

- Imported the original CSV dataset into Excel.
- Examined columns, data types, missing values, and inconsistencies.
- Identified ERROR, UNKNOWN, and blank entries.

Step 2: Data Cleaning

- Standardized missing and unknown categorical values.
- Corrected numerical data types.
- Recovered invalid numerical values using available helper columns.
- Converted transaction dates into proper date values.
- Created additional columns such as Month and Sales Status.
- Preserved the original raw dataset.

Step 3: KPI Development

Created important business metrics:

- Total Sales
- Transaction Count
- Average Transaction Value
- Units Sold
- Average Sales per Unit
- Unknown Item Records
- Unknown Payment Records
- Unknown Location Records
- Recovered Sales Records
- Records That Cannot Be Validated

Step 4: Sales Analysis

Created grouped summary tables to analyze:

- Sales by Item
- Sales by Payment Method
- Sales by Location
- Monthly Sales
- Data Quality Status

Step 5: Dashboard Development

Designed an Excel dashboard containing:

- KPI cards
- Sales by Item bar chart
- Payment Method doughnut chart
- Monthly Sales trend chart
- Key data quality information

---

6. Workbook Structure

The Excel workbook contains six worksheets:

Sheet| Description
README| Project overview and documentation
Data| Original raw dataset
Data_Clean| Cleaned and validated dataset
KPIs| Key Performance Indicators
Pivots| Formula-based grouped summary tables
Dashboard| Visual representation of sales performance

---

7. Key Findings

The cleaning process identified the following data quality results:

Data Quality Status| Records
Original Valid| 8,544
Recovered| 1,417
Cannot Validate| 39
Total| 10,000

Key observations:

- Most records were classified as originally valid.
- Some records required numerical recovery using helper columns.
- A small number of records could not be validated because sufficient numerical information was unavailable.
- Missing and unknown categorical values were retained and standardized rather than silently deleted.

Sales performance findings can be added after verifying the final calculated Pivot tables and dashboard.

---

8. Recommendations

Based on the analysis, a cafe business can:

1. Focus on products generating higher sales.
2. Understand customer payment preferences.
3. Compare in-store and takeaway performance.
4. Monitor monthly sales trends.
5. Improve transaction data collection to reduce missing and invalid values.
6. Maintain consistent data entry practices.

Note: The dataset does not contain sufficient cost, profit, or discount information to calculate profit margins or discount profitability.

---

9. Problems Faced and Solutions

Problem| Solution
Missing values| Standardized missing categorical values as Unknown.
ERROR and UNKNOWN entries| Applied data validation and cleaning logic.
Numerical values stored as text| Converted valid values into numerical data types.
Invalid sales values| Recovered values using available helper columns where possible.
Inconsistent transaction dates| Converted dates into a consistent Excel date format.
Broken formula references (#REF!)| Rebuilt formula-based summary tables using direct worksheet references.
Dashboard readability| Improved chart titles, formatting, and KPI presentation.

---

10. Conclusion

This project provided practical experience in the complete data analysis workflow using Microsoft Excel.

It demonstrates how raw and inconsistent data can be transformed into structured information through data cleaning, validation, KPI development, grouped analysis, and visualization.

The project strengthened my understanding of Excel functions, data quality management, business metrics, and dashboard development.

Skills Demonstrated:
Microsoft Excel | Data Cleaning | Data Validation | KPI Analysis | Data Visualization | Business Analysis

---

Project Type: Data Analytics
Created By: Satyajit Sahoo
