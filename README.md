Amazon Sales Analytics Using Big Data Analytics

Project Overview

The project "Big Data-Driven Amazon Sales Analysis and Interactive Dashboard" analyzes an Amazon-style e-commerce dataset containing 100,000 transactions and 20 attributes.

Apache PySpark is used for data processing, cleaning, and analysis. The results are presented through visualizations and an interactive Streamlit dashboard.

Project Objectives

- Process large-scale sales data using Apache PySpark.
- Clean and validate transaction records.
- Calculate total revenue, average order value, and quantity sold.
- Identify top-performing products.
- Analyze category-wise and brand-wise sales.
- Study payment methods and country-wise sales.
- Analyze order status and monthly sales trends.
- Develop an interactive dashboard for exploring sales data.

Key Features

- Big Data processing using PySpark.
- Data cleaning and preprocessing.
- Product and category analysis.
- Brand-wise and geographical sales analysis.
- Payment method analysis.
- Monthly sales trend analysis.
- Six graphical visualizations.
- Interactive dashboard with filters.
- Transaction details and filtered-data download.

Technologies Used

Technology| Version / Purpose
Python| 3.10
Apache PySpark| 4.2.0
Apache Spark| 4.2.0
Streamlit| 1.64.0
Matplotlib| Data visualization
Pandas| Data handling
Plotly| Interactive visualizations
Java JDK| 17
Visual Studio Code| Development environment
Kaggle Dataset| Data source

Dataset

- Source: Kaggle
- Total records: 100,000 transactions
- Total attributes: 20

Data Preprocessing

The following preprocessing operations were performed:

- Schema verification.
- Date format conversion.
- Missing value detection.
- Duplicate order detection.
- Quantity validation.
- Price validation.
- Data type conversion.

After preprocessing, 100,000 valid records were available for analysis.

Data Analysis

The project performs the following analyses:

1. Total revenue analysis.
2. Average order value calculation.
3. Total quantity sold.
4. Top-selling product analysis.
5. Category-wise sales analysis.
6. Brand-wise sales analysis.
7. Payment method analysis.
8. Country-wise sales analysis.
9. Monthly sales analysis.
10. Order status analysis.

Key Results

- Total Sales: ₹91,825,647.92
- Average Order Value: ₹918.26
- Total Quantity Sold: 300,140
- Processed Records: 100,000

Data Visualizations

Six charts are generated using Matplotlib:

1. Category Sales
2. Top Products
3. Payment Methods
4. Country Sales
5. Order Status
6. Monthly Sales

Interactive Dashboard

The Streamlit dashboard provides:

- Key Performance Indicators (KPIs).
- Interactive data filters.
- Graphical sales analysis.
- Transaction details.
- Filtered data download.

Project Structure

Amazon-Sales-Analytics-using-Big-Data-Analytics/
│
├── Amazon-Sales-BigData/
│   └── Amazon-Sales-BigData/
│       ├── analysis.py
│       ├── dashboard.py
│       ├── visualization.py
│       ├── data/
│       │   └── Amazon.csv
│       └── output/
│
├── README.md
├── requirements.txt
└── pydeck.json

How to Run the Project

1. Clone the Repository

git clone https://github.com/syed-azkar/Amazon-Sales-Analytics-using-Big-Data-Analytics.git

2. Navigate to the Project Directory

cd Amazon-Sales-Analytics-using-Big-Data-Analytics

3. Install Required Dependencies

pip install -r requirements.txt

4. Navigate to the Dashboard Folder

cd Amazon-Sales-BigData/Amazon-Sales-BigData

5. Run the Streamlit Dashboard

streamlit run dashboard.py

Requirements: Python 3.10 and Java JDK 17 should be installed and configured.

Future Enhancements

- Real-time sales analytics.
- Predictive sales analysis.
- Advanced interactive visualizations.
- Cloud-based data processing.

Conclusion

This project demonstrates how Big Data technologies, especially Apache PySpark, can be used to analyze large-scale e-commerce transactions. The interactive Streamlit dashboard makes the results easier to understand and explore.

---

Academic Project | Computer Science and Engineering