# 📊 Data Analysis Portfolio

A collection of end-to-end **data analysis, SQL, Python, Excel, and Tableau projects** demonstrating practical experience in data cleaning, exploratory analysis, statistical analysis, database management, data visualization, and predictive modeling.

The projects cover different business domains including **retail, financial markets, employee analytics, sales, marketing, and real estate**.

---

## 👋 About This Portfolio

This repository demonstrates my ability to take data from raw sources and transform it into meaningful insights using modern data analytics tools.

### Core Skills

* **SQL:** PostgreSQL, joins, subqueries, aggregations, filtering, grouping, database design
* **Python:** Pandas, NumPy, Matplotlib, Seaborn, SciPy, Scikit-learn
* **Machine Learning:** Logistic Regression, classification, cross-validation
* **Excel:** Pivot Tables, Pivot Charts, Slicers, XLOOKUP, formulas, hypothesis testing
* **Tableau:** Interactive dashboards, calculated fields, filters, business storytelling
* **Database:** PostgreSQL, SQLAlchemy, relational database design
* **APIs:** REST API data extraction and processing
* **Data Analysis:** EDA, data cleaning, statistical analysis, business insights

---

# 📁 Projects

## 1. PostgreSQL

### 🚲 Bike Store Sales Analysis

**Files:** `BicyclesDB.sql` and `Bike Store Sales Analysis.sql`

### Project Overview

A relational PostgreSQL database was designed to manage **bike store sales, customers, products, inventory, orders, stores, and employees**.

The analysis queries the database to answer practical business questions related to:

* Sales performance
* Revenue generation
* Customer behavior
* Order processing
* Product performance
* Inventory management
* Employee performance
* Store performance

### Technical Skills

`PostgreSQL` `SQL` `Joins` `Subqueries` `Aggregation` `GROUP BY` `Filtering` `Relational Database Design` `PSQL`

### Database Structure

The database contains interconnected tables representing customers, orders, order items, products, stores, employees, brands, categories, and inventory.

![Bike Store Database ERD](assets/images/bike-store-erd.png)

### Key SQL Concepts Demonstrated

```sql
-- Aggregation
SELECT
    store_id,
    SUM(quantity * list_price) AS total_revenue
FROM order_items
GROUP BY store_id;

-- Joining multiple tables
SELECT
    c.first_name,
    c.last_name,
    o.order_id,
    o.order_date
FROM customers AS c
JOIN orders AS o
    ON c.customer_id = o.customer_id;

-- Subquery
SELECT *
FROM products
WHERE list_price > (
    SELECT AVG(list_price)
    FROM products
);
```

### What This Project Demonstrates

This project demonstrates the ability to work with a **normalized relational database**, write analytical SQL queries, combine data from multiple tables, and convert transactional data into business insights.

---

# 2. Python

## 📈 S&P 500 Options Database Pipeline

**File:** `S&P 500 Database Pipeline.ipynb`

### Project Overview

A Python-based data pipeline was developed to retrieve and process **SPY stock and options trading data** based on a selected expiration date.

The pipeline:

1. Retrieves historical SPY price data.
2. Determines the trading range for a selected date.
3. Identifies options that traded at-the-money (ATM).
4. Retrieves relevant options data.
5. Processes and transforms the API response.
6. Creates and updates database tables.
7. Stores the processed stock and options data in PostgreSQL.

### Architecture

```text
Tradier API
     │
     ▼
Data Retrieval
     │
     ▼
Data Cleaning & Processing
     │
     ▼
ATM Options Identification
     │
     ▼
SQLAlchemy
     │
     ▼
PostgreSQL Database
     │
     ▼
Query & Analysis
```

### Technical Skills

`Python` `Object-Oriented Programming` `SQLAlchemy` `REST APIs` `Data Processing` `PostgreSQL` `Database Management`

### Database ERD

![SPY Database ERD](assets/images/spy-erd.png)

### What This Project Demonstrates

This project demonstrates practical experience in building a **data ingestion pipeline**, interacting with an external API, transforming financial data, and persisting the results in a relational database.

---

## 👥 Salifort Motors — Employee Churn Prediction

**File:** `Salifort Motors - Employee Churn Prediction.ipynb`

### Project Overview

