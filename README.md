# Netflix Clustering & Recommendations | Python & scikit-learn

**Python · scikit-learn · Natural language processing · Unsupervised learning**

How can we group similar films and series when we have catalogue metadata but no viewer ratings? This project compares clustering methods and uses text similarity to recommend related titles.

[Analysis notebook](Netflix__Movies_and_TV_Shows_Clustering.ipynb) · [Dataset](NETFLIX%20MOVIES%20AND%20TV%20SHOWS%20CLUSTERING.csv) · [Recommendation code preview](Recommendation%20Code.png)

## Two ways to explore the catalogue

| Task | Approach | Output |
| --- | --- | --- |
| Find groups of similar titles | Reduce the feature space with PCA, retaining 95% of variance. Compare K-means and agglomerative clustering. | Groups of titles with similar attributes |
| Find neighbours for a single title | Transform content descriptions with TF-IDF and rank items by cosine similarity. | A list of related titles |

[View the dendrogram](Dendogram.png) · [View the hierarchical clusters](Agglomerative%20Cluster.png)

## Running the notebook

Download the CSV and update the notebook’s original Google Drive path. Run the preprocessing cells before fitting the models. For a quick trial, use a smaller sample before computing the full pairwise similarity matrix.

## Evaluation

Use silhouette scores to compare cluster separation. For recommendations, inspect results for a range of seed titles and check whether the matches are relevant and diverse. Similarity alone cannot predict what an individual viewer will enjoy.
