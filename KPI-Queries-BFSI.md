# 🏦 KPI Queries in SQL (BFSI - Banking, Financial Services, Insurance)

---

## 🧾 Overview
Advanced KPI queries using:
- Growth Rates
- Standard Deviation (Risk)
- Moving Average
- Trend Analysis
- Forecasting
- Percentile Segmentation

---

---

## financials
- transaction_id
- transaction_date
- revenue
- cost
- branch

---

## customers
- customer_id
- customer_name
- region
- join_date

---

## loans
- loan_id
- customer_id
- loan_amount
- loan_type
- interest_rate
- loan_date
- close_date
- loan_status
- days_past_due

---

## payments
- payment_id
- loan_id
- payment_date
- payment_amount

---

## support_tickets
- ticket_id
- customer_id
- ticket_open_time
- first_response_time
- ticket_close_time
- resolution_time
- sla_time
- status

---

## transactions
- txn_id
- customer_id
- txn_date
- txn_type
- amount

# 🏦 BFSI KPI QUERIES

---

## 🔹 1. FINANCIAL REPORTING

---

### ✅ KPI: Total Revenue, Cost & Profit
```sql
SELECT 
SUM(revenue) AS total_revenue,
SUM(cost) AS total_cost,
SUM(revenue - cost) AS profit
FROM financials;
```
**Explanation:** Measures overall financial performance.

---

### ✅ KPI: Profit Margin %
```sql
SELECT 
ROUND(SUM(revenue - cost) * 100.0 / SUM(revenue),2) AS profit_margin_pct
FROM financials;
```
**Explanation:** Profitability efficiency.

---

### ✅ KPI: Month-over-Month Revenue Growth
```sql
WITH monthly AS (
SELECT 
DATE_FORMAT(transaction_date,'%Y-%m') month,
SUM(revenue) revenue
FROM financials
GROUP BY month
)

SELECT 
month,
revenue,
LAG(revenue) OVER(ORDER BY month) prev_month,
ROUND((revenue - prev_month) * 100.0 / prev_month,2) AS growth_pct
FROM monthly;
```
**Explanation:** Tracks financial growth.

---

### ✅ KPI: Revenue Volatility (Risk Indicator)
```sql
SELECT 
DATE_FORMAT(transaction_date,'%Y-%m') month,
STDDEV(revenue) AS revenue_volatility
FROM financials
GROUP BY month;
```
**Explanation:** Measures instability in revenue.

---

---

## 🔹 2. PORTFOLIO ANALYSIS

---

### ✅ KPI: Total Loan Portfolio Value
```sql
SELECT 
SUM(loan_amount) AS total_portfolio_value
FROM loans;
```
**Explanation:** Total exposure of bank.

---

### ✅ KPI: Portfolio Distribution by Loan Type
```sql
SELECT 
loan_type,
SUM(loan_amount) AS total_amount
FROM loans
GROUP BY loan_type;
```
**Explanation:** Portfolio diversification.

---

### ✅ KPI: Loan Portfolio Health by Status
```sql
SELECT 
    status,
    COUNT(*) AS loans
FROM loans
GROUP BY status;
```

### ✅ KPI: Top 10% High-Value Customers
```sql
SELECT *
FROM (
SELECT 
customer_id,
SUM(loan_amount) total_loan,
NTILE(10) OVER(ORDER BY SUM(loan_amount) DESC) segment
FROM loans
GROUP BY customer_id
) t
WHERE segment = 1;
```
**Explanation:** Identifies high exposure customers.

---

### ✅ KPI: Portfolio Concentration Risk
```sql
SELECT 
customer_id,
SUM(loan_amount) exposure,
ROUND(SUM(loan_amount) * 100.0 / SUM(SUM(loan_amount)) OVER(),2) contribution_pct
FROM loans
GROUP BY customer_id
ORDER BY contribution_pct DESC;
```
**Explanation:** Detects concentration risk.

---

---

## 🔹 3. RISK ANALYSIS

---

### ✅ KPI: Default Rate %
```sql
SELECT 
ROUND(
COUNT(CASE WHEN loan_status = 'Default' THEN 1 END) * 100.0 
/ COUNT(*),2
) AS default_rate_pct
FROM loans;
```
**Explanation:** Measures credit risk.

---

### ✅ KPI: Loan Amount Risk (Standard Deviation)
```sql
SELECT 
STDDEV(loan_amount) AS loan_risk_std_dev
FROM loans;
```
**Explanation:** Measures variability in loan exposure.

