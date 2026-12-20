
# 🛍️ Customer Segmentation and Market Intelligence
### Understanding Customer Behaviour Using Unsupervised Machine Learning

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Clustering-orange)
![Scikit Learn](https://img.shields.io/badge/Scikit--learn-ML-yellow?logo=scikitlearn)
![Status](https://img.shields.io/badge/Project-Completed-success)

[![GitHub Profile](https://img.shields.io/badge/GitHub-My%20Profile-181717?logo=github)](https://github.com/arsalanmohd13482-blip)

---

## 📌 Project Overview

How can businesses understand their customers beyond their purchasing history?

**Customer Segmentation and Market Intelligence** is an unsupervised machine learning project designed to identify meaningful customer groups based on demographic characteristics, annual income, and spending behaviour.

The project explores three clustering algorithms — K-Means, Hierarchical Clustering, and DBSCAN — to discover customer patterns, compare clustering performance, and identify potential opportunities for targeted marketing strategies.

**Business Domain:** Retail Analytics and Customer Intelligence

**Problem Type:** Unsupervised Learning — Clustering

**Dataset:** Mall Customers Dataset

**Primary Features:** Age, Annual Income, and Spending Score

---

## 🎯 Project Objectives

- Understand unsupervised machine learning and clustering.
- Explore customer demographics and spending behaviour.
- Perform exploratory data analysis and correlation analysis.
- Identify customer segments using K-Means.
- Implement Agglomerative Hierarchical Clustering.
- Understand different linkage methods and dendrograms.
- Apply DBSCAN to identify dense customer groups and noise points.
- Implement Principal Component Analysis (PCA).
- Evaluate and compare clustering algorithms.
- Translate customer segments into practical marketing recommendations.

---

## 📂 Project Workflow

1. Data Loading and Understanding
2. Data Quality Assessment
3. Missing Value and Duplicate Detection
4. Exploratory Data Analysis
5. Univariate Analysis
6. Bivariate and Multivariate Analysis
7. Correlation Analysis
8. Feature Selection and Preparation
9. Feature Scaling
10. K-Means Clustering
11. Elbow Method and Cluster Selection
12. Customer Segment Interpretation
13. Hierarchical Clustering
14. Linkage Method Comparison
15. Dendrogram Analysis
16. DBSCAN Clustering
17. Core, Border, and Noise Point Identification
18. DBSCAN Parameter Tuning
19. Principal Component Analysis (PCA)
20. Model Evaluation and Comparison
21. Final Customer Segmentation Report

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Statistical Analysis | SciPy |
| Dimensionality Reduction | PCA |
| Environment | Jupyter Notebook |

### Algorithms Implemented

- K-Means Clustering
- Agglomerative Hierarchical Clustering
- DBSCAN (Density-Based Spatial Clustering)

### Dimensionality Reduction

- Principal Component Analysis (PCA)

### Evaluation Metrics

- Silhouette Score
- Davies-Bouldin Index
- Within-Cluster Sum of Squares (WCSS / Inertia)

---

## 📊 Dataset Information

The project uses the **Mall Customers Dataset**, containing 200 customer records and 5 original columns.

| Description | Value |
|---|---:|
| Total Records | 200 |
| Original Features | 5 |
| Missing Values | 0 |
| Duplicate Records | 0 |
| Duplicate Customer IDs | 0 |
| Female Customers | 112 |
| Male Customers | 88 |

### Features

| Feature | Description |
|---|---|
| CustomerID | Unique customer identifier |
| Gender | Customer gender |
| Age | Customer age |
| Annual Income (k$) | Annual income in thousands of dollars |
| Spending Score (1-100) | Customer spending score |

**Preprocessing:**

- Removed CustomerID from clustering features.
- Converted Gender using One-Hot Encoding for the prepared dataset.
- Applied StandardScaler to numerical features before clustering.
- Used Annual Income and Spending Score for the primary K-Means and Hierarchical analysis.
- Used Age, Annual Income, and Spending Score for PCA-based analysis.

---

## 📈 Exploratory Data Analysis

EDA was performed to understand customer demographics, income distribution, spending patterns, and relationships between numerical features.

### Key Findings

- Most customers are approximately 25–40 years old.
- Annual income is concentrated around $50k–$85k.
- Spending scores show noticeable concentrations around 40–60 and 70–90.
- Customers with similar annual incomes can have different spending scores.
- Age and spending behaviour vary across customer groups.
- One potential high-income outlier was identified and retained for investigation rather than automatically removed.

**Key Observation:**

Annual Income and Spending Score provide useful information for identifying distinct customer behaviour patterns.

---

## 🔵 K-Means Clustering

K-Means was implemented using **Annual Income and Spending Score** to identify five customer segments.

The Elbow Method was used to examine WCSS and select a suitable number of clusters.

### Customer Segment Analysis

| Cluster | Avg. Annual Income (k$) | Avg. Spending Score | Customers | Segment |
|---|---:|---:|---:|---|
| 0 | 55.30 | 49.52 | 81 | Moderate Customers |
| 1 | 86.54 | 82.13 | 39 | Premium Customers |
| 2 | 25.73 | 79.36 | 22 | Low Income – High Spending |
| 3 | 88.20 | 17.11 | 35 | High Income – Low Spending |
| 4 | 26.30 | 20.91 | 23 | Low Income – Low Spending |

### Key Findings

- **Premium Customers:** High income and high spending behaviour.
- **Potential Customers:** High income but relatively low spending.
- **Active Budget Customers:** Lower income but high spending behaviour.
- **Budget-Conscious Customers:** Low income and low spending.
- **Moderate Customers:** Average income and spending behaviour.

These profiles provide a business-oriented interpretation of the five K-Means clusters.

---

## 🌳 Hierarchical Clustering

Agglomerative Hierarchical Clustering was implemented to understand customer similarities through a hierarchical structure.

The project explored four linkage methods:

- Single Linkage
- Complete Linkage
- Average Linkage
- Ward Linkage

### Key Findings

- Ward linkage was used for the five-cluster model.
- The dendrogram helped visualize how customer groups merge.
- Hierarchical clustering produced five customer groups.
- Its clustering performance was close to K-Means.

The algorithm provides an alternative approach to customer segmentation without requiring centroid-based clustering.

---

## 🔍 DBSCAN Clustering

DBSCAN was implemented to identify customer groups based on data density.

Unlike K-Means and Hierarchical Clustering, DBSCAN can identify noise points that do not belong to sufficiently dense customer groups.

### Parameter Tuning

The project experimented with different values of:

- Epsilon (`eps`)
- Minimum Samples (`min_samples`)

The final tuned configuration was:

| Parameter | Value |
|---|---:|
| Epsilon | 0.35 |
| Minimum Samples | 5 |
| Number of Clusters | 3 |
| Noise Points | 41 |

### Final Cluster Distribution

| Cluster | Customer Count |
|---|---:|
| Cluster 0 | 18 |
| Cluster 1 | 79 |
| Cluster 2 | 62 |
| Noise (-1) | 41 |
| **Total** | **200** |

### Key Observation

DBSCAN identified three dense customer groups and classified 41 observations as noise.

Noise points are not automatically incorrect records. They represent observations that do not fit the density requirements of the selected DBSCAN configuration.

---

## 📉 Principal Component Analysis (PCA)

PCA was applied to three standardized numerical features:

- Age
- Annual Income
- Spending Score

The objective was to reduce the feature space to two principal components for visualization and clustering comparison.

### Explained Variance

| Component | Explained Variance |
|---|---:|
| PC1 | 44.27% |
| PC2 | 33.31% |
| **Total** | **77.57%** |

The first two principal components preserve approximately **77.57% of the total variance** in the original standardized numerical features.

This reduced representation was used for visualizing and comparing the clustering algorithms.

---

## 📊 Model Performance Comparison

The following results were obtained from the notebook's PCA-based model evaluation.

| Clustering Algorithm | Silhouette Score | Davies-Bouldin Index | Inertia |
|---|---:|---:|---:|
| K-Means | 0.393 | 0.805 | 99.249 |
| Hierarchical | 0.381 | 0.835 | N/A |
| DBSCAN | **0.496** | **0.672** | N/A |

### 🏆 Best Performing Model

**DBSCAN — Density-Based Spatial Clustering**

DBSCAN achieved:

| Metric | Result |
|---|---:|
| Silhouette Score | 0.496 |
| Davies-Bouldin Index | 0.672 |
| Identified Clusters | 3 |
| Noise Points | 41 |

### Performance Analysis

- **K-Means:** Produced five clusters with a Silhouette Score of 0.393.
- **Hierarchical:** Produced five clusters with a Silhouette Score of 0.381.
- **DBSCAN:** Achieved the highest Silhouette Score and lowest Davies-Bouldin Index among the evaluated models.

**Important Evaluation Note:**

DBSCAN metrics were calculated after excluding 41 noise points, while K-Means and Hierarchical metrics used all 200 observations. Therefore, the scores are not a perfectly like-for-like comparison.

DBSCAN performed best according to the reported metrics, but its noise-point handling should be considered before selecting it for a real business application.

Inertia is applicable to K-Means but not directly applicable to Hierarchical Clustering or DBSCAN.

---

## 💡 Business Recommendations

Based on the five customer profiles identified through K-Means, the following marketing strategies can be considered.

| Customer Segment | Recommended Strategy |
|---|---|
| Premium Customers | Loyalty rewards, exclusive offers, and premium services |
| High Income – Low Spending | Personalized recommendations and targeted promotions |
| Low Income – High Spending | Membership rewards and value-based offers |
| Low Income – Low Spending | Budget-friendly products and discounts |
| Moderate Customers | Cross-selling and product recommendations |

**Business Insight:**

Businesses should avoid using the same marketing strategy for every customer. Understanding differences in income and spending behaviour can help improve customer engagement, retention, and marketing effectiveness.

---

## 📷 Results and Visualizations

The following visualizations demonstrate the complete analytical workflow.

### 1. Exploratory Data Analysis

[Customer Distributions](https://github.com/arsalanmohd13482-blip/Customer_Segmentation_and_Market_Intelligence/blob/fedb4fa5ee548ff14b2b0a6f2284e1827a03ed63/EDA_Distributions.png)

### 2. Correlation Analysis

[Correlation Heatmap](https://github.com/arsalanmohd13482-blip/Customer_Segmentation_and_Market_Intelligence/blob/fedb4fa5ee548ff14b2b0a6f2284e1827a03ed63/Correlation_heatmap.png)

### 3. Annual Income vs Spending Score

[Income Spending Analysis](
https://github.com/arsalanmohd13482-blip/Customer_Segmentation_and_Market_Intelligence/blob/fedb4fa5ee548ff14b2b0a6f2284e1827a03ed63/Income_spending.png
)

### 4. Elbow Method

[Elbow Method](https://github.com/arsalanmohd13482-blip/Customer_Segmentation_and_Market_Intelligence/blob/fedb4fa5ee548ff14b2b0a6f2284e1827a03ed63/Elbow_method.png)

### 5. K-Means Customer Segmentation

[K-Means Clustering](https://github.com/arsalanmohd13482-blip/Customer_Segmentation_and_Market_Intelligence/blob/fedb4fa5ee548ff14b2b0a6f2284e1827a03ed63/Kmeans_clusters.png)

### 6. Hierarchical Clustering Dendrogram

[Hierarchical Dendrogram](https://github.com/arsalanmohd13482-blip/Customer_Segmentation_and_Market_Intelligence/blob/fedb4fa5ee548ff14b2b0a6f2284e1827a03ed63/Hierarchical_dendrogram.png)

### 7. DBSCAN Customer Segmentation

[DBSCAN Clustering](https://github.com/arsalanmohd13482-blip/Customer_Segmentation_and_Market_Intelligence/blob/63858077d5814b7f16a6af9f35f807bd771cbb56/DBSCAN_clusters.png)

### 8. PCA-Based Model Comparison

[PCA Model Comparison](https://github.com/arsalanmohd13482-blip/Customer_Segmentation_and_Market_Intelligence/blob/fedb4fa5ee548ff14b2b0a6f2284e1827a03ed63/Pca_model_comparison.png)

### 9. Model Evaluation Comparison

[Model Evaluation](
https://github.com/arsalanmohd13482-blip/Customer_Segmentation_and_Market_Intelligence/blob/fedb4fa5ee548ff14b2b0a6f2284e1827a03ed63/Model_evaluation.png)

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/arsalanmohd13482-blip/Customer-Segmentation-and-Market-Intelligence.git

cd Customer-Segmentation-and-Market-Intelligence
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy jupyter
```

### Required Dataset

Place the dataset in the project directory:

`Mall_Customers.csv`

---

## ▶️ Usage

1. Clone the project repository.
2. Open `Customer_Segmentation_and_Market_Intelligence.ipynb`.
3. Make sure the dataset is available in the project directory.
4. Install all required dependencies.
5. Select **Kernel → Restart and Run All**.
6. Explore the generated visualizations, customer segments, and evaluation results.

---

## 📁 Repository Structure

```text
Customer-Segmentation-and-Market-Intelligence/
│
├── Customer_Segmentation_and_Market_Intelligence.ipynb
├── Mall_Customers.csv
├── README.md
│
├── images/
│   ├── 01_customer_distributions.png
│   ├── 02_correlation_heatmap.png
│   ├── 03_income_spending.png
│   ├── 04_elbow_method.png
│   ├── 05_kmeans_clusters.png
│   ├── 06_hierarchical_dendrogram.png
│   ├── 07_dbscan_clusters.png
│   ├── 08_pca_model_comparison.png
│   └── 09_model_evaluation.png
│
└── documentation/
    └── Customer_Segmentation_Project_Results_and_Conclusion.pdf
```

---

## 💡 Learning Outcomes

This project provided practical experience with:

- Exploratory Data Analysis.
- Data cleaning and preprocessing.
- Feature selection and scaling.
- Unsupervised Machine Learning.
- K-Means Clustering.
- Agglomerative Hierarchical Clustering.
- DBSCAN and density-based clustering.
- PCA and dimensionality reduction.
- Dendrogram interpretation.
- Hyperparameter tuning.
- Clustering evaluation metrics.
- Customer behaviour analysis.
- Business-oriented customer segmentation.

---

## 👨‍💻 GitHub Profile

Explore more data analytics and machine learning projects:

[GitHub Profile](https://github.com/arsalanmohd13482-blip)

---

**Project Focus:** Data Science | Unsupervised Learning | Customer Segmentation | Retail Analytics | Machine Learning
