# 🏦 Banking KPI SQL Queries (Complete Pack with Output)

---

# 📊 BFSI SQL KPIs – Production Grade (All 35)

---

Find customers whose balance is above average in their branch:
```sql
SELECT a1.customer_id,
       a1.branch_id,
       a1.balance
FROM accounts a1
WHERE balance > (
    SELECT AVG(a2.balance)
    FROM accounts a2
    WHERE a2.branch_id = a1.branch_id
);```

Or 

```sql
SELECT customer_id,
       branch_id,
       balance
FROM (
    SELECT customer_id,
           branch_id,
           balance,
           AVG(balance) OVER(PARTITION BY branch_id) avg_balance
    FROM accounts
) t
WHERE balance > avg_balance;
```

## 1. Total Deposits (TD)
**Full Form:** Total Deposits  
```sql
SELECT SUM(balance) AS total_deposits
FROM accounts
WHERE account_type = 'Savings';
```
**Why it matters:** Core funding source for banks

---

## 2. Total Loan Portfolio (TLP)
**Full Form:** Total Loan Portfolio  
```sql
SELECT SUM(loan_amount) AS total_loans
FROM loans;
```
**Why it matters:** Interest-earning assets

---

## 3. Loan-to-Deposit Ratio (LDR)
**Full Form:** Loan to Deposit Ratio  
```sql
SELECT total_loans * 100.0 / total_deposits AS ldr_percentage
FROM (
    SELECT 
        (SELECT SUM(loan_amount) FROM loans) AS total_loans,
        (SELECT SUM(balance) FROM accounts WHERE account_type='Savings') AS total_deposits
) t;
```
**Why it matters:** Liquidity risk

---

## 4. Non-Performing Assets Ratio (NPA)
**Full Form:** Non-Performing Assets  
```sql
SELECT 
    SUM(CASE WHEN days_past_due > 90 THEN loan_amount ELSE 0 END) * 100.0 
    / SUM(loan_amount) AS npa_ratio
FROM loans;
```
**Why it matters:** Credit risk

---

## 5. Customer Segmentation
**Full Form:** Balance-based Segmentation  
```sql
SELECT 
    customer_id,
    SUM(balance) AS total_balance,
    NTILE(4) OVER (ORDER BY SUM(balance) DESC) AS segment
FROM accounts
GROUP BY customer_id;
```
**Why it matters:** Identify high-value customers

---

## 6. Daily Transaction Volume (DTV)
**Full Form:** Daily Transaction Volume  
```sql
SELECT 
    DATE(transaction_date) AS txn_date,
    COUNT(*) AS total_transactions
FROM transactions
GROUP BY DATE(transaction_date);
```
**Why it matters:** Track usage

---

## 7. Fraud Detection (Anomaly)
**Full Form:** Statistical Outlier Detection  
```sql
SELECT *
FROM transactions
WHERE amount > (SELECT AVG(amount) + 3 * STDDEV(amount) FROM transactions)
   OR amount < (SELECT AVG(amount) - 3 * STDDEV(amount) FROM transactions);
```
**Why it matters:** Detect fraud

---

## 8. Average Revenue Per User (ARPU)
**Full Form:** Average Revenue Per User  
```sql
SELECT 
    SUM(fee_amount) * 1.0 / COUNT(DISTINCT customer_id) AS arpu
FROM transactions
WHERE status = 'Success';
```
**Why it matters:** Customer profitability

---

## 9. Default Rate (DR)
**Full Form:** Default Rate  
```sql
SELECT 
    COUNT(CASE WHEN status = 'Default' THEN 1 END) * 100.0
    / COUNT(*) AS default_rate
FROM loans;
```
**Why it matters:** Loan risk

---

## 10. Branch Performance
**Full Form:** Business Volume per Branch  
```sql
SELECT 
    branch_id,
    SUM(amount) AS total_business
FROM transactions
GROUP BY branch_id
ORDER BY total_business DESC;
```
**Why it matters:** Branch comparison

---

## 11. Retention Rate (RR)
**Full Form:** Retention Rate  
```sql
WITH last_txn AS (
    SELECT customer_id, MAX(transaction_date) AS last_txn_date
    FROM transactions
    GROUP BY customer_id
)
SELECT 
    COUNT(CASE WHEN last_txn_date >= CURRENT_DATE - INTERVAL '6 months' THEN 1 END)
    * 100.0 / COUNT(*) AS retention_rate
FROM last_txn;
```
**Why it matters:** Customer loyalty

