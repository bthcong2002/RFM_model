# RFM Customer Segmentation: Supermarket Sales

Exploratory analysis and customer segmentation of supermarket sales data, using the **RFM model** (Recency, Frequency, Monetary) and clustering (**K-means**, **Hierarchical Agglomerative Clustering**), with **PCA** for dimensionality reduction and statistical tests.

**Dashboard:** [Looker Studio report](https://lookerstudio.google.com/u/0/reporting/dd7d3227-046c-4d0c-adde-56bd53045c9e/page/XHqQD)

## Dataset

`supermarket_sales.csv`: the public *Supermarket Sales* dataset, 1,000 invoices from 3 branches (Yangon, Mandalay, Naypyitaw), January to March 2019. Columns include invoice, branch, city, customer type (Member / Normal), gender, product line, unit price, quantity, total, date, time, payment method and rating.

> **Important:** the dataset has **no customer ID**. The notebook creates a `Customer ID` from 1 to 200 at random, drawn from a range depending on gender and customer type (for example female members get 1 to 49), and the draw is not seeded. So the RFM and K-means results show **the method**, not the behaviour of real customers, and numbers change a little on every run. With real customer IDs the same code can be reused as is.

## What the notebook does (`RFM_modeling.ipynb`)

| Step | Content |
|---|---|
| 1. Cleaning | Check missing values and types, convert `Date`, drop the uncorrelated `gross margin percentage` column |
| 2. Exploration | Customers by type and gender, satisfaction levels from `Rating`, monthly revenue by city, product lines, payment methods |
| 3. RFM scoring | Recency, Frequency and Monetary per customer; each scored 1 to 5 by quintile; the total score maps to four groups: low potential (1 to 3), regular (4 to 6), potential (7 to 10) and VIP (11 and above) |
| 4. K-means | Skewness check, Box-Cox transform and standard scaling, elbow method to choose k = 4, cluster profiles by mean R, F and M |
| 5. Cohort and retention | First-purchase month cohorts and retention rate, exported to Google Sheets for the dashboard |
| 6. HAC | Min-max scaling, dendrograms with several linkage methods, Ward linkage with k = 3 on rating and total |
| 7. Hypothesis tests | Chi-square (gender and product line: p = 0.33, no evidence of dependence) and one-way ANOVA (total by product line: p = 0.89, no evidence of a difference) |
| 8. PCA | RFM table reduced to 2 components, which keep about 93% of the variance, and plotted by customer group |

## How to run

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn plotly pydotplus imageio pygsheets
jupyter notebook RFM_modeling.ipynb
```

- The notebook was written in Google Colab and reads `/content/supermarket_sales.csv`. Change the path in the first data cell to run it locally.
- The cells that write to Google Sheets (`pygsheets`) need a Google service-account key. **That key is not in this repository and must never be committed.** Skip those cells to run the analysis without the dashboard export.
- It was written with an older seaborn: `sns.distplot` shows a deprecation warning in recent versions and can be replaced by `histplot`.

## Limitations

- Random customer IDs (see above), so segments are illustrative.
- Three months of data is too short to judge real retention.
- K = 4 for K-means is chosen visually from the elbow plot; no silhouette score is reported.

## Files

```
RFM_modeling.ipynb     full analysis
supermarket_sales.csv  data
README.md
```
