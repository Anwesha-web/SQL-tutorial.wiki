# 🎯 Data/BI Analyst – Data Modeling Interview Q&A

---

## ❓1. Where do you start when analyzing transactions, customers, and branch performance?

**Answer:**

> I start by understanding the business objective and defining key KPIs like revenue, transactions, active customers, and branch performance. Then I explore the data, perform data quality checks, build a star schema model in Power BI, and analyze trends using SQL such as daily transactions, active customers, and branch performance. Then I identify patterns or anomalies by breaking metrics into components like volume and value.
Finally, I create dashboards in Power BI and focus on delivering actionable insights to support business decisions.

Identify trends, drops, anomalies
Break metrics:
Revenue = Price × Volume
Example:
Drop due to fewer transactions or lower value

---

## ❓2. Where do you fetch data from?

**Answer:**

> Data is generated from source systems like transaction systems, CRM, or core banking systems. It is then loaded into a data warehouse through ETL pipelines. I typically fetch data from the data warehouse using SQL or connect Power BI directly to it for analysis.

---

## ❓3. How does SQL fetch data from a data warehouse?

**Answer:**

> SQL queries are executed on the data warehouse engine. When I run a query, it is processed by the query optimizer, which retrieves data from stored tables and returns the results to tools like Power BI or SQL editors.

---

## ❓4. What do you mean by transaction-level daily data?

**Answer:**

> Transaction-level daily data means the data is stored at the most granular level, where each row represents an individual transaction. New data is added daily, but it is not pre-aggregated. We use SQL or Power BI to aggregate it into daily, weekly, or monthly summaries.

---

## ❓5. What tables do you use in a banking project?

**Answer:**

> I primarily use a transaction fact table along with dimension tables like customers, accounts, branches, and a date dimension. Additionally, I may use balance and target tables for financial and performance analysis.

---

## ❓6. What is the refresh frequency of these tables?

**Answer:**

- Transactions → Daily / near real-time  
- Customers → Daily / incremental  
- Accounts → Daily  
- Branches → Rarely updated (static)  
- Date dimension → Static  
- Balances → Daily  
- Targets → Monthly  

---

## ❓7. How does data flow in your system?

**Answer:**

> Data flows from source systems to the data warehouse through ETL pipelines. Transactions occur during the day, ETL processes load the data into the warehouse, and it becomes available for analysis the next day or near real-time.

---

## ❓8. Did you build ETL pipelines?

**Answer:**

> No, I did not build ETL pipelines. I worked on curated data from the warehouse, used SQL for data extraction, and performed data modeling in Power BI.

---

## ❓9. How do you perform data modeling?

**Answer:**

> I create a star schema model in Power BI by connecting the transaction fact table with dimension tables like customers, branches, and date to enable efficient analysis.

---

## ❓10. How do you analyze the data using SQL?

**Answer:**

> I perform exploratory analysis using SQL by calculating metrics like daily transactions, revenue, active customers, and branch performance using aggregations like SUM, COUNT, and DISTINCT.

---

## ❓11. Give example SQL queries you used

**Answer:**

### Daily Trend
```sql
SELECT txn_date, COUNT(*) AS total_txns, SUM(amount) AS revenue
FROM transactions
GROUP BY txn_date;