# Mall Customer Segmentation

Customer segmentation of mall shoppers using **Exploratory Data Analysis (EDA)** and **KMeans clustering**, based on annual income and spending score.

## Table of Contents
- [Overview](#overview)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Exploratory Data Analysis](#exploratory-data-analysis)
- [Model](#model)
- [Results](#results)
- [Limitations](#limitations)
- [Future Work](#future-work)

## Overview

The goal of this project is to group mall customers into meaningful segments so that marketing strategies can be targeted at each group. The workflow is:

1. Explore and clean the data (EDA)
2. Choose the number of clusters (elbow method and silhouette score)
3. Train a KMeans model
4. Profile each segment and suggest business actions

## Dataset

**File:** `Mall_Customers.csv` (200 customers, 5 columns, no missing values or duplicates)

| Column | Description |
|---|---|
| `CustomerID` | Unique customer ID |
| `Gender` | Male / Female |
| `Age` | Customer age (18-70) |
| `Annual Income (k$)` | Annual income in thousands of dollars |
| `Spending Score (1-100)` | Score assigned by the mall based on spending behaviour |

> The dataset has no transaction dates or order history, so true RFM and time-based cohort analysis are not possible. Spending Score is used as a proxy for spending, and age groups are used as cohorts.

## Project Structure

```
.
├── Mall_Customers.csv            # Raw data
├── eda.py                        # Exploratory data analysis
├── kmeans_model.py               # Clustering model
├── rfm_cohort.py                 # RFM-style scoring and age-group cohorts
├── Mall_Customers_segmented.csv  # Output with cluster labels
├── eda.png                       # EDA charts
├── requirements.txt
└── README.md
```

## Installation

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
pip install -r requirements.txt
```

**requirements.txt**
```
pandas
numpy
matplotlib
seaborn
scikit-learn
```

## Usage

```bash
python eda.py            # generates EDA charts
python kmeans_model.py   # trains the model and saves segmented data
```

Predict the segment of a new customer:

```python
predict_segment(income=90, spend_score=80)
```

## Exploratory Data Analysis



![EDA](eda.png)



Key findings:

- 112 female and 88 male customers; spending is similar across genders (51.5 vs 48.5).
- Mean age is 38.8, mean income is $60.6k, and mean spending score is 50.2.
- Age and Spending Score are moderately negatively correlated (-0.33): younger customers tend to spend more.
- Income has almost no correlation with Age or Spending Score.
- The Income vs Spending Score scatter plot shows five visible groups.

## Model

**Algorithm:** KMeans clustering (k = 5)
**Features:** Annual Income and Spending Score (standardised with `StandardScaler`)
**Choosing k:** The silhouette score peaks at k = 5 (0.555).

| k | Silhouette |
|---|---|
| 2 | 0.321 |
| 3 | 0.467 |
| 4 | 0.494 |
| **5** | **0.555** |
| 6 | 0.540 |
| 7 | 0.528 |
| 8 | 0.455 |

```python
from sklearn.cluster import KMeans
from sklearn.preprocessing import StandardScaler

X = StandardScaler().fit_transform(df[["Income", "SpendScore"]])
df["Cluster"] = KMeans(n_clusters=5, n_init=10, random_state=42).fit_predict(X)
```

## Results

| Segment | Customers | Avg Age | Avg Income (k$) | Avg Spend Score | Suggested Action |
|---|---|---|---|---|---|
| High income, high spend | 39 | 33 | 87 | 82 | Loyalty and VIP offers |
| High income, low spend | 35 | 41 | 88 | 17 | Targeted promotions |
| Low income, high spend | 22 | 25 | 26 | 79 | Discounts and trend items |
| Low income, low spend | 23 | 45 | 26 | 21 | Low-cost marketing |
| Mid income, mid spend | 81 | 43 | 55 | 50 | Standard campaigns |

> Cluster label numbers may change between runs; read segments from the profile table.

## Limitations

- Small dataset (200 rows).
- Predicting Spending Score from Gender, Age and Income performed poorly (cross-validated R² below 0), so a supervised regression model is not recommended on this data.
- No time dimension, so retention and churn cannot be analysed.

## Future Work

- Apply true RFM and cohort retention on a transactional dataset.
- Try other clustering methods (Gaussian Mixture, DBSCAN, hierarchical).
- Build a Streamlit dashboard for interactive segmentation.

## License

This project is licensed under the MIT License.
