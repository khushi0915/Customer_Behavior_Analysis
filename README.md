🛍️ Customer Shopping Behavior Analysis

📌 Overview

This project analyzes customer shopping behavior using Python, PostgreSQL, and Power BI to uncover actionable business insights. The workflow includes data loading, exploratory data analysis (EDA), data cleaning, SQL-based business analysis, interactive dashboard development, and reporting.

The objective is to understand customer purchasing patterns, identify key business trends, and provide data-driven recommendations for improving sales, customer engagement, and marketing strategies. 

📂 Dataset

The dataset contains customer shopping transactions with information related to:

- Customer demographics
- Product categories
- Purchase amounts
- Payment methods
- Shipping types
- Discounts
- Review ratings
- Subscription status
- Purchase frequency

**Dataset Summary**

- Total Records: **3,900**
- Total Columns: **18**
- Missing Values: **37 (Review Rating column)** 



🛠️ Tools & Technologies

- **Python**
  - Pandas
  - NumPy
  
- **PostgreSQL**
- **Power BI**
- **Jupyter Notebook**
- **Gamma** (Presentation)
- **Git & GitHub**



## 📈 Project Workflow

### 1. Data Loading
- Imported dataset into Python using Pandas.
- Performed initial inspection of the data.

### 2. Exploratory Data Analysis (EDA)
- Checked dataset structure and summary statistics.
- Identified missing values.
- Explored distributions and relationships between variables.

### 3. Data Cleaning
- Handled missing values.
- Standardized column names.
- Performed feature engineering.
- Removed redundant fields.
- Prepared data for SQL analysis. 

### 4. SQL Analysis (PostgreSQL)
Performed business-focused SQL queries including:

- Revenue by gender
- High-value customers using discounts
- Top-rated products
- Shipping type comparison
- Subscriber vs non-subscriber analysis
- Customer segmentation
- Revenue by age group
- Product performance analysis
  
### 5. Power BI Dashboard
Built an interactive dashboard to visualize:

- Revenue trends
- Customer segmentation
- Product performance
- Subscription analysis
- Shipping insights
- Purchase behavior

### 6. Report & Presentation
- Created a detailed business analysis report.
- Designed a presentation using **Gamma** to communicate insights and recommendations.



## 📊 Dashboard Highlights

The dashboard provides interactive visualizations for:

- Revenue by Gender
- Top-Rated Products
- Customer Segmentation
- Subscription Impact
- Shipping Type Analysis
- High-Value Discount Users
- Strategic Business Recommendations 


## 🎯 Key Results

The analysis revealed several important insights:

- Female customers generated slightly higher revenue than male customers.
- Subscription customers contributed significantly higher spending.
- Express shipping customers had higher average purchase values.
- Customer segmentation helped identify loyal, returning, and new customers.
- Top-rated products can be prioritized for marketing campaigns.
- Targeted loyalty programs can improve customer retention. 


## 📁 Project Structure

```
Customer-Shopping-Behavior-Analysis/
│
├── data/
│   └── customer_shopping_behavior.csv
│
├── notebooks/
│   └── Customer_behavior_analysis.ipynb
│
├── sql/
│   └── customer_behavior_analysis.sql
│
├── dashboard/
│   └── customer_behavior_dashboard.pbix
│
├── report/
│   └── Customer Shopping Behavior Analysis.pdf
│
├── presentation/
│   └── Customer-Shopping-Behavior-Analysis.pptx
│
└── README.md
```

## 📌 Conclusion

This project demonstrates an end-to-end data analytics workflow, combining Python for data preparation, PostgreSQL for business analysis, Power BI for visualization, and professional reporting to generate actionable business insights. It showcases practical skills in data cleaning, SQL, dashboard development, and business storytelling.
