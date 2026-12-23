Customer Shopping Behavior Analysis

An end-to-end data analytics project using Python, PostgreSQL and Power BI to turn 3,900 purchase records into business recommendations.

📌 Overview

This project explores spending patterns, customer segments, product preferences and subscription behavior. It covers the full workflow:

Data cleaning (Python) → Business analysis (SQL) → Visualization (Power BI) → Recommendations

📂 Dataset

3,900 rows and 18 columns of customer transactions.

Group	Features
Demographics	Age, Gender, Location, Subscription Status
Purchase details	Item, Category, Amount, Season, Size, Color
Shopping behavior	Discounts, Promo Codes, Previous Purchases, Frequency, Review Rating, Shipping Type

Data quality: 37 missing values in Review Rating.

🛠️ Tools and Skills
Tool	Used for
Python (pandas)	Cleaning, exploration, feature engineering
PostgreSQL (SQL)	Answering 10 business questions
Power BI	Interactive dashboard
🔄 Process
Filled missing review ratings with the median rating of each product category
Renamed columns to snake_case
Created age_group and purchase_frequency_days features
Dropped promo_code_used after a redundancy check against discount_applied
Loaded the cleaned data into PostgreSQL for analysis
📊 Dashboard

Customer Behavior Dashboard

The dashboard shows customer count, average purchase amount, average rating, subscription split, and revenue and sales by category and age group. It can be filtered by subscription status, gender, category and shipping type.

💡 Key Results
Area	Finding
Revenue	$233,081 total, with a $59.76 average purchase
Gender	Male customers generated $157,890 (68%) and female customers $75,191 (32%)
Age	Young Adults contributed the most ($62,143), though all four age groups were close
Subscriptions	Only 27% of customers subscribe, and their average spend is similar to non-subscribers ($59.49 vs $59.87)
Repeat buyers	27.6% of customers with more than 5 purchases subscribe, about the same as the overall rate
Loyalty	80% of customers (3,116) fall in the Loyal segment
Ratings	Gloves (3.86), Sandals (3.84) and Boots (3.82) are rated highest
Discounts	Hats (50%), Sneakers (49.7%) and Coats (49.1%) have the highest share of discounted purchases
Discount users	839 discounted purchases were still above the average amount
Shipping	Express orders average $60.48 vs $58.46 for Standard
🎯 Business Recommendations
Boost subscriptions: offer exclusive benefits, since most repeat buyers have not subscribed.
Strengthen loyalty: reward repeat buyers and move Returning customers into the Loyal segment.
Review the discount policy: balance sales growth against margins.
Position products: feature top-rated and best-selling items in campaigns.
Target marketing: focus on high-revenue age groups and express-shipping users.
▶️ How to Run

Prerequisites: Python 3, Jupyter Notebook, PostgreSQL and Power BI Desktop.

Clone the repository
bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
Install the Python libraries
bash
pip install pandas sqlalchemy psycopg2-binary jupyter
Create a PostgreSQL database
sql
CREATE DATABASE customer_behavior;
Run the notebook after updating the database credentials in it
bash
jupyter notebook customer_behavior_analysis.ipynb
Run the queries in customer_behavior_queries.sql using pgAdmin or psql.
Open customer_behavior_dashboard.pbix in Power BI Desktop.
