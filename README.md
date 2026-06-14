# Customer Shopping Behavior Analysis

## Overview

This project analyzes customer shopping behavior using transactional data from 3,900 purchases. The objective is to identify spending patterns, customer segments, product preferences, and subscription trends to support data-driven business decisions.

The project follows a complete data analytics workflow, including data cleaning in Python, business analysis using SQL, and dashboard creation in Power BI.

---

## Dataset

The dataset contains customer demographic information, purchase details, and shopping behavior attributes.

### Dataset Summary

* Records: 3,900
* Features: 18
* Data Type: Structured tabular data

### Key Attributes

* Customer Demographics

  * Age
  * Gender
  * Location
  * Subscription Status

* Purchase Information

  * Item Purchased
  * Category
  * Purchase Amount
  * Season
  * Size
  * Color

* Shopping Behavior

  * Discount Applied
  * Previous Purchases
  * Frequency of Purchases
  * Review Rating
  * Shipping Type

---

## Tools and Technologies

* Python

  * Pandas
  * NumPy

* SQL

  * MySQL/PostgreSQL

* Power BI

  * Dashboard Development
  * Data Visualization

---

## Project Workflow

### 1. Data Cleaning and Preparation (Python)

* Loaded and explored the dataset.
* Checked data structure and summary statistics.
* Handled missing values in the review rating column.
* Standardized column names using snake_case format.
* Created new features:

  * age_group
  * purchase_frequency_days
* Removed redundant columns after consistency checks.

### 2. Database Integration

* Connected Python to SQL database.
* Loaded the cleaned dataset into the database for analysis.

### 3. Data Analysis (SQL)

Performed business-focused analysis including:

* Revenue by gender
* Revenue by age group
* Subscriber vs non-subscriber spending
* High-spending discount users
* Top-rated products
* Shipping type comparison
* Customer segmentation
* Top products by category
* Repeat buyer behavior
* Discount dependency analysis

### 4. Dashboard Development (Power BI)

Created an interactive dashboard to visualize:

* Revenue trends
* Customer demographics
* Product category performance
* Subscription insights
* Customer segments
* Purchasing behavior metrics

---

## Dashboard

The Power BI dashboard provides an interactive view of key business metrics and customer behavior patterns.

### Dashboard Highlights

* Total Revenue
* Customer Distribution
* Revenue by Gender
* Revenue by Age Group
* Category Performance
* Subscriber Analysis
* Customer Segmentation
* Product Insights

---

## Key Findings

* Identified customer groups contributing the highest revenue.
* Evaluated the impact of subscription status on purchasing behavior.
* Determined top-performing products and categories.
* Analyzed customer loyalty and repeat purchase patterns.
* Assessed the relationship between discounts and purchasing decisions.

---

## How to Run the Project

### Prerequisites

* Python 3.x
* Jupyter Notebook
* MySQL/PostgreSQL
* Power BI Desktop

### Steps

1. Clone the repository.

```bash
git clone <repository-link>
```

2. Install required Python libraries.

```bash
pip install pandas numpy sqlalchemy pymysql
```

3. Open the Jupyter Notebook and run the data cleaning and preprocessing steps.

4. Create a database and update connection credentials in the notebook.

5. Load the cleaned dataset into SQL.

6. Execute the SQL queries for analysis.

7. Open the Power BI dashboard file and refresh the data connection.

---

## Project Structure

```text
Customer-Shopping-Behavior-Analysis/
│
├── data/
│   └── customer_shopping_data.csv
│
├── notebooks/
│   └── analysis.ipynb
│
├── sql/
│   └── business_queries.sql
│
├── dashboard/
│   └── customer_shopping_dashboard.pbix
│
├── report/
│   └── project_report.pdf
│
└── README.md
```

---

## Author

Niyati Govarani
Aspiring Data Analyst | Python | SQL | Power BI
