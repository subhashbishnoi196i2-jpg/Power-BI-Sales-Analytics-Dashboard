# 📊 FinalProject - Power BI Sales Analytics Dashboard\

## 📌 Project Overview

**FinalProject** is a Power BI Sales Analytics Dashboard developed as part of an assigned data analytics project. The objective was to build a professional business intelligence dashboard using a **star schema data model**, **DAX calculations**, and interactive visualizations to analyze sales performance, customer behavior, product trends, and regional performance.

The project includes the core dashboard functionality and most assignment requirements have been completed. Some advanced features remain under development and will be added in future updates.

---

# 📄 Dashboard Pages

## 1️⃣ Business Overview

Provides a high-level summary of business performance.

**Visuals Used**

* KPI Cards
* Area Chart
* Donut Chart
* Column Chart

**Insights**

* Total Revenue
* Total Profit
* Total Customers
* Total Units Sold
* Overall Sales Trend

---

## 2️⃣ Sales Geography

Analyzes sales performance across different regions.

**Visuals Used**

* Map Visual
* Clustered Bar Chart
* Ribbon Chart

**Insights**

* Revenue by Region
* Regional Performance Comparison
* Geographic Sales Distribution

---

## 3️⃣ Customer Analysis

Focuses on customer purchasing behavior and business performance.

**Visuals Used**

* KPI Cards
* Bar Chart
* Donut Chart
* Waterfall Chart

**Insights**

* Customer Distribution
* Average Revenue per Customer
* Return Rate
* Customer Segmentation

---

## 4️⃣ Product Analysis

Analyzes product performance and profitability.

**Visuals Used**

* Treemap
* Clustered Column Chart
* Ribbon Chart
* KPI Cards

**Insights**

* Product Revenue
* Product Profitability
* Product Categories
* Average Product Price

---

# ⭐ Data Model

The dashboard follows a **Star Schema** design for improved performance and easier analysis.

### Dimension Tables

* Customer_Dim
* Product_Dim
* Region_Dim
* Date_Dim

### Fact / Measure Tables

* Measure_Tables

### Relationships

Relationships were created using **Primary Keys** and **Foreign Keys** between the dimension tables and the fact table to support efficient filtering and DAX calculations.

---

# 📐 DAX Measures

The project includes several analytical measures created using DAX.

### Business Measures

* Total Revenue
* Total Profit
* Total Customers
* Total Units Sold
* Return Rate
* Average Revenue per Customer
* Average Product Price

### DAX Functions Used

* CALCULATE()
* FILTER()
* ALL()
* COUNTX()
* AVERAGEX()
* DIVIDE()
* RELATED()

---

# 🧮 Calculated Columns

The following calculated columns were created:

* Customer Full Name (First Name + Last Name)
* Profit Margin Classification

---

# 🎨 Dashboard Features

* Interactive KPI Cards
* Area Charts
* Bar Charts
* Clustered Bar Charts
* Donut Charts
* Column Charts
* Ribbon Charts
* Waterfall Charts
* Treemap
* Map Visual

### Dashboard Canvas

**1900 × 900**

---

# 🎛️ Filtering & Interactivity

Interactive slicers have been implemented across all dashboard pages.

### Available Filters

* Category
* Segment
* Region
* Date Range

---

# 🧭 Navigation

To improve the user experience, **Page Navigator Buttons** have been added to all dashboard pages for easy navigation.

---

# 🛠️ Tools & Technologies

* Microsoft Power BI Desktop
* DAX (Data Analysis Expressions)
* Data Modeling (Star Schema)

---

# ✅ Completed Features

* Star Schema Data Model
* Relationships using Primary & Foreign Keys
* DAX Measures
* Calculated Columns
* Four Interactive Dashboard Pages
* KPI Cards
* Multiple Business Visualizations
* Interactive Slicers
* Page Navigation Buttons
* Responsive Dashboard Layout

---

# ▶️ How to Use

1. Clone or download this repository.
2. Open the `FinalProject.pbix` file using **Power BI Desktop**.
3. Refresh the dataset if required.
4. Navigate through the dashboard pages using the built-in page navigation buttons.
5. Use the slicers to interactively filter the report by:

   * Category
   * Segment
   * Region
   * Date Range

---

# 📈 Project Status

**Status:** 🚧 In Progress

This project was developed as part of an assigned Power BI project. Core requirements—including data modeling, DAX measures, dashboard design, filtering, and navigation—have been completed successfully. Remaining enhancements are planned for future updates to further improve functionality and user experience.

---

## 📬 Contact


If you have any suggestions or feedback, feel free to open an issue or connect through GitHub.

---

### ⭐ If you found this project helpful, consider giving it a star.
