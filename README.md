# 🛒 Zepto SQL Data Analysis using PostgreSQL

## Project Overview

This project demonstrates end-to-end data analysis on a Zepto grocery products dataset using **PostgreSQL**. It covers database creation, data exploration, data cleaning, and business analysis through SQL queries. The project answers real-world business questions related to pricing, discounts, inventory, and product categories.

## Objectives
- Create and manage a PostgreSQL database
- Explore and understand the dataset
- Clean inconsistent and invalid data
- Perform business analysis using SQL
- Generate meaningful insights from product and inventory data
## Tools Used
- PostgreSQL
- SQL
## Technologies & Skills
- PostgreSQL
- SQL
- Data Exploration
- Data Cleaning
- Data Analysis
- Aggregate Functions
- CASE Statements
- GROUP BY
- ORDER BY
- Filtering
- Database Design
## Database Schema
The project creates a table named **zepto** with the following fields:
- SKU ID
- Category
- Product Name
- MRP
- Discount Percentage
- Available Quantity
- Discounted Selling Price
- Weight (grams)
- Out of Stock Status
- Quantity
## Data Exploration
The project includes:
- Row count
- Sample data inspection
- NULL value detection
- Distinct product categories
- In-stock vs out-of-stock analysis
- Duplicate product identification
## Data Cleaning
The following cleaning operations are performed:
- Removed products with zero MRP
- Converted prices from paise to rupees
- Verified cleaned pricing data
## Business Questions Solved
- Top 10 products with the highest discount
- High MRP products that are out of stock
- Estimated revenue by category
- Products with MRP greater than ₹500 and low discounts
- Top 5 categories with the highest average discount
- Best value products based on price per gram
- Product weight classification (Low, Medium, Bulk)
- Total inventory weight by category
## Project Workflow
1. Create the Zepto database table.
2. Import the dataset into PostgreSQL.
3. Perform data exploration.
4. Clean invalid records.
5. Execute SQL queries to answer business questions.
6. Generate business insights from the results.
## Folder Structure
```text
Zepto-SQL-Data-Analysis/
│
├── Dataset/
│   └── zepto_data.csv
│
├── SQL/
│   └── Zepto_SQL_data_analysis.sql
│
├── README.md
└── LICENSE
```
## Key Learning Outcomes
- Writing complex SQL queries
- Data cleaning using SQL
- Business problem solving with SQL
- Inventory analysis
- Pricing and discount analysis
- Revenue estimation
- Database management using PostgreSQL
## Author
**Sathish S**