---

## 12. Monthly Revenue (MR)
**Full Form:** Monthly Revenue  
```sql
SELECT 
    DATE_TRUNC('month', transaction_date) AS month,
    SUM(fee_amount) AS revenue
FROM transactions
WHERE status = 'Success'
GROUP BY DATE_TRUNC('month', transaction_date);
```
**Why it matters:** Revenue trends

---

## 13. SLA Compliance
**Full Form:** Service Level Agreement  
```sql
SELECT 
    COUNT(CASE WHEN processing_time <= sla_time THEN 1 END) * 100.0
    / COUNT(*) AS sla_compliance
FROM transactions;
```
**Why it matters:** Operational efficiency

---

## 14. Failure Rate
**Full Form:** Transaction Failure Rate  
```sql
SELECT 
    COUNT(CASE WHEN status = 'Failed' THEN 1 END) * 100.0
    / COUNT(*) AS failure_rate
FROM transactions;
```
**Why it matters:** System reliability

---

## 15. Dormant Accounts
```sql
WITH last_txn AS (
    SELECT account_id, MAX(transaction_date) AS last_txn_date
    FROM transactions
    GROUP BY account_id
)
SELECT COUNT(*) AS dormant_accounts
FROM last_txn
WHERE last_txn_date < CURRENT_DATE - INTERVAL '1 year';
```
**Why it matters:** Compliance + inactive funds

---

## 16. Top Customers
```sql
SELECT 
    customer_id,
    SUM(loan_amount) AS total_loan
FROM loans
GROUP BY customer_id
ORDER BY total_loan DESC
LIMIT 10;
```
**Why it matters:** High-value clients

---

## 17. Interest Income
```sql
SELECT SUM(interest_amount) AS total_interest_income
FROM loans;
```
**Why it matters:** Core revenue

---

## 18. New Customers
```sql
SELECT COUNT(*) AS new_customers
FROM customers
WHERE join_date >= CURRENT_DATE - INTERVAL '1 month';
```
**Why it matters:** Growth tracking

---

## 19. Repeat Customers
```sql
SELECT customer_id, COUNT(*) AS txn_count
FROM transactions
GROUP BY customer_id
HAVING COUNT(*) > 10;
```
**Why it matters:** Engagement

---

## 20. Average Balance (AB)
**Full Form:** Average Balance  
```sql
SELECT AVG(balance) AS avg_balance
FROM accounts;
```
**Why it matters:** Customer wealth

---

## 21. MoM Growth
**Full Form:** Month over Month Growth  
```sql
WITH monthly AS (
    SELECT DATE_TRUNC('month', transaction_date) AS month,
           SUM(fee_amount) AS revenue
    FROM transactions
    GROUP BY DATE_TRUNC('month', transaction_date)
)
SELECT 
    month,
    revenue,
    LAG(revenue) OVER (ORDER BY month) AS prev,
    (revenue - LAG(revenue) OVER (ORDER BY month)) * 100.0
    / LAG(revenue) OVER (ORDER BY month) AS mom_growth
FROM monthly;
```
**Why it matters:** Trend analysis

---

## 22. Churn Rate (CR)
```sql
WITH last_txn AS (
    SELECT customer_id, MAX(transaction_date) AS last_txn_date
    FROM transactions
    GROUP BY customer_id
)
SELECT 
    COUNT(CASE WHEN last_txn_date < CURRENT_DATE - INTERVAL '6 months' THEN 1 END)
    * 100.0 / COUNT(*) AS churn_rate
FROM last_txn;
```
**Why it matters:** Customer loss

---

## 23. Churn Risk
```sql
WITH last_txn AS (
    SELECT customer_id, MAX(transaction_date) AS last_txn_date
    FROM transactions
    GROUP BY customer_id
)
SELECT 
    customer_id,
    CASE 
        WHEN last_txn_date < CURRENT_DATE - INTERVAL '90 days' THEN 'High'
        WHEN last_txn_date < CURRENT_DATE - INTERVAL '60 days' THEN 'Medium'
        ELSE 'Low'
    END AS churn_risk
FROM last_txn;
```
**Why it matters:** Predict churn

---

## 24. Monthly Active Users (MAU)
**Full Form:** Monthly Active Users  
```sql
SELECT 
    DATE_TRUNC('month', transaction_date) AS month,
    COUNT(DISTINCT customer_id) AS active_users
FROM transactions
GROUP BY DATE_TRUNC('month', transaction_date);
```
**Why it matters:** Engagement

