Auditing Arabica Cupping Scores

ISE 291 – Introduction to Data Science
Section F07 – Team 8

Project Objectives

The project aims to estimate Cupper Points using sensory ratings and coffee production characteristics to help quality-control teams identify records that may need further review.

Methodology

* Data cleaning and preparation of 1,311 Arabica coffee records.
* Exploratory data analysis using descriptive statistics, visualizations, correlation analysis, and PCA.
* Comparison of Linear Regression, Ridge, and Lasso using an 80/20 train-test split and five-fold cross-validation.
* Clustering using K-Means and Agglomerative Clustering.

Key Findings

* Flavor, Aftertaste, and Balance had the strongest correlations with Cupper Points.
* Lasso achieved the lowest cross-validation MSE.
* The selected model achieved an RMSE of 0.2286 and an R² of 0.6669.
* The model can support scoring consistency checks but should not replace professional cuppers.

My Contribution

I conducted the exploratory data analysis and model planning (Sections 7 and 8).

Project Files

* ISE291_project.ipynb
* arabica_ratings_raw.csv
