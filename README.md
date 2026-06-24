# DecodeLabs_DS_Project3_Customer_Segmentation

## Project Overview

This project focuses on Customer Segmentation using Unsupervised Machine Learning techniques. The objective is to identify hidden customer groups from retail data and transform those clusters into actionable business insights.

Customer segmentation helps organizations understand customer behavior, improve marketing strategies, and enhance customer engagement.

---

## Project Objective

* Discover hidden customer segments from unlabeled data.
* Reduce high-dimensional data using Principal Component Analysis (PCA).
* Determine the optimal number of clusters using Elbow Method and Silhouette Score.
* Apply K-Means Clustering for customer grouping.
* Translate clusters into meaningful business personas.

---

## Dataset

Dataset Used: Customer Personality Analysis Dataset

The dataset contains customer demographic information, purchasing behavior, campaign responses, and spending patterns.

### Dataset Features

* Customer Income
* Education
* Marital Status
* Product Spending
* Purchase Frequency
* Campaign Responses
* Website Visits
* Customer Complaints
* And several additional customer attributes

Total Records: 2240

Total Features: 29

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Google Colab

---

## Project Workflow

### 1. Data Preprocessing

* Loaded customer data
* Handled missing values
* Removed unnecessary columns
* Encoded categorical variables
* Standardized features using StandardScaler

### 2. Dimensionality Reduction (PCA)

Principal Component Analysis (PCA) was applied to reduce the dimensionality of the dataset while retaining important information.

Benefits:

* Reduced computational complexity
* Improved visualization
* Removed redundant information

### 3. Elbow Method

The Elbow Method was used to determine the optimal number of clusters by analyzing the Within-Cluster Sum of Squares (WCSS).

### 4. Silhouette Score

Silhouette Score was calculated for multiple cluster values to validate cluster quality and separation.

### 5. K-Means Clustering

K-Means Clustering was applied using the optimal number of clusters identified through the Elbow Method and Silhouette Score.

### 6. Cluster Visualization

Clusters were visualized using PCA-transformed data to observe customer group separation.

### 7. Business Intelligence Translation

Customer groups were converted into actionable business personas to support marketing and customer engagement strategies.

---

## Business Personas

### Cluster 0 – Budget Conscious Customers

Customers with lower spending patterns who prefer value-oriented purchases.

### Cluster 1 – Premium Customers

High-income customers with strong purchasing power and higher overall spending.

### Cluster 2 – Frequent Buyers

Customers who purchase regularly and engage actively with products and campaigns.

### Cluster 3 – Occasional Customers

Customers with moderate engagement and infrequent purchasing behavior.

(Note: Personas may vary slightly depending on clustering results.)

---

## Model Evaluation

The clustering solution was evaluated using:

* Elbow Method
* Silhouette Score

These methods helped determine the most appropriate number of customer segments.

---

## Key Learnings

* Unsupervised Learning Techniques
* Principal Component Analysis (PCA)
* K-Means Clustering
* Cluster Validation Methods
* Customer Analytics
* Business Intelligence Translation

---

## Results

Successfully segmented customers into meaningful groups and transformed mathematical clusters into actionable business personas.

The project demonstrates how unsupervised learning can uncover hidden patterns and support data-driven business decisions.

---

## Conclusion

A complete Customer Segmentation Pipeline was developed using PCA and K-Means Clustering. The project successfully identified customer groups, validated cluster quality, and translated findings into business insights that can support targeted marketing and customer relationship strategies.

---

## Author

Smitha 

---

## Internship

DecodeLabs Data Science Internship – Week 3 Project