---

## 25. Customer Lifetime Value (CLTV)
**Full Form:** Customer Lifetime Value  
```sql
SELECT 
    customer_id,
    SUM(fee_amount) AS lifetime_value
FROM transactions
GROUP BY customer_id;
```
**Why it matters:** Long-term value

---

## 26. Transaction Growth
```sql
WITH txn_data AS (
    SELECT DATE_TRUNC('month', transaction_date) AS month,
           COUNT(*) AS total_txns
    FROM transactions
    GROUP BY DATE_TRUNC('month', transaction_date)
)
SELECT 
    month,
    total_txns,
    LAG(total_txns) OVER (ORDER BY month) AS prev,
    (total_txns - LAG(total_txns) OVER (ORDER BY month)) * 100.0
    / LAG(total_txns) OVER (ORDER BY month) AS growth
FROM txn_data;
```
**Why it matters:** Usage growth

---

## 27. Average Transaction Value (ATV)
**Full Form:** Average Transaction Value  
```sql
SELECT SUM(amount) * 1.0 / COUNT(*) AS avg_txn_value
FROM transactions
WHERE status = 'Success';
```
**Why it matters:** Spending behavior

---

## 28. Cross-Sell Ratio
```sql
-- Cross-Sell Ratio
-- Measures how many customers are using multiple products/services

SELECT 
    COUNT(CASE WHEN product_count > 1 THEN customer_id END) * 100.0
    / COUNT(*) AS cross_sell_ratio
FROM (
    SELECT 
        customer_id,
        COUNT(DISTINCT product_type) AS product_count
    FROM customer_products
    GROUP BY customer_id
) t;
```
**Why it matters:** Revenue expansion

---

## 29. Deposit Growth
```sql
WITH monthly AS (
    SELECT DATE_TRUNC('month', created_date) AS month,
           SUM(balance) AS deposits
    FROM accounts
    GROUP BY DATE_TRUNC('month', created_date)
)
SELECT 
    month,
    deposits,
    LAG(deposits) OVER (ORDER BY month) AS prev,
    (deposits - LAG(deposits) OVER (ORDER BY month)) * 100.0
    / LAG(deposits) OVER (ORDER BY month) AS growth
FROM monthly;
```
**Why it matters:** Funding growth

---

## 30. Loan Approval Rate (LAR)
**Full Form:** Loan Approval Rate  
```sql
SELECT 
    COUNT(CASE WHEN status = 'Approved' THEN 1 END) * 100.0
    / COUNT(*) AS approval_rate
FROM loan_applications;
```
**Why it matters:** Credit decisions

---

## 31. Loan Processing Time (LPT)
**Full Form:** Loan Processing Time  
```sql
SELECT 
    AVG(DATEDIFF(day, application_date, approval_date)) AS avg_processing_days
FROM loan_applications
WHERE approval_date IS NOT NULL;
```
**Why it matters:** Efficiency

---

## 32. Net Interest Margin (NIM)
**Full Form:** Net Interest Margin  
```sql
SELECT 
    (SUM(interest_income) - SUM(interest_expense)) * 100.0
    / SUM(earning_assets) AS nim
FROM financials;
```
**Why it matters:** Profitability

---

## 33. Cost-to-Income Ratio (CIR)
**Full Form:** Cost to Income Ratio  
```sql
SELECT 
    SUM(operating_cost) * 100.0 / SUM(total_income) AS cost_to_income_ratio
FROM financials;
```
**Why it matters:** Efficiency

---

## 34. Bounce Rate
```sql
SELECT 
    COUNT(CASE WHEN status = 'Failed' THEN 1 END) * 100.0
    / COUNT(*) AS bounce_rate
FROM transactions;
```
**Why it matters:** Failure tracking

---

## 35. Inactive Customers
```sql
SELECT COUNT(*) AS inactive_customers
FROM (
    SELECT customer_id
    FROM transactions
    GROUP BY customer_id
    HAVING MAX(transaction_date) < CURRENT_DATE - INTERVAL '30 days'
) t;
```
OR

```sql
WITH last_txn AS (
    SELECT customer_id, MAX(transaction_date) AS last_txn_date
    FROM transactions
    GROUP BY customer_id
)
SELECT COUNT(*) AS inactive_customers
FROM last_txn
WHERE last_txn_date < CURRENT_DATE - INTERVAL '3 months';
**Why it matters:** Reactivation campaigns
```
---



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

