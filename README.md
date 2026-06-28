Customer Shopping Behavior Analysis
An end-to-end data analytics project analyzing 3,900 retail transactions to uncover customer spending patterns, product preferences, and loyalty behavior — spanning Python, SQL, and Power BI.
Problem Statement
A retail company needed to understand what drives purchases and repeat buying across demographics, product categories, and sales channels. The core question: how can consumer data be used to improve engagement and optimize marketing strategy?
What Was Built

Python (Pandas): Cleaned raw data — imputed 37 missing review ratings using category-level medians, engineered age_group and purchase_frequency_days features, removed redundant promo_code_used column, and loaded the cleaned dataset into PostgreSQL.
SQL (PostgreSQL): Wrote 10 business queries covering revenue by gender, customer segmentation (New/Returning/Loyal), discount dependency by product, subscription impact, shipping type comparison, and top products per category.
Power BI: Built an interactive dashboard with slicers for gender, subscription status, category, and shipping type — visualizing revenue by age group, category-level sales, and subscription split.

Key Insights

Male customers generated 2× the revenue of female customers despite similar average spend — driven by volume.
80% of customers qualify as "Loyal" (>10 previous purchases), yet only 27% are subscribed — a clear retention gap.
Express shipping users spend ~3.5% more on average than Standard users.
Hat, Sneakers, and Coat have the highest discount dependency (~49–50%), signaling margin risk.

Business Impact (Hypothetical)
Targeting the 73% non-subscribed loyal customers with a subscription incentive campaign could realistically increase subscription revenue by 30–40%, while reducing reliance on discounts for high-dependency products could recover 5–8% gross margin.
