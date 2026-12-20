
# Customer Segmentation & Market Intelligence
### Unsupervised Machine Learning | Python | Scikit-learn | PCA

How can businesses understand customer spending behaviour and identify meaningful customer groups?

This project explores customer segmentation using unsupervised machine learning. Using the Mall Customers dataset, I performed exploratory data analysis, applied three clustering algorithms, experimented with DBSCAN parameters, and evaluated the final models to identify useful customer patterns.

The objective was not just to create clusters, but to understand what those groups represent and how businesses can use them for targeted marketing strategies.

---

## Project Overview

The project follows an end-to-end machine learning workflow:

- Data understanding and quality checks
- Exploratory Data Analysis (EDA)
- Feature selection and standardization
- K-Means clustering
- Agglomerative Hierarchical Clustering
- DBSCAN clustering and parameter tuning
- Principal Component Analysis (PCA)
- Model evaluation and comparison
- Customer behaviour interpretation
- Business recommendations

## Dataset Information

The Mall Customers dataset contains 200 customer records and five original columns.

| Feature | Description |
|---|---|
| CustomerID | Unique customer identifier |
| Gender | Customer gender |
| Age | Customer age |
| Annual Income (k$) | Annual income in thousands |
| Spending Score (1-100) | Spending behaviour score |

### Data Preparation

- Checked duplicate records and missing values.
- Removed the CustomerID column before clustering.
- Encoded categorical gender information for numerical analysis.
- Standardized numerical features before distance-based clustering.
- Retained the original dataset for meaningful interpretation.

## Exploratory Data Analysis

EDA was performed to understand customer demographics, income distribution, spending behaviour, and relationships between numerical features.

### 1. Customer Feature Distributions

![EDA Distributions](images/01_eda_distributions.png)

### 2. Correlation Analysis

![Correlation Heatmap](images/02_correlation_heatmap.png)

### 3. Annual Income vs Spending Score

![Income vs Spending](images/03_income_spending.png)

**Key observations:**

- Customer income alone does not explain spending behaviour.
- Customers with similar income levels can have different spending scores.
- Spending behaviour varies across age groups.
- The income and spending relationship provides useful information for customer segmentation.

## K-Means Clustering

K-Means was implemented using Annual Income and Spending Score.

The Elbow Method was used to examine the suitable number of clusters. Five clusters were selected for the customer segmentation experiment.

### Elbow Method

![Elbow Method](images/04_elbow_method.png)

### K-Means Customer Segments

![K-Means Clusters](images/05_kmeans_clusters.png)

### Customer Segment Interpretation

The following profiles are based on the actual K-Means centroid values:

| Cluster | Average Income (k$) | Average Spending Score | Customers | Interpretation |
|---|---:|---:|---:|---|
| 0 | 55.30 | 49.52 | 81 | Moderate customers |
| 1 | 86.54 | 82.13 | 39 | Premium customers |
| 2 | 25.73 | 79.36 | 22 | Low-income, high-spending |
| 3 | 88.20 | 17.11 | 35 | High-income, low-spending |
| 4 | 26.30 | 20.91 | 23 | Budget-conscious customers |

These profiles demonstrate how customers with different income and spending characteristics can be grouped for targeted marketing.

## Hierarchical Clustering

Agglomerative Hierarchical Clustering was implemented using Ward linkage with five clusters.

A dendrogram was generated to understand the hierarchical merging structure of customer observations.

### Dendrogram

![Hierarchical Dendrogram](images/06_hierarchical_dendrogram.png)

## DBSCAN Clustering

DBSCAN was used to identify density-based customer groups and detect observations that did not belong to sufficiently dense regions.

Different combinations of `eps` and `min_samples` were tested.

### Final Tuned Parameters

| Parameter | Value |
|---|---:|
| Epsilon (`eps`) | 0.35 |
| Minimum Samples | 5 |
| Number of Clusters | 3 |
| Noise Points | 41 |

### Final Cluster Distribution

