# Task 6: Customer Segmentation (Mall Customers, K-Means)

Synent Technologies Data Science Internship, Task 6.

## Problem Statement

A shopping mall wants to understand its customers better. The goal is to group customers into meaningful segments using **K-Means clustering**, describe each segment, and suggest a marketing action for each one.

## Dataset

[Mall Customer Segmentation Data](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python) (Kaggle): 200 customers, 5 columns.

| Column | Description |
|---|---|
| customer_id | Unique customer ID |
| gender | Female / Male |
| age | Age in years (18 to 70) |
| annual_income | Annual income in thousand dollars (15 to 137) |
| spending_score | Score from 1 to 100 assigned by the mall based on customer behavior |

There are no missing values and no duplicates. Two customers (IDs 198 and 199, income 137 k$) are statistical outliers by the IQR rule; they were kept because they are real customers.

## Approach

1. **Load and clean:** rename columns, check missing values, duplicates and outliers, encode gender, standardize the numeric features.
2. **Exploratory analysis:** distributions, gender comparison, pairplot and correlation heatmap.
3. **Choose k:** elbow method (inertia) and silhouette score for k = 2 to 10, on two feature sets (income + spending, and age + income + spending).
4. **Final model:** K-Means with k = 5 on standardized annual income and spending score.
5. **Profile and name the segments** using average income and spending, then describe them with age and gender.
6. **Recommendations** for each segment.

## Results

### Choosing k

With income and spending score, the silhouette score peaks at **k = 5 (0.555)** and the inertia curve has a clear elbow there. Adding age made clusters less distinct (best silhouette 0.428), so age and gender were used only to describe the segments.

| k | Silhouette (income + spending) | Silhouette (age + income + spending) |
|---|---|---|
| 3 | 0.467 | 0.358 |
| 4 | 0.494 | 0.404 |
| **5** | **0.555** | 0.417 |
| 6 | 0.540 | 0.428 |

![Choosing k](images/05_choose_k.png)

### Customer segments

![Customer segments](images/06_customer_segments.png)

| Segment | Customers | Share | Avg. age | Avg. income (k$) | Avg. spending score | Female |
|---|---|---|---|---|---|---|
| Average Customers | 81 | 40.5% | 42.7 | 55.3 | 49.5 | 59% |
| Premium Customers | 39 | 19.5% | 32.7 | 86.5 | 82.1 | 54% |
| Careful Wealthy | 35 | 17.5% | 41.1 | 88.2 | 17.1 | 46% |
| Budget Savers | 23 | 11.5% | 45.2 | 26.3 | 20.9 | 61% |
| Enthusiastic Spenders | 22 | 11.0% | 25.3 | 25.7 | 79.4 | 59% |

Final model silhouette score: **0.555**.

![Age and gender by segment](images/07_segment_age_gender.png)

### Key findings

- Income and spending score are almost uncorrelated (0.01), yet customers form five clearly separated groups.
- Younger customers spend more (age and spending score correlation: -0.33). Enthusiastic Spenders and Premium Customers are the youngest segments.
- Gender is balanced in every segment (46% to 61% women), so it does not define any group.

### Marketing recommendations

| Segment | Recommended action |
|---|---|
| Premium Customers | Protect and reward: loyalty program, early access, premium services. |
| Careful Wealthy | Biggest growth opportunity: high income but low spending. Test personalized offers and exclusive events. |
| Enthusiastic Spenders | Keep engaged with trendy products, installment options and social media campaigns. |
| Average Customers | Stable base: seasonal campaigns and small upgrades to move them toward Premium. |
| Budget Savers | Low-cost promotions and discounts only. |

## Exploratory Analysis Charts

| Distributions | Gender comparison |
|---|---|
| ![Distributions](images/01_distributions.png) | ![Gender comparison](images/02_gender_comparison.png) |

| Pairplot | Correlation |
|---|---|
| ![Pairplot](images/03_pairplot.png) | ![Correlation](images/04_correlation.png) |

## Limitations

- Only 200 customers and three behavior variables.
- Clusters use income and spending score only; the spending score is assigned by the mall, not an actual purchase amount.
- K-Means assumes roughly round clusters; this works well here because the groups are clearly separated.

## Repository Contents

```
├── synent_task6_customer_segmentation.ipynb   # full analysis (Google Colab)
├── mall_customers.csv                         # original data
├── mall_customers_segmented.csv               # data with cluster and segment columns
├── images/                                    # all charts (01 to 07)
└── README.md
```

## How to Run

Open the notebook in Google Colab and run all cells. The dataset is downloaded automatically with `kagglehub`.

Libraries: pandas, numpy, matplotlib, seaborn, scikit-learn, kagglehub.
