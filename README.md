# 🛍️ Customer Shopping Behavior Analysis

<p align="center">
  <b>End-to-End Data Analytics Project using Python, MySQL, SQL & Power BI</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-Data%20Cleaning-blue?logo=python" />
  <img src="https://img.shields.io/badge/MySQL-Database-orange?logo=mysql" />
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-yellow?logo=powerbi" />
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-purple?logo=pandas" />
</p>

---

## 📌 Project Overview

**Customer Shopping Behavior Analysis** is an end-to-end data analytics project focused on understanding customer purchasing patterns, product preferences, customer segments, subscription behavior, and revenue contribution.

The project analyzes **3,900 customer purchase transactions across 18 columns** and transforms raw transactional data into meaningful business insights using:

> **Python → MySQL → Power BI**

The objective is not only to analyze the data but also to answer practical business questions that can support better marketing, customer retention, subscription, pricing, and product strategies.

---

# 🎯 Business Objectives

The main objectives of this project are:

- Understand customer purchasing behavior
- Identify high-value customers
- Analyze revenue contribution across customer groups
- Compare subscribers and non-subscribers
- Identify top-performing products
- Analyze the impact of discounts
- Segment customers based on purchase history
- Understand purchasing behavior across age groups
- Compare Standard and Express shipping customers
- Build an interactive Power BI dashboard
- Generate actionable business recommendations

---

# 📊 Dataset Overview

The dataset contains:

| Property | Details |
|---|---|
| Total Records | 3,900 |
| Total Columns | 18 |
| Data Type | Customer Transactional Data |
| Primary Focus | Shopping Behavior & Customer Analysis |
| Missing Values | 37 in Review Rating |

### Key Features

#### 👤 Customer Demographics

- Age
- Gender
- Location
- Subscription Status

#### 🛒 Purchase Information

- Item Purchased
- Category
- Purchase Amount
- Season
- Size
- Color

#### 📈 Shopping Behavior

- Discount Applied
- Promo Code Used
- Previous Purchases
- Frequency of Purchases
- Review Rating
- Shipping Type

---

# 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| 🐍 Python | Data cleaning & preprocessing |
| 🐼 Pandas | Data manipulation |
| 🗄️ MySQL | Database storage |
| 📊 Power BI | Interactive dashboard |
| 📓 Jupyter Notebook | Python analysis |

---

# 🔄 Project Workflow

```text
                 RAW DATA
                    │
                    ▼
            ┌───────────────┐
            │     Python    │
            │ Pandas + EDA  │
            └───────┬───────┘
                    │
                    ▼
          Data Cleaning & Processing
                    │
                    ▼
            Feature Engineering
                    │
                    ▼
              ┌───────────┐
              │   MySQL   │
              │  Database │
              └─────┬─────┘
                    │
                    ▼
              SQL Analysis
                    │
                    ▼
              Business Insights
                    │
                    ▼
             ┌─────────────┐
             │  Power BI   │
             │  Dashboard  │
             └─────────────┘
                    │
                    ▼
          Business Recommendations
