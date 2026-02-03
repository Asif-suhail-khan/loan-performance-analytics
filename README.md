# Loan Performance Analytics

---

## 1. What is this project about?
This project analyzes historical loan data to understand how loans are issued, how repayments are received, and where financial risk exists in the loan portfolio.

It focuses on core business KPIs such as loan volume, funded amounts, repayments, and loan quality (Good vs Bad loans).

---

## 2. Why is this analysis needed?
Financial institutions need continuous visibility into their lending business to answer questions like:
- Are loan applications increasing or decreasing?
- How efficiently is capital being deployed?
- Are borrowers paying back on time?
- Where is credit risk building up?

This project converts raw loan data into clear metrics and visual insights that support informed business decisions.

---

## 3. What data is used?
The analysis is based on a structured financial loan dataset.

### 3.1 Dataset Characteristics
- One record represents one loan
- Time-based analysis uses the loan issue date

### 3.2 Key Fields Used
- `id`
- `issue_date`
- `loan_amount`
- `total_payment`
- `loan_status`
- `int_rate`
- `dti`
- `term`
- `address_state`
- `emp_length`
- `purpose`
- `home_ownership`

---

## 4. What key business questions does this project answer?

### 4.1 How many loans are being applied for?
- Total Loan Applications
- Month-to-Date (MTD) Loan Applications

**Why this matters:**  
Shows overall demand and recent lending momentum.

---

### 4.2 How much money is being funded?
- Total Funded Amount
- Month-to-Date (MTD) Funded Amount

**Why this matters:**  
Indicates how much capital the institution is deploying.

---

### 4.3 How much money is coming back?
- Total Amount Received
- Month-to-Date (MTD) Amount Received

**Why this matters:**  
Helps track cash inflow and borrower repayment behavior.

---

### 4.4 How risky is the loan portfolio?
- Average Interest Rate
- Average Debt-to-Income (DTI) Ratio

**Why this matters:**  
Reflects borrower risk and overall cost of lending.

---

## 5. How are good loans and bad loans defined?

### 5.1 Loan Classification
- **Good Loans:** Fully Paid, Current
- **Bad Loans:** Charged Off

---

### 5.2 What metrics are analyzed for each loan type?

**Good Loans**
- Application count and percentage
- Total funded amount
- Total amount received

**Bad Loans**
- Application count and percentage
- Total funded amount
- Total amount received

**Why this matters:**  
Helps assess portfolio quality and credit risk exposure.

---

## 6. How are trends and patterns analyzed?

### 6.1 How does lending change over time?
- Monthly loan applications
- Monthly funded amount
- Monthly amount received

**Purpose:**  
Identify seasonality and long-term trends.

---

### 6.2 Which regions perform better or worse?
- Funded Amount by State

**Purpose:**  
Compare regional lending performance.

---

### 6.3 How do loan terms affect funding?
- Funded Amount by Loan Term

**Purpose:**  
Understand borrower preference for short vs long tenures.

---

### 6.4 Does employment stability matter?
- Funded Amount by Employment Length

**Purpose:**  
Analyze the impact of employment history on lending.

---

### 6.5 Why are loans taken?
- Funded Amount by Loan Purpose

**Purpose:**  
Identify major borrowing reasons.

---

### 6.6 Does home ownership influence lending?
- Funded Amount by Home Ownership Type

**Purpose:**  
Assess how ownership status relates to loan funding.

---

## 7. What tools are used?
- Python
- Pandas
- NumPy
- Matplotlib
- Plotly
- Pycharm

---

## 8. What are the key takeaways?
- Clear visibility into loan demand and funding trends
- Better understanding of repayment behavior
- Separation of healthy loans from risky loans
- Identification of regional and borrower-level risk patterns

---

## 9. Where can this analysis be used?
- Loan portfolio monitoring
- Credit risk assessment
- Financial performance reporting
- Business intelligence dashboards  
