# Swiggy Sales Analysis – End-to-End Data Warehouse Project

## Project Overview

This project builds a complete SQL-based data warehouse solution for Swiggy food delivery data.  
It includes data cleaning, duplicate removal, dimensional modeling (Star Schema), KPI generation, and business analysis queries.

The objective is to transform raw transactional data into a structured analytical model optimized for reporting and BI tools.

---

## Business Requirements

1. Perform data cleaning and validation:
   - Null checks
   - Blank value checks
   - Duplicate detection
   - Duplicate removal using ROW_NUMBER()

2. Design a Star Schema with:
   - Dimension tables
   - Central fact table

3. Develop KPIs:
   - Total Orders
   - Total Revenue
   - Average Dish Price
   - Average Rating

4. Perform business analysis:
   - Monthly trends
   - Location analysis
   - Restaurant performance
   - Spending distribution
   - Ratings distribution

---

## Data Cleaning

### Null Check

```sql
SELECT 
    SUM(CASE WHEN State IS NULL THEN 1 ELSE 0 END) AS Null_State,
    SUM(CASE WHEN City IS NULL THEN 1 ELSE 0 END) AS Null_City,
    SUM(CASE WHEN Order_Date IS NULL THEN 1 ELSE 0 END) AS Null_OrderDate,
    SUM(CASE WHEN Restaurant_Name IS NULL THEN 1 ELSE 0 END) AS Null_Restaurant,
    SUM(CASE WHEN Category IS NULL THEN 1 ELSE 0 END) AS Null_Category
FROM swiggy_data;
```

### Blank Value Check

```sql
SELECT *
FROM swiggy_data
WHERE LTRIM(RTRIM(Restaurant_Name)) = '';
```

### Duplicate Detection

```sql
SELECT *,
       ROW_NUMBER() OVER (
           PARTITION BY State, City, Order_Date, Restaurant_Name,
                        Location, Category, Dish_Name,
                        Price_INR, Rating, Rating_Count
           ORDER BY Order_Date
       ) AS rn
FROM swiggy_data;
```

### Duplicate Removal

```sql
WITH Dups AS (
    SELECT *,
           ROW_NUMBER() OVER (
               PARTITION BY State, City, Order_Date, Restaurant_Name,
                            Location, Category, Dish_Name,
                            Price_INR, Rating, Rating_Count
               ORDER BY Order_Date
           ) AS rn
    FROM swiggy_data
)
DELETE FROM Dups
WHERE rn > 1;
```

---

## Dimensional Modelling – Star Schema

### Dimension Tables

#### dim_date

- DateKey (PK)
- FullDate
- Year
- Month
- Quarter
- Week

#### dim_location

- LocationKey (PK)
- State
- City
- Location

#### dim_restaurant

- RestaurantKey (PK)
- Restaurant_Name

#### dim_category

- CategoryKey (PK)
- Category

#### dim_dish

- DishKey (PK)
- Dish_Name

---

## Fact Table

### fact_swiggy_orders

- DateKey (FK)
- LocationKey (FK)
- RestaurantKey (FK)
- CategoryKey (FK)
- DishKey (FK)
- Price_INR
- Rating
- Rating_Count

---

## KPI Queries

### Total Orders, Revenue, Average Price, Average Rating

```sql
SELECT 
    COUNT(*) AS TotalOrders,
    SUM(Price_INR) AS TotalRevenue,
    AVG(Price_INR) AS AveragePrice,
    AVG(Rating) AS AverageRating
FROM fact_swiggy_orders;
```

---

## Monthly Order Trends

```sql
SELECT 
    d.Year,
    d.Month,
    COUNT(*) AS TotalOrders
FROM fact_swiggy_orders f
JOIN dim_date d ON f.DateKey = d.DateKey
GROUP BY d.Year, d.Month
ORDER BY d.Year, d.Month;
```

---

## Top 10 Cities by Orders

```sql
SELECT TOP 10 
    l.City,
    COUNT(*) AS OrderCount
FROM fact_swiggy_orders f
JOIN dim_location l ON f.LocationKey = l.LocationKey
GROUP BY l.City
ORDER BY OrderCount DESC;
```

---

## Top 10 Restaurants

```sql
SELECT TOP 10 
    r.Restaurant_Name,
    COUNT(*) AS Orders
FROM fact_swiggy_orders f
JOIN dim_restaurant r ON f.RestaurantKey = r.RestaurantKey
GROUP BY r.Restaurant_Name
ORDER BY Orders DESC;
```

---

## Customer Spending Buckets

```sql
SELECT 
    CASE 
        WHEN Price_INR < 100 THEN 'Under 100'
        WHEN Price_INR BETWEEN 100 AND 199 THEN '100-199'
        WHEN Price_INR BETWEEN 200 AND 299 THEN '200-299'
        WHEN Price_INR BETWEEN 300 AND 499 THEN '300-499'
        ELSE '500+'
    END AS SpendBucket,
    COUNT(*) AS TotalOrders
FROM fact_swiggy_orders
GROUP BY 
    CASE 
        WHEN Price_INR < 100 THEN 'Under 100'
        WHEN Price_INR BETWEEN 100 AND 199 THEN '100-199'
        WHEN Price_INR BETWEEN 200 AND 299 THEN '200-299'
        WHEN Price_INR BETWEEN 300 AND 499 THEN '300-499'
        ELSE '500+'
    END;
```

---

## Ratings Distribution

```sql
SELECT 
    Rating,
    COUNT(*) AS RatingCount
FROM fact_swiggy_orders
GROUP BY Rating
ORDER BY Rating;
```

---

## Advanced SQL Concepts Used

- Common Table Expressions (CTE)
- Window Functions (ROW_NUMBER, RANK)
- Aggregate Functions
- Foreign Keys and Referential Integrity
- Date-based aggregations
- Conditional CASE logic
- Ranking and trend analysis

---

## Tech Stack

- SQL Server
- T-SQL
- Data Warehousing
- Star Schema Modelling
- Power BI (for dashboard visualization)

---

## Conclusion

This project demonstrates:

- End-to-end data cleaning
- Dimensional modelling implementation
- Business KPI development
- Analytical SQL query writing
- Data warehouse design for reporting systems
