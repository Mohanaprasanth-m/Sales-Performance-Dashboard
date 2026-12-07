# 📊 Sales Performance Dashboard – Power BI

## 1. Project Overview

The Sales Performance Dashboard is an interactive business intelligence project developed using Microsoft Power BI.

The project analyzes sales, profit, customer activity, product performance and regional performance to help understand overall business performance and identify meaningful business insights.

## 2. Project Objectives

- Analyze overall sales and profit performance.
- Monitor important business KPIs.
- Identify high-performing product categories.
- Analyze regional sales performance.
- Identify top-selling products.
- Understand monthly sales trends.
- Provide insights to support business decisions.

## 3. Tools and Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- CSV Dataset
- GitHub

## 4. Dataset Description

**Dataset:** Sample Superstore Dataset

The dataset contains sales transaction information, including:

- Order ID
- Order Date
- Ship Date
- Customer ID
- Customer Name
- Segment
- Region
- Category
- Sub-Category
- Product Name
- Sales
- Quantity
- Discount
- Profit

## 5. Data Cleaning and Transformation

Data preparation was performed using Power Query.

Activities included:

- Checking column names.
- Correcting data types.
- Checking missing values.
- Identifying duplicate records.
- Validating numeric and date columns.
- Preparing data for visualization.

## 6. Key Performance Indicators (KPIs)

The dashboard includes:

1. Total Sales
2. Total Profit
3. Total Orders
4. Total Quantity
5. Total Customers
6. Profit Margin

## 7. Dashboard Visualizations

The dashboard contains the following visualizations:

| Visualization | Purpose |
|---|---|
| Line Chart | Monthly Sales Trend |
| Donut Chart | Sales by Category |
| Clustered Column Chart | Profit by Category |
| Clustered Bar Chart | Sales by Region |
| Clustered Bar Chart | Top 10 Products by Sales |
| KPI Cards | Overall Business Performance |
| Slicers | Interactive Data Filtering |

## 8. DAX Measures

DAX was used to calculate business metrics such as:

- Total Sales
- Total Profit
- Total Orders
- Total Quantity
- Total Customers
- Profit Margin

Refer to `Documentation/DAX_Measures.md` for the formulas and explanations.

## 9. Key Business Insights

- Technology contributes the largest share of total sales.
- West and East are the leading sales regions.
- Technology generates the highest profit contribution.
- Furniture contributes comparatively lower profit.
- Top-performing products were identified using sales analysis.

Refer to `Documentation/Business_Insights.md` for detailed findings.

## 10. Project Structure

```text
Sales-Performance-Dashboard/
│
├── Sales_Performance_Dashboard.pbix
│
├── Dataset/
│   └── Sample_Superstore.csv
│
├── Screenshots/
│   └── Sales_Dashboard.png
│
├── Documentation/
│   ├── DAX_Measures.md
│   └── Business_Insights.md
│
└── README.md
```

## 11. How to Run the Project

1. Download or clone this repository.
2. Install Microsoft Power BI Desktop.
3. Open `Sales_Performance_Dashboard.pbix`.
4. If required, update the dataset source path.
5. Refresh the data.
6. Explore the dashboard using the available slicers and filters.

## 12. Project Outcome

Developed an interactive one-page Power BI dashboard to monitor sales performance, analyze profitability, evaluate product categories and compare regional performance.

The project demonstrates practical skills in data cleaning, DAX calculations, data visualization and business analysis.

## 13. Author

**Mohan Prasanth**

Data Analyst Portfolio Project