# 🏦 BFSI KPI QUERIES (WITH OUTPUT + IMPORTANCE)

---

## 🔹 1. FINANCIAL REPORTING

---

### ✅ KPI: Total Revenue, Cost & Profit

    SELECT 
    SUM(revenue) AS total_revenue,
    SUM(cost) AS total_cost,
    SUM(revenue - cost) AS profit
    FROM financials;

#### 🔹 Sample Output

| total_revenue | total_cost | profit |
|---------------|-----------|--------|
| 1,000,000     | 700,000   | 300,000 |

**Explanation:** Measures overall financial performance.

#### 🔹 Why this is important
If profit is low or negative, business sustainability is at risk  

**Example:**
- Revenue = 1M  
- Cost = 950K  
- Profit = very low → margin pressure  

---

### ✅ KPI: Profit Margin %

    SELECT 
    ROUND(SUM(revenue - cost) * 100.0 / SUM(revenue),2) AS profit_margin_pct
    FROM financials;

#### 🔹 Sample Output

| profit_margin_pct |
|------------------|
| 30.00            |

**Explanation:** Profitability efficiency.

#### 🔹 Why this is important
Low margin means inefficient cost management  

**Example:**
- Margin = 5% → weak profitability  
- Margin = 30% → strong business  

---

### ✅ KPI: Month-over-Month Revenue Growth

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

#### 🔹 Sample Output

| month   | revenue | prev_month | growth_pct |
|--------|--------|------------|------------|
| 2024-01 | 100000 | NULL       | NULL       |
| 2024-02 | 120000 | 100000     | 20.00      |

**Explanation:** Tracks financial growth.

#### 🔹 Why this is important
Declining growth signals business slowdown  

---

### ✅ KPI: Revenue Volatility (Risk Indicator)

    SELECT 
    DATE_FORMAT(transaction_date,'%Y-%m') month,
    STDDEV(revenue) AS revenue_volatility
    FROM financials
    GROUP BY month;

#### 🔹 Sample Output

| month   | revenue_volatility |
|--------|-------------------|
| 2024-01 | 15000             |

**Explanation:** Measures instability in revenue.

#### 🔹 Why this is important
High volatility = unstable business  

---

## 🔹 2. PORTFOLIO ANALYSIS

---

### ✅ KPI: Total Loan Portfolio Value

    SELECT 
    SUM(loan_amount) AS total_portfolio_value
    FROM loans;

#### 🔹 Sample Output

| total_portfolio_value |
|----------------------|
| 2,000,000            |

**Explanation:** Total exposure of bank.

#### 🔹 Why this is important
Higher exposure = higher overall risk  

---

### ✅ KPI: Portfolio Distribution by Loan Type

    SELECT 
    loan_type,
    SUM(loan_amount) AS total_amount
    FROM loans
    GROUP BY loan_type;

#### 🔹 Sample Output

| loan_type | total_amount |
|----------|--------------|
| Home     | 1,000,000    |
| Auto     | 500,000      |

**Explanation:** Portfolio diversification.

#### 🔹 Why this is important
Lack of diversification increases risk  

---

### ✅ KPI: Loan Portfolio Health by Status

    SELECT 
        status,
        COUNT(*) AS loans
    FROM loans
    GROUP BY status;

#### 🔹 Sample Output

| status   | loans |
|----------|-------|
| Active   | 500   |
| Closed   | 300   |
| Default  | 50    |

#### 🔹 Why this is important
High defaults indicate portfolio stress  

---

### ✅ KPI: Top 10% High-Value Customers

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

#### 🔹 Sample Output

| customer_id | total_loan | segment |
|-------------|-----------|---------|
| C101        | 500000    | 1       |

**Explanation:** Identifies high exposure customers.

#### 🔹 Why this is important
Top customers carry highest risk  

---

### ✅ KPI: Portfolio Concentration Risk

    SELECT 
    customer_id,
    SUM(loan_amount) exposure,
    ROUND(SUM(loan_amount) * 100.0 / SUM(SUM(loan_amount)) OVER(),2) contribution_pct
    FROM loans
    GROUP BY customer_id
    ORDER BY contribution_pct DESC;

#### 🔹 Sample Output

