# OLTP vs OLAP — Interview Questions & Answers

---

## 1. What is OLTP?

**Answer:**
OLTP (Online Transaction Processing) is a transactional system designed to handle real-time operations.

- It stores current, detailed, operational data  
- Processes frequent INSERT, UPDATE, DELETE operations  
- Data is captured in real-time  
- Used in systems like banking, e-commerce, and order processing  

👉 You can say:
“OLTP systems generate and store operational data while ensuring fast and reliable transactions.”

---

## 2. What is OLAP?

**Answer:**
OLAP (Online Analytical Processing) is an analytical system used for data analysis and reporting.

- Data is cleaned, transformed, and structured  
- Stored in data warehouses or data marts  
- Optimized for complex queries and aggregations  
- Used in BI tools like Power BI for reporting  

👉 You can say:
“OLAP systems use processed data (often coming from OLTP systems) for analysis and decision-making.”

---

## 3. What is the key difference between OLTP and OLAP?

**Answer:**
The key difference is their purpose:

- OLTP is used to run business operations (transactions)  
- OLAP is used to analyze data for decision-making  

OLTP focuses on fast writes and real-time data, whereas OLAP focuses on complex reads and historical analysis.

---

## 4. Why are OLTP systems highly normalized?

**Answer:**
OLTP systems are highly normalized to reduce data redundancy and maintain data consistency. Since frequent updates occur, normalization ensures minimal duplication and better data integrity.

---

## 5. Why are OLAP systems denormalized?

**Answer:**
OLAP systems are denormalized (e.g., star schema) to improve query performance. Analytical queries involve joins and aggregations, so reducing joins and pre-structuring data helps in faster querying.

---

## 6. What type of queries run in OLTP vs OLAP?

**Answer:**
- OLTP → Short, simple queries (INSERT, UPDATE, DELETE)  
- OLAP → Complex queries (JOIN, GROUP BY, aggregations)  

Example:  
- OLTP: Insert a new order  
- OLAP: Calculate total sales by region for the last 5 years  

---

## 7. Can OLTP and OLAP systems be the same?

**Answer:**
No, typically they are separate systems because they have different workloads and performance requirements. Combining them can degrade performance, so organizations use separate transactional databases and data warehouses.

---

## 8. What is a real-world example of OLTP vs OLAP?

**Answer:**
In an e-commerce system:

- OLTP → Captures orders, payments, and customer data  
- OLAP → Analyzes sales trends, customer behavior, and revenue  

Data is moved from OLTP to OLAP using ETL processes.

---

## 9. What is ETL in the context of OLTP and OLAP?

**Answer:**
ETL (Extract, Transform, Load) is the process of moving data from OLTP systems to OLAP systems. Data is extracted from transactional systems, transformed into an analytical format, and loaded into a data warehouse.

---

## 10. Why not run analytical queries directly on OLTP?

**Answer:**
Running analytical queries on OLTP can slow down transactional operations because:

- OLAP queries are resource-intensive  
- OLTP requires fast response times  

Separating systems ensures better performance and stability.

---

## 11. What is a data warehouse?

**Answer:**
A data warehouse is an OLAP system that stores historical, integrated, and structured data from multiple sources to support reporting and analysis.

---

## 12. What schema is used in OLAP systems?

**Answer:**
OLAP systems typically use:

- Star schema  
- Snowflake schema  

These schemas are optimized for fast querying and reporting.

---

## 13. What are ACID properties and where are they used?

**Answer:**
ACID stands for Atomicity, Consistency, Isolation, and Durability. These properties ensure reliable and accurate transactions and are critical in OLTP systems.

---

## 14. Which system is used in Power BI?

**Answer:**
Power BI works on OLAP-type systems. It consumes data from data warehouses or structured datasets designed for analysis.

---

## 15. Is OLTP raw data and OLAP a data warehouse?

**Answer:**
Not exactly.

OLTP is a transactional system that generates and stores real-time operational data. OLAP is an analytical system, often implemented as a data warehouse, where data is cleaned, transformed, and structured for reporting and analysis.

---

## 16. How are OLTP and OLAP connected?

**Answer:**
OLTP systems generate transactional data, which is extracted, transformed, and loaded (ETL) into OLAP systems like data warehouses. OLAP systems are then used for reporting, dashboards, and business insights.

---

## 17. How would you explain OLTP vs OLAP in your project?

**Answer:**
In my project, I primarily worked with OLAP systems. I loaded data into Power BI, created a star schema model, defined relationships, and built DAX measures for reporting. The source data likely came from OLTP systems, but my focus was on analytical processing.

---

## 🔥 Key One-Liner (Interview Gold)

OLTP runs the business, while OLAP helps the business make decisions.

---