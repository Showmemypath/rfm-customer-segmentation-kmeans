# Customer Segmentation using RFM and K-Means

## Problem
Segment e-commerce customers into meaningful groups based on purchase behavior, using only raw transaction data, to support targeted marketing decisions.

## Dataset
[UCI Online Retail Dataset](https://archive.ics.uci.edu/dataset/352/online+retail) — ~540k transaction-level records (one row per item purchased) from a UK-based online retailer, including invoice number, product, quantity, unit price, customer ID, and country.

## Approach

**Data Cleaning**
- Dropped rows with missing `Description`, negative/zero quantity and price (returns/cancellations), and duplicate rows

**Feature Engineering (RFM)**
- Loaded cleaned data into SQLite and used SQL `GROUP BY` aggregations to compute, per customer:
  - **Recency** — days since last purchase (relative to the most recent transaction in the dataset)
  - **Frequency** — count of distinct invoices
  - **Monetary** — total spend (quantity × unit price)

**EDA**
- Univariate analysis on each RFM feature individually (distributions, boxplots, outlier counts)
- Bivariate analysis via correlation matrix and pairplot
- Found all three features heavily right-skewed with outliers

**Preprocessing**
- Applied `log1p` transform to reduce skew
- Standard-scaled features before clustering
- Kept outliers in (rather than removing/capping), since high-value outlier customers are a meaningful segment in RFM analysis, not noise

**Model Selection**
- Evaluated k = 2 to 10 using the Elbow method (inertia), Silhouette score, and Davies-Bouldin score
- Selected **k = 3** — best balance of cluster separation and business interpretability over higher-k options with marginally better scores

## Results

Three customer segments emerged consistently across runs:

| Segment | Recency | Frequency | Monetary |
|---|---|---|---|
| **Lapsed, Mid-High Spenders** | Older purchases | Low (0–2 orders) | Mid–high spend |
| **Lapsed, High Spenders** | Older purchases | Low (0–2 orders) | Highest spend, largest customer share by value |
| **Recently Active, Mixed Spend** | Most recent purchases | Wide range | Widest spend range (both low and high spenders) |

## Tools
Python, Pandas, NumPy, SQLite, Scikit-learn, Matplotlib, Seaborn, Plotly

## How to Run

```bash
git clone https://github.com/Showmemypath/rfm-customer-segmentation-kmeans.git
cd rfm-customer-segmentation-kmeans
pip install -r requirements.txt
```

Open `rfm-customer-segmentation-kmeans.ipynb` in Jupyter and run all cells. The dataset downloads automatically via `kagglehub` and the SQLite database is generated on first run.

## Project Structure
```
├── rfm-customer-segmentation-kmeans.ipynb       # Full analysis: cleaning, SQL feature engineering, EDA, modeling, evaluation
├── README.md
├── requirements.txt
└── .gitignore
```