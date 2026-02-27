# Customer_behavior_Analysis
Data Analytics Project showcasing customer  behavior  analysis using python,sql and power Bi
🛍️ Customer Shopping Behavior Analysis
🔎 Overview

This project analyzes 3,900 customer purchase records to uncover patterns in spending behavior, product preferences, customer segments, and subscription trends.

The goal of this analysis is to generate data-driven insights that help businesses improve revenue, customer retention, and marketing strategies.

This is an end-to-end Data Analytics project covering:

Data Cleaning & EDA in Python

SQL Analysis in PostgreSQL

Dashboard Creation in Power BI

Business Reporting & Presentation

📂 Dataset

Total Records: 3,900

Total Columns: 18

Data Type: Customer demographics + transactional data

Missing Data: 37 values in Review Rating (handled using median imputation)

Dataset Includes:

Customer demographics

Purchase amount

Product category

Shipping type

Subscription status

Discount usage

Review rating

Purchase frequency

🛠️ Tools & Technologies
Tool	Purpose
Python (Pandas, NumPy, Matplotlib, Seaborn)	Data Cleaning & EDA
PostgreSQL	SQL-based business analysis
Power BI	Interactive dashboard creation
Gamma	Business presentation
Jupyter Notebook	Development environment
⚙️ Project Workflow
1️⃣ Data Loading & Exploration

Imported dataset using Pandas

Checked structure with .info() and .describe()

Identified missing values and inconsistencies

2️⃣ Data Cleaning

Handled 37 missing values in Review Rating using median imputation

Removed inconsistencies

Standardized column formats

3️⃣ Feature Engineering

Created new analytical features:

age_group (for segmentation analysis)

purchase_frequency_days (to understand buying patterns)

4️⃣ Database Integration

Loaded cleaned dataset into PostgreSQL

Performed structured SQL analysis

Used GROUP BY, aggregations, filters, and ranking queries

📊 SQL Analysis – Key Insights
Revenue Insights

Revenue breakdown by gender

Revenue by product category

Revenue by age group

Product Performance

Top 5 products by rating

Discount-dependent products

Shipping & Subscription Analysis

Shipping type comparison

Subscribers vs Non-subscribers

Customers with >5 purchases more likely to subscribe

Customer Segmentation
Segment	Percentage
Loyal	79.9%
Returning	17.97%
New	2.13%
Repeat Buyer Analysis

27.56% customers are repeat buyers

Repeat buyers show higher probability of subscription

📈 Power BI Dashboard

An interactive dashboard was created to visualize:

Total Customers: 3.9K

Average Purchase: $59.76

Average Review Rating: 3.75

Revenue by Category

Revenue by Age Group

Subscription trends

Customer segmentation

Dashboard includes slicers, KPI cards, and drill-down features for dynamic business exploration.

📌 Business Recommendations

Based on analysis:

✅ Boost subscription programs with exclusive benefits

✅ Implement loyalty rewards for repeat buyers

✅ Optimize discount strategy to protect margins

✅ Highlight top-rated products in marketing

✅ Focus targeted campaigns on high-revenue age groups

▶️ How to Run the Project
Step 1: Clone Repository
git clone https://github.com/your-username/customer-shopping-analysis.git
Step 2: Install Required Libraries
pip install pandas numpy matplotlib seaborn psycopg2
Step 3: Run Python Notebook

Open Jupyter Notebook and run:

customer_analysis.ipynb
Step 4: Setup PostgreSQL

Create database

Import cleaned CSV file

Execute SQL queries from /sql folder

Step 5: Open Power BI File

Open .pbix file

Refresh data connection

📁 Project Structure
├── data/
├── notebooks/
├── sql/
├── powerbi/
├── presentation/
├── report/
└── README.md
🎯 Skills Demonstrated

Data Cleaning & Preprocessing

Exploratory Data Analysis

SQL Query Optimization

Business KPI Development

Dashboard Design & Data Visualization

Customer Segmentation

Data Storytelling & Business Reporting

👤 Author

Rohan Bhore
Data Analyst | SQL | Python | Power BI