| customer_id | exposure | contribution_pct |
|-------------|----------|------------------|
| C101        | 500000   | 25.00            |
| C205        | 300000   | 15.00            |

**Explanation:** Detects concentration risk.

#### 🔹 Why this is important (Concentration Risk)
If one or few customers contribute a large %, it's risky  

**Example:**
- If 1 customer = 25% of portfolio  
- If they default → huge financial impact  

---

## 🔹 3. RISK ANALYSIS

---

### ✅ KPI: Default Rate %

    SELECT 
    ROUND(
    COUNT(CASE WHEN loan_status = 'Default' THEN 1 END) * 100.0 
    / COUNT(*),2
    ) AS default_rate_pct
    FROM loans;

#### 🔹 Sample Output

| default_rate_pct |
|------------------|
| 5.00             |

**Explanation:** Measures credit risk.

#### 🔹 Why this is important
Higher default rate = higher losses  

---

### ✅ KPI: Loan Amount Risk (Standard Deviation)

    SELECT 
    STDDEV(loan_amount) AS loan_risk_std_dev
    FROM loans;

#### 🔹 Sample Output

| loan_risk_std_dev |
|-------------------|
| 120000            |

**Explanation:** Measures variability in loan exposure.

#### 🔹 Why this is important
High variation = uneven risk distribution  

---

### ✅ KPI: High-Risk Loans (Z-Score)

    WITH stats AS (
    SELECT AVG(loan_amount) avg_val, STDDEV(loan_amount) std_val FROM loans
    )

    SELECT 
    loan_id,
    loan_amount,
    ROUND((loan_amount - avg_val)/std_val,2) AS risk_score
    FROM loans, stats
    WHERE ABS((loan_amount - avg_val)/std_val) > 2;

#### 🔹 Sample Output

| loan_id | loan_amount | risk_score |
|--------|-------------|-----------|
| L101   | 900000      | 2.5       |

**Explanation:** Detects abnormal/high-risk loans.

#### 🔹 Why this is important
Outliers can cause major financial loss  

---

### ✅ KPI: Risk Trend Over Time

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

#### 🔹 Sample Output

| month | defaults | prev | risk_trend |
|------|----------|------|------------|
| Jan  | 10       | NULL | Stable     |
| Feb  | 15       | 10   | Increasing Risk |

**Explanation:** Tracks risk pattern.

#### 🔹 Why this is important
Helps predict future risk trends  

---

## 🔹 4. LOAN PERFORMANCE ANALYSIS

---

### ✅ KPI: Loan Repayment Rate

    SELECT 
    ROUND(
    COUNT(CASE WHEN loan_status = 'Closed' THEN 1 END) * 100.0 
    / COUNT(*),2
    ) AS repayment_rate
    FROM loans;

#### 🔹 Sample Output

| repayment_rate |
|---------------|
| 80.00         |

**Explanation:** Measures successful repayments.

#### 🔹 Why this is important
Low repayment = high default risk  

---

### ✅ KPI: Average Loan Tenure

    SELECT 
    AVG(DATEDIFF(close_date, loan_date)) AS avg_tenure_days
    FROM loans
    WHERE loan_status = 'Closed';

#### 🔹 Sample Output

| avg_tenure_days |
|-----------------|
| 365             |

**Explanation:** Average loan duration.

#### 🔹 Why this is important
Helps understand customer repayment behavior  

---

### ✅ KPI: EMI Payment Trend (Moving Average)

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

#### 🔹 Sample Output

| month | total_payment | moving_avg |
|------|--------------|-----------|
| Jan  | 50000        | 50000     |
| Feb  | 60000        | 55000     |

**Explanation:** Tracks repayment trends.

#### 🔹 Why this is important
Detects improvement or decline in repayments  

---

### ✅ KPI: Delinquency Rate

    SELECT 
    ROUND(
    COUNT(CASE WHEN days_past_due > 30 THEN 1 END) * 100.0 
    / COUNT(*),2
    ) AS delinquency_rate
    FROM loans;

#### 🔹 Sample Output

| delinquency_rate |
|------------------|
| 8.00             |

**Explanation:** Measures overdue loans.

#### 🔹 Why this is important
Higher delinquency = early warning of defaults  

---

## 🔹 5. SLA METRICS

---

### ✅ KPI: Average Resolution Time

    SELECT 
    AVG(TIMESTAMPDIFF(HOUR, ticket_open_time, ticket_close_time)) AS avg_resolution_hours
    FROM support_tickets;

