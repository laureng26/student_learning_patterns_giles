# Student Learning Patterns - Data Science Final Project
This project uses unsupervised machine learning to identify student learning patterns by grouping students with similar academic behaviors.

## Download Data
Download the full data zip from `https://www.kaggle.com/datasets/anlgrbz/student-demographics-online-education-dataoulad/data` and upzip the csv files into the data/raw folder.

## Steps to Reproduce Results
1. Run all cells in notebooks/initial_eda.ipynb to reproduce overall data info (optional)
2. Run all cells in src/cleaning.ipynb to clean data
3. Run all cells in notebooks/before_cluster.ipynb and notebooks/distribution_eda.ipynb to reproduce cleaned data figures (optional)
4. Run all cells in src/k_means.ipynb to fit the k means algo on the data
5. Run all cells in src/cluster.ipynb to visualize and profile the clusters. This is where we chose K=4