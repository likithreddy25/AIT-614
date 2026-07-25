# AIT-614 -- Iowa Bridge Infrastructure Risk Analysis

Exploratory data analysis and PySpark ML classification on Databricks, predicting Iowa bridge condition (Good / Fair / Poor) from structural attributes and environmental exposure, using the National Bridge Inventory (NBI) dataset.

## Data

Iowa_Selected_Bridges.txt -- NBI records for Iowa bridges (23,716 rows after cleaning), including structure number, owning agency, county, year built/reconstructed, average daily traffic, main span material and design, number of spans, structure length, deck/superstructure/substructure condition ratings, overall bridge condition category, freeze-thaw cycle counts, and total precipitation.

## Notebooks

- EDA_updated.ipynb -- Databricks/PySpark exploratory analysis: schema profiling, null-count auditing, descriptive statistics (df.describe()), and visualizations over structural and environmental features.
- MLModeling_updated.ipynb -- PySpark MLlib classification pipeline (VectorAssembler feature engineering, median imputation, 70/30 train/test split) comparing Logistic Regression (AUC 0.864) against a Random Forest Classifier (AUC 0.905, 100 trees), with accuracy/precision/recall/F1 and confusion-matrix evaluation; bridge age was the dominant predictor by feature importance.
 
  - ## Motivation
 
  - Bridge condition ratings (deck/superstructure/substructure) are collected through periodic manual inspection. Environmental exposure -- freeze-thaw cycling and precipitation -- is a known driver of structural deterioration. This project explores how well condition category can be predicted from structural and environmental attributes alone, which is relevant to prioritizing inspection and maintenance resources.
 
  - ## Tech stack
 
  - Python, PySpark (Spark SQL, Spark MLlib), Databricks, Jupyter Notebook
 
  - ## Course context
 
  - Coursework project for AIT 614 (George Mason University).
 
