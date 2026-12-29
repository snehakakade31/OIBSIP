# Customer Segmentation Analysis

## Project Overview
This project focuses on segmenting e-commerce customers based on their purchasing behavior using the RFM (Recency, Frequency, Monetary) analysis and K-Means clustering algorithm.

## Objective
To identify different customer groups and understand their purchasing patterns so businesses can develop targeted marketing strategies and improve customer retention.

## Dataset
- Dataset: UCI Online Retail Dataset
- Source: UCI Machine Learning Repository
- Original records: 541,909
- Columns: 8
- Cleaned records: 392,692
- Customers analyzed: 4,338

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Data Cleaning
- Removed records with missing CustomerID.
- Removed cancelled invoices.
- Removed transactions with non-positive quantities or prices.
- Removed duplicate records.
- Created a TotalAmount column using Quantity × UnitPrice.

## RFM Analysis
Three customer behavior features were calculated:

- Recency: Number of days since the customer's last purchase.
- Frequency: Number of unique invoices per customer.
- Monetary: Total amount spent by each customer during the dataset period.

The RFM features were standardized using StandardScaler.

## Clustering Method
K-Means clustering was applied to group customers based on their RFM values.

The Elbow Method was used to select 4 clusters.

## Cluster Results

| Cluster | Customers | Customer Segment |
|---|---:|---|
| 0 | 3,054 | Regular Customers |
| 1 | 1,067 | At-Risk Customers |
| 2 | 13 | Premium Customers |
| 3 | 204 | Loyal Customers |

## Business Insights
- Regular customers form the largest customer segment.
- At-risk customers have high recency and low purchase frequency.
- Premium customers have exceptionally high purchase frequency and spending.
- Loyal customers purchase frequently and have relatively high spending.

## Marketing Recommendations
- Regular Customers: Offer targeted promotions to encourage repeat purchases.
- At-Risk Customers: Send reactivation emails and special offers.
- Premium Customers: Provide VIP benefits and exclusive rewards.
- Loyal Customers: Offer loyalty rewards and personalized promotions.
- 
## Conclusion
RFM analysis and K-Means clustering helped identify four distinct customer segments. These insights can help businesses improve customer retention, personalize marketing campaigns, and build stronger customer relationships.
