# 🛍️ Customer Shopping Behavior Analysis

An end-to-end data analytics project analyzing 3,900 retail transactions to uncover customer spending patterns, segment behavior, and revenue drivers using Python, PostgreSQL, and Power BI.

---

## 📊 Dashboard Preview

<img width="1419" height="809" alt="Customer_Shopping_Behavior_Analysis" src="https://github.com/user-attachments/assets/3a7e2c82-b944-4003-af67-0848d28dc42f" />


---

## 🔍 Key Insights

- **Male customers generate 2x more revenue** ($157,890 vs $75,191) despite both genders having similar average purchase amounts — indicating a volume difference, not spending power
- **73% of customers are unsubscribed**, yet subscribers and non-subscribers spend nearly the same ($59.49 vs $59.87 avg) — subscriptions aren't driving higher spend, suggesting the loyalty program needs restructuring
- **80% of customers are Loyal** (11+ purchases), meaning retention is strong but new customer acquisition is critically weak — only 83 new customers in the dataset
- **Young Adults contribute the highest revenue** ($62,143), making them the primary target demographic
- **Express shipping users spend $2 more on average** than Standard — a signal that higher-intent buyers prefer faster delivery
- **Hat, Sneakers, and Coat** have ~50% discount dependency — these products may be unsellable at full price

## 🛠️ Tech Stack

Python · PostgreSQL · Power BI · Pandas · SQLAlchemy

## 📁 Repository Structure

```
├── Customer_Shopping_Behaviour_Analysis.ipynb   # Data cleaning & EDA
├── customers.sql                                 # 10 business queries
├── Customer_Shopping_Behavior_Analysis.pdf       # Full project report
├── Customer_Shopping_Behavior_Analysis.png       # Power BI dashboard
└── customer_shopping_behavior.csv                # Raw dataset
```

## 💡 Business Impact

Implementing the findings — targeted acquisition campaigns for new customers, restructured subscription incentives, and discount caps on high-dependency products — could realistically improve new customer conversion by 15–20% and reduce unnecessary discount spend by 10%.
