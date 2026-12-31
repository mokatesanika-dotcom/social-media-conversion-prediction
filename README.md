# Social Media Ad Campaign Conversion Prediction

An end-to-end data science project that predicts customer conversion from digital marketing campaign data using Machine Learning, and presents insights through SQL analysis and an interactive Power BI dashboard.

## 📌 Project Overview

This project analyzes a digital marketing dataset of 8,000 customers to predict whether a customer will convert (make a purchase/take action) based on campaign engagement metrics, demographics, and behavioral data.

## 🛠️ Tools & Technologies

- **Python** (pandas, scikit-learn, imbalanced-learn) — Data cleaning, feature engineering, ML modeling
- **SQL** (SQLite) — Data storage and analytical queries
- **Power BI** — Interactive dashboard and data visualization
- **Excel** — Initial data exploration

## 📊 Dataset

- **Source:** Digital Marketing Campaign Dataset (Kaggle)
- **Size:** 8,000 rows, 20 columns
- **Key features:** Age, Income, Campaign Channel, Campaign Type, Ad Spend, Click Through Rate, Website Visits, Time on Site, Email Engagement, Previous Purchases, Loyalty Points
- **Target variable:** `Conversion` (0 = Not Converted, 1 = Converted)

## 🔍 Approach

1. **Data Cleaning & EDA** — Removed irrelevant columns, checked for missing values, encoded categorical variables
2. **Handling Class Imbalance** — The dataset was imbalanced (87.6% converted vs 12.4% not converted). Applied **SMOTE** to balance the training data
3. **Model Building** — Trained a **Random Forest Classifier** to predict conversion
4. **Evaluation** — Used precision, recall, and F1-score (not just accuracy) due to class imbalance
5. **Feature Importance** — Identified the top factors driving conversion
6. **SQL Analysis** — Loaded data into SQLite and ran queries to analyze conversion patterns by channel, gender, and campaign type
7. **Dashboard** — Built a Power BI dashboard with KPIs and visualizations for business stakeholders

## 📈 Results

| Metric | Before SMOTE | After SMOTE |
|---|---|---|
| Accuracy | 88.25% | 86.06% |
| Class 0 (Not Converted) Recall | 0.07 | 0.34 |
| Class 0 Precision | 0.78 | 0.42 |

**Key Insight:** After balancing the data, the model became significantly better at identifying customers who *wouldn't* convert — a 5x improvement in recall for the minority class, which is critical for targeted marketing decisions.

### Top Conversion Drivers (Feature Importance):
1. Time on Site
2. Ad Spend
3. Email Clicks
4. Click Through Rate
5. Previous Purchases

## 📊 Power BI Dashboard

The dashboard includes:
- KPI cards: Total Customers, Average Conversion Rate, Total Ad Spend
- Conversion rate by Campaign Channel
- Conversion trend by Age
- Actual vs Predicted conversion comparison (model performance)

## 📁 Repository Structure

```
├── digital_marketing_campaign_dataset.csv  # Original dataset
├── model_predictions.csv                   # Test set with model predictions
├── marketing_project.db                    # SQLite database
├── conversion_model.pkl                    # Saved trained model
├── conversion_prediction.ipynb             # Python analysis & ML notebook
├── dashboards.pbix                         # Power BI dashboard
└── README.md
```

## 💡 Business Recommendations

- Invest more in **referral marketing**, which showed the highest conversion rate among all channels
- Focus on **website engagement (Time on Site)** and **email engagement**, which were among the strongest predictors of conversion, along with Ad Spend
- Use the model to identify at-risk (non-converting) customers early and target them with personalized campaigns

## 👤 Author

Sanika Mokate

---
*This project was built as part of a data science portfolio to demonstrate skills in Python, SQL, and Power BI.*
