# Customer Segmentation using K-Means Clustering

## Project Overview

Customer segmentation is one of the most common applications of Unsupervised Machine Learning.

In this project, K-Means Clustering is used to group mall customers based on their **Annual Income** and **Spending Score**. The identified customer segments can help businesses design targeted marketing campaigns, improve customer retention, and increase sales.

This project demonstrates the complete machine learning workflow, including data exploration, feature scaling, cluster selection, model training, evaluation, and business interpretation.

---

## Business Problem

A shopping mall wants to better understand its customers so that different marketing strategies can be created for different customer groups.

Instead of treating every customer the same, the goal is to automatically identify customer segments based on purchasing behavior.

---

## Dataset

Dataset: **Mall Customers Dataset**

Features:

- CustomerID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1-100)

For clustering, the following features were selected:

- Annual Income (k$)
- Spending Score (1-100)

---

## Machine Learning Workflow

- Import Libraries
- Load Dataset
- Exploratory Data Analysis (EDA)
- Data Validation
- Feature Selection
- Feature Scaling using StandardScaler
- Determine Optimal K using Elbow Method
- Train K-Means Clustering Model
- Assign Cluster Labels
- Visualize Customer Segments
- Evaluate using Silhouette Score
- Cluster Profiling
- Business Insights

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Results

The Elbow Method suggested an optimal value of:

**K = 5**

The trained K-Means model achieved a Silhouette Score of approximately:

**0.55**

The model successfully identified five meaningful customer segments.

---

## Customer Segments

| Segment | Description |
|---------|-------------|
| VIP Customers | High Income, High Spending |
| Potential Customers | High Income, Low Spending |
| Young Spenders | Low Income, High Spending |
| Regular Customers | Average Income, Average Spending |
| Budget Customers | Low Income, Low Spending |

---

## Business Insights

### VIP Customers
- Premium memberships
- Exclusive offers
- Loyalty rewards

### Potential Customers
- Personalized marketing
- Product recommendations
- Promotional campaigns

### Young Spenders
- Student discounts
- Reward programs
- Trend-focused marketing

### Regular Customers
- Seasonal promotions
- Membership benefits

### Budget Customers
- Affordable product bundles
- Discount campaigns

---

## Folder Structure

```
customer-segmentation/
│
├── customer_segmentation.ipynb
├── Mall_Customers.csv
├── requirements.txt
├── README.md
└── .gitignore
```

---

## Installation

Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/customer-segmentation.git
```

Install dependencies

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

---

## Future Improvements

- Compare with Hierarchical Clustering
- Apply DBSCAN for density-based clustering
- Perform PCA before clustering
- Deploy the model using Streamlit

---

## Author

Ayushi Makwana

Aspiring Machine Learning Engineer

GitHub:
https://github.com/ayusshi