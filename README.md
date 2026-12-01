# 🍔 Food Delivery Analytics

An end-to-end analytics project on a synthetic food-delivery business across **10 Egyptian cities**: SQL Server database → Python data generation & fixes → SQL analysis → Excel report → a 4-page Power BI dashboard driven by a clean semantic model and custom DAX/HTML visuals.

> All data is **synthetic**, generated for portfolio / self-study purposes.

---

## 📊 Dashboard Preview

| Executive Dashboard | Customer Insights |
|---|---|
| ![Executive](docs/screenshots/01_executive_dashboard.png) | ![Customers](docs/screenshots/02_customer_insights.png) |

| Restaurant Performance | Driver Performance |
|---|---|
| ![Restaurants](docs/screenshots/03_restaurant_performance.png) | ![Drivers](docs/screenshots/04_driver_performance.png) |

---

## 📌 Project at a Glance

| Metric | Value |
|---|---|
| Customers | 3,000 |
| Restaurants | 141 (8 cuisines, 10 cities) |
| Drivers | 400 |
| Orders | ~88K (92% delivered) |
| Revenue | ~EGP 44.9M |

---

## 🛠️ Tech Stack

SQL Server · Python (pandas, numpy, pyodbc, Faker) · Excel · Power BI (DAX, semantic modeling) · Git/GitHub

---

## 📂 Project Structure

```
Food_Delivery_Analytics
├── database/                  # Schema: tables, constraints, indexes
├── sql/                       # Business analysis queries (revenue, customers, restaurants, drivers, menu)
├── python/
│   ├── data_generation/       # Synthetic data generators + data-fix scripts
│   └── analysis/              # KPI analysis, validation, export to Excel
├── data/raw/                  # Generated CSVs
├── excel/                     # analysis_results.xlsx
├── powerbi/                   # Food_Delivery_Analytics.pbix
├── docs/screenshots/          # Dashboard screenshots
└── README.md
```

---

## 🗄️ Database

8 tables with primary/foreign keys: `Customers`, `Restaurants`, `Drivers`, `Orders`, `Order_Items`, `Menu_Items`, `Payments`, `Reviews`.

---

## 🔧 Data Quality Fixes (Round 2)

While validating the Power BI slicers, the data itself turned out to have gaps. Fixed at the source (SQL Server), not with DAX workarounds:

1. **Missing cities** – Assiut, Ismailia, Mansoura and Minya had customers and drivers but **no restaurants or orders**. → `fix_missing_city_data.py` added restaurants, menu items, orders, order items, payments and reviews for them.
2. **Unbalanced cuisines** – the same script added restaurants so every city covers all cuisines.
3. **Restaurants with zero orders** – the 65 cuisine-gap restaurants had no orders. → `fix_missing_city_data2.py` generated their orders.

Safety model for both scripts: append-only, IDs continue from `MAX(id)+1`, single transaction, `DRY_RUN` preview, and a referential-integrity check at the end (0 orphans, 0 duplicate IDs).

---

## 🧩 Power BI Semantic Model

- Star-schema style model with a dedicated `_Measures` table.
- Resolved a **relationship ambiguity** between `Orders` and `Restaurants` (two paths; Power BI had silently deactivated one) so every slicer filters every visual on its page.
- Calculated columns: `restaurant_display_name` (disambiguates duplicate names), `order_month`, `signup_year`, `signup_month`.
- Core measures: Total Revenue, Total Orders, Total Customers/Restaurants/Drivers, Average Order Value, Average Restaurant/Driver Rating, Orders Delivered/Cancelled, Revenue Growth %, Average Delivery Time.
- ~22 **HTML-string measures** rendered with the HTML Content visual (KPI cards, Top-N bars, donut and line/area charts built with inline CSS/SVG) for a fully custom, dynamic look.

---

## 📉 Dashboard Pages

**Executive Dashboard** – KPIs, monthly revenue trend, Top 5 cities, Top 8 restaurants, orders by status, revenue by payment method.

**Customer Insights** – sign-up trend, customers by city, gender split, top customers.

**Restaurant Performance** – orders & revenue by cuisine, rating by city, top restaurants, restaurant map.

**Driver Performance** – delivery time by city, driver status, vehicle types, top drivers, drivers per city.

Slicers (city, year, payment method, status, gender, vehicle type…) are page-specific and cross-filter through the data model.

---

## 🚀 How to Run

1. Run `database/01_create_tables.sql` → `02_create_constraints.sql` → `03_create_indexes.sql` in SQL Server.
2. Load the data: `python/data_generation/load_to_sql.py` (set your server/database inside the script).
3. *(Optional)* run the fix scripts with `DRY_RUN = True` first, then `False`.
4. Run `sql/*.sql` for business queries and `python/analysis/analysis.py` for KPIs.
5. Open `powerbi/Food_Delivery_Analytics.pbix` and refresh the SQL Server connection.

```bash
pip install pandas numpy pyodbc faker openpyxl
```

---

## 📚 Skills Demonstrated

SQL · Database Design · Data Modeling (relationships, star schema) · DAX · Python · Data Cleaning & Validation · Dashboard Design · Data Storytelling

---

## 👨‍💻 Author

**Yousef Wanass** – Junior Data Analyst

[GitHub](https://github.com/yousefwanass) · [LinkedIn](https://www.linkedin.com/in/yousef-wanas-368556311/)

⭐ If you found this project useful, feel free to star the repository.