#### 🔹 Sample Output

| avg_resolution_hours |
|----------------------|
| 24                   |

**Explanation:** Service efficiency.

#### 🔹 Why this is important
Slow resolution impacts customer satisfaction  

---

### ✅ KPI: SLA Breach %

    SELECT 
    ROUND(
    COUNT(CASE WHEN resolution_time > sla_time THEN 1 END) * 100.0 
    / COUNT(*),2
    ) AS sla_breach_pct
    FROM support_tickets;

#### 🔹 Sample Output

| sla_breach_pct |
|----------------|
| 12.00          |

**Explanation:** Measures SLA violations.

#### 🔹 Why this is important
High SLA breaches reduce trust  

---

### ✅ KPI: Ticket Resolution Trend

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

#### 🔹 Sample Output

| day | tickets | prev | trend |
|----|--------|------|-------|
| 1  | 50     | NULL | Stable |
| 2  | 70     | 50   | Increase |

**Explanation:** Tracks workload trend.

#### 🔹 Why this is important
Helps manage support workload  

---

### ✅ KPI: First Response Time (FRT)

    SELECT 
    AVG(TIMESTAMPDIFF(MINUTE, ticket_open_time, first_response_time)) AS avg_frt_minutes
    FROM support_tickets;

#### 🔹 Sample Output

| avg_frt_minutes |
|-----------------|
| 30              |

**Explanation:** Customer responsiveness.

#### 🔹 Why this is important
Faster response improves customer experience  

---

# 🚀 FINAL INTERVIEW LINE

“I built BFSI KPI queries using SQL including financial reporting metrics, portfolio exposure analysis, risk KPIs using standard deviation and Z-score, loan performance tracking, and SLA monitoring using trend and time-based analysis.”

---

# 📊 Variance Analysis in Banking using SQL

Variance analysis = comparing **Actual vs Expected / Previous / Target values**

Used in banking for:
- Revenue tracking
- Loan performance
- Deposit growth
- Risk monitoring

---

# 🏦 1. Revenue Variance (Actual vs Target)

## 🎯 Objective:
Compare actual revenue with target revenue per branch/month

## 📌 Table:
branch_revenue

| branch_id | month | actual_revenue | target_revenue |
|----------|------|----------------|----------------|

---

## ✅ SQL Query: Revenue Variance

SELECT 
    branch_id,
    month,
    actual_revenue,
    target_revenue,
    (actual_revenue - target_revenue) AS variance,
    ROUND(
        (actual_revenue - target_revenue) * 100.0 / target_revenue, 2
    ) AS variance_pct
FROM branch_revenue;

---

## 📤 Sample Output:

| branch_id | month | actual_revenue | target_revenue | variance | variance_pct |
|----------|--------|----------------|----------------|----------|--------------|
| B101     | Jan    | 120000         | 100000         | 20000    | 20%          |
| B102     | Jan    | 90000          | 100000         | -10000   | -10%         |

---

## 💡 Why this is important:
- Helps track branch performance vs goals  
- Negative variance → underperformance  
- Positive variance → exceeding targets  

---

# 💳 2. Transaction Volume Variance (MoM)

## 🎯 Objective:
Compare current month transactions with previous month

## 📌 Table:
transactions

| txn_id | txn_date | amount |
|--------|----------|--------|

---

## ✅ SQL Query: Month-over-Month Variance

WITH monthly_txn AS (
    SELECT 
        DATE_TRUNC('month', txn_date) AS month,
        COUNT(*) AS total_txn
    FROM transactions
    GROUP BY DATE_TRUNC('month', txn_date)
)

SELECT 
    month,
    total_txn,
    LAG(total_txn) OVER (ORDER BY month) AS prev_month_txn,
    (total_txn - LAG(total_txn) OVER (ORDER BY month)) AS variance
FROM monthly_txn;

---

## 📤 Sample Output:

| month | total_txn | prev_month_txn | variance |
|------|----------|----------------|----------|
| Jan  | 5000     | NULL           | NULL     |
| Feb  | 6500     | 5000           | 1500     |

---

## 💡 Why this is important:
- Detects growth or drop in customer activity  
- Helps identify seasonal trends or issues  

---

# 🏦 3. Loan Portfolio Variance (Current vs Previous)

## 🎯 Objective:
Track change in total loan portfolio

## 📌 Table:
loans

| loan_id | disbursement_date | loan_amount |
|--------|-------------------|-------------|

