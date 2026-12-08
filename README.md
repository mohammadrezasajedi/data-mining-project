# Data Mining Coursework

Three Python notebooks covering PCA, market basket analysis, and customer segmentation.

| Notebook | Dataset | Methods |
| --- | --- | --- |
| `adult-income-pca.ipynb` | Adult Census Income | Manual PCA, explained variance, K-means |
| `instacart-market-basket-analysis.ipynb` | Instacart Market Basket Analysis | Apriori, association rules, experimental regression and reorder prediction |
| `mall-customer-segmentation.ipynb` | Mall Customers | K-means, DBSCAN, Ward hierarchical clustering |

## Setup

Install the dependencies:

    python3 -m pip install jupyter pandas numpy matplotlib seaborn scikit-learn scipy mlxtend kneed

Place each dataset's CSV files next to its notebook:

- Adult Census Income: `adult.csv`
- Instacart: `aisles.csv`, `departments.csv`, `products.csv`, `orders.csv`,
  `order_products__prior.csv`, `order_products__train.csv`
- Mall Customers: `Mall_Customers.csv`

## Status

The Instacart regression and reorder prediction sections are experimental.

## Credits

The PCA exercise was designed by Amirerfan Teimoori, as credited in the notebook.
