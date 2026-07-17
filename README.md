# Lab 3: Clustering Analysis Using K-Means and K-Medoids Algorithms

**Student:** Shrisan kapali  
**Professor:** Satish Penmatsa  
**Course:** Advanced Big Data and Data Mining (MSCS 634 B01)  
**Date:** 07/19/2026

---

# Clustering Analysis: K-Means vs. K-Medoids

## Overview

This project explores clustering techniques using the Wine Dataset from the `scikit-learn` Python library. The goal is to apply and compare two popular clustering algorithms: **K-Means** and **K-Medoids**. By visualizing the results and computing evaluation metrics such as the Silhouette Score and the Adjusted Rand Index (ARI), this analysis assesses the quality, structure, and alignment of the generated clusters.

## Key Insights and Observations

Based on the comparative analysis of both algorithms, the following observations were made:

### 1. General Performance & Cluster Density

From the scatter plots, both K-Means and K-Medoids clustering produced visually similar groupings. However, looking at the performance metrics:

- **Silhouette Score:** K-Means achieved a score of `0.2849`, compared to K-Medoids' `0.2660`. This indicates that the K-Means clusters are denser and better separated.
- **Adjusted Rand Index (ARI):** K-Means scored `0.8975`, while K-Medoids scored `0.7263`. This demonstrates that the K-Means clusters are more accurately aligned with the actual, true class labels of the dataset.

### 2. Differences in Cluster Shapes and Positioning

- **K-Means:** The algorithm positions its centroids (marked as "X" on the plots) exactly at the mathematical center of the data mass.
- **K-Medoids:** The medoids are positioned slightly off-center compared to K-Means. This happens because K-Medoids forces the cluster center to be an actual, existing data point, rather than a floating mathematical average.

### 3. Algorithm Selection: When to use which?

**When K-Means may be preferred:**
K-Means is preferred when working with data that is free of extreme anomalies. It helps minimize variance and creates tighter groupings, which often results in higher performance metrics on clean datasets.

**When K-Medoids may be preferred:**
K-Medoids is the better choice when the dataset contains outliers or high levels of noise. Because it uses actual data points as anchors rather than calculating mathematical averages, it is highly robust and effective against extreme outliers that would otherwise skew the results.

## Challenges Encountered

During the implementation of this project, a couple of technical dependencies had to be navigated:

- **K-Medoids Package:** The K-Medoids algorithm is not included in the standard `scikit-learn` library. Implementing it required installing the `scikit-learn-extra` package.
- **NumPy Compatibility:** The `scikit-learn-extra` package was compiled using older 1.x versions of NumPy. Attempting to run it with a newer NumPy 2.x environment causes module crash errors. To successfully run the K-Medoids code, NumPy had to be explicitly downgraded to a 1.x version (`pip install "numpy<2"`).