---

## ✅ SQL Query: Portfolio Growth Variance

WITH monthly_loans AS (
    SELECT 
        DATE_TRUNC('month', disbursement_date) AS month,
        SUM(loan_amount) AS total_loan
    FROM loans
    GROUP BY DATE_TRUNC('month', disbursement_date)
)

SELECT 
    month,
    total_loan,
    LAG(total_loan) OVER (ORDER BY month) AS prev_loan,
    (total_loan - LAG(total_loan) OVER (ORDER BY month)) AS variance
FROM monthly_loans;

---

## 📤 Sample Output:

| month | total_loan | prev_loan | variance |
|------|-----------|----------|----------|
| Jan  | 5000000  | NULL     | NULL     |
| Feb  | 6000000  | 5000000  | 1000000  |

---

## 💡 Why this is important:
- Tracks loan book growth  
- Sudden spikes may indicate aggressive lending (risk)

---

# ⚠️ 4. NPA (Non-Performing Asset) Variance

## 🎯 Objective:
Compare bad loans month-over-month

## 📌 Table:
loan_status

| loan_id | month | status | loan_amount |
|--------|------|--------|-------------|

---

## ✅ SQL Query: NPA Variance

WITH npa_data AS (
    SELECT 
        month,
        SUM(CASE WHEN status = 'NPA' THEN loan_amount ELSE 0 END) AS npa_amount
    FROM loan_status
    GROUP BY month
)

SELECT 
    month,
    npa_amount,
    LAG(npa_amount) OVER (ORDER BY month) AS prev_npa,
    (npa_amount - LAG(npa_amount) OVER (ORDER BY month)) AS variance
FROM npa_data;

---

## 📤 Sample Output:

| month | npa_amount | prev_npa | variance |
|------|-----------|----------|----------|
| Jan  | 500000    | NULL     | NULL     |
| Feb  | 800000    | 500000   | 300000   |

---

## 💡 Why this is important:
- Rising NPA = higher credit risk  
- Critical KPI for banks  

---

# 💰 5. Deposit Growth Variance

## 🎯 Objective:
Track increase/decrease in deposits

## 📌 Table:
deposits

| account_id | date | deposit_amount |
|------------|------|----------------|

---

## ✅ SQL Query: Deposit Variance

WITH monthly_deposits AS (
    SELECT 
        DATE_TRUNC('month', date) AS month,
        SUM(deposit_amount) AS total_deposit
    FROM deposits
    GROUP BY DATE_TRUNC('month', date)
)

SELECT 
    month,
    total_deposit,
    LAG(total_deposit) OVER (ORDER BY month) AS prev_deposit,
    (total_deposit - LAG(total_deposit) OVER (ORDER BY month)) AS variance
FROM monthly_deposits;

---

## 📤 Sample Output:

| month | total_deposit | prev_deposit | variance |
|------|---------------|--------------|----------|
| Jan  | 10000000      | NULL         | NULL     |
| Feb  | 12000000      | 10000000     | 2000000  |

---

## 💡 Why this is important:
- Indicates bank liquidity growth  
- Helps treasury planning  

---

# 🧠 Interview Tip

#variance analysis

“What is variance analysis in banking?”

Variance analysis compares actual performance with targets or previous periods. It helps identify deviations in KPIs like revenue, loan portfolio, deposits, and NPAs. SQL window functions like LAG are used to calculate these differences for decision-making and risk monitoring.


#Trend Analysis
# 📈 Trend Analysis in Banking using SQL

Trend analysis = analyzing data over time to identify **patterns, growth, or decline**

Used in banking for:
- Revenue trends
- Transaction behavior
- Loan growth
- NPA trends
- Deposit patterns

---

# 🏦 1. Revenue Trend (Monthly)

## 🎯 Objective:
Analyze revenue growth over time

## 📌 Table:
branch_revenue

| branch_id | date | revenue |
|----------|------|---------|

---

## ✅ SQL Query: Monthly Revenue Trend

SELECT 
    DATE_TRUNC('month', date) AS month,
    SUM(revenue) AS total_revenue
FROM branch_revenue
GROUP BY DATE_TRUNC('month', date)
ORDER BY month;

---

## 📤 Sample Output:

| month | total_revenue |
|------|---------------|
| Jan  | 1000000       |
| Feb  | 1200000       |
| Mar  | 1500000       |

---

