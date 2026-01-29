# Retail Sales Analysis Project

## 📋 Project Overview

This project contains a comprehensive SQL analysis of retail sales data. It involves creating a database, performing data cleaning, and answering 10 key business questions to derive meaningful insights from retail transactions.

## 🎯 Objectives

- Create a structured retail sales database
- Perform data cleaning and validation
- Analyze customer behavior and sales patterns
- Generate business insights through SQL queries
- Identify top-performing categories, customers, and time periods

## 📊 Database Schema

### Table: `retail_sales`

The project uses a single table with the following structure:

| Column | Data Type | Description |
|--------|-----------|-------------|
| `transaction_id` | INT (Primary Key) | Unique identifier for each transaction |
| `sale_date` | DATE | Date of the transaction |
| `sale_time` | TIME | Time of the transaction |
| `customer_id` | INT | Unique customer identifier |
| `gender` | VARCHAR(15) | Customer gender |
| `age` | INT | Customer age |
| `category` | VARCHAR(15) | Product category (Clothing, Beauty, etc.) |
| `quantity` | INT | Quantity of items sold |
| `price_per_unit` | FLOAT | Price per unit |
| `cogs` | FLOAT | Cost of goods sold |
| `total_sale` | FLOAT | Total sale amount |

## 🔧 Setup Instructions

1. **Create the Database:**
   ```sql
   CREATE DATABASE sql_project_p2;
   ```

2. **Create the Table:**
   Run the table creation script provided in the SQL file.

3. **Load Data:**
   Import your retail sales data into the `retail_sales` table.

4. **Data Cleaning:**
   Execute the data cleaning queries to remove NULL values and ensure data integrity.

## 📈 Analysis Queries

### Q1: Sales on Specific Date
Retrieve all transactions made on '2022-11-05'
- **Purpose:** View all sales activity for a specific date
- **Use Case:** Daily sales reporting and trend analysis

### Q2: Filtered Transactions
Find all clothing transactions with quantity ≥ 4 during November 2022
- **Purpose:** Identify high-volume category purchases within a time period
- **Use Case:** Inventory management and promotional analysis

### Q3: Sales by Category
Calculate total sales and order count for each product category
- **Purpose:** Compare revenue performance across categories
- **Use Case:** Category profitability analysis

### Q4: Average Customer Age
Find the average age of customers who purchased from the Beauty category
- **Purpose:** Understand target demographic for specific categories
- **Use Case:** Marketing segmentation and customer profiling

### Q5: High-Value Transactions
Identify all transactions with total sales greater than 1000
- **Purpose:** Focus on premium customer transactions
- **Use Case:** VIP customer analysis and premium product tracking

### Q6: Transaction Count by Gender and Category
Analyze transaction distribution across gender and product categories
- **Purpose:** Understand purchasing patterns by demographics
- **Use Case:** Gender-specific marketing strategies

### Q7: Best Selling Month
Identify the highest average sales month for each year
- **Purpose:** Identify seasonal trends and peak selling periods
- **Use Case:** Inventory planning and seasonal promotions

### Q8: Top 5 Customers
Rank customers by total sales to identify top performers
- **Purpose:** Identify high-value customers
- **Use Case:** Customer retention and loyalty programs

### Q9: Unique Customers by Category
Count unique customers purchasing from each category
- **Purpose:** Understand category reach and customer base diversity
- **Use Case:** Market penetration analysis

### Q10: Sales by Time Shift
Categorize orders into three shifts:
- **Morning:** Before 12:00 PM
- **Afternoon:** 12:00 PM - 5:00 PM
- **Evening:** After 5:00 PM
- **Purpose:** Analyze peak shopping hours
- **Use Case:** Staffing optimization and operational planning

## 🛠️ Technologies Used

