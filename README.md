# PRODIGY_ML_02 – Customer Segmentation using K-Means Clustering

## Machine Learning Internship – Task 2

This project is part of my Machine Learning Internship at **Prodigy InfoTech**.

### Objective
Build a K-Means Clustering model to group retail customers based on their purchasing behaviour using:
- **Annual Income:** `Annual Income (k$)`
- **Spending Score:** `Spending Score (1-100)`

### Dataset
- **File:** `Mall_Customers.csv`
- **Source:** Mall Customer Segmentation Data (Kaggle)
- **Features Used:** Annual Income and Spending Score

### Technologies Used
- Python
- Jupyter Notebook
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn

### Project Workflow
1. Import the required Python libraries.
2. Load and explore the customer dataset.
3. Check dataset information, missing values and duplicate records.
4. Perform Exploratory Data Analysis (EDA).
5. Visualize customer gender, age, annual income and spending score.
6. Select Annual Income and Spending Score as features for clustering.
7. Use the Elbow Method and WCSS to find a suitable number of clusters.
8. Apply the K-Means Clustering algorithm with K = 5.
9. Visualize customer clusters and their centroids.
10. Evaluate clustering performance using the Silhouette Score.
11. Analyse customer segments using average income, spending score and cluster size.

### Model Evaluation
- **Algorithm:** K-Means Clustering
- **Number of Clusters (K):** 5
- **Evaluation Metric:** Silhouette Score

### Repository Contents
- `PRODIGY_ML_02.ipynb` – Jupyter Notebook containing the complete code, analysis and visualizations.
- `Mall_Customers.csv` – Dataset used for customer segmentation.

### How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/deepikachauhan731-sketch/PRODIGY_ML_02
   ```
2. Open `PRODIGY_ML_02.ipynb` in Jupyter Notebook or VS Code.
3. Make sure `Mall_Customers.csv` is in the same folder as the notebook.
4. Run all cells to perform customer segmentation.

### Learning Outcome

Gained hands-on experience with:
- Unsupervised Machine Learning
- Dataset Exploration
- Data Visualization
- Feature Selection
- K-Means Clustering
- Cluster Centroids
- Elbow Method
- Within-Cluster Sum of Squares (WCSS)
- Silhouette Score
- Customer Segment Analysis

**Internship Organization:** PRODIGY INFOTECH 
