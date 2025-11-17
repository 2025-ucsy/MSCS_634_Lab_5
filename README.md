
# MSCS 634 – Lab 5: Hierarchical and DBSCAN Clustering on the Wine Dataset

This repository contains my work for **Lab 5**, which focuses on applying
**Hierarchical (Agglomerative)** and **DBSCAN** clustering algorithms to the
Wine dataset from `sklearn.datasets`.

## Files

- `MSCS_634_Lab_5_Wine_Clustering.ipynb`  
  Jupyter Notebook that includes:

  - **Step 1 – Data Preparation and Exploration**
    - Load the Wine dataset from `sklearn.datasets`.
    - Display basic structure using `.head()`, `.info()`, and `.describe()`.
    - Standardize the features with `StandardScaler`.
    - Perform a 2D PCA projection for visualization.

  - **Step 2 – Hierarchical Clustering**
    - Apply **AgglomerativeClustering** with different values of `n_clusters`.
    - Visualize resulting clusters in the 2D PCA space.
    - Generate and interpret a **dendrogram** built with SciPy's `linkage` and `dendrogram`.
    - Record silhouette, homogeneity, and completeness scores for each `n_clusters`
      setting (using the known Wine labels only as a reference).

  - **Step 3 – DBSCAN Clustering**
    - Apply **DBSCAN** with several combinations of `eps` and `min_samples`.
    - Visualize clusters and highlight noise points in PCA space.
    - Compute and report:
      - **Silhouette Score**
      - **Homogeneity Score**
      - **Completeness Score**
    - Summarize how parameter choices affect the number of clusters and noise.

  - **Step 4 – Analysis and Insights**
    - Markdown section to compare Hierarchical vs DBSCAN clustering results.
    - Discussion of parameter influence, strengths/weaknesses of each algorithm,
      and overall insights about the Wine dataset.

- `README.md` (this file)  
  A brief description of the lab purpose, methods, and key observations.

## Purpose of the Lab

The main goals of this lab are to:

- Practice using **unsupervised learning** techniques for clustering.
- Understand how **Hierarchical** and **DBSCAN** clustering behave on a real dataset.
- Learn how to:
  - Standardize features before clustering.
  - Tune clustering parameters (`n_clusters`, `eps`, `min_samples`).
  - Interpret cluster structure using dendrograms and scatter plots.
  - Evaluate clustering quality using **silhouette**, **homogeneity**, and
    **completeness** scores.

## Key Insights (to be updated after running the notebook)

After you run the notebook and inspect the visualizations and metrics, summarize:

- Which algorithm (and parameter settings) produced the most meaningful clusters.
- How the clusters related to the original Wine classes (if you choose to compare).
- How sensitive DBSCAN was to changes in `eps` and `min_samples`.
- How helpful the dendrogram was in choosing a reasonable number of clusters.

## Challenges and Decisions

You can briefly describe challenges such as:

- Choosing good ranges for `n_clusters`, `eps`, and `min_samples`.
- Interpreting evaluation metrics in an unsupervised setting.
- Balancing the number of clusters vs. amount of noise in DBSCAN.

Also mention any design decisions you made (e.g., using PCA for 2D visualization,
linkage method used for the dendrogram, etc.).

## How to Run

1. Clone the repository (after you upload these files to GitHub):

   ```bash
   git clone <your-repo-url>
   cd MSCS_634_Lab_5
   ```

2. Install dependencies:

   ```bash
   pip install numpy pandas matplotlib scikit-learn scipy
   ```

3. Open the notebook:

   ```bash
   jupyter notebook MSCS_634_Lab_5_Wine_Clustering.ipynb
   ```

4. Run all cells in order and update the markdown discussion with your own
   analysis before submitting.

---
