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