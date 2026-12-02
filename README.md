<div align="center">

# E-Commerce Customer Intelligence

### Customer Segmentation and Purchasing Behavior Analysis Using RFM Analysis and K-Means Clustering

A machine learning project that segments customers based on purchasing behavior using **RFM (Recency, Frequency, Monetary) Analysis** and **K-Means Clustering**. The project transforms raw Amazon purchase transactions into actionable customer segments that can support personalized marketing, customer retention, and business decision-making.

<br>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![K-Means](https://img.shields.io/badge/K--Means-Clustering-4B8BBE?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

<br>

*Machine Learning • Customer Segmentation • Unsupervised Learning • RFM Analysis • Business Analytics*

</div>

---

## Project Overview

Understanding customer behavior is essential for businesses seeking to improve customer retention and maximize revenue. Rather than treating every customer the same, organizations can identify groups of customers with similar purchasing patterns and design targeted marketing strategies for each segment.

This project analyzes Amazon purchase transactions collected during **2022** and builds a complete customer segmentation pipeline. Customer purchasing behavior is summarized using RFM features and clustered using the K-Means algorithm. The resulting customer segments are interpreted and translated into business recommendations.

---

## Objectives

- Analyze customer purchasing behavior from Amazon transaction data.
- Perform exploratory data analysis to identify purchasing trends.
- Engineer customer-level RFM features.
- Apply K-Means clustering for customer segmentation.
- Evaluate the optimal number of customer segments.
- Visualize customer groups using Principal Component Analysis (PCA).
- Generate business insights and marketing recommendations.

---

## Dataset

This project uses the **Amazon Purchases Dataset** from the **Open e-commerce 1.0: Five years of crowdsourced U.S. Amazon purchase histories with user demographics** dataset published through Harvard Dataverse.

Only the **`amazon-purchases.csv`** file is used in this project.

**Dataset Source**

- Harvard Dataverse
- Dataset: Open e-commerce 1.0: Five years of crowdsourced U.S. Amazon purchase histories with user demographics
- DOI: 10.7910/DVN/YGLYDY

https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/YGLYDY

### Dataset Features

| Feature | Description |
|---------|-------------|
| Order Date | Date of purchase |
| Purchase Price Per Unit | Price per purchased item |
| Quantity | Number of items purchased |
| Shipping Address State | Customer shipping state |
| Title | Product title |
| ASIN/ISBN (Product Code) | Product identifier |
| Category | Product category |
| Survey ResponseID | Unique customer identifier |


---

# Workflow

```text
Raw Transaction Data
        │
        ▼
Data Cleaning
        │
        ▼
Exploratory Data Analysis
        │
        ▼
RFM Feature Engineering
        │
        ▼
Feature Scaling
        │
        ▼
K-Means Clustering
        │
        ▼
Cluster Evaluation
(Elbow Method + Silhouette Score)
        │
        ▼
PCA Visualization
        │
        ▼
Business Insights
```

---

# Exploratory Data Analysis

Exploratory analysis was conducted to understand customer purchasing behavior and sales patterns before segmentation.

The analysis includes:

- Monthly sales trend
- Monthly order volume
- Revenue by product category
- Top-selling products
- Revenue by shipping state
- Customer spending distribution
- Purchase quantity distribution

### Example Visualizations


![Monthly Sales Trend 2022](figures/eda/monthly_sales_trend_2022.png)
![Monthly Order Volume 2022](figures/eda/monthly_order_volume_2022.png)
![Top Product Categories](figures/eda/top_10_product_categories_revenue_2022.png)
![Top Products by Revenue](figures/eda/top_10_products_revenue_2022.png)


---

# Feature Engineering

Customer-level features were created using the RFM framework.

| Feature | Description |
|---------|-------------|
| Recency | Number of days since the customer's last purchase |
| Frequency | Total number of purchases |
| Monetary | Total customer spending |

These features summarize purchasing behavior and serve as input for customer segmentation.

---

# Customer Segmentation

Customer segmentation was performed using **K-Means Clustering**.

Before training:

- Features were standardized using StandardScaler.
- The Elbow Method was used to identify the optimal number of clusters.
- Silhouette Score was used to validate clustering quality.

## Optimal Number of Clusters

Both evaluation methods indicated that **three customer segments** provided the best clustering performance.

### Model Evaluation

![Elbow Method Figure](figures/modeling/elbow_method.png)

![Silhouette Score Figure](figures/modeling/silhouette_scores.png)

---

# Customer Segments

The clustering model identified three meaningful customer groups.

| Segment | Characteristics |
|---------|-----------------|
| High-Value Customers | Recent purchasers with high purchase frequency and high spending |
| Regular Customers | Active customers with moderate purchase frequency and spending |
| At-Risk Customers | Customers with infrequent purchases and long periods of inactivity |

![Customer Segment Distriution](figures/customer_segment_distribution.png)

---

# PCA Visualization

Principal Component Analysis (PCA) was used to project the three-dimensional RFM feature space into two dimensions for visualization.

The first two principal components explain **95.14%** of the total variance, indicating that the visualization preserves most of the information contained in the original RFM features.


![PCA Customer Segmentation](figures/modeling/pca_customer_segments.png)


---

# Business Insights

### High-Value Customers

- Highest purchase frequency
- Highest spending
- Most recent purchases

Recommended actions:

- Loyalty rewards
- VIP memberships
- Exclusive promotions
- Personalized recommendations

---

### Regular Customers

- Consistent purchasing behavior
- Moderate spending
- Strong engagement potential

Recommended actions:

- Cross-selling
- Seasonal promotions
- Product recommendations

---

### At-Risk Customers

- Long time since last purchase
- Lowest spending
- Lowest purchase frequency

Recommended actions:

- Win-back campaigns
- Discount incentives
- Personalized email marketing
- Re-engagement promotions

---

# Technologies Used

### Programming

- Python

### Data Analysis

- Pandas
- NumPy

### Visualization

- Matplotlib

### Machine Learning

- Scikit-learn

### Development Environment

- Jupyter Notebook

---

# Results

The project successfully developed a customer segmentation pipeline capable of identifying distinct purchasing behaviors using RFM analysis and K-Means clustering.

Key outcomes include:

- Complete customer segmentation workflow
- Three interpretable customer segments
- PCA visualization with **95.14% explained variance**
- Business-ready customer insights
- Marketing strategy recommendations

---

# Future Improvements

Potential future enhancements include:

- Customer segment prediction using Random Forest or XGBoost
- Interactive dashboard using Streamlit
- Automated segmentation pipeline
- Customer lifetime value prediction
- Recommendation system integration
- Time-based customer behavior analysis

---

# Installation

```bash
git clone https://github.com/juliaverzosa/ecommerce-customer-intelligence.git

cd ecommerce_customer_intelligence

pip install -r requirements.txt
```

---

# Usage

Run the notebooks in numerical order:

```text
data_understanding.ipynb

↓

data_cleaning.ipynb

↓

eda.ipynb

↓

rfm_feature_engineering.ipynb

↓

customer_segmentation.ipynb

↓

customer_insights.ipynb
```

---
