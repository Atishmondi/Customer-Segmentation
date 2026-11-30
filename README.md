# Customer Segmentation

Grouping shopping-mall customers into segments with K-Means clustering on age, annual income and spending score.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Atishmondi/Customer-Segmentation/blob/main/customer_segmentation.ipynb)

## Dataset

200 mall customers with gender, age (18–70), annual income ($15k–$137k) and a spending score from 1 to 100.

## Approach

- Selected age, annual income and spending score as features, and standardised them
- Used the elbow method (k = 1–10) to choose the number of clusters
- Fitted K-Means with k = 3 and profiled each cluster

| Elbow curve | Segments |
|---|---|
| ![Elbow curve](docs/elbow.png) | ![Customer segments](docs/segments.png) |

## Segments found

| Cluster | Customers | Avg age | Avg income | Avg spending score | Profile |
|---|---|---|---|---|---|
| 0 | 69 | 53 | $46k | 39 | Older, moderate income, cautious spenders |
| 1 | 38 | 39 | $87k | 20 | High earners who spend little |
| 2 | 93 | 28 | $61k | 71 | Young, mid income, high spenders |

Cluster 1 is the clearest marketing opportunity: these customers have money but aren't spending it in the mall. Cluster 2 is the core high-value audience.

## Run it

Open the notebook in Colab with the badge above. Upload the customer CSV and update the path in the loading cell. To run it locally:

```bash
pip install pandas scikit-learn seaborn matplotlib
jupyter notebook customer_segmentation.ipynb
```

Full write-up: [customer-segmentation-report.docx](customer-segmentation-report.docx)
