# Customer Segmentation using K-Means Clustering

A machine learning project that segments retail customers into distinct groups based on their **annual income** and **spending score**, using the K-Means clustering algorithm.

## 📌 Problem Statement

Create a K-Means clustering algorithm to group customers of a retail store based on their purchase history, so the business can design targeted marketing strategies for each segment.

## 📊 Dataset

**Mall Customer Segmentation Data** (Kaggle)
🔗 https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python

| Column | Description |
|---|---|
| CustomerID | Unique ID for each customer |
| Gender | Male / Female |
| Age | Customer's age |
| Annual Income (k$) | Customer's annual income in thousands of dollars |
| Spending Score (1-100) | Score assigned based on spending behavior |

200 customer records, no missing values.

## ⚙️ Methodology

1. **Feature Selection** — Used `Annual Income` and `Spending Score` as the clustering features (best represent purchasing behavior).
2. **Scaling** — Standardized features with `StandardScaler` since K-Means is distance-based.
3. **Elbow Method** — Ran K-Means for k = 1 to 10 and plotted inertia (WCSS) to find the optimal number of clusters.
4. **Model Training** — Fit K-Means with `k = 5`, the value identified from the elbow plot.
5. **Visualization** — Plotted the 5 clusters with their centroids.
6. **Interpretation** — Calculated average age, income, and spending score per cluster to profile each segment.

## 📈 Results

### Elbow Plot
![Elbow Plot](elbow_plot.png)

### Customer Clusters
![Customer Clusters](customer_clusters.png)

### Cluster Profiles

| Cluster | Avg Age | Avg Income (k$) | Avg Spending Score | Segment |
|---|---|---|---|---|
| 0 | 43 | 55 | 50 | Average customers |
| 1 | 33 | 87 | 82 | **High value** — high income, high spend |
| 2 | 25 | 26 | 79 | Young, low income, high spend |
| 3 | 41 | 88 | 17 | High income, low spend (cautious savers) |
| 4 | 45 | 26 | 21 | Budget-conscious, low spend |

**Business takeaway:** Cluster 1 represents the most valuable customers (worth retaining via loyalty programs); Cluster 3 has spending power that isn't being captured (target with promotions); Cluster 2 are price-insensitive young spenders (good for trend-driven marketing).

## 🗂️ Project Structure

```
customer_segmentation/
│
├── Mall_Customers.csv              # Raw dataset
├── customer_segmentation_kmeans.py # Main script
├── elbow_plot.png                  # Elbow method output
├── custo

## ▶️ How to Run

2. Install dependencies:
   ```bash
  
3. Run the script:
   ```bash

## 🛠️ Tech Stack

- Python
- pandas, numpy
- scikit-learn (KMeans, StandardScaler)
- matplotlib

## 📄 License

This project is for educational purposes as part of a course/internship task.
