# Blinkit business_Audit-Dashboard
Blinkit Audit Full Business &amp; Data Analytics Dashboard

# Blinkit Sales & Outlet Performance Analysis

An end-to-end Business Intelligence (BI) project combining SQL data cleaning, KPI aggregation, and an interactive sales dashboard for **Blinkit** (`8,523` items across multiple outlet types, sizes, and tiers)[cite: 1, 2].

## Key KPIs
* **Total Sales:** `$1.20M` (`1.20` million)[cite: 1, 2]
* **Average Sales per Item:** `$141` (`140` integer / `$141` rounded in dashboard)[cite: 1, 2]
* **Total Items / Orders:** `8,523`[cite: 1, 2]
* **Average Rating:** `3.9`–`4.0`[cite: 1, 2]

## Data Cleaning & SQL Highlights
* **Standardized `Item_Fat_Content`:** Consolidated `'LF'` and `'low fat'` into `'Low Fat'`, and `'reg'` into `'Regular'` using a `CASE` statement[cite: 1].
* **KPI & Breakdown Queries:** Calculated total sales, average sales, item count, average rating, sales by fat content (`Low Fat` vs. `Regular`), sales by item type (led by *Fruits and Vegetables* and *Snack Foods*), pivot analysis by outlet location tier (`Tier 1`, `Tier 2`, `Tier 3`), sales by establishment year, percentage share by outlet size (`Medium`, `Small`, `High`), and full metrics by outlet type (`Supermarket Type1`, `Grocery Store`, `Supermarket Type2`, `Supermarket Type3`)[cite: 1].

## Dashboard Overview
* **Filters:** Filter dynamically by `Outlet Location Type`, `Outlet Size`, and `Item Type`[cite: 2].
* **Visualizations:** KPI summary cards, metric switcher (`Total Sales`, `Avg Sales`, `No Of Items`, `Avg Rating`), `Fat Content` donut chart, `Item Type` horizontal bar chart, `Fat by Outlet` comparison, `Outlet Establishment` trend line, `Outlet Size` donut chart, `Outlet Location` tier comparison, and an `Outlet Type` summary table[cite: 2].

## Project Structure
* `blinkit_queries.sql` — Data cleaning and analytical SQL queries[cite: 1]
* `blinkit_dashboard.pbix` (or `.twbx` / `.xlsx`) — BI dashboard workbook[cite: 2]
* `dashboard_screenshot.png` — Dashboard preview image[cite: 2]
* `README.md` — Project documentation
