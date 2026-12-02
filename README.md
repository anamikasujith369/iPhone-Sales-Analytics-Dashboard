# 📱 iPhone Sales Analytics Dashboard | Power BI

An interactive and visually designed **Power BI dashboard** developed to analyze iPhone sales data and transform raw sales records into meaningful business insights.

This project explores sales performance, revenue trends, product preferences, customer distribution, and payment behavior across different markets. The dashboard uses a modern dark-themed design to present key business metrics in a clear and engaging way.

## 📊 Project Overview

The iPhone Sales Analytics Dashboard provides a consolidated view of sales performance across different iPhone models, storage capacities, colors, countries, and payment methods.

The main objective is to understand how products perform, identify customer preferences, compare market performance, and communicate useful insights through interactive visualizations.

## 🎯 Project Objectives

- Analyze overall iPhone sales and revenue performance.
- Identify the best-performing iPhone models.
- Understand customer preferences for storage and color options.
- Compare sales performance across different countries.
- Analyze payment method distribution.
- Track sales trends over time.
- Present key performance indicators through an interactive dashboard.

## 🗂️ Dataset Information

**Dataset:** iPhone Sales Analytics Dataset  
**Source:** [Kaggle – iPhone Sales Analytics Dataset](https://www.kaggle.com/datasets/jawadaahmed/iphone-sales-analytics-dataset)

The dataset contains 100 sales records and 10 columns.

| Column | Description |
|---|---|
| Order_ID | Unique order identifier |
| Customer_Name | Customer name |
| Country | Country where the sale occurred |
| iPhone_Model | Purchased iPhone model |
| Storage | Storage capacity |
| Color | iPhone color |
| Quantity | Number of units purchased |
| Price | Unit price |
| Sale_Date | Date of purchase |
| Payment_Method | Payment method used |

**Countries covered:** Canada, Germany, Pakistan, UAE, UK, and USA.

**iPhone models covered:** iPhone 12, iPhone 13, iPhone 14, iPhone 14 Pro, iPhone 15, and iPhone 15 Pro Max.

## 🛠️ Tools & Technologies

- **Microsoft Power BI Desktop** – Dashboard development and visualization.
- **Power Query** – Data cleaning and transformation.
- **DAX (Data Analysis Expressions)** – Calculated measures and business metrics.
- **CSV** – Source dataset.

## 🧹 Data Cleaning & Preparation

The dataset was prepared using Power Query before dashboard development.

Key preparation steps included:

- Examining the dataset structure and column quality.
- Checking for missing values and data errors.
- Checking duplicate order IDs.
- Ensuring appropriate data types for numerical and date columns.
- Preparing the dataset for analysis and visualization.

The final dataset contained 100 records, with no missing values or data errors identified during the quality check.

## 📈 Key Performance Indicators (KPIs)

The dashboard includes the following key metrics:

| KPI | Description |
|---|---|
| Total Sales | Total revenue generated from sales |
| Total Customers | Number of distinct customers |
| Total Orders | Number of unique orders |
| Units Sold | Total quantity of iPhones sold |
| Average Price | Average unit price of products |
| Average Order Value | Average revenue per order |
| Sales per Unit | Average revenue generated per unit sold |

## 📊 Dashboard Features

### 1. Sales Overview

The Sales Overview page provides a high-level view of business performance through:

- KPI cards for key sales metrics.
- Revenue trend analysis.
- iPhone model performance comparison.
- Global sales performance by country.
- Payment method distribution.
- Storage preference analysis.
- Color preference analysis.
- Interactive slicers for filtering the report.

### 2. Product Intelligence

The Product Intelligence page focuses on product-level analysis, including:

- Sales performance across iPhone models.
- Comparison of product categories.
- Storage preference analysis.
- Color preference analysis.
- Product performance across different markets.

## 🧮 DAX Measures

The following DAX measures were created to calculate the main business metrics.

**1. Total Sales**

```dax
Total Sales =
SUMX(
    iPhoneSales,
    iPhoneSales[Price] * iPhoneSales[Quantity]
)
```

**2. Total Orders**

```dax
Total Orders =
DISTINCTCOUNT(iPhoneSales[Order_ID])
```

**3. Units Sold**

```dax
Units Sold =
SUM(iPhoneSales[Quantity])
```

**4. Average Price**

```dax
Average Price =
AVERAGE(iPhoneSales[Price])
```

**5. Total Customers**

```dax
Total Customers =
DISTINCTCOUNT(iPhoneSales[Customer_Name])
```

**6. Average Order Value**

```dax
Average Order Value =
DIVIDE(
    [Total Sales],
    [Total Orders]
)
```

**7. Sales per Unit**

```dax
Sales per Unit =
DIVIDE(
    [Total Sales],
    [Units Sold]
)
```

## 🎨 Dashboard Design

The dashboard follows a modern, dark-themed visual approach inspired by Apple's clean and minimal design language.

Design elements include:

- Deep navy background.
- Dark glass-style visual panels.
- Blue and purple accent colors.
- Consistent KPI card styling.
- Conditional formatting to highlight maximum-performing categories.
- Carefully arranged charts and slicers for easier navigation.

## 💡 Business Questions Explored

This dashboard helps explore questions such as:

1. How much revenue was generated from iPhone sales?
2. Which iPhone model performs best in terms of sales?
3. Which countries contribute the most to total revenue?
4. Which payment methods are most commonly used?
5. Which storage capacity is preferred by customers?
6. Which iPhone colors are most popular?
7. How does sales performance change over time?

## 📁 Repository Structure

```text
iPhone-Sales-Analytics-Dashboard/
│
├── README.md
│
├── Dashboard/
│   └── iPhone_Sales_Analytics.pbix
│
├── Dataset/
│   └── iphone_sales.csv
│
└── Screenshots/
    ├── sales_overview.png
    └── product_intelligence.png
```

## 🚀 How to Use This Project

1. Download or clone this repository.
2. Install Microsoft Power BI Desktop.
3. Open the `.pbix` file.
4. If necessary, update the dataset source path in Power Query.
5. Refresh the data to explore the dashboard.

## 📌 Key Learnings

Through this project, I gained practical experience in:

- Data cleaning and transformation using Power Query.
- Creating calculated measures using DAX.
- Designing interactive Power BI dashboards.
- Selecting appropriate visualizations for business questions.
- Applying conditional formatting.
- Presenting data through a consistent visual design.
- Translating raw sales data into meaningful business insights.

## 👩‍💻 Author

**Anamika Sujith**

MSc Data Science Student | Aspiring Data Analyst

Interested in data analytics, business intelligence, data visualization, and transforming data into actionable insights.

---

⭐ If you find this project interesting, feel free to explore the repository!
