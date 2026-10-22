# OSMI Workplace Clusters

Clusters tech employees by their answers to the OSMI Mental Health in Tech Survey 2016, to show where an HR mental health programme should start.

The notebook keeps the 1,146 employees (self-employed respondents are dropped), one-hot encodes 28 questions about the current workplace and the employee's own mental health into 97 binary columns, and clusters them with k-means (k = 4). It checks the result against two other seeds and Ward's hierarchical clustering, shows the clusters in two dimensions with PCA and t-SNE, and describes each cluster with heatmaps. Age, gender, country and job role stay out of the clustering and are only used to describe the clusters afterwards.

## Dataset

OSMI Mental Health in Tech Survey 2016: 1,433 respondents, 63 questions. The CSV is included in `Data/`, so no download is needed. Licence: CC BY-SA 4.0.

https://www.kaggle.com/datasets/osmi/mental-health-in-tech-2016

> Open Sourcing Mental Illness. (2019). *OSMI mental health in tech survey 2016* (Version 2) [Data set]. Kaggle. https://www.kaggle.com/datasets/osmi/mental-health-in-tech-2016

## Setup

Python 3.13 (the results below come from Python 3.13.7 on Windows).

```bash
pip install -r requirements.txt
```

## Run

Open `Mental Health Clustering.ipynb` in Jupyter or VS Code and run all cells. It runs on a CPU in under a minute and saves the figures to `Figures/`.

The seed is fixed at 42392. On another operating system, k-means can still assign a few employees differently, so the cluster sizes may be off by a handful.

## Results

| Cluster                   | Employees |
| ------------------------- | --------- |
| Safe, with condition      | 275       |
| Unsafe, without condition | 251       |
| Safe, without condition   | 236       |
| Unsafe, with condition    | 384       |

The clusters split employees by two things: whether they report a mental health condition, and whether they feel safe talking about mental health at work. The average silhouette width at k = 4 is only 0.057, so the clusters overlap a lot. Two other seeds reproduce them closely (adjusted Rand index 0.959 and 0.921), while Ward's hierarchical clustering agrees less (0.411).

**Recommendation:** start with the largest cluster, "Unsafe, with condition": 384 people (34%) who have a condition and don't feel safe talking about it at work. Two measures fit their answers best: a clear and confidential process for taking leave, and training for managers. Both should be offered to all staff, because sorting real employees by their health would expose the people the programme wants to protect.

![The four clusters in two dimensions, with PCA and t-SNE](Figures/clusters_2d.png)

These are the answers that set each cluster apart most:

![Heatmap of the most distinctive answers per cluster](Figures/cluster_profiles.png)

## Sources

The papers cited in the notebook:

- Hubert, L., & Arabie, P. (1985). Comparing partitions. *Journal of Classification, 2*(1), 193–218. https://doi.org/10.1007/BF01908075
- Jolliffe, I. T., & Cadima, J. (2016). Principal component analysis: A review and recent developments. *Philosophical Transactions of the Royal Society A, 374*(2065), Article 20150202. https://doi.org/10.1098/rsta.2015.0202
- MacQueen, J. B. (1967). Some methods for classification and analysis of multivariate observations. In *Proceedings of the Fifth Berkeley Symposium on Mathematical Statistics and Probability* (Vol. 1, pp. 281–297). University of California Press. https://projecteuclid.org/euclid.bsmsp/1200512992
- Rousseeuw, P. J. (1987). Silhouettes: A graphical aid to the interpretation and validation of cluster analysis. *Journal of Computational and Applied Mathematics, 20*, 53–65. https://doi.org/10.1016/0377-0427(87)90125-7
- van der Maaten, L., & Hinton, G. (2008). Visualizing data using t-SNE. *Journal of Machine Learning Research, 9*, 2579–2605. https://jmlr.org/papers/volume9/vandermaaten08a/vandermaaten08a.pdf
- Ward, J. H., Jr. (1963). Hierarchical grouping to optimize an objective function. *Journal of the American Statistical Association, 58*, 236–244.
