# Customer Segmentation with K-Means

## Problem
A retail business wants to understand its customers so it can target them with different offers.

## Approach
- Cleaned and explored 200 customer records
- Scaled income and spending score
- Chose k = 5 using the elbow method and silhouette score (0.55)
- Named each segment and attached a recommended action

## Results
| Segment | Customers | Recommended action |
|---|---|---|
| Premium Spenders | 39 | VIP loyalty program |
| Average Customers | 81 | Regular promotions |
| Careful High Earners | 35 | Value-focused offers |
| Enthusiastic Spenders | 22 | Installment plans, rewards |
| Budget Savers | 23 | Low-cost discounts |

## How to run
pip install -r requirements.txt, then open the notebook and Run All.

## Data
Mall Customers dataset from Kaggle.

## Tools
Python, pandas, scikit-learn, matplotlib, seaborn

```python
plt.savefig("../cluster_plot.png", dpi=150, bbox_inches="tight")
plt.show()
```