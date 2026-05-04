# 🎯 Data/BI Analyst – Full Interview Q&A

---

## ❓1. Where do you start when analyzing transactions, customers, and branch performance?

**Answer:**

I start by understanding the business objective and defining key KPIs like revenue, transactions, active customers, and branch performance. Then I explore the data, perform data quality checks, build a star schema model in Power BI, analyze trends using SQL, and finally create dashboards to generate actionable insights.

---

## ❓2. Where do you fetch data from?

**Answer:**

Data is generated from source systems like transaction systems, CRM, or core banking systems. It is loaded into a data warehouse through ETL pipelines, from where I extract data using SQL or connect Power BI directly.

---

## ❓3. How does SQL fetch data from a data warehouse?

**Answer:**

SQL queries are executed on the data warehouse engine. The query optimizer processes the request, retrieves data from stored tables, and returns the results to tools like Power BI or SQL editors.

---

## ❓4. What do you mean by transaction-level daily data?

**Answer:**

Transaction-level daily data means data is stored at the most granular level, where each row represents an individual transaction. New data is added daily, and it is later aggregated into daily, weekly, or monthly summaries using SQL or Power BI.

---

## ❓5. What tables do you use in a banking project?

**Answer:**

I work with a transaction fact table along with dimension tables like customers, accounts, branches, and date. I may also use balance and target tables for additional financial analysis.

---

## ❓6. What is the refresh frequency of these tables?

**Answer:**

- Transactions → Daily / near real-time  
- Customers → Daily / incremental  
- Accounts → Daily  
- Branches → Static / rarely updated  
- Date dimension → Static  
- Balances → Daily  
- Targets → Monthly  

---

## ❓7. How does data flow in your system?

**Answer:**

Source Systems → ETL Pipelines → Data Warehouse → SQL / Power BI  

Transactions occur during the day, ETL processes load data into the warehouse, and it becomes available for analysis daily or near real-time.

---

## ❓8. Did you build ETL pipelines?

**Answer:**

No, I worked on curated data from the data warehouse. My role focused on SQL-based data extraction and data modeling in Power BI.

---

## ❓9. How do you perform data modeling?

**Answer:**

I build a star schema model in Power BI by connecting the transaction fact table with dimension tables like customers, branches, accounts, and date for efficient analysis.

---

## ❓10. How do you analyze the data using SQL?

**Answer:**

I perform exploratory analysis using SQL by aggregating transaction data to calculate metrics like revenue, transaction volume, active customers, and branch performance.

---

## ❓11. Give example SQL queries you used

**Answer:**

Daily Trend:
    SELECT txn_date, COUNT(*) AS total_txns, SUM(amount) AS revenue
    FROM transactions
    GROUP BY txn_date;

Active Customers:
    SELECT txn_date, COUNT(DISTINCT customer_id) AS active_customers
    FROM transactions
    GROUP BY txn_date;

Branch Performance:
    SELECT branch_id, COUNT(*) AS transactions, SUM(amount) AS revenue
    FROM transactions
    GROUP BY branch_id;

---

## ❓12. How do you use Power BI?

**Answer:**

I connect Power BI to the data warehouse, load tables, create relationships, define measures, and build dashboards with KPIs, trends, and filters for business analysis.

---

## ❓13. Do you rebuild the data model daily?

**Answer:**

No, the data model is built once. I only refresh the data daily. The model is updated only when there are structural changes like new tables or columns.

---

## ❓14. What happens during daily refresh?

**Answer:**

Power BI fetches the latest data from the warehouse while retaining existing relationships, measures, and dashboards.

---

## ❓15. What is most important in your analysis?

**Answer:**

I focus on converting data into actionable insights by identifying trends, anomalies, and root causes rather than just reporting numbers.

---

## ❓16. Give a structured project summary

**Answer:**

1. Data Source & Storage  
Data was generated from transactional systems and stored in a data warehouse. I worked on curated datasets rather than raw source data.

2. Data Granularity  
The data was at transaction level, where each row represents an individual transaction, and new data was added daily.

3. Data Extraction  
I used SQL to extract and analyze data from key tables such as transactions, customers, accounts, and branches.

4. Data Modeling  
I built a star schema model in Power BI by connecting the transaction fact table with dimension tables like customers, accounts, branches, and date.

5. Data Refresh  
The transaction table was refreshed daily, while other tables followed incremental or static refresh patterns.

6. Analysis & Visualization  
I analyzed customer activity, transaction trends, and branch performance using SQL and Power BI, and created dashboards with KPIs and filters.

7. Business Impact  
I identified patterns, trends, and anomalies and converted them into actionable insights to support business decision-making.

---

## 🔥 Final Power Statement

I work on transaction-level data from the data warehouse, use SQL for analysis, build a star schema in Power BI, and convert business problems into actionable insights.