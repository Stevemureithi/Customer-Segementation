
📊 Project Summary — Unsupervised Learning Test (Customer Segmentation)

This project applies unsupervised learning techniques on the Kaggle Customer Segmentation dataset (source
). The goal is to explore, clean, visualize, and cluster customer data to identify meaningful behavioral segments.

Part A — Load & Basic EDA (Tasks 1–8)

Loaded the dataset into Pandas, examined shape, column names, dtypes, and displayed the first rows.

Performed initial exploratory analysis: counted unique values, identified most common categories, and checked for missing values.

Summarized numeric features (Age, Income, Spending Score) using descriptive statistics (mean, median, std, quartiles).

Created categorical bins from Age (e.g., Young, Adult, Senior) and counted group sizes.

Detected unrealistic values (e.g., negative or zero income/spending).

Verified the uniqueness of customer IDs and identified the most frequent group.

Part B — Data Cleaning & Filtering (Tasks 9–15)

Removed rows with missing values in key columns (noting trade-offs between data completeness and dataset size).

Dropped duplicate entries and reported counts.

Filtered out underage customers (Age < 18).

Created new categorical features from numeric values using conditional logic (e.g., “High Spender”).

Imputed missing numeric values with column means.

Grouped customers into categories using quantile-based bucketing (e.g., Low/Medium/High spenders).

Scaled numeric features (StandardScaler) to prepare for clustering.

Part C — Aggregation & Feature Engineering (Tasks 16–22)

Used groupby to compute average income by gender.

Aggregated max, min, and mean statistics per group for numeric columns.

Engineered new features, such as the income-to-age ratio.

Flagged “high-value customers” based on above-average income and spending.

Measured correlations between numeric features.

Compared gender-based differences in average spending score.

Built pivot tables for spending score segmented by age group and gender.

Part D — Visualizations & Group Exploration (Tasks 23–27)

Plotted histograms of Age to see distribution.

Created bar charts of average spending score by gender.

Built scatterplots of Annual Income vs Spending Score to observe potential clusters.

Constructed boxplots of Spending Score by age group.

Generated heatmaps of feature correlations to detect relationships.

Part E — Dimensionality Reduction (Tasks 28–31)

Applied PCA on scaled Income and Spending Score, and plotted explained variance.

Visualized the first two PCA components, colored by Gender.

Ran t-SNE to generate a nonlinear 2D embedding.

Compared PCA vs t-SNE plots, finding t-SNE generally showed tighter clusters.

Part F — Clustering & Evaluation (Tasks 32–40)

Ran K-Means clustering for k=2–10 and plotted the elbow curve.

Calculated silhouette scores to determine the best k.

Visualized clusters with scatter plots.

Conducted Hierarchical clustering using Ward’s method and plotted a dendrogram.

Cut the dendrogram at k clusters and compared with K-Means using the Adjusted Rand Index (ARI).

Profiled clusters by computing average Age, Income, and Spending Score.

Checked cluster sizes for balance (flagging overly small clusters).

Tested K-Means stability by running with different random states and comparing ARI scores.

Exported the dataset with final cluster labels to CSV for downstream analysis.

✅ Key Takeaways

Data required cleaning (handling missing values, duplicates, unrealistic entries, scaling).

PCA gave a linear view of variance; t-SNE highlighted nonlinear structures more effectively.

K-Means clustering (validated with silhouette scores and ARI) produced clear, interpretable clusters.

Cluster profiling revealed distinct customer segments by income, age, and spending behavior, supporting potential business applications like targeted marketing.

Exported labeled dataset is ready for further modeling or reporting."# Customer-Segementation" 
