
#  Customer Segmentation with K-Means & PCA

Cluster mall customers into meaningful groups using **unsupervised learning**.
This project demonstrates **K-Means clustering + PCA visualization** and shows how businesses can tailor marketing strategies to different customer segments.



## What’s inside

* **Dataset:** Mall Customers (200 rows, Age, Annual Income, Spending Score, Gender)
* **Techniques:**
  * Preprocessing with `StandardScaler` + `OneHotEncoder`
  * K-Means clustering (Elbow method + Silhouette Score to choose k)
  * PCA (2D visualization of clusters)
  * Business interpretation of segments
* **Output:**
  * Cluster assignments for each customer
  * Profiles of clusters (avg. Age, Income, Spending, % Female)
  * 2D scatterplot of clusters in PCA space
 
    
## Why this project is useful

* Shows a **classic machine learning use-case**: segmentation without labels
* Demonstrates **model selection** (Elbow + Silhouette)
* Converts raw clustering into **business insights** (customer profiles)
* Creates a clean visualization for presentations/portfolios



## Tech stack

Python · pandas · numpy · matplotlib · scikit-learn

## Project workflow

### 1. Load & Explore Data

* Start with Mall Customers dataset (embedded here, normally 200 rows).
* Inspect with `.describe()` and `.isnull().sum()`.
* Quick histograms for **Age**, **Annual Income**, **Spending Score**.

### 2. Preprocessing

* Drop non-informative ID column.
* Scale numeric features (`StandardScaler`).
* Encode categorical (`Genre`) with `OneHotEncoder`.

### 3. Choosing k

* Loop over k = 2–10.
* Compute **inertia\_** (Elbow method) and **Silhouette Score**.
* Plot both to find the best tradeoff.
* Select best k by maximum valid silhouette score.

### 4. Final Clustering

* Fit K-Means with best k.
* Assign clusters to customers.
* Print cluster counts and silhouette score.

### 5. Business Profiles

* Group clusters by average **Age, Income, Spending Score**.
* Add `% Female` if `Genre` exists.
* Print cluster summaries like:

  - Cluster 0: Age≈25, Income≈40, Spend≈75, %Female≈60%
  

### 6. PCA Visualization

* Reduce to 2 principal components.
* Scatterplot of clusters in PCA space.
* Shows natural separation between groups.


## Example outputs

* **Elbow & Silhouette plots** → help choose number of clusters
* **Cluster profiles table** → easy-to-read business insights
* **2D scatterplot** → visual proof of clustering quality

