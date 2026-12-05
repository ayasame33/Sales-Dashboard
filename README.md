# Sales Dashboard | Power BI

##  Project Overview

This project presents an interactive **Sales Performance Dashboard** built with **Microsoft Power BI** to analyze sales performance across a multi-branch retail business for **2024–2025**.

The dashboard provides management with a clear view of sales performance, product and customer behavior, branch performance, sales targets, and operational indicators through three analytical pages.

---

##  Business Problem

The business needs an interactive solution to monitor sales performance across its branches and identify areas that require attention.

The dashboard addresses key business questions such as:

- How are sales performing over time?
- Which products and categories contribute most to sales?
- Which branches and sales representatives perform best?
- How does actual sales performance compare with targets?
- What are the main customer segments?
- How do customers pay and through which channels are orders placed?
- What are the main cancellation and delivery performance indicators?

---

##  Dataset

The dataset covers the period from **January 2024 to December 2025**, with **EGP** as the reporting currency.

The project uses multiple related tables representing transactional sales data and supporting business dimensions:

- **Sales (Fact)** — Sales orders and transactional information
- **Customers (Dimension)** — Customer information and segmentation
- **Products (Dimension)** — Product, category, brand, cost, and pricing information
- **Employees (Dimension)** — Sales representatives and employee information
- **Branches (Dimension)** — Branch and geographic information
- **Targets (Fact)** — Monthly sales targets by branch
- **Date_Table (Dimension)** — Date structure used for time-based analysis
- **_Measures** — Centralized DAX measures

The `Sales` table represents the transactional level of the model, with one row per sales order.

---

##  Tools & Technologies

- **Microsoft Power BI**
- **Microsoft Excel**
- **Power Query**
- **DAX**
- **Star Schema Data Modeling**

---

##  Data Cleaning & Preparation

The project includes data preparation and transformation to make the tables suitable for analysis and relational modeling.

Key preparation steps included:

1. Reviewing and preparing the tables.
2. Cleaning and transforming the data.
3. Preparing the tables for relational modeling.
4. Creating the required `Date_Table`.
5. Building the Power BI data model.
6. Creating DAX measures for analysis.
7. Connecting the measures to interactive dashboard visuals.

---

##  Data Model

The data was structured using a **Star Schema**, with `Sales` as the central fact table and the main business dimensions connected through one-to-many relationships.

Key modeling steps included:

- Creating the required `Date_Table`.
- Establishing relationships between `Sales` and the `Customers`, `Products`, `Employees`, and `Branches` dimensions.
- Connecting `Targets` to `Branches` and the date structure for target analysis.
- Using the date relationships to support time-based sales analysis.

### Data Model

![Data Model](images/data-model.png)

---

##  Dashboard

The dashboard consists of three interactive pages designed for different levels of business analysis.

### 1. Executive Overview

Provides a high-level view of overall sales performance, including:

- Net Sales
- Profit
- Profit Margin %
- Orders
- Average Order Value
- Monthly Net Sales vs Previous Year
- Sales by Category
- Sales by Branch
- Geographic Sales Distribution
- Region and Year filtering

![Executive Overview](images/dashboard-executive-overview.png)

---

### 2. Products & Customers

Focuses on product performance, profitability, and customer behavior.

Key analysis includes:

- Units Sold
- Unique Customers
- Average Selling Price
- Return Rate
- Top 10 Products
- Category Performance
- Sub-Category Breakdown
- Customer Segments
- Top 5 Customers
- Category and Year filtering

![Products & Customers](images/dashboard-products-customers.png)

---

### 3. Branches & Team

Focuses on branch performance, sales representatives, targets, and operational indicators.

Key analysis includes:

- Target Achievement %
- Sales vs Target
- Cancellation Rate
- Average Delivery Days
- Actual vs Target
- Target Achievement Gauge
- Top Sales Representatives
- Payment Methods
- Channel & Order Status
- Region and Year filtering

![Branches & Team](images/dashboard-branches-team.png)

---

##  Key KPIs

| KPI | Description |
|---|---|
| **Net Sales** | Total sales after applicable adjustments |
| **Profit** | Net Sales minus Total Cost |
| **Profit Margin %** | Profit as a percentage of Net Sales |
| **Orders** | Number of sales orders |
| **Units Sold** | Total quantity of products sold |
| **Average Order Value** | Average Net Sales per order |
| **Avg Selling Price** | Average selling price |
| **Unique Customers** | Number of distinct customers |
| **Target Achievement %** | Net Sales compared with the assigned target |
| **Sales vs Target** | Difference between Net Sales and Target |
| **Cancellation Rate** | Cancelled orders as a percentage of total orders |
| **Return Rate** | Returned orders as a percentage of total orders |
| **Avg Delivery Days** | Average number of days between Order Date and Ship Date |

---

## Key Insights

The dashboard enables management to analyze:

- Sales trends and year-over-year performance.
- The contribution of different product categories and branches.
- Top-performing products and customers.
- Customer segment performance.
- Branch and sales representative performance.
- Actual sales performance compared with targets.
- Payment method and sales channel patterns.
- Order cancellation and delivery performance.

##  Recommendations

Based on the analytical areas covered by the dashboard, management can use the results to:

- Monitor branches that are below their sales targets.
- Investigate categories and products with weaker sales or profitability.
- Identify and maintain high-performing products and branches.
- Monitor cancellation and delivery performance to identify operational issues.
- Evaluate customer segment contribution and prioritize valuable segments.
- Use sales representative performance to support performance management and improvement.
