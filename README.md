# Customer Shopping Behavior Analysis

An end-to-end data analytics project covering data preparation, SQL analysis, and Power BI visualization using a retail customer dataset.

---

## Project Overview

This project analyzes customer shopping behavior across 3,900 records and 18 features to extract business insights on revenue, customer segments, product performance, and purchasing patterns.

**Tools used:** Python · SQL (PostgreSQL / MySQL / MS SQL Server) · Power BI

---

## Project Structure

```
├── Customer_Shopping_Behavior_Analysis.ipynb   # Data cleaning & preparation (Python)
├── customer_behavior_sql_queries.sql           # Business queries (SQL)
├── customer_behavior_dashboard.pbix            # Interactive dashboard (Power BI)
├── customer_shopping_behavior.csv              # Raw dataset
├── Customer Shopping Behavior Analysis.pdf     # Project report
├── Customer-Shopping-Behavior-Analysis.pptx   # Presentation deck
└── Business Problem Document.pdf              # Business requirements
```

---

## Dataset

| Feature | Details |
|---|---|
| Records | 3,900 customers |
| Columns | 18 (demographics, purchase info, behavior) |
| Target fields | Purchase Amount, Review Rating, Subscription Status, Frequency |

Key columns: `customer_id`, `age`, `gender`, `item_purchased`, `category`, `purchase_amount`, `location`, `season`, `review_rating`, `subscription_status`, `shipping_type`, `discount_applied`, `previous_purchases`, `payment_method`, `frequency_of_purchases`

---

## Workflow

### 1. Data Preparation (Python)
- Loaded and explored dataset with pandas
- Imputed 37 missing `review_rating` values using per-category median
- Standardized column names to snake_case
- Dropped redundant `promo_code_used` column (identical to `discount_applied`)
- Engineered new features:
  - `age_group` — quartile-based segments: Young Adult, Adult, Middle-aged, Senior
  - `purchase_frequency_days` — numeric mapping of purchase frequency

### 2. Data Loading (SQL)
Loaded cleaned DataFrame into a SQL database using SQLAlchemy:
- **PostgreSQL** — `postgresql+psycopg2`
- **MySQL** — `mysql+pymysql`
- **MS SQL Server** — `mssql+pyodbc`

### 3. SQL Analysis
10 business questions answered:

| # | Question |
|---|---|
| Q1 | Total revenue by gender |
| Q2 | Discount users who still spent above average |
| Q3 | Top 5 products by average review rating |
| Q4 | Average purchase amount: Standard vs Express shipping |
| Q5 | Subscriber vs non-subscriber spend comparison |
| Q6 | Top 5 products with highest discount rate |
| Q7 | Customer segmentation: New / Returning / Loyal |
| Q8 | Top 3 products per category |
| Q9 | Repeat buyers (>5 purchases) and subscription likelihood |
| Q10 | Revenue contribution by age group |

### 4. Visualization (Power BI)
Interactive dashboard built in `customer_behavior_dashboard.pbix` connected to the SQL database.

---

## How to Run

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd customer-trends-data-analysis-SQL-Python-PowerBI
   ```

2. **Run the Jupyter notebook**
   Open `Customer_Shopping_Behavior_Analysis.ipynb` and run all cells to clean the data and load it into your SQL database.

3. **Configure your database connection**
   Update the credentials in the notebook (username, password, host, database name) to match your local setup.

4. **Run SQL queries**
   Open `customer_behavior_sql_queries.sql` in your SQL client and execute the queries against the `customer` table.

5. **Open the Power BI dashboard**
   Open `customer_behavior_dashboard.pbix` and connect it to your SQL database to explore the interactive visualizations.

---

## Requirements

```
pandas
sqlalchemy
psycopg2-binary     # PostgreSQL
pymysql             # MySQL
pyodbc              # MS SQL Server
```
