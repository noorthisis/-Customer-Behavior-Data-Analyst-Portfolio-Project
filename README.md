# -Customer-Behavior-Data-Analyst-Portfolio-Project
# 🛍️ Customer Shopping Behavior Analysis
### A Data Analyst Portfolio Project | Python · SQL · Power BI

---

## 📌 Project Overview

This is an end-to-end data analytics project that analyzes customer shopping behavior using a real-world style retail dataset. The goal is to uncover meaningful business insights — such as which customer segments drive the most revenue, how discounts impact spending, and what products perform best — using the full data analyst toolkit: **Python for EDA, SQL for business queries, and Power BI for dashboarding**.

This project is perfect for:
- 📊 BCA (AI & Data Science) students who want to build a strong **Portfolio Project** for interviews and LinkedIn
- 📚 Anyone learning Python, SQL, and Power BI
- 💼 Freshers preparing for internships and entry-level roles in Data Analytics or Data Science

---

## 📁 Project Structure

```
customer-trends-data-analysis-SQL-Python-PowerBI/
│
├── customer_shopping_behavior.csv           # Raw dataset (3,900 rows, 18 columns)
├── Customer_Shopping_Behavior_Analysis.ipynb # Python EDA notebook (Jupyter)
├── customer_behavior_sql_queries.sql        # 10 business SQL queries
├── customer_behavior_dashboard.pbix         # Power BI dashboard file
├── Customer-Shopping-Behavior-Analysis.pptx # Project presentation
├── Customer Shopping Behavior Analysis.pdf  # PDF version of presentation
└── Business Problem Document.pdf            # Problem statement & objectives
```

---

## 🗂️ Dataset

- **File:** `customer_shopping_behavior.csv`
- **Rows:** ~3,900 customer records
- **Columns:** 18 features including:

| Column | Description |
|--------|-------------|
| Customer ID | Unique customer identifier |
| Age | Customer age |
| Gender | Male / Female |
| Item Purchased | Product name |
| Category | Clothing, Footwear, etc. |
| Purchase Amount (USD) | Transaction value |
| Location | US state |
| Season | Winter, Spring, Summer, Fall |
| Review Rating | Product rating (1–5) |
| Subscription Status | Yes / No |
| Shipping Type | Standard, Express, etc. |
| Discount Applied | Yes / No |
| Previous Purchases | Number of past purchases |
| Frequency of Purchases | Weekly, Monthly, etc. |

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| Python (Pandas, Matplotlib, Seaborn) | Data cleaning & EDA |
| SQL (PostgreSQL / MySQL / MS SQL Server) | Business queries |
| Power BI | Interactive dashboard |
| Jupyter Notebook | Python analysis environment |

---

## 🚀 How to Use This Project

### Step 1 — Clone or Download the Repository

```bash
git clone https://github.com/noorthisis/customer-trends-data-analysis-SQL-Python-PowerBI.git
```
Or download the ZIP and extract it.

---

### Step 2 — Python EDA (Jupyter Notebook)

#### Prerequisites
```bash
pip install pandas matplotlib seaborn sqlalchemy psycopg2-binary jupyter
```

#### Run the Notebook
1. Open **Jupyter Notebook** or **VS Code**
2. Open `Customer_Shopping_Behavior_Analysis.ipynb`
3. Make sure `customer_shopping_behavior.csv` is in the **same folder**
4. Run all cells from top to bottom

#### What the notebook does:
- Loads and explores the dataset (`df.head()`, `df.info()`, `df.describe()`)
- Handles missing values — imputes `Review Rating` with category-wise median
- Renames columns to snake_case for cleaner code
- Engineers new features:
  - `age_group` → Young Adult / Adult / Middle-aged / Senior (using `pd.qcut`)
  - `purchase_frequency_days` → numeric version of purchase frequency
- Drops the redundant `promo_code_used` column (identical to `discount_applied`)
- Exports the cleaned data to a SQL database for querying

---

### Step 3 — Load Data into SQL

The notebook includes connection code for **three databases** — use whichever you have installed.

#### PostgreSQL
```python
from sqlalchemy import create_engine

engine = create_engine("postgresql+psycopg2://username:password@localhost:5432/customer_behavior")
df.to_sql("customer", engine, if_exists="replace", index=False)
```

#### MySQL
```python
engine = create_engine("mysql+pymysql://root:your_password@localhost:3306/customer_behavior")
df.to_sql("customer", engine, if_exists="replace", index=False)
```

#### MS SQL Server
```python
from urllib.parse import quote_plus
driver = quote_plus("ODBC Driver 17 for SQL Server")
engine = create_engine(f"mssql+pyodbc://sa:your_password@localhost,1433/customer_behavior?driver={driver}")
df.to_sql("customer", engine, if_exists="replace", index=False)
```

> 💡 Replace `username`, `password`, and `database` with your actual credentials before running.

---

### Step 4 — Run SQL Queries

Open `customer_behavior_sql_queries.sql` in **pgAdmin**, **MySQL Workbench**, or **DBeaver** and run the queries. The file contains **10 business questions**:

| # | Business Question |
|---|-------------------|
| Q1 | Total revenue by gender |
| Q2 | Discount users who still spent above average |
| Q3 | Top 5 products by average review rating |
| Q4 | Average purchase amount: Standard vs Express shipping |
| Q5 | Do subscribers spend more? Revenue comparison |
| Q6 | Top 5 products with highest discount usage rate |
| Q7 | Customer segmentation — New, Returning, Loyal |
| Q8 | Top 3 most purchased products per category |
| Q9 | Are repeat buyers more likely to subscribe? |
| Q10 | Revenue contribution by age group |

---

### Step 5 — Explore the Power BI Dashboard

1. Open **Power BI Desktop** (free download from Microsoft)
2. Open `customer_behavior_dashboard.pbix`
3. The dashboard visualizes:
   - Revenue by gender, age group, and season
   - Top products and categories
   - Subscription vs non-subscription spend comparison
   - Customer segmentation KPIs

> 💡 If the data doesn't load, go to **Transform Data → Data Source Settings** and re-point to your local CSV file.

---

## 📊 Key Business Insights

- 👥 **Loyal customers** (10+ purchases) are significantly more likely to hold subscriptions
- 💸 **Subscribed customers** generate higher average spend than non-subscribers
- 🎽 **Clothing** is the top-performing category across most age groups
- 🚚 Customers using **Express shipping** tend to have higher purchase amounts
- 🏷️ Some products have discount rates above 60% — indicating potential margin risk

---

## 📂 Project Files Guide

| File | What to Do With It |
|------|--------------------|
| `.ipynb` | Open in Jupyter Notebook or VS Code |
| `.sql` | Open in pgAdmin / MySQL Workbench / DBeaver |
| `.pbix` | Open in Power BI Desktop |
| `.csv` | Keep in same folder as the notebook |
| `.pptx` / `.pdf` | Use for presenting your project in interviews |
| `Business Problem Document.pdf` | Read this first to understand the project objectives |

---

## 👩‍💻 Author

**Shabnoor**
BCA (AI & Data Science) — Graphic Era University, Dehradun
🔗 [LinkedIn](https://www.linkedin.com/in/shabnoor-5aba4a320/) · [GitHub](https://github.com/noorthisis)

---

## ⭐ If you found this project helpful, give it a star on GitHub!
