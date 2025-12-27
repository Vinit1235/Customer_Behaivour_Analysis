# Customer Behaviour Analysis & Dashboard

## Project Overview
A concise analysis project exploring customer shopping behaviour and revenue patterns, with a Power BI dashboard and CSV datasets used for analysis. This repository contains the raw and cleaned datasets and a SQL script used for data preparation.

## Files
- `customer_shopping_behavior.csv` — raw source dataset with original customer shopping records.
- `cleaned_customer_shopping_behavior.csv` — cleaned, preprocessed dataset intended for analysis and dashboarding.
- `CUSTANA.sql` — SQL script containing queries and transformations used to prepare aggregates and reporting tables.

## Purpose
Reproduce KPIs and visualizations shown in the dashboard screenshot: total customers, average purchase amount, average review rating, revenue and sales by category, subscription breakdown, and top-selling / top-revenue items. The README includes Python snippets to reproduce the calculations and guidance to recreate the Power BI visuals.

## Prerequisites
- Windows (example commands included). Power BI Desktop (recommended) to open and edit dashboard visuals.
- Python 3.8+ for reproducing analysis via scripts or notebooks.

Suggested Python packages (install in a virtual environment):

```powershell
python -m venv .venv
.venv\Scripts\Activate
pip install --upgrade pip
pip install pandas numpy matplotlib seaborn jupyterlab
```

## Quick Data Preview (Python)
Load the cleaned dataset quickly with pandas:

```python
import pandas as pd

df = pd.read_csv("cleaned_customer_shopping_behavior.csv")
print(df.shape)
print(df.columns)
print(df.head())
```

## Key KPIs & Example Code
Adjust column names if your CSV uses different headers (common column names used below: `customer_id`, `purchase_amount`, `review_rating`, `category`, `quantity`, `item_purchased`, `subscription_status`, `age_group`, `gender`).

```python
import pandas as pd

df = pd.read_csv("cleaned_customer_shopping_behavior.csv")

kpis = {
    'num_customers': df['customer_id'].nunique(),
    'avg_purchase': df['purchase_amount'].mean(),
    'avg_rating': df['review_rating'].mean(),
}

revenue_by_cat = df.groupby('category')['purchase_amount'].sum().sort_values(ascending=False)
sales_by_cat = df.groupby('category')['quantity'].sum().sort_values(ascending=False)
sub_counts = df['subscription_status'].value_counts()
top_items_by_revenue = df.groupby('item_purchased')['purchase_amount'].sum().nlargest(10)

print(kpis)
print(revenue_by_cat)
print(top_items_by_revenue)
```

## Recreate the Dashboard (Power BI)
1. Open Power BI Desktop.
2. Import `cleaned_customer_shopping_behavior.csv` as the data source.
3. Add slicers for: `subscription_status`, `gender`, `age_group`, `category`.
4. Create KPI cards for:
   - Number of Customers: `DistinctCount(customer_id)`
   - Average Purchase Amount: `Average(purchase_amount)`
   - Avg Review Rating: `Average(review_rating)`
5. Visuals to create:
   - Bar chart: Total Revenue by `category` (sum of `purchase_amount`).
   - Bar chart: Total Sales by `category` (sum of `quantity`).
   - Pie chart: Customers Count by `subscription_status`.
   - Horizontal bar: Total Revenue by `age_group`.
   - Table: `item_purchased`, `Total Revenue` (sum of `purchase_amount`), `Total Sales` (sum of `quantity`), sorted by revenue.
6. Format title, fonts, and colors to match screenshot (large centered title, left-aligned slicers).

## Using `CUSTANA.sql`
The SQL script likely contains transformations and aggregates used for analysis. To run:

- If you have a SQL server (Postgres/MySQL/SQL Server), load the CSV into a staging table and execute `CUSTANA.sql` in that client.

- Quick local test using SQLite (may require syntax adjustment):

```powershell
sqlite3 custana.db < CUSTANA.sql
```

## Recommended Workflow
- Inspect raw data: `pd.read_csv('customer_shopping_behavior.csv').info()`
- Run cleaning steps (if not already done) to produce `cleaned_customer_shopping_behavior.csv`.
- Use the cleaned dataset for Power BI import or SQL ETL.
- Keep transformation notebooks or scripts in the repo for reproducibility.

## Reproducibility: Notebook & Scripts
I can add a Jupyter notebook that computes the KPIs and reproduces charts (matplotlib/seaborn) if you want a runnable analysis script. This will also include code to verify numbers used in the dashboard.

## Contributing
- Add notebooks (`.ipynb`) or scripts (`.py`) used to create `cleaned_customer_shopping_behavior.csv`.
- Add a Power BI `.pbix` file if you want an editable dashboard file stored in the repo.

## License
Add a `LICENSE` file if you plan to share this publicly (MIT or Apache 2.0 are common).

---

If you want, I can now:
- create a `requirements.txt` and a minimal notebook that reproduces KPIs, or
- open the `cleaned_customer_shopping_behavior.csv` and print column types / basic stats.
