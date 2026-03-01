# Customer-Shopping-Behavior-Dashboard

Project Overview:

This project focuses on analyzing customer shopping behavior using transactional data from 3,900 purchases across different product categories. The main objective of the project is to understand customer purchasing patterns, spending behavior, product preferences, and subscription trends. By analyzing these factors, businesses can make better strategic decisions related to marketing, product placement, and customer retention.

The project follows a complete data analytics workflow, including data cleaning, exploratory data analysis, database integration, SQL-based business analysis, and interactive visualization through Power BI.

Dataset Description:

The dataset contains 18 columns that capture customer demographics, purchase details, and shopping behavior. Important features include Age, Gender, Location, Subscription Status, Item Purchased, Category, Purchase Amount, Season, Size, Color, Discount Applied, Previous Purchases, Purchase Frequency, Review Rating, and Shipping Type.

During preprocessing, 37 missing values were identified in the Review Rating column and handled using median imputation based on product categories to maintain data consistency.

Data Processing and Analysis:

Data cleaning and preprocessing were performed using Python and the pandas library. The dataset was explored using summary statistics and structural checks. Column names were standardized, new features such as age groups and purchase frequency metrics were created, and redundant variables were removed.

After cleaning, the dataset was stored in MySQL, where SQL queries were used to answer key business questions. The analysis included revenue comparison by gender, identifying high-spending discount users, determining top-rated products, comparing shipping types, analyzing subscription behavior, and segmenting customers into New, Returning, and Loyal groups.

Power BI Dashboard:

An interactive Power BI dashboard was developed to visualize insights from the analysis. The dashboard presents key metrics such as revenue by demographics, product performance, customer segmentation, subscription trends, and discount impact. Interactive filters allow users to explore data dynamically and identify patterns easily.

Business Impact:

The insights generated from this project help businesses improve customer targeting, subscription strategies, product marketing, and loyalty programs, ultimately supporting data-driven decision making.