## 💡 Why this is important:
- Identifies growth or decline in revenue  
- Helps in financial planning and forecasting  

---

# 💳 2. Transaction Trend (Daily)

## 🎯 Objective:
Track daily transaction volume

## 📌 Table:
transactions

| txn_id | txn_date | amount |
|--------|----------|--------|

---

## ✅ SQL Query: Daily Transaction Trend

SELECT 
    txn_date,
    COUNT(*) AS total_txn,
    SUM(amount) AS total_amount
FROM transactions
GROUP BY txn_date
ORDER BY txn_date;

---

## 📤 Sample Output:

| txn_date | total_txn | total_amount |
|----------|----------|--------------|
| 01-Jan   | 200      | 500000       |
| 02-Jan   | 250      | 600000       |

---

## 💡 Why this is important:
- Detects spikes or drops in activity  
- Useful for fraud monitoring and operations  

---

# 🏦 3. Loan Disbursement Trend

## 🎯 Objective:
Analyze how loans are growing over time

## 📌 Table:
loans

| loan_id | disbursement_date | loan_amount |
|--------|-------------------|-------------|

---

## ✅ SQL Query: Monthly Loan Trend

SELECT 
    DATE_TRUNC('month', disbursement_date) AS month,
    SUM(loan_amount) AS total_loan
FROM loans
GROUP BY DATE_TRUNC('month', disbursement_date)
ORDER BY month;

---

## 📤 Sample Output:

| month | total_loan |
|------|------------|
| Jan  | 5000000    |
| Feb  | 7000000    |
| Mar  | 6500000    |

---

## 💡 Why this is important:
- Shows lending growth trends  
- Helps detect aggressive or slow lending periods  

---

# ⚠️ 4. NPA Trend

## 🎯 Objective:
Track bad loans over time

## 📌 Table:
loan_status

| loan_id | month | status | loan_amount |
|--------|------|--------|-------------|

---

## ✅ SQL Query: NPA Trend

SELECT 
    month,
    SUM(CASE WHEN status = 'NPA' THEN loan_amount ELSE 0 END) AS npa_amount
FROM loan_status
GROUP BY month
ORDER BY month;

---

## 📤 Sample Output:

| month | npa_amount |
|------|------------|
| Jan  | 500000     |
| Feb  | 800000     |
| Mar  | 900000     |

---

## 💡 Why this is important:
- Rising trend indicates increasing credit risk  
- Critical for risk monitoring  

---

# 💰 5. Deposit Trend

## 🎯 Objective:
Analyze deposit growth over time

## 📌 Table:
deposits

| account_id | date | deposit_amount |
|------------|------|----------------|

---

## ✅ SQL Query: Monthly Deposit Trend

SELECT 
    DATE_TRUNC('month', date) AS month,
    SUM(deposit_amount) AS total_deposit
FROM deposits
GROUP BY DATE_TRUNC('month', date)
ORDER BY month;

---

## 📤 Sample Output:

| month | total_deposit |
|------|---------------|
| Jan  | 10000000      |
| Feb  | 12000000      |
| Mar  | 15000000      |

---

## 💡 Why this is important:
- Indicates liquidity growth  
- Helps in treasury and fund management  

---

# 📊 6. Moving Average Trend (Advanced)

## 🎯 Objective:
Smooth fluctuations and identify real trend

## 📌 Table:
transactions

---

## ✅ SQL Query: 3-Month Moving Average

SELECT 
    DATE_TRUNC('month', txn_date) AS month,
    SUM(amount) AS total_amount,
    AVG(SUM(amount)) OVER (
        ORDER BY DATE_TRUNC('month', txn_date)
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ) AS moving_avg_3_month
FROM transactions
GROUP BY DATE_TRUNC('month', txn_date)
ORDER BY month;

---

## 📤 Sample Output:

| month | total_amount | moving_avg_3_month |
|------|--------------|--------------------|
| Jan  | 1000000      | 1000000            |
| Feb  | 1200000      | 1100000            |
| Mar  | 1500000      | 1233333            |

---

## 💡 Why this is important:
- Removes short-term fluctuations  
- Helps identify true trend direction  

---

# 🧠 Interview Tip

“What is trend analysis in banking?”

Trend analysis is used to analyze data over time to identify patterns such as growth, decline, or seasonality in KPIs like revenue, transactions, loans, deposits, and NPAs. SQL aggregations and window functions help track these trends for better forecasting and decision-making.