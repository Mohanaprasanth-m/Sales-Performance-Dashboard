DAX Measures – Sales Performance Dashboard

1. Project Overview:
This document contains the DAX measures used to calculate key performance indicators (KPIs) and analyze sales performance in the Sales Performance Dashboard.

2. DAX Measures:

01.Total Sales

Total Sales = SUM(FactSales[Sales])

Purpose: Calculates the total revenue generated from all sales transactions.

02.Total Profit

Total Profit = SUM(FactSales[Profit])

Purpose: Calculates the total profit earned from sales.

03.Total Orders

Total Orders = DISTINCTCOUNT(FactSales[Order ID])

Purpose: Counts the number of unique customer orders.

04.Total Quantity

Total Quantity = SUM(FactSales[Quantity])

Purpose: Calculates the total quantity of products sold.

05.Total Customers

Total Customers = DISTINCTCOUNT(FactSales[Customer ID])

Purpose: Counts the number of unique customers.

06.Profit Margin

Profit Margin = DIVIDE([Total Profit],[Total Sales],0)

Purpose: Calculates the percentage of sales revenue retained as profit.

Formula:
Profit Margin = (Total Profit / Total Sales) × 100

3. DAX Functions Used:

Function                Purpose

SUM()              Adds numeric values
DISTINCTCOUNT()    Counts unique values |
DIVIDE()           Performs safe division |
CALCULATE()        Modifies filter context |
AVERAGE()          Calculates average values |

4. Dashboard KPIs:

The following measures are displayed as KPI cards:
- Total Sales
- Total Profit
- Total Orders
- Total Quantity
- Total Customers
- Profit Margin

5. Conclusion:

DAX measures were used to calculate business metrics and provide meaningful insights into sales performance, profitability, order volume and customer activity.