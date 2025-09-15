Customer Behavior Analysis
📊 Overview
This project analyzes customer behavior data from an e-commerce dataset to uncover insights into purchasing patterns, customer satisfaction, and the impact of membership types on spending habits. The analysis includes data assessment, cleaning, and visualization to support data-driven decision-making.

📁 Dataset
File: e_commerce.csv

Rows: 350

Columns: 11

Features
Column Name	Description	Data Type
Customer ID	Unique identifier for each customer	Object
Gender	Gender of the customer	Object
Age	Age of the customer	Integer
City	City where the customer is located	Object
Membership Type	Type of membership (Gold, Silver, Bronze)	Object
Total Spend	Total amount spent by the customer	Float
Items Purchased	Number of items purchased	Integer
Average Rating	Average rating given by the customer	Float
Discount Applied	Whether a discount was applied	Boolean
Days Since Last Purchase	Days since the last purchase	Integer
Satisfaction Level	Customer satisfaction level	Object
🧹 Data Cleaning
The dataset was already fairly clean, but the following steps were taken:

Filled 2 missing values in the Satisfaction Level column using the mean.

Changed the data type of Customer ID from integer to object for correct representation.

📈 Key Visualizations
Customer Satisfaction Distribution:

Pie chart showing the proportion of Satisfied, Neutral, and Unsatisfied customers.

Total Spending by Membership Type and Satisfaction Level:

Box plot comparing spending habits across membership types and satisfaction levels.

🧠 Insights
The dataset is well-balanced with no duplicates and minimal missing values.

Gold members tend to spend more on average compared to Silver and Bronze members.

Satisfaction levels are distributed across all membership types, with noticeable spending differences between satisfied and unsatisfied customers.

🛠️ Tools Used
Python

Pandas – Data manipulation and analysis

NumPy – Numerical operations

Matplotlib – Basic plotting

Seaborn – Advanced statistical visualizations
