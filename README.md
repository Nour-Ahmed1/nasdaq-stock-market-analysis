# NASDAQ Stock Market Analysis & Risk Classification

> An end-to-end Data Science pipeline fetching live market data via the NASDAQ API, featuring comprehensive EDA, market concentration analysis, and risk classification.

## About The Project

This project demonstrates a complete data workflow applied to real-time US Stock Market data. Instead of relying on static datasets, it integrates with the NASDAQ API to fetch current market snapshots, cleans and processes the data, and extracts actionable insights using advanced visualization techniques.

A key focus of this project is understanding market structure, including identifying market concentration (the dominance of mega-cap companies) and calculating shares outstanding. Finally, a Machine Learning classification model is applied to categorize stocks based on their daily volatility and risk levels.

## Pipeline Architecture & Key Features

1. **Live Data Collection:** Successfully fetched and parsed over 5,000 rows of real-time market data in JSON format directly from the **NASDAQ API** using the `requests` library.
2. **Data Cleaning & Preprocessing:** 
   * Handled inconsistent data types, null values, and special characters using robust Regex operations.
   * Converted raw financial strings into numeric formats suitable for analysis.
3. **Exploratory Data Analysis (EDA):**
   * Generated Five-Number Summaries and measured skewness.
   * Categorized companies into Mega, Large, Mid, and Small/Micro Cap.
   * Calculated and visualized Correlation Matrices.
4. **Data Visualization:** Utilized Matplotlib, Seaborn, and **Plotly (Treemaps)** to visualize market concentration, price distributions (using log scales), and Risk vs. Reward relationships.
5. **Machine Learning Classification:** Built and evaluated a **Decision Tree Classifier** to predict stock risk levels based on market cap and price dynamics, including Confusion Matrix evaluation.

## Tech Stack

* **Language:** Python
* **Data Collection:** `requests` (API Integration)
* **Data Manipulation:** Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn, Plotly
* **Machine Learning:** Scikit-Learn (Decision Tree, Classification Metrics)
* **Environment:** Jupyter Notebook