---

### ✅ KPI: High-Risk Loans (Z-Score)
```sql
WITH stats AS (
SELECT AVG(loan_amount) avg_val, STDDEV(loan_amount) std_val FROM loans
)

SELECT 
loan_id,
loan_amount,
ROUND((loan_amount - avg_val)/std_val,2) AS risk_score
FROM loans, stats
WHERE ABS((loan_amount - avg_val)/std_val) > 2;
```
**Explanation:** Detects abnormal/high-risk loans.

---

### ✅ KPI: Risk Trend Over Time
```sql
WITH monthly AS (
SELECT 
DATE_FORMAT(loan_date,'%Y-%m') month,
COUNT(CASE WHEN loan_status = 'Default' THEN 1 END) defaults
FROM loans
GROUP BY month
)

SELECT 
month,
defaults,
LAG(defaults) OVER(ORDER BY month) prev,
CASE 
WHEN defaults > prev THEN 'Increasing Risk'
WHEN defaults < prev THEN 'Decreasing Risk'
ELSE 'Stable'
END AS risk_trend
FROM monthly;
```
**Explanation:** Tracks risk pattern.

---

---

## 🔹 4. LOAN PERFORMANCE ANALYSIS

---

### ✅ KPI: Loan Repayment Rate
```sql
SELECT 
ROUND(
COUNT(CASE WHEN loan_status = 'Closed' THEN 1 END) * 100.0 
/ COUNT(*),2
) AS repayment_rate
FROM loans;
```
**Explanation:** Measures successful repayments.

---

### ✅ KPI: Average Loan Tenure
```sql
SELECT 
AVG(DATEDIFF(close_date, loan_date)) AS avg_tenure_days
FROM loans
WHERE loan_status = 'Closed';
```
**Explanation:** Average loan duration.

---

### ✅ KPI: EMI Payment Trend (Moving Average)
```sql
WITH monthly AS (
SELECT 
DATE_FORMAT(payment_date,'%Y-%m') month,
SUM(payment_amount) total_payment
FROM payments
GROUP BY month
)

SELECT 
month,
total_payment,
AVG(total_payment) OVER(ORDER BY month ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) moving_avg
FROM monthly;
```
**Explanation:** Tracks repayment trends.

---

### ✅ KPI: Delinquency Rate
```sql
SELECT 
ROUND(
COUNT(CASE WHEN days_past_due > 30 THEN 1 END) * 100.0 
/ COUNT(*),2
) AS delinquency_rate
FROM loans;
```
**Explanation:** Measures overdue loans.

---

---

## 🔹 5. SLA METRICS (Service Level)

---

### ✅ KPI: Average Resolution Time
```sql
SELECT 
AVG(TIMESTAMPDIFF(HOUR, ticket_open_time, ticket_close_time)) AS avg_resolution_hours
FROM support_tickets;
```
**Explanation:** Service efficiency.

---

### ✅ KPI: SLA Breach %
```sql
SELECT 
ROUND(
COUNT(CASE WHEN resolution_time > sla_time THEN 1 END) * 100.0 
/ COUNT(*),2
) AS sla_breach_pct
FROM support_tickets;
```
**Explanation:** Measures SLA violations.

---

### ✅ KPI: Ticket Resolution Trend
```sql
WITH daily AS (
SELECT 
DATE(ticket_open_time) day,
COUNT(*) tickets
FROM support_tickets
GROUP BY day
)

SELECT 
day,
tickets,
LAG(tickets) OVER(ORDER BY day) prev,
CASE 
WHEN tickets > prev THEN 'Increase'
WHEN tickets < prev THEN 'Decrease'
ELSE 'Stable'
END AS trend
FROM daily;
```
**Explanation:** Tracks workload trend.

---

### ✅ KPI: First Response Time (FRT)
```sql
SELECT 
AVG(TIMESTAMPDIFF(MINUTE, ticket_open_time, first_response_time)) AS avg_frt_minutes
FROM support_tickets;
```
**Explanation:** Customer responsiveness.

---

---

# 🚀 FINAL INTERVIEW LINE

**“I built BFSI KPI queries using SQL including financial reporting metrics, portfolio exposure analysis, risk KPIs using standard deviation and Z-score, loan performance tracking, and SLA monitoring using trend and time-based analysis.”**