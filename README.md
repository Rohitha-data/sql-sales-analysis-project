SQL Sales Analysis Project (PostgreSQL)
📌 Project Overview

This project performs a complete SQL-based analysis of retail sales data using PostgreSQL.
The goal is to explore customer purchase behavior, calculate revenue metrics, and identify useful business insights such as:

Total revenue generated

Monthly revenue trends

Top customers

Purchase frequency

Best-selling products

This project is beginner-friendly and demonstrates core SQL concepts commonly used in data analyst roles.

🧰 Tech Stack / Tools Used

Database: PostgreSQL

Files: CSV datasets (customers.csv, sales.csv)

SQL Concepts Used:

CREATE TABLE

PRIMARY KEY / FOREIGN KEY

JOINs

GROUP BY & Aggregations

Date functions (EXTRACT, DATE)

ORDER BY & LIMIT

📂 Project Structure
/ (root)
├── README.md
├── sales_project.sql          # SQL script with table creation + analysis queries
├── customers.csv              # Customer dataset
└── sales.csv                  # Sales transactions dataset

🚀 How to Run This Project
1️⃣ Install PostgreSQL

Download from: https://www.postgresql.org/download/

2️⃣ Create a New Database
CREATE DATABASE sales_analysis;

3️⃣ Import Tables

Open psql and run the SQL script:

\i '/path/to/sales_project.sql';

4️⃣ Load CSV Data
COPY customers FROM '/path/to/customers.csv' DELIMITER ',' CSV HEADER;
COPY sales FROM '/path/to/sales.csv' DELIMITER ',' CSV HEADER;

🔍 Key Analysis Queries (Included in SQL File)
📌 1. Total Revenue
SELECT SUM(total_amount) AS total_revenue
FROM sales;

📌 2. Monthly Revenue Trend
SELECT 
    DATE_TRUNC('month', sale_date) AS month,
    SUM(total_amount) AS revenue
FROM sales
GROUP BY month
ORDER BY month;

📌 3. Top 5 Customers by Spending
SELECT 
    c.customer_name,
    SUM(s.total_amount) AS total_spent
FROM customers c
JOIN sales s ON c.customer_id = s.customer_id
GROUP BY c.customer_name
ORDER BY total_spent DESC
LIMIT 5;

📌 4. Total Orders per Customer
SELECT 
    customer_id,
    COUNT(*) AS order_count
FROM sales
GROUP BY customer_id;

📈 Final Insights

Based on the analysis:

Identified monthly changes in revenue

Found highest-spending customers

Measured customer order frequency

Observed product demand patterns

Created a clean SQL workflow usable for real business scenarios

🗺 ER Diagram (Simple Representation)
customers
---------
customer_id (PK)
customer_name
email
location

sales
---------
sale_id (PK)
customer_id (FK)
product_name
quantity
total_amount
sale_date


Relationship:
One customer → Many sales (1:N)
