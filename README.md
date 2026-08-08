# E-Commerce Customer Segmentation Using K-Means

## 📌 Project Overview

This project applies unsupervised machine learning to segment e-commerce customers into meaningful groups based on their annual income and spending behaviour.

K-Means clustering was used to identify customer segments and generate business insights that can support targeted marketing and customer engagement strategies.

---

## 🎯 Objectives

- Clean and preprocess the customer dataset.
- Perform exploratory data analysis.
- Select relevant features for customer segmentation.
- Standardize the selected features.
- Determine an appropriate number of clusters.
- Apply K-Means clustering.
- Analyze and visualize the resulting customer segments.
- Generate business recommendations from the clusters.

---

## 📊 Dataset

The dataset contains **1,000 customer records** and the following attributes:

| Feature | Description |
|---|---|
| CustomerID | Unique customer identifier |
| Gender | Customer gender |
| Age | Customer age |
| Annual Income (k$) | Annual income in thousands of dollars |
| Spending Score (1-100) | Customer spending behaviour score |

The dataset contained missing values but no duplicate records. Missing numerical values were handled using median imputation, while missing categorical values were handled using mode imputation.

---

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Plotly

---

## 🔬 Methodology

The project follows this workflow:

1. Data loading
2. Data inspection
3. Data cleaning
4. Exploratory Data Analysis
5. Feature selection
6. Feature scaling
7. Elbow Method
8. Silhouette Score analysis
9. K-Means clustering
10. Cluster profiling
11. Business interpretation
12. Interactive dashboard

### Features Used for Clustering

The primary clustering features were:

- Annual Income (k$)
- Spending Score (1-100)

`CustomerID` was excluded because it is an identifier, while `Gender` and `Age` were used for descriptive analysis and cluster profiling.

---

## 📈 Model Selection

Different values of K were evaluated using the Elbow Method and Silhouette Score.

The highest observed Silhouette Score was **0.580 at K=2**. However, the Elbow Method indicated a useful bend around the **4–5 cluster range**.

For this project, **K=5** was selected because it provided a more detailed and actionable customer segmentation.

---

## 👥 Customer Segments

The final K-Means model produced five customer segments:

| Cluster | Segment | Customers | Avg. Age | Avg. Income (k$) | Avg. Spending |
|---|---|---:|---:|---:|---:|
| 0 | Moderate Customers | 239 | 37.02 | 55.34 | 43.93 |
| 1 | High-Income Low Spenders | 136 | 65.08 | 106.91 | 5.26 |
| 2 | Young High Spenders | 151 | 28.68 | 31.03 | 68.85 |
| 3 | Affluent Low Spenders | 176 | 45.82 | 82.48 | 29.71 |
| 4 | Young Moderate Spenders | 298 | 29.61 | 34.06 | 53.12 |

---

## 💡 Business Insights

### High-Income Low Spenders
Customers in this group have the highest average income but the lowest spending score.

**Suggested strategy:** personalized offers, premium services and targeted engagement campaigns.

### Young High Spenders
These customers have relatively low income but the highest spending score.

**Suggested strategy:** loyalty programmes, youth-oriented campaigns and attractive promotions.

### Affluent Low Spenders
These customers have relatively high income but comparatively low spending.

**Suggested strategy:** premium offers and personalized marketing.

### Young Moderate Spenders
This is the largest customer segment.

**Suggested strategy:** retention campaigns, discounts and loyalty rewards.

### Moderate Customers
These customers show moderate income and spending behaviour.

**Suggested strategy:** regular promotions, loyalty benefits and personalized recommendations.

---

## 📊 Visualizations

The project includes:

- Customer segmentation scatter plot
- Elbow Method plot
- Silhouette Score analysis
- Cluster center visualization
- Customer count by segment
- Age vs Spending Score
- Gender distribution across clusters
- Interactive Plotly dashboard

---

## 📁 Repository Contents

```text
ecommerce-customer-segmentation/
│
├── customer_segmentation.ipynb
├── customers.csv
├── customer_segments.csv
└── README.md
