# 📊 Blinkit Sales Analysis Dashboard (Power BI)

## 📌 Overview

This project presents an **interactive Power BI dashboard** analyzing **Blinkit sales performance**.
It offers insights into sales trends, outlet performance, customer preferences, and product categories to help make **data-driven business decisions**.

The dashboard was built using:

* **Power BI Desktop** for data modeling & visualization
* **Blinkit sales dataset** (cleaned & transformed for analysis)
* **DAX (Data Analysis Expressions)** for calculated metrics

---

## 🎯 Objectives

* Analyze **total sales** and **revenue trends**
* Identify **top-performing outlets** and **categories**
* Study **item visibility & price impact** on sales
* Compare **fat content** and **establishment year** effects on revenue

---

## 📂 Dataset

* **Source:** Blinkit Grocery Sales Data
* **Key Fields:**

  * `Item_Identifier` – Unique item code
  * `Item_Weight` – Weight of product
  * `Item_Fat_Content` – Low Fat / Regular
  * `Item_Visibility` – Display percentage
  * `Item_Type` – Category of item
  * `Item_MRP` – Price
  * `Outlet_Identifier` – Unique store code
  * `Outlet_Establishment_Year`
  * `Outlet_Size`, `Outlet_Location_Type`, `Outlet_Type`
  * `Item_Outlet_Sales` – Total sales value

---

## 🛠️ Steps Involved

1. **Data Import**

   * Loaded dataset into Power BI Desktop
2. **Data Cleaning**

   * Fixed inconsistencies (e.g., "LF", "low fat" → "Low Fat")
   * Filled missing values in `Item_Weight` & `Outlet_Size`
3. **Data Transformation**

   * Created new columns & measures using DAX
4. **Visualization**

   * Designed KPI cards, bar charts, donut charts, and trend lines
5. **Dashboard Publishing**

   * Published report to Power BI Service

---

## 📊 Dashboard Features

* **KPIs:** Total Sales, Avg. Sales, Total Items, Avg. MRP
* **Category & Outlet Analysis:** Sales breakdown by item type & outlet type
* **Geographic View:** Location-based sales trends
* **Yearly Trend:** Outlet performance by establishment year
* **Interactive Filters:** Fat content, outlet type, location type

---

## 📸 Dashboard Preview

<img width="1454" height="910" alt="Screenshot 2025-02-20 204453" src="https://github.com/user-attachments/assets/d17d2524-7341-4ab0-9f6f-1a1ec875ac7e" />


---

## 📈 Key Insights

* **Regular fat products** contributed more sales than low-fat ones.
* Outlets established earlier showed **higher sales consistency**.
* High **item visibility** doesn’t always mean higher sales—placement strategy matters.
* Tier 3 cities showed **unexpected growth** in certain categories.

---
## 📧 Contact

**Author:** Manish Bhakuni
**Email:** mbhakuni678@gmail.com



