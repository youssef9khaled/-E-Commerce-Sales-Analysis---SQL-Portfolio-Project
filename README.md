# 🛒 E-Commerce Sales Analysis - SQL Portfolio Project

## 🎯 Project Overview
Comprehensive analysis of an E-commerce sales database using SQLite to uncover key business insights about customer behavior, product performance, supplier efficiency, and revenue trends.

The goal was to simulate real-world analytics tasks and demonstrate the ability to clean, query, and interpret data using SQL.

**Tools Used:** SQLite, DB Browser for SQLite, Data Analysis, Business Intelligence


## 🗂️ Dataset Schema
The dataset was designed to mimic a realistic e-commerce business and includes the following tables:

- **Customers** – Customer information
- **Orders** – Order details, dates, and status
- **OrderItems** – Each product within an order
- **Products** – Product names, prices, and categories
- **Categories** – Category information
- **Suppliers** – Product suppliers

  ![Schema](dataschema.png)

## 🚀 Quick Start
1. **Download** `ecommerce_database.sql` and import into SQLite
2. **Run** `sales_analysis_queries.sql` to execute all analyses
3. **View** exported CSV files for results
4. **Explore** individual queries below for specific insights

---

## 💡 Business Questions & SQL Solutions

### 1️⃣ Who is the most loyal customer?
```sql
SELECT c.CustomerName, COUNT(o.OrderID) AS TotalOrders
FROM Customers AS c
JOIN Orders AS o ON c.CustomerID = o.CustomerID
GROUP BY c.CustomerName
ORDER BY TotalOrders DESC
LIMIT 1;
```
### 2️⃣ Which category sells the most?
```sql
SELECT cat.CategoryName AS Category, SUM(orit.Quantity * orit.UnitPrice) AS Revenue
FROM OrderItems AS orit
JOIN Products AS prod ON orit.ProductID = prod.ProductID
JOIN Categories AS cat ON prod.CategoryID = cat.CategoryID
GROUP BY cat.CategoryName
ORDER BY Revenue DESC;
```
### 3️⃣ Which product generates the most revenue?
```sql
SELECT prod.ProductName, SUM(orit.Quantity * orit.UnitPrice) AS Revenue
FROM OrderItems AS orit
JOIN Products AS prod ON orit.ProductID = prod.ProductID
GROUP BY prod.ProductName
ORDER BY Revenue DESC;
```
### 4️⃣ Which month had the best sales performance?
```sql
SELECT 
  strftime('%m', OrderDate) AS Month,
  SUM(TotalAmount) AS Sales,
  CASE 
    WHEN strftime('%m', OrderDate) = '07' THEN 'July'
    WHEN strftime('%m', OrderDate) = '08' THEN 'August'
    WHEN strftime('%m', OrderDate) = '09' THEN 'September'
  END AS MonthName
FROM Orders
GROUP BY Month
ORDER BY Sales DESC;
```
### 5️⃣ How long does shipment usually take?
```sql
WITH shipment_time AS (
  SELECT 
    OrderID,
    CAST(julianday(ShippingDate) - julianday(OrderDate) AS INTEGER) AS ShippingDays
  FROM Orders
  WHERE OrderStatus IN ('Shipped', 'Delivered')
)
SELECT 
  MAX(ShippingDays) AS Max_Shipping_Days,
  MIN(ShippingDays) AS Min_Shipping_Days,
  ROUND(AVG(ShippingDays), 0) AS Avg_Shipping_Days
FROM shipment_time;
```
### 6️⃣ Which country generates the most revenue?
```sql
SELECT c.Country, SUM(o.TotalAmount) AS Revenue
FROM Customers AS c
JOIN Orders AS o ON c.CustomerID = o.CustomerID
GROUP BY c.Country
ORDER BY Revenue DESC;
```
### 7️⃣ What is the most preferred payment method?
```sql
SELECT PaymentMethod, COUNT(OrderID) AS Total_Orders
FROM Orders
GROUP BY PaymentMethod
ORDER BY Total_Orders DESC;
```
### 8️⃣ Who is the most important supplier?
```sql
SELECT sup.SupplierName AS Supplier, SUM(orit.Quantity) AS Units_Sold_Supplied
FROM OrderItems AS orit
JOIN Products AS prod ON orit.ProductID = prod.ProductID
JOIN Suppliers AS sup ON prod.SupplierID = sup.SupplierID
GROUP BY sup.SupplierName
ORDER BY Units_Sold_Supplied DESC;
```
### 9️⃣ Who is the most satisfied customer?
```sql
SELECT c.CustomerName, AVG(r.Rating) AS AvgRating
FROM ProductReviews AS r
JOIN Customers AS c ON r.CustomerID = c.CustomerID
GROUP BY c.CustomerName
ORDER BY AvgRating DESC;
```
### 🔟 Order Value Analysis (Subquery Example)
```sql
SELECT 
  MAX(order_value) AS Max_Order_Value,
  MIN(order_value) AS Min_Order_Value,
  ROUND(AVG(order_value), 2) AS Avg_Order_Value
FROM (
  SELECT OrderID, TotalAmount AS order_value
  FROM Orders
);
```
### 📈 Key Insights Discovered
### 🏆 Customer Insights
**Most Loyal Customer**: Identified customer with highest repeat orders for retention strategies

**Customer Satisfaction**: Rated customers based on product reviews and feedback

### 🛍️ Product Performance
**Top Category**: Category contributing most to total revenue

**Best-Selling Products**: Products generating highest revenue

**Supplier Impact**: Most important supplier by units sold

### 📊 Sales & Operations
**Seasonal Trends**: Month with highest sales performance

**Shipping Efficiency **: Average, minimum, and maximum shipping times

**Payment Preferences**: Most popular payment methods among customers

### 🌍 Geographical Analysis
**Top Countries**: Regions generating the most revenue

**Market Focus**: Insights for geographical expansion strategies

### 🛠️ Technical Skills Demonstrated
SQL Concepts Applied:
-Complex Joins across multiple tables

-Aggregate Functions (SUM, COUNT, AVG, MAX, MIN)

-Common Table Expressions (CTEs) for complex calculations

-Subqueries for advanced analysis

-CASE Statements for conditional logic

-Date Functions for time-based analysis

-GROUP BY and ORDER BY for data organization

Data Operations:
**Data Export** to CSV for further analysis

**Query Optimization** for efficient execution

**Results Interpretation** for business insights
### 📂 Data Export Methods

```sql
.headers on
.mode csv
.output top_sales.csv
SELECT * FROM Orders;
.output stdout
```
🚀 Project Outcomes
This project strengthened my ability to:

-**Write complex SQL queries**for real business scenarios

-**Analyze e-commerce data** and extract meaningful insights

-**Prepare datasets for data visualization** tools like Tableau or Power BI

-**Translate business questions** into technical SQL solutions

-**Present data-driven recommendations** for business strategy

📞 Contact
For questions or collaboration opportunities, feel free to connect with me on [LinkedIn](https://www.linkedin.com/in/youssef-gebreal-297a43338/)
