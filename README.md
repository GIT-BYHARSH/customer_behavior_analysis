# 🛍️ Retail Customer Behavior & Shopping Trends Analytics

An end-to-end data analytics project analyzing **3,900+ retail transaction records** to uncover customer purchasing patterns, subscription trends, demographic insights, and revenue performance — with actionable business recommendations.

📁 **Dataset:** Retail Customer Shopping Behavior (Kaggle)  
🛠️ **Stack:** Python · PostgreSQL · Power BI

---

## 🧠 Project Overview

This project answers key business questions that retail companies care about:

- Who are our most valuable customers?
- Which product categories drive the most revenue?
- How do demographics (age, gender, location) affect purchase behavior?
- What is the impact of subscriptions and discounts on revenue?
- How can we improve customer retention?

---

## 🔍 Key Insights

| Insight | Finding |
|--------|---------|
| 📦 Total Records Analyzed | **3,900+ transactions (18 features)** |
| 💰 Total Revenue | **$233,000+** |
| 👑 Top Customer Segment | **Loyal Customers (3,116)** |
| 🏆 Top Revenue Age Group | **Young Adults ($62,143)** |
| 🔁 Returning Customers | **701** |
| 🆕 New Customers | **83** |

---

## 🛠️ Tech Stack

| Layer | Tools Used |
|-------|-----------|
| Data Cleaning & EDA | Python (Pandas, NumPy, Matplotlib, Seaborn) |
| Database & Querying | PostgreSQL (CTEs, Joins, Window Functions) |
| Dashboard & Reporting | Power BI (DAX, KPI Cards, Data Modeling) |
| Version Control | Git, GitHub |

---

## 📁 Project Structure

```
customer_behavior_analysis/
│
├── Retail_Customer_Analysis.ipynb   # EDA + data cleaning notebook
├── customer_shopping_behavior.csv   # Raw dataset
├── customer_behavior.db             # SQLite/PostgreSQL database
└── README.md
```

---

## 📊 What Was Done

### 1. Data Cleaning (Python)
- Loaded 3,900+ records with 18 features
- Resolved 37 missing values via median imputation
- Engineered new columns: `age_group` and `purchase_frequency_days`

### 2. SQL Analysis (PostgreSQL)
- Optimized data storage for efficient querying
- Wrote 10+ advanced SQL queries using CTEs, Joins, and Window Functions
- Extracted segment-level revenue and behavioral patterns

### 3. Power BI Dashboard
- Built interactive dashboard with KPI cards
- Covered 4 product categories
- Generated 5 actionable business recommendations for stakeholders

---

## 💡 Business Recommendations

1. **Focus retention efforts on Loyal customers** — they represent 80%+ of the base
2. **Target Young Adults** with premium products — highest revenue contributors
3. **Expand subscription program** — subscribers show higher purchase frequency
4. **Optimize discount strategy** — discounts impact margin without proportional revenue gain
5. **Stock high-demand categories** based on seasonal purchase trends

---

## ⚙️ How to Run

```bash
# 1. Clone the repo
git clone https://github.com/GIT-BYHARSH/customer_behavior_analysis.git
cd customer_behavior_analysis

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# 3. Open notebook
jupyter notebook Retail_Customer_Analysis.ipynb
```

---

## 👤 Author

**Harsh Kumar Gautam** — B.Tech CSE (AI & ML), ABES Engineering College  
📧 harshgautam1406@gmail.com | 💼 [LinkedIn](https://linkedin.com/in/harsh-gautam-analyst) | 💻 [GitHub](https://github.com/GIT-BYHARSH)
