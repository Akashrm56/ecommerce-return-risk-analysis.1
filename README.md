# ecommerce-return-risk-analysis.1
End-to-End E-Commerce Return Risk Analysis using Python, Machine Learning, and Power BI Dashboard.
🛒 E-Commerce Return Risk Analysis using Python, Machine Learning & Power BI

## Project Overview

This project is an end-to-end Data Analytics and Machine Learning solution developed to analyze customer product return behavior in an e-commerce business.

The project covers the complete analytics workflow, including data cleaning, exploratory data analysis (EDA), machine learning model development, and interactive dashboard creation using Power BI.

The objective is to identify patterns behind product returns, evaluate business performance, predict return risk, and provide actionable insights that can help reduce return rates and improve profitability.

---

# 🎯 Project Objectives

- Analyze overall e-commerce sales and return trends.
- Identify product categories with the highest return rates.
- Analyze return patterns across different regions.
- Understand customer return reasons.
- Study the relationship between discounts, profit margins, shipping costs, and returns.
- Build machine learning models to predict whether an order is likely to be returned.
- Develop an interactive Power BI dashboard for business decision-making.

---

# 🛠️ Tools & Technologies Used

| Technology | Purpose |
|------------|----------|
| Python | Data Analysis & Machine Learning |
| Pandas | Data Cleaning & Manipulation |
| NumPy | Numerical Computations |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Scikit-Learn | Machine Learning Models |
| Power BI | Interactive Dashboard |
| Jupyter Notebook | Development Environment |

---

# 📂 Dataset Information

The dataset contains approximately *35,000 e-commerce transactions* with information such as:

- Order ID
- Product Category
- Region
- Customer Age
- Customer Gender
- Product Price
- Quantity
- Discount
- Shipping Cost
- Profit Margin
- Payment Method
- Return Status
- Return Reason
- Order Date
- Delivery Date

---

# 📊 Data Cleaning & Preprocessing

The following preprocessing steps were performed before analysis:

- Removed duplicate records.
- Checked and handled missing values.
- Converted date columns into datetime format.
- Created additional features:
  - Delivery Days
  - Order Month
  - Order Quarter
  - Order Year
- Converted categorical variables using One-Hot Encoding.
- Prepared the dataset for machine learning.

---

# 📈 Exploratory Data Analysis (EDA)

Several business questions were answered through visualization.

### Sales & Return Analysis

- Return Distribution
- Return Rate by Product Category
- Return Rate by Region
- Return Rate by Payment Method

### Customer Analysis

- Customer Age Distribution
- Customer Gender Distribution

### Business Analysis

- Return Reasons
- Discount vs Return Relationship
- Average Profit Margin by Category
- Average Shipping Cost by Region

---

# 🤖 Machine Learning

The objective was to predict whether an order will be returned.

## Models Used

### Logistic Regression

A baseline classification model was trained.

*Accuracy:* *94.48%*

Since the dataset was highly imbalanced, a balanced Logistic Regression model was also trained.

Balanced Model Accuracy:

*54.32%*

---

### Random Forest Classifier

Random Forest was trained to improve prediction performance.

*Accuracy:* *94.12%*

Feature Importance analysis was performed to identify the variables contributing most to return prediction.

Top important features included:

- Profit Margin
- Shipping Cost
- Product Price
- Customer Age
- Discount

---

# 📊 Business Insights

The analysis generated several important insights:

- Fashion products have the highest return rate.
- Electronics generate the highest average profit margin.
- East region records the highest percentage of returned orders.
- Slow delivery contributes the least to returns.
- Profit Margin and Shipping Cost are among the strongest predictors of product returns.
- Customer demographics and discounts also influence return behavior.

---

# 📉 Power BI Dashboard

An interactive dashboard was created to visualize business performance.

### Dashboard KPIs

- Total Orders
- Total Revenue
- Total Returns
- Return Rate (%)
- Average Profit Margin
- Average Shipping Cost

### Interactive Filters

- Product Category
- Region
- Payment Method
- Return Status

### Dashboard Visualizations

- Return Rate by Category
- Return Rate by Region
- Total Returns by Return Reason
- Average Profit Margin by Category

The dashboard allows users to interactively explore return trends and business performance.

---

# 📁 Project Structure


ecommerce-return-risk-analysis/

│
├── Dataset/
│   └── Kaggle_Ecommerce_Data.csv
│
├── Notebook/
│   └── ecommerce_return_analysis.ipynb
│
├── Dashboard/
│   └── ecommerce_return_dashboard.pbix
│
├── Screenshots/
│   ├── dashboard.png
│   ├── return_rate_category.png
│   ├── return_rate_region.png
│   ├── return_distribution.png
│   ├── feature_importance.png
│   └── random_forest_confusion_matrix.png
│
├── high_risk_products.csv
├── requirements.txt
└── README.md


---

# 📸 Dashboard Preview

> (Add your Power BI dashboard screenshot here after uploading it to GitHub.)

Example:


Screenshots/dashboard.png


---

# 📌 Future Improvements

Possible enhancements include:

- Hyperparameter tuning
- XGBoost Classifier
- LightGBM Model
- SHAP Explainability
- Streamlit Web Application
- Deployment using Flask or FastAPI
- Real-time dashboard integration

---

# 🚀 Key Learning Outcomes

This project demonstrates practical experience in:

- Data Cleaning
- Exploratory Data Analysis
- Feature Engineering
- Data Visualization
- Machine Learning
- Classification Models
- Business Intelligence
- Dashboard Design
- Business Insight Generation

---

# 👨‍💻 Author

*Akash Mandal*

Aspiring Data Analyst

### Skills

- Python
- SQL
- Excel
- Power BI
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
