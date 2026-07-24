# AIT-614 -- Iowa Bridge Infrastructure Risk Analysis

Exploratory data analysis and machine learning classification on Iowa's National Bridge Inventory (NBI) data, predicting bridge condition (Good / Fair / Poor) from structural attributes and environmental exposure.

## Data

Iowa_Selected_Bridges.txt -- NBI records for Iowa bridges, including structure number, owning agency, county, year built/reconstructed, average daily traffic, main span material and design, number of spans, structure length, deck/superstructure/substructure condition ratings, overall bridge condition category, freeze-thaw cycle counts, and total precipitation.

## Notebooks

- EDA_updated.ipynb -- exploratory analysis of bridge condition against structural and environmental features (age, material, span design, traffic volume, freeze-thaw exposure, precipitation)
- - MLModeling_updated.ipynb -- classification models trained to predict bridge condition category from the above features
 
  - ## Motivation
 
  - Bridge condition ratings (deck/superstructure/substructure) are collected through periodic manual inspection. Environmental exposure -- freeze-thaw cycling and precipitation -- is a known driver of structural deterioration. This project explores how well condition category can be predicted from structural and environmental attributes alone, which is relevant to prioritizing inspection and maintenance resources.
 
  - ## Tech stack
 
  - Python, pandas, scikit-learn, Jupyter Notebook
 
  - ## Course context
 
  - Coursework project for AIT 614 (George Mason University).
  - 