- **Database Management System:** SQL
- **Key Techniques:**
  - Data Cleaning (WHERE clauses for NULL handling)
  - Aggregation Functions (SUM, COUNT, AVG, RANK)
  - Grouping and Partitioning (GROUP BY, PARTITION BY)
  - Common Table Expressions (CTE/WITH clause)
  - Conditional Logic (CASE statements)
  - Date/Time Functions (EXTRACT, TO_CHAR)
  - Window Functions for ranking and analysis

## 📁 Project Structure

```
Retails_sales project.sql
├── Database Creation
│   └── CREATE DATABASE sql_project_p2
├── Table Definition
│   └── CREATE TABLE retail_sales
├── Data Exploration
│   ├── COUNT total sales
│   ├── COUNT unique customers
│   └── Distinct categories
├── Data Cleaning
│   └── DELETE rows with NULL values
└── Business Analysis (Q1-Q10)
    ├── Q1: Sales on specific date
    ├── Q2: Filtered transactions by category and date
    ├── Q3: Sales aggregation by category
    ├── Q4: Demographic analysis (average age)
    ├── Q5: High-value transaction filtering
    ├── Q6: Cross-dimensional transaction analysis
    ├── Q7: Seasonal trend analysis
    ├── Q8: Customer value ranking
    ├── Q9: Customer reach by category
    └── Q10: Shift-based order analysis
```

## 📊 Data Cleaning Process

The project includes a comprehensive data cleaning phase that:
1. Identifies rows with NULL values in critical columns
2. Removes incomplete records using DELETE statements
3. Validates data integrity across all fields

**Columns validated for NULL values:**
- transaction_id
- sale_date
- sale_time
- gender
- category
- quantity
- cogs
- total_sale

## 🔍 Key Insights You Can Derive

After running all analysis queries, you'll be able to answer:

✅ Which product categories generate the most revenue?
✅ What is the peak shopping time?
✅ Who are the most valuable customers?
✅ What are seasonal buying patterns?
✅ How does customer behavior differ by gender?
✅ Which demographic groups prefer which categories?
✅ What is the average transaction value by category?
✅ How does quantity purchased vary by category?

## 📝 Sample Output Format

Each query returns specific metrics:
- **Aggregated Data:** Total sales, counts, averages
- **Ranked Data:** Top customers, best months
- **Dimensional Data:** Breakdown by category, gender, time period
- **Filtered Data:** Specific date ranges, value thresholds

## 🚀 How to Use This Project

### Step 1: Database Setup
```sql
CREATE DATABASE sql_project_p2;
USE sql_project_p2;
```

### Step 2: Create Table
Run the CREATE TABLE statement to establish the schema

### Step 3: Import Data
Load your retail sales data into the table

### Step 4: Clean Data
Execute the data cleaning queries to ensure data quality

### Step 5: Explore Data
Run exploration queries to understand your dataset

### Step 6: Analyze
Execute Q1-Q10 queries to derive business insights

### Step 7: Export & Report
Export results to CSV/Excel for presentations and reports

## 💡 Best Practices

- Always backup your database before running DELETE statements
- Review data cleaning results before committing deletions
- Test queries on a sample dataset first
- Use indexes on frequently filtered columns (sale_date, category, customer_id) for performance
- Consider creating views for frequently used queries

## 🎓 Learning Outcomes

By completing this project, you will master:

✨ SQL database creation and table design
✨ Data cleaning and validation techniques
✨ Aggregate and window functions
✨ GROUP BY and partitioning logic
✨ Date/time manipulation in SQL
✨ Real-world business analytics
✨ Report generation and insight extraction

## 📞 Support & Next Steps

### Possible Extensions:
- Add profit margin calculations
- Implement inventory tracking
- Create customer segmentation analysis
- Build predictive models for seasonal trends
- Add data visualization integration

### Performance Optimization:
- Create indexes on frequently queried columns
- Partition large tables by date range
- Archive historical data separately

---

**Project Type:** SQL Data Analysis
**Difficulty Level:** Intermediate
**Estimated Duration:** 2-4 hours

