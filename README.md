# RetailPulse – Retail Sales & Inventory Intelligence Platform

An end-to-end retail analytics project that transforms historical retail transaction data into actionable business insights using **Python, SQL, Pandas, and Tableau**.

## Project Overview

RetailPulse is a retail business analytics project designed to analyze sales performance, customer purchasing behavior, product demand, returns, and simulated inventory requirements.

The project uses the Online Retail II dataset to identify business trends and present insights through interactive Tableau dashboards.

## Business Objectives

- Analyze overall retail sales performance.
- Identify top-performing products and countries.
- Understand customer purchasing patterns.
- Measure repeat customer rates and customer segments.
- Analyze product returns and order cancellations.
- Estimate inventory requirements using historical product demand.
- Build interactive dashboards to support business decisions.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis and preprocessing |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib / Seaborn | Exploratory data analysis |
| SQL | Business data analysis |
| Tableau | Interactive dashboards |
| Google Colab | Development environment |

## Dataset

**Dataset:** UCI Online Retail II

The dataset contains historical retail transactions from two periods:

- 2009–2010
- 2010–2011

**Dataset source:** [UCI Machine Learning Repository – Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii)

The dataset includes invoice numbers, product codes, descriptions, quantities, invoice dates, prices, customer IDs, and countries.

## Project Workflow

1. Data Collection
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Business KPI Calculation
5. Customer Segmentation
6. SQL-Based Analysis
7. Product Demand and Inventory Simulation
8. Tableau Dashboard Development
9. Business Insights and Recommendations

## Key Business KPIs

| KPI | Result |
|---|---:|
| Total Revenue | 19,664,025.57 |
| Total Orders | 39,574 |
| Total Customers | 5,861 |
| Total Products | 5,387 |
| Total Units Sold | 11,188,113 |
| Average Order Value | 496.89 |
| Repeat Customers | 4,236 |
| Repeat Customer Rate | 72.27% |

*Note: Values are based on the project's cleaned analysis dataset. Currency is not specified.*

## Exploratory Data Analysis

The analysis covers:

- Monthly revenue trends
- Top 10 products by revenue
- Top 10 countries by revenue
- Product demand analysis
- Customer purchasing behavior
- Returns and cancellations

## Customer Analysis

Customers were segmented based on their total purchase value:

- **Low Value:** Below 1,000
- **Medium Value:** 1,000–4,999
- **High Value:** 5,000 and above

The analysis also identifies repeat customers and one-time customers to understand customer retention patterns.

## SQL Analysis

SQL was used to perform business-focused queries, including:

- Total revenue and order calculations
- Top-performing products
- Country-wise sales analysis
- Monthly revenue analysis
- Customer-related analysis

## Inventory & Demand Analysis

Product demand was estimated using historical sales quantities and average monthly demand.

A simulated two-month stock requirement was calculated to classify products into:

- Sufficient Stock
- Reorder Required

**Important:** The dataset does not contain actual stock-on-hand or warehouse inventory records. Therefore, inventory classifications are simulated estimates based on historical demand, not actual inventory status.

## Tableau Dashboards

The project contains three interactive dashboards:

### 1. Executive Sales Overview
- Total Revenue
- Total Orders
- Total Customers
- Average Order Value
- Monthly Revenue Trend
- Country-wise Revenue

### 2. Product & Customer Insights
- Top 10 Products
- Top 10 Customers
- Customer Segmentation
- Repeat vs One-Time Customers

### 3. Inventory & Returns Intelligence
- Simulated Inventory Status
- Top 10 Products by Demand
- Product Returns
- Order Cancellations

## Key Business Insights

- The United Kingdom contributes substantially more revenue than other countries.
- Repeat customers account for 72.27% of identified customers.
- A small group of high-value customers contributes significantly to customer revenue.
- Product demand varies considerably, highlighting the importance of demand-based inventory planning.
- Returns and cancellations provide additional opportunities to investigate operational issues.

## Business Recommendations

- Develop customer retention strategies to encourage repeat purchases.
- Create targeted offers for high-value customers.
- Monitor high-demand products to support inventory planning.
- Investigate products with frequent returns and cancellations.
- Monitor monthly revenue trends to support business planning.

## Project Structure

```text
RetailPulse-Retail-Analytics/
│
├── data/
│   ├── RetailPulse_Sales.csv
│   ├── RetailPulse_Customers.csv
│   ├── RetailPulse_Inventory.csv
│   ├── RetailPulse_Monthly_Sales.csv
│   ├── RetailPulse_Top_Products.csv
│   ├── RetailPulse_Country_Sales.csv
│   ├── RetailPulse_Cancellations.csv
│   └── RetailPulse_Returns.csv
│
├── RetailPulse_Retail_Analytics.ipynb
├── RetailPulse_Dashboard.twbx
├── RetailPulse_Final_Project_Report.pdf
└── README.md
```

## Project Deliverables

- Python analysis notebook
- Cleaned and processed CSV datasets
- SQL business analysis
- Three Tableau dashboards
- Final project report in PDF format

## Limitations

- Some transactions have missing customer IDs.
- The dataset contains historical transaction data.
- Actual warehouse stock information is unavailable.
- Inventory status is based on simulated demand estimates.

## Conclusion

RetailPulse demonstrates an end-to-end retail analytics workflow, from data preparation and exploratory analysis to SQL querying, business insights, and interactive Tableau dashboards.

The project highlights how data analytics can help businesses understand sales performance, customer behavior, product demand, and operational trends.

---

**Developed as a Business Analyst Portfolio Project**

**Technologies:** Python | SQL | Pandas | NumPy | Tableau | Google Colab