A machine learning analysis was conducted to identify factors associated with **employee turnover** and build a classification model capable of predicting whether an employee is likely to leave the company.

### Analytical Workflow

```text
Raw Employee Data
       │
       ▼
Data Cleaning
       │
       ▼
Exploratory Data Analysis
       │
       ▼
Feature Analysis
       │
       ▼
Train / Test Split
       │
       ▼
Logistic Regression
       │
       ▼
Cross-Validation
       │
       ▼
Model Evaluation
```

### Technical Skills

`Python` `Pandas` `EDA` `Matplotlib` `Seaborn` `SciPy` `Scikit-learn` `Logistic Regression` `Cross-Validation`

### Analysis Areas

* Employee satisfaction
* Working hours
* Number of projects
* Performance evaluation
* Employee tenure
* Salary level
* Employee turnover patterns

![Salifort Motors Analysis](assets/images/salifort-analysis.png)

### What This Project Demonstrates

This project demonstrates how Python and machine learning can be used to transform employee data into **predictive insights that can support HR decision-making**.

---

# 3. Excel

## 👟 Adidas US Sales — Exploratory Data Analysis

**File:** `Adidas US Sales EDA.xlsx`

### Project Overview

An Excel-based analysis of Adidas sales data was created to evaluate **operating margins, sales performance, and differences across business dimensions**.

### Analysis Performed

* Data cleaning
* Data manipulation
* Pivot Tables
* Pivot Charts
* Slicers
* Filtering
* Excel formulas
* Statistical analysis
* Hypothesis testing

### Key Business Questions

* How do operating margins vary across different categories?
* Which business segments perform better?
* Are observed differences statistically significant?
* How does sales performance change across different dimensions?

### Dashboard / Analysis

![Adidas Excel Analysis](assets/images/adidas-excel-analysis.png)

### What This Project Demonstrates

This project demonstrates the ability to use Excel for both **exploratory business analysis and statistical investigation**, rather than relying only on basic spreadsheet calculations.

---

## 🏠 Milwaukee Property Sales Dashboard

**File:** `2022 Milwaukee Property Sales Dashboard.xlsx`

### Project Overview

An interactive Excel dashboard was developed to analyze **residential property sales in Milwaukee**.

The dashboard allows users to filter and explore property sales using interactive controls and visualizations.

### Technical Skills

`Excel` `Data Cleaning` `Pivot Tables` `Pivot Charts` `Slicers` `XLOOKUP` `Filtering` `Excel Formulas` `Dashboard Development`

### Dashboard

![Milwaukee Property Sales Dashboard](assets/images/milwaukee-dashboard.png)

### Analysis Includes

* Property sales trends
* Property characteristics
* Sales values
* Location-based analysis
* Interactive filtering
* Pivot-based visualizations

### What This Project Demonstrates

This project demonstrates the ability to transform a large dataset into an **interactive business dashboard designed for non-technical users**.

---

# 4. Tableau

## 📣 Marketing Analysis — Term Deposit Campaign

**Tableau:** Tableau Public dashboard

### Project Overview

An interactive Tableau storyboard was developed to evaluate the performance of a **term deposit marketing campaign**.

The analysis compares the current campaign with a previous campaign and identifies demographic groups that were most responsive to the campaign.

### Key Analysis Areas

* Campaign performance
* Customer demographics
* Conversion behavior
* Response rates
* Comparison between campaigns
* Identification of high-performing customer segments

### Dashboard

![Term Deposit Campaign Dashboard](assets/images/term-deposit-dashboard.png)

### What This Project Demonstrates

This project demonstrates the ability to use Tableau to transform customer and marketing data into **interactive visual business insights** and communicate findings to decision-makers.

---

## 👟 Adidas Sales Dashboard

### Project Overview

An interactive Tableau dashboard was created to analyze Adidas sales performance across:

* Years
* Store locations
* Product categories
* Sales performance
* Operating margins

### Dashboard

![Adidas Tableau Dashboard](assets/images/adidas-tableau-dashboard.png)

### What This Project Demonstrates

The dashboard demonstrates the ability to build interactive visualizations that allow users to **explore sales performance dynamically across multiple business dimensions**.

---

# 🛠️ Technology Stack

