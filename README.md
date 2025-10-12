<!-- Banner (optional). Replace with your own image in /assets -->
<h1 align="center">🛒 Superstore Sales Analysis — Advanced Excel Project</h1>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License"></a>
  <img src="https://img.shields.io/badge/Excel-Advanced-1f6feb.svg" alt="Excel Advanced">
  <img src="https://img.shields.io/badge/Dashboard-Interactive-blue.svg" alt="Interactive Dashboard">
  <img src="https://img.shields.io/badge/Status-Complete-brightgreen.svg" alt="Status">
  <a href="#"><img src="https://img.shields.io/badge/PRs-welcome-ff69b4.svg" alt="PRs welcome"></a>
</p>

<p align="center">
  <i>Analyze sales performance, understand discount impact, and surface actionable insights — all in Excel.</i>
</p>

---

## ✨ Highlights

- Cleaned and enriched ~10K Superstore records (30 fields)
- Interactive **Excel dashboard** with slicers & KPIs
- **Pivot Tables/Charts**, **What-If Analysis** (Scenario Manager & Goal Seek)
- Lightweight **macro automation**
- Executive **presentation** with insights and recommendations

---

## 👀 Dashboard Preview

<!-- Static screenshot -->
<p align="center">
  <img src=<img width="1266" height="607" alt="image" src="https://github.com/user-attachments/assets/831bf96d-89a5-414f-a916-b4b4ab5576f8" />
" alt="Dashboard Preview" width="90%">
</p>

<!-- Animated GIF demo (optional) -->
<p align="center">
  <img src="dashboard_demo.gif" alt="Dashboard Demo" width="90%">
</p>

> Tip: If you don’t have a GIF yet, see **How to add animations** below.

---

## 🔎 Project Overview

**Why:** Identify sales trends, evaluate channels, and recommend improvements.  
**Goals:**
- Trend analysis across time, category, region, and segment  
- Measure **discount impact** on revenue & profit  
- Highlight top products/channels and seasonality  
- Deliver an **interactive dashboard** for quick decision-making

**Dataset:** ~9,996 rows × 30 columns (Order ID, Customer ID, Product ID, Category, Sub-Category, Sales, Quantity, Discount, Profit, …)

---

## 🧹 Data Preparation

- Removed duplicates; fixed date types for Order/Ship dates  
- Added helper columns: `Year`, `Month`, `Quarter`, `Weekday`, `End_of_Month`  
- Calculated fields:  
  - `Adjusted_Sales = Sales × (1 – Discount)`  
  - Validation checks for Sales & Discount consistency

---

## 📈 Key Insights

- **Shipping:** *Standard Class* generated the highest revenue (~₹1.16M)  
- **Categories:** *Technology (~₹713K)* and *Office Supplies (~₹642K)* led performance  
- **Discounts:** Net revenue down by ~₹322K due to high/blanket discounting  
- **Seasonality:** Clear Q4 peaks each year (holiday demand)

> Your exact numbers may vary depending on the filters applied in the dashboard.

---

## ✅ Recommendations

- Focus on **Technology & Office Supplies** to maximize revenue  
- Replace blanket discounts with **targeted promotions**  
- Keep **Standard Class** strong; promote premium shipping via loyalty incentives  
- Align inventory & campaigns to **Q4 peaks**  
- Monitor **Consumer segment** (high revenue, but pressured margins)

---

## 🛠️ Tools

- **Microsoft Excel**: Power Query, Pivot Tables/Charts, Slicers, What-If Analysis, Macros  
- **PowerPoint**: Executive summary & storytelling

---

## 🧩 How to Use

1. **Open** `Superstores Analysis_Vishnu Raj.xlsx`  
2. Explore the **Dashboard** sheet (use slicers to filter by categories/segments/regions)  
3. Review the **PPT** for a crisp summary of findings

---

