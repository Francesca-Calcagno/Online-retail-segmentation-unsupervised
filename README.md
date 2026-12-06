# Online Retail Segmentation (Unsupervised Learning)

Exploratory analysis and segmentation of the **Online Retail II** dataset (UCI) in R: univariate analysis, PCA and a systematic comparison of clustering methods with internal and external validation.

Course project for *Data Analysis* (Prof. Antonio Punzo). The full write-up is in [`report/report.pdf`](report/report.pdf); the analysis source is [`analysis.Rmd`](analysis.Rmd).

## Dataset

[Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) (UCI Machine Learning Repository): transactions of a UK-based online store between December 2009 and December 2011, over one million rows. The data file is **not included**: download it from UCI and place `online_retail_II.xlsx` in a `data/` folder.

## Pipeline

**1. Cleaning.** Removal of rows without `CustomerID`, exact sale/return pairs, cancellations (invoices starting with "C"), non-positive prices and duplicates. From 1,067,371 rows to 778,024.

**2. Engineered features.** `TotalAmount`, `z_UnitPrice_in_SKU` (price anomaly within the same product), `season_sin` / `season_cos` (cyclical encoding of the month) and `qty_share_inv` (share of the line in the invoice quantity).

**3. Univariate analysis.** Distributions, outliers and parametric fits (lognormal, gamma, Weibull; mixtures for the price z-score).

**4. PCA.** Standardised PCA on six variables. PC1 (31.2%) contrasts price with quantity and line weight; PC2 (18.8%) captures seasonality. The first four components explain about 80% of the variance.

**5. Clustering.** Clustering tendency (Hopkins statistic 0.988) and comparison of:
- hierarchical clustering (average, complete, centroid and Ward linkage; Euclidean and Manhattan distance)
- k-means
- PAM (Euclidean and Manhattan)
- Gaussian mixture models (`mclust`)

Each solution is evaluated with silhouette width and Dunn index, and compared with the customer country using confusion matrices, adjusted Rand index and Meilă's variation of information.

## Main findings

- The selected solution is **hierarchical clustering with complete linkage and Manhattan distance, k = 3**, chosen as the best compromise between quality, stability and interpretability (average silhouette 0.19, Dunn 0.026).
- The structure is moderate: the clusters are practical segments, not sharply separated natural groups.
- Clusters are not driven by geography (adjusted Rand index close to zero against country).

## Limitations

- The unit of analysis is the **transaction line**, not the customer.
- Clustering is run on a **random sample of 800 lines** (`set.seed(1)`) for computational reasons.

## Reproduce

Install the R packages used in the report (among others `readxl`, `dplyr`, `ggplot2`, `cluster`, `factoextra`, `NbClust`, `fpc`, `mclust`, `psych`), put the dataset in `data/` and knit `analysis.Rmd`.

## Author

**Francesca Calcagno**, Master's student in Data Science
[LinkedIn](https://www.linkedin.com/in/francesca-calcagno-9554a5381/) · [GitHub](https://github.com/Francesca-Calcagno)
