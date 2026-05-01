# 📊 Customer Segmentation Analysis
## 📌 Problem Statement

Businesses often struggle to understand diverse customer behaviors, making it difficult to design targeted marketing strategies.
This project aims to analyze customer data and identify distinct customer segments based on income and spending patterns to enable better decision-making.

## 📂 Dataset Details
- Dataset: Mall Customers Dataset
- Total Records: 200 customers
- Features:
  - CustomerID – Unique customer identifier
  - Gender – Male/Female
  - Age – Customer age
  - Annual Income (k$) – Yearly income
  - Spending Score (1-100) – Customer spending behavior
- The dataset is clean, with:
  - No missing values
  - No duplicates
  - Balanced distribution across features

## ⚙️ Approach
1. Data Preprocessing
- Loaded dataset using pandas
- Checked for missing values and duplicates
- Encoded categorical variable (Gender) for analysis

2. Exploratory Data Analysis (EDA)
- Analyzed distribution of:
  - Annual Income
  - Spending Score
- Visualized relationships:
  - Income vs Spending Score
- Observed:
  - Wide variation in income and spending
  - No strong linear relationship
  - Presence of natural groupings
    
3. Customer Segmentation (K-Means Clustering)
- Selected features:
  - Annual Income
  - Spending Score
- Used Elbow Method to determine optimal clusters (K = 5)
- Applied K-Means clustering
- Visualized clusters and centroids

## 📈 Results

The analysis identified 5 distinct customer segments:

1. High Income – High Spending
  - Premium customers
  - High value for business
2. High Income – Low Spending
  - Potential customers
  - Opportunity for targeted marketing
3. Low Income – High Spending
  - Highly engaged customers
  - Responsive to offers
4. Low Income – Low Spending
  - Low-value segment
  - Minimal business impact
5. Medium Income – Medium Spending
  - Core customer base
  - Stable and consistent

## 🎯 Key Insight

Customer spending behavior is not solely dependent on income, highlighting the importance of behavioral segmentation over traditional demographic-based targeting.

## 🚀 Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 📌 Conclusion

This project demonstrates how clustering techniques can be used to uncover meaningful customer segments, enabling businesses to design personalized marketing strategies and improve customer engagement.