| Category              | Technologies                                 |
| --------------------- | -------------------------------------------- |
| Database              | PostgreSQL                                   |
| Query Language        | SQL                                          |
| Programming           | Python                                       |
| Data Manipulation     | Pandas, NumPy                                |
| Visualization         | Matplotlib, Seaborn                          |
| Statistics            | SciPy                                        |
| Machine Learning      | Scikit-learn                                 |
| Excel                 | Pivot Tables, Pivot Charts, Slicers, XLOOKUP |
| BI / Visualization    | Tableau                                      |
| Database Connectivity | SQLAlchemy                                   |
| API Integration       | REST APIs                                    |
| Version Control       | Git / GitHub                                 |

---

# 🔄 End-to-End Data Analysis Workflow

Across these projects, I follow a structured analytical workflow:

```text
        ┌─────────────────┐
        │   Data Source   │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ Data Collection │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ Data Cleaning   │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │      EDA        │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ Statistical /   │
        │ ML Analysis     │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ Visualization   │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ Business        │
        │ Insights        │
        └─────────────────┘
```

---

# 📊 Project Summary

| Project                       | Tool                | Primary Focus                |
| ----------------------------- | ------------------- | ---------------------------- |
| Bike Store Sales Analysis     | PostgreSQL          | Sales & inventory analysis   |
| SPY Options Database Pipeline | Python + PostgreSQL | API data pipeline            |
| Employee Churn Prediction     | Python + ML         | Predictive analytics         |
| Adidas US Sales EDA           | Excel               | Sales & statistical analysis |
| Milwaukee Property Sales      | Excel               | Interactive dashboard        |
| Term Deposit Campaign         | Tableau             | Marketing analytics          |
| Adidas Sales Dashboard        | Tableau             | Sales visualization          |

---

# 🎯 Key Competencies Demonstrated

### Data Analysis

* Data cleaning and transformation
* Exploratory data analysis
* Statistical analysis
* Pattern identification
* Business-oriented analysis

### SQL & Databases

* Relational database design
* Complex joins
* Subqueries
* Aggregations
* Filtering and grouping
* Database querying and management

### Python & Machine Learning

* Data manipulation with Pandas
* Data visualization
* Statistical analysis
* Classification modeling
* Model validation
* API integration
* Database pipelines

### Business Intelligence

* Interactive dashboards
* Pivot Tables and Pivot Charts
* Slicers and filters
* Tableau storytelling
* Business KPI analysis

---

# 📂 Repository Structure

```text
Data-Analysis-Portfolio/
│
├── README.md
│
├── PostgreSQL/
│   ├── BicyclesDB.sql
│   ├── Bike Store Sales Analysis.sql
│   └── Bike Store Data/
│
├── Python/
│   ├── S&P 500 Database Pipeline.ipynb
│   └── Salifort Motors - Employee Churn Prediction.ipynb
│
├── Excel/
│   ├── Adidas US Sales EDA.xlsx
│   ├── 2022 Milwaukee Property Sales Dashboard.xlsx
│   └── 2022 Milwaukee Property Sales Dashboard.pdf
│
├── Tableau/
│   └── Tableau project information
│
└── assets/
    └── images/
        ├── bike-store-erd.png
        ├── spy-erd.png
        ├── salifort-analysis.png
        ├── adidas-excel-analysis.png
        ├── milwaukee-dashboard.png
        ├── term-deposit-dashboard.png
        └── adidas-tableau-dashboard.png
```

---

# 📌 Data Sources

The projects use data from a combination of public datasets, APIs, and open government data sources.

* Bike Store dataset
* Tradier API
* Kaggle HR Analytics dataset
* Kaggle Adidas Sales dataset
* Milwaukee Open Data
* UCI Bank Marketing dataset

---

# 🚀 Why This Portfolio?

These projects showcase my progression from **data manipulation and SQL querying to statistical analysis, machine learning, database pipelines, and interactive business intelligence dashboards**.

The goal is not only to analyze data, but to answer practical questions:

> **What happened? Why did it happen? What does the data tell us? And how can those insights support better decisions?**

---

## 📬 Contact

For professional opportunities, collaboration, or data analytics projects, please feel free to connect with me through my GitHub profile or resume.
