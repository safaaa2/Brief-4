# 📊 Excel Data Analytics Dashboard  
### 🔎 Nettoyage, Préparation & Visualisation Interactive avec Power Query

![Excel](https://img.shields.io/badge/Tool-Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![PowerQuery](https://img.shields.io/badge/PowerQuery-Data%20Transformation-yellow?style=for-the-badge)
![Dashboard](https://img.shields.io/badge/Dashboard-Interactive-orange?style=for-the-badge)

---

## 🚀 Project Overview

This project demonstrates a complete **Data Analytics workflow using Excel and Power Query**, transforming raw multi-year sales files into a structured and interactive business dashboard.

The objective is to clean, consolidate, analyze and visualize data to support decision-making.

---

## 🎯 Project Objectives

- ✅ Data Cleaning & Validation
- 🔄 Data Consolidation using Power Query
- 📊 Creation of Dynamic Pivot Tables (TCD)
- 📈 Interactive Data Visualizations
- 🎛 Dynamic Filters & Slicers
- 🔁 Automatic Data Refresh
- 🛠 Error Handling & Data Validation

---

## 📂 Data Sources

- `Données_ventes_2018.xlsx`
- `Données_ventes_2019.xlsx`
- `Données_ventes_2020.xlsx`

---

## 🧹 Step 1 – Data Preparation

- Standardization of column names
- Format harmonization (Date, Currency, Numeric)
- Validation of key fields:
  - 📅 Date
  - 📦 Product
  - 🌍 Region
  - 💰 Revenue
  - 🔢 Quantity
  - 🛒 Average Basket
  - 🚚 Delivery Delay
  - 🔁 Return Rate
  - ⭐ Satisfaction Rate

---

## 🔄 Step 2 – Data Transformation with Power Query

- Import multiple Excel files
- Combine into a single dataset
- Remove duplicates
- Handle missing values
- Data type correction
- Load cleaned table into sheet: `Données`

---

## 📊 Step 3 – Pivot Tables (TCD)

Created dedicated Pivot Tables for:

- 📈 Revenue Evolution
- 🌍 Sales by Region
- 📦 Sales by Product
- 🔢 Quantity Sold
- 🚚 On-Time Delivery Rate
- 🔁 Return Rate
- ⭐ Customer Satisfaction
- 📢 Traffic Source
- 🛒 Average Basket

---

## 📈 Step 4 – Dashboard & Visualizations

### Key Visualizations:

- 📊 Revenue Over Time
- 🌍 Regional Sales Distribution
- 📦 Top Performing Products
- 🚚 Delivery Performance
- ⭐ Satisfaction Analysis
- 📢 Marketing Channel Performance

### KPI Section:

- 💰 Total Revenue
- 🛒 Average Basket
- 📦 Total Units Sold
- 🏆 Best Product

---

## 🎛 Dynamic Features

- Year Filter
- Product Filter
- Region Filter
- Traffic Source Filter
- Multi-selection support (Ctrl)

---

## 🛠 Error Handling

- `IFERROR()` implementation
- Avoiding MAX() including Grand Totals
- Pivot table validation
- Consistency testing with filters

---

## 🔁 Automatic Refresh

- New yearly file can be added to data folder
- Power Query auto-refresh updates:
  - Pivot Tables
  - Charts
  - KPIs
  - Slicers

---

## 🏆 Final Result

A professional, fully interactive **Sales Performance Monitoring Dashboard** built entirely in Excel.

---

## 👩‍💻 Author

**Safa Nya**  
Data Analytics Student  
📍 Morocco  

---

⭐ If you like this project, feel free to star the repository!
