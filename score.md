Below is the **clear explanation of what a Behaviour Score is**, and **exactly how to calculate it for a customer** — with formulas, examples, and data points.

This is used in **Banking, Fintech, Credit systems, Telecom, and Customer 360 platforms**.

---

# ✅ **What Is a Behaviour Score?**

A **Behaviour Score** is a numerical score (usually 0–100 or 0–1000) that measures **how a customer behaves** financially or operationally based on patterns such as:

* How often they transact
* How predictable their patterns are
* Whether they exhibit risky or stable behaviour
* How they use different channels (web, mobile, in-branch)
* How frequently issues occur
* How responsive they are to communications
* How consistent their balances and payments are

It is **not** a credit score.
It is a **customer interaction and usage score**.

Used in:

* Customer 360 dashboards
* Fraud and risk detection
* Segmentation (VIP, Active, Dormant, At Risk)
* Support prioritization
* Personalization engines

---

# 🎯 **What Data Is Required?**

You can generate a behaviour score using the following inputs:

### **1. Transaction Behaviour**

* Number of transactions
* Frequency (daily/weekly/monthly)
* Spend pattern
* Merchant diversity
* Declined/failed transaction count
* High-value vs low-value transactions

### **2. Account Behaviour**

* Average balance
* Volatility of balance
* Overdraft usage
* Number of accounts active

### **3. Digital Behaviour**

* Login frequency
* Device changes
* Session duration
* App/web usage patterns

### **4. Service Interaction**

* Number of complaints
* SLA breaches
* Call center interactions
* Ticket severity & frequency

### **5. Risk Indicators**

* Suspicious events
* Rapid behaviour changes
* Password resets / failed logins

Use whichever data you have available.

---

# 🧮 **How to Calculate Behaviour Score (Simple Version)**

You standardize every metric → convert to 0–100 → assign weight → sum them.

### **Step 1: Normalize the metrics**

Example:

* Logins per month (0–50) → convert to 0–100
* Transactions per month (0–1000) → convert to 0–100
* Complaints per month (0–10) → convert to 0–100 (inverse)

Formula:

```
normalized_score = (value - min) / (max - min) * 100
```

---

### **Step 2: Assign weights**

Example (you can choose):

| Category               | Weight |
| ---------------------- | ------ |
| Transactions           | 40%    |
| Digital/Login Activity | 20%    |
| Complaints / Service   | 20%    |
| Risk Indicators        | 20%    |

---

### **Step 3: Calculate the weighted score**

```
Behaviour Score = 
  (Transactions_Score * 0.4) +
  (Activity_Score * 0.2) +
  (Service_Score * 0.2) +
  (Risk_Score * 0.2)
```

---

# 🧮 **Example (Complete Calculation)**

### Consider a customer:

* Transactions this month: **120**
* Logins: **25**
* Complaints: **1**
* Failed transactions: **5**

### Step 1: Normalize

Assume:

* Max transactions = 200
* Max logins = 50
* Max complaints = 10 (inverse)
* Max failed txns = 20 (inverse)

```
Transactions_Score = (120/200)*100 = 60
Activity_Score     = (25/50)*100  = 50
Service_Score      = (1/10)*100   = 90 (inverse: lower is better)
Risk_Score         = (5/20)*100   = 75 (inverse)
```

### Step 2: Weight & combine

```
Behaviour Score =
(60 * 0.4) + 
(50 * 0.2) + 
(90 * 0.2) + 
(75 * 0.2)

= 24 + 10 + 18 + 15
= **67**
```

### Final Behaviour Score = **67/100**

---

# 🎯 **Behaviour Score Tiers (You Can Display in 360 View)**

| Score  | Category                | Meaning                                |
| ------ | ----------------------- | -------------------------------------- |
| 80–100 | **Highly Engaged**      | Predictable, stable, profitable        |
| 60–79  | **Moderately Active**   | Good behaviour, normal activity        |
| 40–59  | **Inconsistent**        | Irregular activity, moderate risk      |
| 20–39  | **At Risk**             | Drop in behaviour, likely to churn     |
| 0–19   | **Dormant / High Risk** | Very low activity or negative patterns |

---

# 🧩 **If You Want a More Advanced Version**

I can generate:

### ✔ A **Machine-learning Behaviour Score Model**

– Logistic regression or random forest
– Features & weights
– Training method
– Scoring API

### ✔ A **SQL-based behaviour scoring script**

(Fast to deploy, zero ML needed)

### ✔ A **Customer 360 Behaviour Score Microservice API**

(Node.js, Python, Java)

### ✔ A **visual gauge chart** for PPT

(Behaviour score speedometer)

Just tell me what depth you need.
