# MSCS 634 – Advanced Big Data and Data Mining  
## Lab 3: Clustering Analysis Using K-Means and K-Medoids  
**Student Name:** Prakash Tamang  
**Date:** February 14, 2026  

---

## Overview

This lab explores clustering techniques using the Wine dataset from the sklearn library. Two unsupervised learning algorithms were implemented: **K-Means** and **K-Medoids**. The goal was to analyze clustering structure, evaluate cluster quality, and compare algorithm performance using quantitative metrics and visualization.

Clustering performance was evaluated using:

- **Silhouette Score** – Measures how well-separated and compact the clusters are.
- **Adjusted Rand Index (ARI)** – Measures agreement between predicted clusters and true class labels.

---

## Dataset Preparation

The Wine dataset contains 178 samples and 13 numerical features representing chemical properties of wines from three different classes.

Data preparation steps included:

- Loading the dataset into a Pandas DataFrame.
- Verifying that no missing values were present.
- Checking for duplicate rows.
- Reviewing summary statistics and visualizing feature distributions using boxplots.
- Standardizing all features using **z-score normalization (StandardScaler)** to ensure equal feature contribution.

No missing values or duplicates were detected. Standardization was necessary because clustering algorithms are sensitive to feature scale differences.

---

## K-Means Clustering Results

K-Means was implemented with **k = 3**, reflecting the three known wine classes.

### Performance Metrics:

- **Silhouette Score:** 0.2849  
- **Adjusted Rand Index (ARI):** 0.8975  

The ARI score indicates strong alignment between K-Means clusters and the true wine classes. Although the Silhouette Score suggests moderate separation, PCA visualization demonstrates relatively compact and well-defined clusters.

K-Means performed effectively due to the dataset's structured and well-separated nature.

---

## K-Medoids Clustering Results

K-Medoids was implemented with **k = 3** using actual data points as cluster representatives.

### Performance Metrics:

- **Silhouette Score:** 0.2676  
- **Adjusted Rand Index (ARI):** 0.7411  

Compared to K-Means, K-Medoids produced slightly lower cluster separation and weaker alignment with true labels. While medoids provide robustness to noise and outliers, the Wine dataset does not contain significant extreme values, reducing the advantage of this approach.

---

## Visualization and Comparison

Principal Component Analysis (PCA) was used to project the high-dimensional data into two dimensions for visualization.

Observations from the scatter plots:

- K-Means clusters appear more compact and better separated.
- Centroids are positioned near geometric centers of clusters.
- K-Medoids clusters show slightly more overlap.
- Medoids represent actual observations, which can improve robustness in noisier datasets.

### Comparative Insight

K-Means outperformed K-Medoids in this analysis, as reflected by the higher ARI and slightly better Silhouette Score. 

- **K-Means** is preferable when clusters are spherical and data is well-behaved.
- **K-Medoids** is preferable when robustness to noise and outliers is required.

In this dataset, K-Means provided stronger cluster structure and closer alignment with actual wine classes.

---

## Key Insights

- Standardization significantly impacts clustering performance.
- Silhouette Score evaluates geometric cluster quality.
- ARI evaluates agreement with ground truth labels.
- K-Means achieved stronger clustering alignment in this structured dataset.
- Visualization is essential for interpreting unsupervised learning results.

---

## Challenges and Decisions

- PCA was used to visualize clusters in two dimensions while preserving as much variance as possible.
- Parameter selection (k = 3) was chosen based on known dataset structure.
- Proper scaling was critical to avoid biased clustering results.

---

## Repository Contents

This repository includes:

- `MSCS634_Lab3_Clustering.ipynb` – Complete Jupyter Notebook implementation.
- `README.md` – Summary of lab objectives, methodology, and results.

---

## Conclusion

This lab demonstrates how clustering algorithms can uncover structure in unlabeled data. Through metric evaluation and visualization, it was determined that K-Means produced better-defined clusters for the Wine dataset. The comparison highlights how algorithm choice should depend on dataset characteristics, noise levels, and structural assumptions.