| Cluster | Number of Customers |
|---|---:|
| Cluster 0 | 18 |
| Cluster 1 | 79 |
| Cluster 2 | 62 |
| Noise (-1) | 41 |

DBSCAN identified three clusters and classified 41 observations as noise. Noise observations were not automatically treated as invalid data.

## Principal Component Analysis (PCA)

PCA was applied to three standardized numerical features:

- Age
- Annual Income
- Spending Score

The dimensionality was reduced from three features to two principal components.

| Component | Explained Variance |
|---|---:|
| PC1 | 44.27% |
| PC2 | 33.31% |
| **Total** | **77.57%** |

The two components retain approximately 77.57% of the total variance, providing a simpler representation for visualization and clustering.

## Final Model Comparison

All three algorithms were compared in the two-dimensional PCA feature space.

### Cluster Visualization

![PCA Model Comparison](images/07_pca_model_comparison.png)

### Evaluation Metrics

| Algorithm | Silhouette Score | Davies-Bouldin Index | Inertia |
|---|---:|---:|---:|
| K-Means | 0.393 | 0.805 | 99.249 |
| Hierarchical | 0.381 | 0.835 | N/A |
| DBSCAN | **0.496** | **0.672** | N/A |

### Evaluation Metrics Visualization

![Model Evaluation](images/08_model_evaluation.png)

### Metric Interpretation

- **Silhouette Score:** Higher values indicate better-defined and separated clusters.
- **Davies-Bouldin Index:** Lower values indicate more compact and separated clusters.
- **Inertia:** Measures within-cluster sum of squared distances and is applicable to K-Means.

### Best-Performing Algorithm

DBSCAN achieved the highest Silhouette Score (0.496) and the lowest Davies-Bouldin Index (0.672) among the evaluated models.

Therefore, DBSCAN was the best-performing approach in this experiment based on the reported metrics.

**Evaluation limitation:** DBSCAN metrics were calculated after excluding its 41 noise observations, whereas K-Means and Hierarchical Clustering were evaluated using all 200 observations. This difference should be considered when interpreting the comparison.

## Business Recommendations

Based on the customer profiles identified through K-Means:

| Customer Segment | Recommended Strategy |
|---|---|
| Premium Customers | Loyalty rewards, exclusive offers, and premium experiences |
| Potential Customers | Personalized recommendations and targeted promotions |
| Active Spenders | Reward points and relevant product bundles |
| Budget-Conscious Customers | Affordable offers and value-based discounts |
| Moderate Customers | Cross-selling and repeat-purchase campaigns |

These recommendations are potential marketing strategies derived from the observed customer profiles, not proven outcomes of a marketing experiment.

## Final Conclusion

This project demonstrates how unsupervised machine learning can help businesses understand customer behaviour and identify meaningful customer groups.

K-Means provided interpretable customer profiles based on annual income and spending score. Hierarchical Clustering helped explore relationships between customer groups, while DBSCAN identified density-based clusters and noise observations.

After parameter tuning, DBSCAN achieved the strongest reported evaluation results, with a Silhouette Score of 0.496 and a Davies-Bouldin Index of 0.672.

The analysis highlights that income alone is not enough to understand customer spending behaviour. Customer segmentation can help businesses develop personalized marketing campaigns, improve customer engagement, and make more informed decisions.

---

## Tools & Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- SciPy
- K-Means Clustering
- Agglomerative Hierarchical Clustering
- DBSCAN
- Principal Component Analysis (PCA)

## Project Structure

```text
Customer-Segmentation-and-Market-Intelligence/
│
├── images/
├── Customer_Segmentation_and_Market_Intelligence.ipynb
├── Mall_Customers.csv
└── README.md
```

## Skills Demonstrated

Exploratory Data Analysis | Data Preprocessing | Feature Scaling | Unsupervised Machine Learning | Customer Segmentation | Dimensionality Reduction | Model Evaluation | Data Visualization | Business Insights

---
**A machine learning model identifies patterns. Understanding those patterns is what makes the analysis valuable.**
