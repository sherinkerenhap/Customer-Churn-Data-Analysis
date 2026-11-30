# Customer Churn Data Quality and Exploratory Analysis

## 📌 Project Overview
This project focuses on **Data Quality Assessment, Data Cleaning, and Exploratory Data Analysis (EDA)** using a synthetic Customer Churn dataset.

The main objective is to identify data quality issues, prepare a clean and analysis-ready dataset, and explore customer churn patterns to support better business decisions.

## 🎯 Objectives
- Understand the structure of the customer churn dataset.
- Identify missing values and duplicate records.
- Detect invalid and extreme values (outliers).
- Clean and validate the dataset.
- Perform Exploratory Data Analysis (EDA).
- Identify patterns related to customer churn.

## 📂 Dataset Information
- **Dataset Name:** Customer Churn Sample
- **Total Records:** 15
- **Total Columns:** 11

### Dataset Features
- CustomerID
- Gender
- Age
- TenureMonths
- SubscriptionType
- MonthlyCharges
- TotalCharges
- ContractType
- SupportTickets
- PaymentMethod
- Churn

## 🛠️ Tools and Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- GitHub

## 🔍 Data Quality Assessment

The following checks were performed:

| Quality Check | Result |
|---|---:|
| Total Records | 15 |
| Total Columns | 11 |
| Missing Values | 0 |
| Duplicate Rows | 0 |
| Duplicate Customer IDs | 0 |
| Invalid Age Values | 0 |
| Invalid Tenure Values | 0 |
| Invalid Monthly Charges | 0 |
| Invalid Support Tickets | 0 |
| Incorrect Total Charges | 0 |
| IQR Outliers Flagged | 0 |

## 🧹 Data Cleaning
- Created a copy of the original dataset.
- Checked and removed duplicate records, if any.
- Validated numerical columns.
- Checked TotalCharges against MonthlyCharges × TenureMonths.
- Verified missing values and duplicate records.
- Exported the cleaned dataset as a CSV file.

**Result:** The dataset contained no identified data quality issues requiring correction. No records were removed.

## 📊 Exploratory Data Analysis

The following visualizations were created:

1. Customer Churn Distribution
2. Churn by Contract Type
3. Churn by Subscription Type
4. Support Tickets vs Churn
5. Tenure vs Churn

### Key Findings
- Overall churn rate: **46.67%**
- Retention rate: **53.33%**
- Month-to-Month contract customers showed 100% churn in this sample.
- Customers who churned had a median of 4 support tickets, compared with 1 for retained customers.
- Churned customers had a shorter median tenure than retained customers.
- Enterprise customers showed no churn in this sample.

## 💡 Business Insights
- The sample suggests that Month-to-Month customers may need closer attention.
- Customer support experiences should be investigated.
- Early-stage customer retention may be worth improving.
- These findings are descriptive patterns, not proof of cause and effect.

## ⚠️ Limitations
- The dataset is synthetic and contains only 15 records.
- Results may not represent real-world customer behaviour.
- The analysis identifies
