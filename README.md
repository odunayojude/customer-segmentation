# Customer Segmentation with K-Means

Grouping 200 retail customers into 5 segments by income and spending behavior,
so a business can give each group a different offer.

## Problem
A retail business treats all customers the same way. It wants to know who its
customers are and how to target each group.

## Approach
1. Explored and validated the data (no missing values or duplicates)
2. Scaled income and spending score with StandardScaler
3. Chose k = 5 using the elbow method and silhouette score (0.55)
4. Built segments with K-Means and named each one from its profile
5. Attached a recommended action to every segment

## Results

![Customer segments](reports/segments_scatter.png)

| Segment | Customers | Avg age | Avg income (k$) | Avg spending score | Recommended action |
|---|---|---|---|---|---|
| Premium Spenders | 39 | 32.7 | 86.5 | 82.1 | VIP loyalty program |
| Enthusiastic Spenders | 22 | 25.3 | 25.7 | 79.4 | Installment plans, rewards |
| Average Customers | 81 | 42.7 | 55.3 | 49.5 | Regular promotions |
| Careful High Earners | 35 | 41.1 | 88.2 | 17.1 | Value-focused offers |
| Budget Savers | 23 | 45.2 | 26.3 | 20.9 | Low-cost discounts |

**Key insight:** Careful High Earners have the highest income but the lowest
spending. That is 18% of customers, and they are the biggest growth opportunity.

![Segment sizes](reports/segment_sizes.png)

## How to run
```bash
git clone https://github.com/odunayojude/customer-segmentation.git
cd customer-segmentation
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```
Then open `Notebooks/01_load_data.ipynb` and click **Run All**.

## Limitations
- Only 200 customers, so results are indicative, not final
- Segments use two features (income and spending score)
- Re-run the model regularly as customer behavior changes

## Tools
Python, pandas, scikit-learn, matplotlib, seaborn

## Data
Mall Customers dataset from Kaggle