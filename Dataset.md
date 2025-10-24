Dataset
● Synthetic Circle - This dataset comprises 10000 two-dimensional points arranged into
100 circles, each containing 100 points. It was designed to evaluate clustering
algorithms by providing a clear and structured clustering challenge.
○ Dataset Characteristics - Multivariate
○ Feature Type - Real Numbers
○ # Instances - 10000
○ # Features - 2
○ Target Variable - Integer

Objectives
● Get hands-on with clustering methods: understand, implement, and compare.
● Explore how dimensionality reduction affects clustering results.
● Practice data exploration, preprocessing, clean code, and clear reporting.
● Improve ability to interpret results: strengths, weaknesses, and use cases.

Deliverable
● Well-structured with sections, headings, and subheadings
● Clean and readable, with comments and meaningful variable names
● Written like a report: includes explanations, visualizations, and discussion (not just code)
● Fully cited: any references (papers, blogs, documentation) must be acknowledged

Tasks / Outline
1. Introduction
● Briefly describe the datasets: its features and what “conflicting” means.
● State the objective of this notebook.

2. Exploratory Data Analysis (EDA)
● Summarize the datasets: number of samples, features, data types, missing values.
● Visualize important feature distributions and correlations.
● Identify any potential data quality issues.

3. Preprocessing
● Handle missing values (imputation or removal).
● Encode categorical variables (One-Hot Encoding or similar).
● Normalize or standardize numerical features.
● (Optional) Perform feature selection or engineering, undersampling and other
techniques.

4. Clustering Methods
Use at least two clustering algorithms (choose from K-Means, ROCK, Hierarchical,
DBSCAN, Gaussian Mixture Models, etc.) across the 2 datasets.

For each method:
● Choose and explain hyperparameters (e.g., number of clusters, distance metric).
● Visualize results (cluster assignments, cluster sizes, 2D plots).
● Evaluate clusters with metrics (e.g., silhouette score, Davies–Bouldin index).
● Discuss pros and cons and use cases of this method.

5. Dimensionality Reduction
Apply at least one dimensionality reduction techniques (e.g., PCA, LDA etc) to each dataset.
● Visualize the data after reduction.
● Explain why each method was chosen.

6. Clustering After Dimensionality Reduction
● Re-run your clustering methods on the reduced data.
● Compare results before vs. after reduction:
○ Are clusters more compact, more separated, or less meaningful?
○ Compare quantitative metrics and provide qualitative observations.

7. Comparison & Discussion
● Which clustering methods worked best?
● How did dimensionality reduction affect clustering performance?
● What are the limitations of your approach?

8. Conclusion
● Summarize key findings and insights from the exercise.

9. References

● Cite all external sources used (papers, documentation, tutorials).

