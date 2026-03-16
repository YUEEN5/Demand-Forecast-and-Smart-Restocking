# Demand-Forecast-and-Smart-Restocking System

## Overview
This project presents an intelligent inventory management system that predicts product demand and recommends optimal restocking decisions for retail stores. The system combines machine learning-based demand forecasting with inventory optimization techniques to support data-driven restocking strategies.

The framework is designed to handle large-scale retail datasets containing thousands of items with varying sales patterns.

---

## Problem Statement
Retail businesses often face challenges in managing inventory efficiently due to fluctuating demand and limited forecasting capabilities. Overstocking increases storage costs while understocking leads to lost sales.

This project aims to develop an automated system capable of forecasting product demand and generating intelligent restocking recommendations.

---

## Solution
The proposed solution integrates time-series forecasting with inventory optimization techniques. Products are first grouped based on their sales patterns using clustering methods, and separate forecasting models are trained for each cluster.

The predicted demand is then combined with the Economic Order Quantity (EOQ) model to determine optimal restocking quantities and reorder points.

To improve decision transparency, a Large Language Model (LLM) is also used to generate natural language explanations for restocking recommendations.

---

## Key Features
- Demand forecasting for large-scale retail datasets
- Cluster-based forecasting for improved prediction accuracy
- Automated restocking recommendation using EOQ
- Explainable AI component using LLM
- Scalable framework capable of handling thousands of products

---

## Methodology

### 1. Data Preprocessing
Sales transaction data is cleaned and aggregated into time-series format.

### 2. Feature Extraction
Statistical features such as variance, entropy, and sales patterns are extracted from product time series.

### 3. Product Clustering
Products are grouped using **K-Means clustering** based on similar demand patterns.

### 4. Demand Forecasting
Separate **LightGBM models** are trained for each cluster to predict future demand.

### 5. Restocking Optimization
The **Economic Order Quantity (EOQ)** formula is used to compute optimal restocking quantities and reorder points.

### 6. Explainable AI
A **Large Language Model (LLM)** analyzes historical data and forecast results to generate explanations for restocking decisions.

---

## Technologies Used

- Python
- LightGBM
- Scikit-learn
- Pandas
- NumPy
- Time Series Analysis
- Large Language Models (Google Gemini)

---

## Results
The cluster-based forecasting approach significantly improved prediction performance compared to the baseline model.

Key improvements:
- **19% increase in R²**
- **53% reduction in Mean Absolute Error (MAE)**

These improvements enabled more accurate restocking decisions and reduced inventory inefficiencies.

---

## Project Structure
